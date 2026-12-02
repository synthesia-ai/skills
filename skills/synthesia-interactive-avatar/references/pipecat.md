# Pipecat Quickstart — Synthesia Interactive Avatar

Use this when the user's bot is built on [Pipecat](https://docs.pipecat.ai). The plugin is [`pipecat-synthesia`](https://github.com/synthesia-ai/pipecat-synthesia); its README and `examples/` (a runnable bot per join mode) are the full guide.

## Prerequisites

1. **Synthesia API key** with Interactive Avatar access and the Interactive Avatars (write) scope, and an Interactive Avatar id (default: Kenji, `7572faa9-15da-400d-8227-ef1ab8932523`).
2. **A LiveKit project**, for both join modes: the avatar always runs in a LiveKit room. LiveKit Cloud's free tier is fine. Pipecat can't join a room Synthesia hosts.
3. **Python 3.11+** and `pipecat-ai` 1.14 or later, below 2.0.

## Install

```bash
uv add "pipecat-synthesia[livekit]>=1.0,<2"
```

An existing bot on `pipecat-ai` 1.14 or later keeps its version; below that, upgrade it or ask the user. For a new bot, pin a tested minor (`"pipecat-ai==1.16.*"`). Newer minors aren't tested, so the plugin logs a warning at startup. Environment: `SYNTHESIA_API_KEY`, `LIVEKIT_URL`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`, plus the bot's provider keys.

## Pick the join mode

| Users connect over | Join mode | Room adapter |
| --- | --- | --- |
| LiveKit, or no transport chosen yet | **Direct**: the avatar publishes video into the users' room | `LiveKitTransportRoom(transport)` |
| Daily or SmallWebRTC | **Relayed**: the video reaches users through the bot as Pipecat frames | `PrivateLiveKitRoom()` |

Relayed join is tested with Daily and SmallWebRTC only. On another transport, tell the user it's untested; over Pipecat's LiveKit transport, use a direct join.

## Direct join

Put the avatar straight after the TTS (or speech-to-speech model), and the input filter straight after `transport.input()`:

```python
from pipecat.audio.vad.silero import SileroVADAnalyzer
from pipecat.pipeline.pipeline import Pipeline
from pipecat.processors.aggregators.llm_context import LLMContext
from pipecat.processors.aggregators.llm_response_universal import (
    LLMContextAggregatorPair,
    LLMUserAggregatorParams,
)
from pipecat.transports.livekit.transport import LiveKitParams, LiveKitTransport
from pipecat_synthesia import SynthesiaVideoService
from pipecat_synthesia.livekit import LiveKitTransportRoom

transport = LiveKitTransport(
    url, bot_token, room_name, LiveKitParams(audio_in_enabled=True, audio_out_enabled=True)
)
room = LiveKitTransportRoom(transport)
avatar = SynthesiaVideoService(avatar_ids=["7572faa9-15da-400d-8227-ef1ab8932523"], room=room)
pair = LLMContextAggregatorPair(
    LLMContext([]),
    user_params=LLMUserAggregatorParams(vad_analyzer=SileroVADAnalyzer()),  # VAD goes here
)

pipeline = Pipeline(
    [
        transport.input(),
        room.input_filter(),  # keeps the avatar's voice off the bot's input
        stt,
        pair.user(),
        llm,
        tts,
        avatar,  # straight after the TTS
        transport.output(),
        pair.assistant(),
    ]
)
```

- **`room.input_filter()` is required.** Without it the bot hears the avatar and replies to itself.
- **Mint the bot token with `.with_kind("agent")`** (a top-level claim, not the `agent` grant). Without it the avatar worker counts the bot as a human, so the session never ends when the user leaves, and keeps billing. Pipecat's dev runner (`python bot.py -t livekit`) mints tokens without it, and `LiveKitTransportRoom` raises `ValueError`; mint the token yourself, as `examples/mint_tokens.py` does.
- **LiveKit URL, key and secret from the bot's room's project**, with a URL Synthesia can reach (not a private address). Otherwise the session fails with `503 service_unavailable`.
- **Greet the first participant that isn't the avatar** (`avatar.avatar_identity`). The avatar usually arrives first, so `on_first_participant_joined` fires for it.
- **End the call on `on_session_ended` with `no_humans_left`**, not the instant the last human leaves: a reconnect leaves and rejoins moments apart. `examples/bot_direct_join.py` shows both.
- **End the call yourself if the last user leaves before the avatar joins.** The avatar worker never sees that leave, so the session runs, and bills, until the bot leaves or the session hits its length cap.

