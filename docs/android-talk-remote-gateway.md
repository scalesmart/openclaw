# Android Talk remote Gateway fixes

This branch contains fixes for using OpenClaw Android Talk mode against a remote
Gateway, especially when the Gateway is exposed over TLS as `wss://host:port`.

## What changed

- Android manual Gateway setup now preserves the TLS setting instead of treating
  manual endpoints as non-TLS.
- The Android connection screen accepts a full Gateway URL such as
  `wss://example.ts.net:8443` and parses host, port, and TLS settings from it.
- Talk mode can target a selected session key and persist that setting.
- Talk mode lists recent Gateway sessions in the Voice tab and restarts the
  realtime relay when the selected target changes.
- Talk mode can keep the screen awake while a voice session is active.
- Android voice E2E debug runs clear stale mic/Talk state before synthetic turns.
- Gateway Talk transcription config now falls back to `talk.realtime` provider
  config when creating transcription sessions.

## Why it matters

The previous behavior made a common mobile setup fail silently or intermittently:

1. Run the OpenClaw Gateway on a desktop or server.
2. Expose it to the Android device over a secure remote URL.
3. Enter a `wss://...` Gateway URL manually in the Android app.
4. Start Talk or Dictation.

In that setup, the Android app could connect to the Gateway but still lose the
TLS intent for manual endpoints. Separately, transcription sessions could fail
when the Gateway had realtime Talk config but no separate voice-call streaming
config.

## Verification

- Manual Android URL entry accepts and persists `wss://host:port`.
- Talk mode connects to a remote Gateway over TLS.
- Dictation and Talk STT/TTS work in a real Android device test.
- Gateway regression coverage:

```bash
node scripts/run-vitest.mjs run --config test/vitest/vitest.gateway.config.ts src/gateway/server-methods/talk.test.ts
```

Result from local verification: 58 Talk gateway tests passed.

Android Gradle verification still requires a local Java/Android toolchain.

## Provider and session routing

Android Talk uses two different routing layers:

- Voice/realtime provider comes from Gateway Talk config, usually
  `talk.realtime`.
- Agent/chat routing comes from the session key passed to `talk.session.create`
  and agent-consult turns.

By default, Android routes voice turns to its node-owned main session. Use the
Voice tab's Talk target picker to send voice into a recent Gateway session, or
paste a session key manually when the target is not listed.
