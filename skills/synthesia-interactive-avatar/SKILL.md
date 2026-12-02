---
name: synthesia-interactive-avatar
description: |
  Integrate the Synthesia Interactive Avatar into a voice agent — in a room Synthesia hosts, the user's own LiveKit room (Python or Node.js agents), or a Pipecat bot. Detects the user's setup, then attaches the avatar or scaffolds a boilerplate agent. Use when: (1) adding a real-time, interactive, conversational, or lip-sync avatar to a LiveKit agent, Pipecat bot, app, or site, or swapping avatars mid-session, (2) the user mentions the Synthesia avatar plugin, livekit-plugins-synthesia, @livekit/agents-plugin-synthesia, pipecat-synthesia, synthesia.AvatarSession, SynthesiaVideoService, the Interactive Avatar, a `dep_` deployment ID, or Synthesia hosting the room, (3) migrating from another avatar provider (HeyGen LiveAvatar, Tavus, Beyond Presence, Hedra), (4) debugging Synthesia avatar issues — SynthesiaError (type AUTH, UNKNOWN_AVATAR, TIMEOUT, ...), avatar never joins, avatar joins but no lip-sync, (5) building any voice agent where the user wants a human face on it, even if they don't name Synthesia.
license: MIT
metadata:
  author: synthesia
  version: "1.8.0"
---

# Synthesia Interactive Avatar Integration

The Synthesia Interactive Avatar is a photoreal, lip-synced avatar that joins a LiveKit room as a regular participant and speaks the agent's audio. There are two ways to run it:

- **Synthesia hosts the room.** The user's backend starts a session with a deployment ID; their agent and browser join Synthesia's room with the tokens it returns. No LiveKit project, no plugin.
- **The user hosts the room.** A **plugin component for LiveKit Agents (Python or Node.js)** reroutes the agent's audio to Synthesia's hosted avatar worker, which joins the user's room and broadcasts synced audio + video. Pipecat bots use the `pipecat-synthesia` plugin instead.

Users who just want the avatar on their website, with no agent, backend or LLM of their own, need nothing built: Synthesia's managed widget is a snippet they paste into the page (see Step 2).

This skill assesses what the user already has, picks ONE integration pathway, and implements it.

## Constraints — read before doing anything

These shape every recommendation. State them to the user up front if they're relevant:

