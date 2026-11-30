# LiveKit Agents (Node.js) — Synthesia Interactive Avatar

Use this for a Node.js LiveKit agent. The plugin is `@livekit/agents-plugin-synthesia` ([npm](https://www.npmjs.com/package/@livekit/agents-plugin-synthesia), [reference](https://developers.synthesia.io/docs/ia-livekit-plugin-reference)). It mirrors the Python plugin with camelCase names and **durations in milliseconds**.

## Install

```bash
npm install @livekit/agents-plugin-synthesia
```

`@livekit/agents` (same version as the plugin) and `@livekit/rtc-node` (≥ 1.1.0) are **peer dependencies**; install them in the agent project if they aren't already. Set `SYNTHESIA_API_KEY` in the agent's environment, plus `LIVEKIT_URL` / `LIVEKIT_API_KEY` / `LIVEKIT_API_SECRET`.

## Attach

```typescript
import { voice } from '@livekit/agents';
import * as synthesia from '@livekit/agents-plugin-synthesia';

const session = new voice.AgentSession(/* ... */);
const avatar = new synthesia.AvatarSession(
  new synthesia.AvatarConfig({ avatarIds: ['<interactive-avatar-id>'] }),
);

await avatar.start(session, ctx.room); // before session.start()
await session.start({ agent: new Agent(/* ... */), room: ctx.room });
```

The room must already be connected when `start()` runs (`await ctx.connect()` first).

## Differences from Python

- Options object: `apiKey`, `apiUrl`, `joinTimeout` (**ms**, default 30000), `avatarParticipantIdentity`, `avatarParticipantName`.
- `await avatar.swapAvatar(id, { timeout })` (timeout in ms, default 15000); `'default'` returns to the first id.
- Extra properties: `avatarIdentity`, `provider`, `sessionId` (null until started; quote it to support).
- `retryAfter` on errors is in **milliseconds**.
- **No `session_ended` / `error` events.** The plugin shuts itself down and logs the cause. To detect a lost avatar, watch your own `Room` for the avatar participant leaving.
- Invalid `avatarIds` throw at construction: a bare string → `TypeError`, wrong count (not 1–5) → `Error`.

Everything else (constraints, error types and retry guidance, dispatch, frontend, troubleshooting) is the same as `references/api-and-troubleshooting.md` and `references/greenfield-quickstart.md`.
