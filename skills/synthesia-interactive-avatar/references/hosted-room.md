# Hosted Room Quickstart — Synthesia Interactive Avatar

Use this when the user has **no LiveKit project** (or wants the quickest start). Synthesia hosts the room and avatar; the user's backend starts a session, and their agent and browser join with the tokens it returns.

The runnable version is [interactive-avatar-quickstarts/hosted-room](https://github.com/synthesia-ai/interactive-avatar-quickstarts/tree/main/hosted-room).

## Prerequisites — gather before writing code

1. **Synthesia API key** from a workspace with Interactive Avatar access, with the `interactive_avatars:write` scope.
2. **A deployment ID** (`dep_…`). The user creates it in Synthesia Studio (**Build with API → Synthesia hosts the room**) and picks the avatar there; you can't create it. Without one, use GREENFIELD instead.
3. **OpenAI API key** with Realtime access (or keys for the providers the user prefers).
4. **Python 3.10+.**

## Project setup

```bash
uv add "livekit-agents[openai]~=1.8" python-dotenv
```

`.env.example` (commit it, never `.env`):

```bash
SYNTHESIA_API_KEY=
SYNTHESIA_DEPLOYMENT_ID=
OPENAI_API_KEY=
```

The user fills in `.env` themselves; never ask for keys in chat.

## Backend: start a session

```python
SESSIONS_URL = "https://developers.synthesia.io/api/interactive-avatars/sessions"
running_agents: set[asyncio.Task] = set()

async with (
    aiohttp.ClientSession(timeout=aiohttp.ClientTimeout(total=15)) as http,
    http.post(
        SESSIONS_URL,
        json={"deploymentId": os.environ["SYNTHESIA_DEPLOYMENT_ID"]},
        headers={"Authorization": f"Bearer {os.environ['SYNTHESIA_API_KEY']}"},
    ) as resp,
):
    body = await resp.json(content_type=None)
    if resp.status != 201:
        raise RuntimeError(f"{body.get('code')}: {body.get('detail')} ({body.get('requestId')})")

conn = body["connection"]
task = asyncio.create_task(run_agent(conn["livekitUrl"], conn["agentToken"]))
running_agents.add(task)  # keep a reference, or the task can be garbage-collected
task.add_done_callback(running_agents.discard)
return {"url": conn["livekitUrl"], "token": conn["participantToken"]}  # to the browser
```

- Send `deploymentId` alone. Adding `avatarIds`, `livekitUrl` or `livekitToken` fails with `400 validation_error`.
- **60-second window.** Both tokens and `joinBy` expire 60 s after the session starts, so start the agent immediately.
- **One agent per session.** A task in the web server is fine for a demo. In production, hand each `agentToken` to a worker (job queue).
- `agentToken` never goes to the browser. Put the endpoint behind the app's auth and cap concurrent sessions: every call starts a session, and an open endpoint can use up the workspace's concurrent-session limit.

## Agent

```python
import asyncio
from collections.abc import Callable

from livekit import rtc
from livekit.agents import Agent, AgentSession, room_io, utils
from livekit.agents.types import ATTRIBUTE_PUBLISH_ON_BEHALF
from livekit.agents.voice.avatar import DataStreamAudioOutput
from livekit.plugins import openai

JOIN_TIMEOUT = 60  # seconds; matches the session's joinBy window


async def run_agent(livekit_url: str, agent_token: str) -> None:
    room = rtc.Room()
    await room.connect(livekit_url, agent_token)  # billing starts when the agent joins
    try:
        avatar, user = await asyncio.wait_for(
            asyncio.gather(_participant(room, _is_avatar(room)), _participant(room, _is_user)),
            JOIN_TIMEOUT,
        )
        ended = asyncio.Event()

        def on_left(p: rtc.RemoteParticipant) -> None:
            if p.identity == user.identity:  # any reason, including a crashed tab
                ended.set()

        room.on("participant_disconnected", on_left)
        room.on("disconnected", lambda *_: ended.set())  # session ended
        if user.identity not in room.remote_participants:  # left before the avatar arrived
            ended.set()

        async with utils.http_context.open():  # plugins need an HTTP session outside a worker
            session = AgentSession(llm=openai.realtime.RealtimeModel(voice="ash"))
            # The avatar takes speech over a data stream, not a published track.
            session.output.audio = DataStreamAudioOutput(
                room,
                destination_identity=avatar.identity,
                wait_remote_track=rtc.TrackKind.KIND_VIDEO,
            )
            session.on("close", lambda _: ended.set())
            try:
                await session.start(
                    agent=Agent(instructions="You are a friendly assistant. Keep replies short."),
                    room=room,
                    room_options=room_io.RoomOptions(participant_identity=user.identity),
                    record=False,
                )
                session.generate_reply(instructions="Greet the user briefly.")
                await ended.wait()
            finally:
                await session.aclose()
    except asyncio.TimeoutError:
        pass  # avatar or user didn't join in time
    finally:
        await room.disconnect()  # leaving ends billing


def _is_avatar(room: rtc.Room) -> Callable[[rtc.RemoteParticipant], bool]:
    # The avatar publishes on behalf of this agent.
    me = room.local_participant.identity
    return lambda p: p.attributes.get(ATTRIBUTE_PUBLISH_ON_BEHALF) == me


def _is_user(p: rtc.RemoteParticipant) -> bool:
    return p.kind == rtc.ParticipantKind.PARTICIPANT_KIND_STANDARD


async def _participant(room, match) -> rtc.RemoteParticipant:
    found = asyncio.get_running_loop().create_future()

    def check(p):
        if not found.done() and match(p):
            found.set_result(p)

    def on_attributes(_changed, p):
        check(p)

    room.on("participant_connected", check)
    room.on("participant_attributes_changed", on_attributes)
    try:
        for p in room.remote_participants.values():
            check(p)
        return await found
    finally:
        room.off("participant_connected", check)
        room.off("participant_attributes_changed", on_attributes)
```

Rules that aren't obvious from the code:

- **Speech goes over the data stream** (`DataStreamAudioOutput` to the avatar's identity). The avatar ignores a published audio track, so a plain `AgentSession` without this joins fine but the avatar never speaks.
- **Find the avatar by attribute.** The session response has no avatar identity. The avatar's `lk.publish_on_behalf` attribute equals the agent's identity.
- **Outside a LiveKit worker:** wrap plugin use in `utils.http_context.open()` and pass `record=False`. No `JobContext`, `agent.py dev` or Agent Console: the room is Synthesia's.
- **No LiveKit Inference.** It bills a LiveKit project the user doesn't have here. Use each provider's own plugin and key.
- **Always leave.** Synthesia bills while the agent is in the room. Leave when the user disconnects for any reason (`AgentSession` only closes on a clean leave, not a crashed tab), or after `JOIN_TIMEOUT`.
- **Pipecat can't join a hosted room yet** (`pipecat-synthesia` always creates its own session). For Pipecat, use the user's own LiveKit room instead.

## Frontend

Any LiveKit client: see the quickstart's `index.html`. The avatar arrives as a normal participant with an audio and a video track; attach both to one `<video>` element. If setup fails after `room.connect` (for example, mic denied), disconnect so the session ends.

## Call limits

Session length (default 20 min) and inactivity timeout (default 5 min) are set on the deployment in Studio, not in code.

## Errors from `POST /sessions`

Responses are `application/problem+json` with `code`, `detail` and `requestId` (quote it to Synthesia support).

| `code` (HTTP) | Fix |
| --- | --- |
| `unauthenticated` (401) | Key invalid or expired. |
| `401` / `403` with a valid key | Key lacks `interactive_avatars:write`. |
| `unknown_reference` (404) | Deployment ID doesn't exist, isn't an API deployment, or is in another workspace. |
| `feature_not_in_plan`, `quota_exceeded`, `no_credit` (402) | Plan lacks Interactive Avatars, or the workspace is out of credit. |
| `concurrency_limit` (429) | All concurrent sessions in use. A slot can stay taken for a few minutes after a session ends: wait and retry. |
| `deployment_disabled`, `configuration_not_published` (409), `configuration_invalid` (422) | Check the deployment in Studio. |
| `validation_error` (400) | Something besides `deploymentId` was sent. |

## Symptoms

| Symptom | Cause / fix |
| --- | --- |
| Avatar never appears | Browser joined after `joinBy`, or the agent crashed: check the server log. |
| Avatar appears but never speaks | Agent audio isn't going over `DataStreamAudioOutput`, or the model can't reach its provider (check the key). |
| Session keeps billing after the user left | The agent didn't leave the room. |
