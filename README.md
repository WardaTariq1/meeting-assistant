# Meeting Brief
Turn transcripts and recorded discussions into a structured review.

## Start
Install Node 22 and the Expo tooling for SDK 52. Run `npm install`, then `npx expo start`. Use a development build or compatible Expo Go client; a physical device is recommended for audio tests. For native projects run `npx expo prebuild` or EAS development build. Start the optional provider bridge in backend/ separately. Use your computer LAN address in Settings; Android emulator can use 10.0.2.2. If local HTTP is blocked by platform policy, use an HTTPS development tunnel or configure development-only cleartext networking. Never embed AI provider keys.

Run `npm test` for domain helpers and `npm run typecheck` after installing dependencies. Record with consent only. A recording is attached in memory and sent to the backend only on AI review. Saved text sessions stay in AsyncStorage.

## Features and boundaries
Transcript input; deterministic decision/action/question extraction; optional audio recording and transcription; model-based meeting summaries; local session history. No automatic joining of calls, speaker diarization or calendar integration.
No cloud account or AI key is included. Native audio, dependency resolution and device UI must be validated in the Expo/iOS/Android toolchain. Model responses are advisory.
