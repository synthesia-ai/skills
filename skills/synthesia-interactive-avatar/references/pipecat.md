# Pipecat — Synthesia Interactive Avatar

Use this when the user has a [Pipecat](https://github.com/pipecat-ai/pipecat) bot (or wants one). The plugin is `pipecat-synthesia` ([PyPI](https://pypi.org/project/pipecat-synthesia/), [GitHub](https://github.com/synthesia-ai/pipecat-synthesia), [reference](https://developers.synthesia.io/docs/ia-pipecat-plugin-reference)). It adds one processor, `SynthesiaVideoService`, **directly after the TTS**. Everything upstream stays as it was.

## Requirements

- Python **3.11+**, `pipecat-ai>=1.14,<2` (tested 1.14–1.16). Pin `pipecat-ai` if stability matters; a newer minor logs one warning.
- A Synthesia API key (`SYNTHESIA_API_KEY`) from a workspace with Interactive Avatar access, and an **Interactive Avatar id** (not a Studio avatar id). There is no endpoint that lists avatars; copy the id from Studio (avatar `•••` menu → **Copy Interactive ID**) or reuse a stock id from a quickstart.
- A LiveKit project. The `[livekit]` extra is required for **both** join modes because the avatar is reached through LiveKit.

```bash
uv add "pipecat-synthesia[livekit]"   # or: pip install "pipecat-synthesia[livekit]"
```

## Pick the join mode (make the call, don't offer a menu)

| Users connect over | Join mode | Room class | Extra needs |
| --- | --- | --- | --- |
| LiveKit, or undecided | **Direct join** (default) | `LiveKitTransportRoom(transport)` | `room.input_filter()`; bot token with the `kind="agent"` claim |
| Daily, SmallWebRTC, other non-LiveKit | **Relayed join** | `PrivateLiveKitRoom()` | The user's own LiveKit project for the private room; five `video_out_*` transport settings |

Relayed join over Pipecat's LiveKit transport is untested; use a direct join there.

## Direct join

```python
from pipecat_synthesia import SynthesiaVideoService
from pipecat_synthesia.livekit import LiveKitTransportRoom

transport = LiveKitTransport(url, bot_token, room_name,
                             LiveKitParams(audio_in_enabled=True, audio_out_enabled=True))
room = LiveKitTransportRoom(transport)
avatar = SynthesiaVideoService(avatar_ids=[avatar_id], room=room)  # SYNTHESIA_API_KEY from env

pipeline = Pipeline([
    transport.input(),
    room.input_filter(),   # REQUIRED: drops the avatar's own audio off the bot's input
    stt, pair.user(), llm, tts,
    avatar,                # straight after the TTS
    transport.output(),
    pair.assistant(),
])
```

- **`room.input_filter()` straight after `transport.input()`.** Without it the bot transcribes the avatar and answers itself.
- **Bot token must carry the top-level `kind="agent"` claim** (not just the `agent` grant). Pipecat's dev runner (`-t livekit`) mints the grant only, so `LiveKitTransportRoom(transport)` raises `ValueError`. Mint the token yourself (see `examples/mint_tokens.py` and `examples/bot_direct_join.py` in the plugin repo). Without the claim the session never ends when the human leaves and **keeps billing**.
- **LiveKit credentials from the bot's project.** Keys from a different project make the worker unable to join, reported only as a generic `503 service_unavailable`.
- No `video_out_*` settings: the avatar publishes video into the room itself.

## Relayed join

```python
from pipecat_synthesia.livekit import PrivateLiveKitRoom

avatar = SynthesiaVideoService(avatar_ids=[os.environ["SYNTHESIA_AVATAR_ID"]],
                               room=PrivateLiveKitRoom())  # LIVEKIT_URL / _API_KEY / _API_SECRET

transport_params = TransportParams(
    audio_in_enabled=True, audio_out_enabled=True,
    video_out_enabled=True, video_out_is_live=True,
    video_out_width=512, video_out_height=512, video_out_framerate=25,  # avatar is 512×512 @ 25 fps
)
```

Pipeline order is the same as above, minus `room.input_filter()`. Tested with SmallWebRTC (`python bot.py`) and Daily. Daily relayed join needs the user's own LiveKit project.

## Rules that bite

- **VAD goes on the user aggregator**, never on the transport: `LLMUserAggregatorParams(vad_analyzer=SileroVADAnalyzer())`. `TransportParams` silently discards `vad_analyzer`, leaving a bot that never detects speech.
- **Service position:** immediately after TTS, before `transport.output()`. It consumes `TTSAudioRawFrame` (so the user doesn't hear raw TTS next to the avatar) and emits `BotStartedSpeakingFrame` / `BotStoppedSpeakingFrame` from the avatar's real playout.
- **`required=True` (default)** ends the call if the avatar can't start; `required=False` continues voice-only. An unexpected leave mid-call always continues voice-only.
- **Don't pass `join_timeout`** (that's the LiveKit plugin). Use `launch_timeout` (default 90 s, bounds the whole launch).
- **`avatar_ids`:** 1–5 ids, first is active; the `av_` prefix is added for you.
- **Swapping:** `await avatar.swap_avatar("<id>")` after `on_avatar_connected` (ids must be in `avatar_ids`, or `"default"`).
- **Ending:** there is no end-session API. Billing stops about 5 s after the bot or last human leaves. End the call yourself when nobody is left.
- **Pipecat's own idle timeout is 300 s.**

## Events and errors

Events: `on_avatar_connected`, `on_avatar_ready`, `on_avatar_disconnected`, `on_session_ended` (reason), `on_metrics`; plus Pipecat's `on_error`. Read the category off `frame.exception.category`, not the frame.

Errors are one class, `SynthesiaError`, with the same `ErrorType` as the LiveKit plugin (`AUTH`, `FEATURE_NOT_IN_PLAN`, `INVALID_ROOM_TOKEN`, `LIVEKIT_CREDENTIALS_REJECTED`, `INVALID_SESSION_REQUEST`, `UNKNOWN_AVATAR`, `QUOTA_EXCEEDED`, `RATE_LIMITED`, `CONCURRENCY_LIMIT`, `TIMEOUT`, `CONNECTION`) plus `CLIENT_UPGRADE_REQUIRED`, `AVATAR_SWAP_FAILED`, `UNKNOWN`. Retryable: `RATE_LIMITED`, `CONCURRENCY_LIMIT`, `TIMEOUT`, `CONNECTION`. See [errors](https://developers.synthesia.io/docs/errors).

## Troubleshooting

| Symptom | Likely cause / fix |
| --- | --- |
| `ValueError` constructing `LiveKitTransportRoom` | Bot token lacks the `kind="agent"` claim (often the `-t livekit` dev runner). Mint the token yourself. |
| Bot replies to itself | `room.input_filter()` missing or not directly after `transport.input()`. |
| `503 service_unavailable` on direct join | Avatar token minted from a different LiveKit project than the bot's. |
| Bot never detects speech / can't be interrupted | VAD set on the transport, not the user aggregator. |
| Blurry, stretched or slow video (relayed) | `video_out_*` not set to 512×512 @ 25 fps, `video_out_is_live=True`. |
| `UNKNOWN_AVATAR` | A Studio avatar id, a stock actor avatar, or an id outside the workspace. Use an Interactive ID. |
| `TypeError` on `join_timeout` | LiveKit-plugin argument. Use `launch_timeout`. |
| Session keeps billing after the user leaves | Missing `kind="agent"` claim, or the app isn't ending the call when nobody is left. |