- **Access-gated.** The API key must come from a Synthesia workspace with Interactive Avatar access and have the **Interactive Avatars (write)** scope (`interactive_avatars:write`). Other keys are rejected (plugin: `SynthesiaError` `AUTH` or `FEATURE_NOT_IN_PLAN`; hosted room: `unauthenticated`, `insufficient_scope` or `feature_not_in_plan`), including a `Legacy (v2)` Video API key. If the user has no key, stop and point them to [Studio → Developers → API keys](https://docs.synthesia.io/docs/developers) — nothing you build will run without it. (The no-code widget needs no key; see Step 2.)
- **No sandbox.** Unlike some competitors, there is no free sandbox avatar — every session counts against the workspace's quota (HTTP 402 `QUOTA_EXCEEDED` on cap).
- **Hosted room needs a deployment.** The user creates it in Synthesia Studio (**Build with API → Synthesia hosts the room**), picks the avatar there and gives you its `dep_…` ID; you can't create it for them.

Plugin routes only (LiveKit and Pipecat):

- **LiveKit Agents: Python or Node.js.** `livekit-plugins-synthesia` needs Python 3.10+. Each `@livekit/agents-plugin-synthesia` release pins `@livekit/agents` to its own version, so install the one that equals the project's. Releases start at 1.9.1; if none matches, upgrade `@livekit/agents` to a version that has one, or ask the user. Node uses camelCase names and milliseconds.
- **Default avatar:** Kenji, `"7572faa9-15da-400d-8227-ef1ab8932523"`. `AvatarConfig` takes `avatar_ids`: a list of one to five Interactive Avatar ids (Studio → Avatars → `•••` → **Copy Interactive ID**; a plain Studio avatar id is rejected, and stock actor-based avatars can't be used). The first is the active avatar; the rest are precomputed so `swap_avatar()` can switch to them mid-session. Use Kenji alone unless the user names other avatars available to their workspace — inaccessible ids raise `SynthesiaError` with `type` `UNKNOWN_AVATAR` at `start()`, and a bare string instead of a list raises `ValueError` (Node: `TypeError`).
- **Install (LiveKit plugin):** `pip install "livekit-plugins-synthesia~=1.8"` (or the `uv add` equivalent); Node: `npm install @livekit/agents-plugin-synthesia@<the project's @livekit/agents version>`.
- **Pipecat:** `pipecat-synthesia` needs Python 3.11+, `pipecat-ai` 1.14 to below 2.0, and a LiveKit project for the avatar's room; see `references/pipecat.md`.

## Step 1: Discover what the user has

Check the codebase and conversation before asking anything. **Do not ask questions the codebase already answers.**

### Signals to scan for automatically

| Signal | Where to look | What it means |
|--------|--------------|---------------|
| `livekit-agents` / `livekit.agents` imports | `pyproject.toml`, `requirements.txt`, imports | Has a Python LiveKit Agent → **Attach** |
| `AgentSession(llm=...realtime...)` | agent entrypoint | Realtime voice-to-voice mode |
| `AgentSession(stt=..., llm=..., tts=..., vad=...)` | agent entrypoint | Component-pipeline mode |
| `@livekit/agents` in `package.json` | Node project | Node agent → **Attach** (Node); note its exact version |
| `pipecat-ai` dependency / `from pipecat` imports | `pyproject.toml`, `requirements.txt`, imports | Pipecat bot → **Pipecat** |
| Another provider's `AvatarSession` from `livekit.plugins.*` or `@livekit/agents-plugin-*` (`tavus`, `bey`, `anam`, `liveavatar`, `lemonslice`, `simli`, `bithuman`, `hedra`, …) | imports, `package.json` | Another LiveKit avatar plugin → **Swap** |
| Calls to `api.heygen.com` / `api.liveavatar.com` | code, config | HeyGen LiveAvatar platform integration — see migration notes below |
| `livekit.plugins.synthesia` or `@livekit/agents-plugin-synthesia` already imported | imports, `package.json` | Existing integration → **debug**, don't rebuild; go to `references/api-and-troubleshooting.md` |
| `pipecat_synthesia` already imported | imports | Existing Pipecat integration → **debug** with `references/pipecat.md` |
| `deploymentId` / `SYNTHESIA_DEPLOYMENT_ID` in backend code, or `agentToken` handling | code, `.env` | Existing hosted-room integration → **debug** with `references/hosted-room.md` |
| `interactive-avatars.synthesia-embeds.io` script or iframe, `data-deployment-id`, or `<synthesia-interactive-avatar>` | HTML, templates | Managed widget → **No-code**; nothing to integrate |
| `SYNTHESIA_API_KEY` | `.env`, secret config | Synthesia key present |
| `LIVEKIT_URL` / `LIVEKIT_API_KEY` / `LIVEKIT_API_SECRET` | `.env`, config | LiveKit credentials present |
| `OPENAI_API_KEY` | `.env` | Can default to OpenAI Realtime for greenfield |
| LiveKit client SDK / `useVoiceAssistant` | frontend code | Has a LiveKit frontend — avatar appears there automatically |
| Python version | `pyproject.toml`, `python --version` | Must be 3.10+ (Pipecat: 3.11+) |
| `livekit-agents` version | `pyproject.toml`, lockfile, `pip show livekit-agents` | LiveKit plugin: must be ≥ 1.8.2 |

### Questions to ask (only what's still unknown)

If the user wants the avatar on their website without building anything, skip the questions: route to **No-code** in Step 2. Otherwise ask as one concise checklist, never one at a time:

```
To wire up the Synthesia Interactive Avatar, I need to know:

1. **Do you have a Synthesia API key with Interactive Avatar access and the Interactive
   Avatars (write) scope?** Without one, every session is rejected, so confirm this first.
2. **Do you already have a LiveKit Agent, a Pipecat bot, or a LiveKit project?** (Python or
   Node? Realtime model, or your own STT + LLM + TTS pipeline?) If not, Synthesia can host
   the room: create a deployment in Synthesia Studio (Build with API → Synthesia hosts the
   room) and share its `dep_…` ID.
3. **If we're building from scratch:** do you have an OpenAI API key (for a Realtime voice
   model), or do you have preferred STT/LLM/TTS providers?
```

Skip any question the codebase or conversation already answered.

## Step 2: Route to ONE pathway

**Always pick the simplest path that works. Make the call — do not offer a menu.**

```
Wants the avatar on a website without building anything (no agent, backend or LLM of their own),
or already has the widget snippet?
  → NO-CODE — nothing to build. Point them to the managed widget: create it in Studio
    (Build in Studio) and paste its snippet into the page. A blank widget usually means the
    page's origin isn't in the deployment's allowed origins.
    Docs: https://developers.synthesia.io/docs/ia-website-widget

Existing hosted-room code (deploymentId / agentToken) already present?
  → DEBUG — read references/hosted-room.md, fix in place

Existing livekit.plugins.synthesia (or @livekit/agents-plugin-synthesia) code already present?
  → DEBUG — read references/api-and-troubleshooting.md, fix in place

Agent (Python or Node.js) using another provider's LiveKit avatar plugin (tavus, bey, anam, liveavatar, …)?
  → SWAP — near drop-in replacement, see below

Working LiveKit Agent, Python or Node.js (realtime OR pipeline)?
  → ATTACH — three-line pattern, implemented inline below

Pipecat bot (pipecat-ai), with or without pipecat_synthesia already?
  → PIPECAT — read references/pipecat.md; debug existing code there too

No agent at all, and no LiveKit project?
  → HOSTED ROOM (default for new builds) — Synthesia hosts the room; scaffold a backend
    endpoint + agent + frontend. No LiveKit setup.
    → read references/hosted-room.md and follow it end-to-end
    → no deployment and the user can't create one? Use GREENFIELD instead.

No agent, but the user has a LiveKit project or wants to run their own room?
  → GREENFIELD — scaffold a minimal Python agent + avatar plugin.
    Default: OpenAI Realtime (fewest moving parts, one extra key).
    Use the component pipeline variant only if the user lacks Realtime access or
    explicitly wants specific STT/LLM/TTS providers.
    → read references/greenfield-quickstart.md and follow it end-to-end
    → wants Node.js? Start from https://github.com/livekit-examples/agent-starter-node,
      then ATTACH (Node).
```

Then tell the user what you recommend and why, in 2–3 sentences, and proceed directly to implementation. Example:

> You already have a working pipeline agent (Deepgram STT + GPT-4o + ElevenLabs TTS), so this is an **Attach**: install the plugin, add three lines to your entrypoint, and the avatar lip-syncs to your existing TTS. No changes to your pipeline or frontend.

## Step 3: Implement

### Pathway: ATTACH (existing LiveKit agent)

Works identically for realtime and pipeline agents — the component intercepts `session.output.audio` regardless of what produces it.

1. Install: `uv add "livekit-plugins-synthesia~=1.8"` (or pip equivalent). Raise any `livekit-agents` pin below 1.8.2 first; the plugin requires it. Node: `npm install @livekit/agents-plugin-synthesia@<version>`, with `<version>` exactly the project's `@livekit/agents` version; if no plugin is published for it, upgrade `@livekit/agents` to one that is, or ask the user.
2. Add `SYNTHESIA_API_KEY` to the agent's environment (secret manager or `.env` — never hard-code, never in frontend code).
3. In the entrypoint, after building `AgentSession` and **before** `session.start(...)`:

```python
from livekit.plugins import synthesia

avatar = synthesia.AvatarSession(
    synthesia.AvatarConfig(avatar_ids=["7572faa9-15da-400d-8227-ef1ab8932523"]),  # Kenji
)
await avatar.start(session, room=ctx.room)
```

Node.js, in the `entry` function after `await ctx.connect()` and `new voice.AgentSession(...)`:

```ts
import * as synthesia from '@livekit/agents-plugin-synthesia';

const avatar = new synthesia.AvatarSession(
  new synthesia.AvatarConfig({ avatarIds: ['7572faa9-15da-400d-8227-ef1ab8932523'] }), // Kenji
);
await avatar.start(session, ctx.room); // before session.start()
```

4. If the user wants to switch avatars mid-session, pass every id up front (max five — only precomputed ids can be swapped in) and call:

```python
await avatar.swap_avatar("<another-id-from-avatar-ids>")  # switch mid-session
await avatar.swap_avatar("default")                       # back to the first id
```

In Node.js: `await avatar.swapAvatar('<id>')`.

That's the whole integration. No frontend changes: the avatar joins as a regular LiveKit participant, so any LiveKit client renders it automatically.

### Pathway: SWAP (from another LiveKit avatar plugin)

LiveKit standardised the avatar-plugin pattern, so this is usually a three-line diff:

| Their code | Replace with |
|------------|--------------|
| `from livekit.plugins import tavus` (or `bey`, `anam`, `liveavatar`, …) | `from livekit.plugins import synthesia` |
| `tavus.AvatarSession(replica_id=..., persona_id=...)` etc. | `synthesia.AvatarSession(synthesia.AvatarConfig(avatar_ids=["7572faa9-15da-400d-8227-ef1ab8932523"]))` |
| `TAVUS_API_KEY` / provider env vars | `SYNTHESIA_API_KEY` |

Keep their `await avatar.start(session, room=ctx.room)` call and its position. Remove the old plugin extra from dependencies, add the synthesia extra.

Node.js: the same swap. Replace the other `@livekit/agents-plugin-*` package, import and `AvatarSession` with the Synthesia ones from ATTACH, and keep their `avatar.start(...)` call.

**Migrating from HeyGen LiveAvatar specifically:** if they used HeyGen's *LITE mode* (their own STT + LLM + TTS pipeline driving a WebSocket), they already have a complete pipeline — build a LiveKit `AgentSession` around those same providers, then **Attach**. If they used HeyGen's *FULL mode* (HeyGen hosted the whole pipeline), they have no pipeline of their own — treat as **Greenfield**. Either way, delete their `X-API-KEY` / `livekit_client_token` plumbing; the Synthesia component mints room tokens itself inside the agent process.

### Pathway: PIPECAT

Read `references/pipecat.md` and follow it. Pick the join mode from how the user's clients connect: LiveKit → direct join; Daily or SmallWebRTC → relayed join.

### Pathway: HOSTED ROOM

Read `references/hosted-room.md` and follow it. Ask the user for the `dep_…` deployment ID first: nothing runs without it. If they can't create one, use GREENFIELD.

### Pathway: GREENFIELD

Read `references/greenfield-quickstart.md` and follow it. It contains the full `.env` template, both agent variants (realtime and pipeline), frontend options, and run instructions.

## Principles

- **LiveKit plugin: attach before start.** `await avatar.start(session, room=ctx.room)` must complete before `await session.start(...)`, in a connected room. Wrong order → avatar never appears, often with no error.
- **LiveKit plugin: never reassign `session.output.audio` after attaching.** The component owns that routing; overriding it silently kills lip-sync. (The hosted room is the opposite: you set it yourself, see `references/hosted-room.md`.)
- **Match the voice to the avatar.** The avatar lip-syncs whatever voice the model produces — a mismatched persona (e.g. a female-presenting voice on a male-presenting avatar) reads as broken. Propose a voice that fits from the provider's list ([OpenAI Realtime](https://platform.openai.com/docs/guides/realtime), [OpenAI TTS](https://platform.openai.com/docs/guides/text-to-speech), or the user's TTS provider) and confirm with the user rather than shipping a default.
- **The API key stays server-side** (the agent process, or the backend in a hosted room). It is a workspace-bound secret. If you see `SYNTHESIA_API_KEY` heading toward frontend code, stop and restructure.
- **LiveKit plugin: two different "consoles" — never conflate them.** The *terminal* run mode (`python agent.py console`) is a local mock room: the avatar will never appear there and no error is raised. The **LiveKit Cloud Agent Console** (dashboard → project → Agents → Console) is the opposite — a real browser room that renders video for avatar agents, and the fastest place to test. So: run with `dev`, test in the Agent Console. When talking to the user, say "terminal `console` run mode" vs "LiveKit Cloud Agent Console" explicitly — a bare "don't use console" will be read as a warning against the very tool they should be using.
- **LiveKit plugin: fail fast on access.** Verify the API key works before writing lots of code: a quick `dev`-mode run surfaces `SynthesiaError` with `type` `AUTH` or `FEATURE_NOT_IN_PLAN` (no Interactive Avatar access) immediately.
- **Plugin routes: respect retryability.** Branch on `e.retryable` (`if not e.retryable: raise`). Retryable types: `TIMEOUT` (raise `join_timeout` — cold starts happen), `CONNECTION`, `RATE_LIMITED` and `CONCURRENCY_LIMIT` (honour `e.retry_after`; Node: `e.retryAfter`, in ms). Pipecat's `SynthesiaError` has the same attributes; see `references/pipecat.md`. Everything else is a config problem to surface, not loop.

Full parameter, method, event, and exception tables plus the symptom→fix troubleshooting matrix are in `references/api-and-troubleshooting.md`. Read it whenever an error name appears or behaviour doesn't match expectations.

## Step 4: Verify and wrap up

1. LiveKit plugin: run `python agent.py dev` (Node: the project's dev script), then connect. Fastest path: **LiveKit Cloud Agent Console** — dashboard → the same project → Agents → Console → select the agent by its `agent_name` (`synthesia-avatar-agent` in the boilerplate) → **Start session**. Otherwise use the user's own LiveKit frontend. Hosted room: run the backend and open its frontend; there is no Agent Console. Pipecat: run the bot (on a direct join, with a bot token minted with `kind="agent"`), then join its room from the user's client.
2. Confirm the avatar joins and publishes video: within `join_timeout` (default 30 s) on the LiveKit plugin, when `on_avatar_ready` fires on Pipecat, within a few seconds in a hosted room.
3. Speak to the agent; confirm the avatar's lip-sync matches the reply audio.
4. Confirm no secrets ended up client-side.

## What to consult

- `references/hosted-room.md` — Synthesia hosts the room: session request, agent, frontend, errors.
- `references/pipecat.md` — Pipecat: join modes, pipeline wiring, token and VAD gotchas, events, errors.
- `references/greenfield-quickstart.md` — full scaffold: env, install, both agent variants, frontend options, run instructions.
- `references/api-and-troubleshooting.md` — `AvatarSession` / `AvatarConfig` parameters, methods, events, exceptions with retryability, and the troubleshooting matrix.
- [API keys and scopes](https://docs.synthesia.io/docs/developers) — creating a key with the Interactive Avatars (write) scope.
- [interactive-avatar-quickstarts/minimal](https://github.com/synthesia-ai/interactive-avatar-quickstarts/tree/main/minimal) — end-to-end quickstart: agent + frontend. Crib its frontend/token endpoint; its agent is latency-tuned beyond this skill's templates (the avatar lines are identical).
- [interactive-avatar-quickstarts/hosted-room](https://github.com/synthesia-ai/interactive-avatar-quickstarts/tree/main/hosted-room) — runnable hosted-room app: backend, agent, frontend.
- [Let Synthesia host the room](https://developers.synthesia.io/docs/ia-hosted-call) — hosted-room API docs.
- [Add the widget to your website](https://developers.synthesia.io/docs/ia-website-widget) — the no-code managed widget.
- [pipecat-synthesia](https://github.com/synthesia-ai/pipecat-synthesia) — the Pipecat plugin's README and runnable examples for each join mode.
- [LiveKit Agents docs](https://docs.livekit.io/agents/) — framework reference.
