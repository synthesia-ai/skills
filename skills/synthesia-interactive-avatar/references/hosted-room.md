# Hosted room — Synthesia runs the room

Use this when the user wants the quickest start, has no LiveKit project, or has no real-time stack yet. The user's **backend** starts a session; **Synthesia hosts the LiveKit room**; the user's **agent** joins it with a token. Your agent still does the thinking (listen, decide, speak). Full guide: [Let Synthesia host the room](https://developers.synthesia.io/docs/ia-hosted-call).

Not for users who already run their own LiveKit room or a Pipecat bot; use the plugins for those (bring-your-own route).

## Steps

1. **Studio:** create an **API deployment**, pick its avatar, set call limits (session length, inactivity timeout), copy the deployment id (`dep_…`, not a secret).
2. **Create an API key** in Studio with the `interactive_avatars:write` scope. Keep it on the backend only.
3. **Start a session from the backend:**

```bash
curl -X POST https://developers.synthesia.io/api/interactive-avatars/sessions \
  -H "Authorization: Bearer $SYNTHESIA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"deploymentId": "dep_..."}'
```

Send `deploymentId` **alone**: adding `avatarIds`, `livekitUrl` or `livekitToken` fails with `400 validation_error` (those belong to the bring-your-own route).

4. **Response `connection`:** `livekitUrl`, `participantToken` (join-only, for the end user's client), `joinBy` (join before this or the session ends), `agentToken` and `agentIdentity` (for the agent).
5. **Join:** the end user's client uses `livekitUrl` + `participantToken` with a normal LiveKit client SDK; the avatar appears as a regular participant. The agent joins with `livekitUrl` + `agentToken` under `agentIdentity` and publishes its speech audio to the room. **Billing starts when the agent joins.** Never send `agentToken` to a browser.

## Errors

`429 concurrency_limit` (concurrent-session cap), `402` (`feature_not_in_plan`, `quota_exceeded`, `no_credit`), `404 unknown_reference` (deployment missing, not an API deployment, or not in this workspace). All codes: [errors](https://developers.synthesia.io/docs/errors); request/response: the Start an interactive avatar session API reference.