## Relayed join

```python
from pipecat_synthesia import SynthesiaVideoService
from pipecat_synthesia.livekit import PrivateLiveKitRoom

avatar = SynthesiaVideoService(
    avatar_ids=["7572faa9-15da-400d-8227-ef1ab8932523"],
    room=PrivateLiveKitRoom(),  # reads LIVEKIT_URL, LIVEKIT_API_KEY, LIVEKIT_API_SECRET
)
# same pipeline and aggregator pair as a direct join, minus room.input_filter()
```

Set all five on the transport params (`TransportParams`, or `DailyParams` for Daily). Without them users see no avatar, or a stretched one while resizing pins a CPU core:

```python
video_out_enabled=True,
video_out_is_live=True,
video_out_width=512,
video_out_height=512,
video_out_framerate=25,
```

## Rules for both modes

- **Voice activity detection goes on the user aggregator**, as in the direct-join snippet. Transport params ignore a `vad_analyzer`, and the bot never hears speech.
- **Speech-to-speech models** (for example OpenAI Realtime) take the `stt`/`llm`/`tts` slot, with `avatar` straight after.
- **Idle timeout:** Pipecat ends a call after 300 s without speech. Change it with `PipelineWorker(idle_timeout_secs=...)`.
- **`required=True`** (the default) ends the call if the avatar can't start; `False` carries on voice-only. If the avatar leaves mid-call the bot continues voice-only and fires `on_avatar_disconnected`; push an `EndWorkerFrame` there to end instead.
- **One avatar identity per room.** The default is `synthesia-avatar-agent`, and LiveKit evicts a participant when another joins with the same identity. If another avatar agent can share the room, pass `LiveKitTransportRoom(transport, avatar_identity=...)`.
- **Deploying:** use `WorkerRunner(handle_sigterm=True)`, or a container stop kills the bot before the avatar session ends.

## Events

Unlike the LiveKit plugin, `SynthesiaVideoService` emits events: `on_avatar_connected`, `on_avatar_ready`, `on_avatar_disconnected`, `on_session_ended` (with a reason such as `no_humans_left`), `on_metrics` and `on_error` (the `SynthesiaError` is in `frame.exception`).

## Errors

Every failure is a `SynthesiaError` with a `type` from `ErrorType`, the same types as the LiveKit plugin plus `CLIENT_UPGRADE_REQUIRED`, `AVATAR_SWAP_FAILED` and `UNKNOWN`. Branch on `e.retryable` and honour `e.retry_after` (seconds): only `RATE_LIMITED`, `CONCURRENCY_LIMIT`, `TIMEOUT` and `CONNECTION` are retryable. Quote `e.request_id` to support.

## Symptoms

| Symptom | Cause / fix |
| --- | --- |
| Call ends about 4 s in, avatar silent | A plain Studio avatar id (`UNKNOWN_AVATAR`): use the Interactive Avatar id. |
| Bot replies to itself | Direct join without `room.input_filter()`. |
| `ValueError` mentioning `kind="agent"` | Bot token without the claim, often from `-t livekit`. Mint it yourself. |
| `503 service_unavailable` on a direct join | LiveKit key from a different project than the bot's room, or a LiveKit URL Synthesia can't reach. |
| No avatar video (relayed join) | `video_out_enabled` not set. |
| Stretched avatar, a CPU core pinned | Transport video isn't 512×512 at 25 fps. |
| Bot never detects speech | VAD passed to the transport params. |
| Avatar leaves when another agent joins the room | Two avatars share the default identity. Dispatch one agent per room, or set a unique `avatar_identity`. |
| Call ends at almost exactly 5 minutes | Pipecat's idle timeout. |

Full reference: [Pipecat plugin reference](https://developers.synthesia.io/docs/ia-pipecat-plugin-reference).
