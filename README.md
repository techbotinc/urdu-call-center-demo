# Urdu AI Call Center — Phase 1 Web-Call Demo

Single static page: `index.html` (no build, no dependencies, no paid services).

- "Baat karein / بات کریں" button starts a voice call with a demo clinic
  receptionist (Noor Clinic, farzi/demo data).
- Listening: Web Speech API `SpeechRecognition`, lang `ur-PK` (Chrome/Android).
- Speaking: `speechSynthesis`, utterance lang `ur-PK`, Urdu voice preferred.
- Brain without key: built-in rule-based Urdu receptionist — greeting,
  appointment booking (name → day → time → confirm), timings, fee, location,
  doctor, Sunday-closed, emergency redirect, goodbye.
- Brain with key: user pastes own free Gemini API key in Settings; stored only
  in browser localStorage, sent only to Google
  (`generativelanguage.googleapis.com`, model `gemini-2.5-flash`, fallback
  `gemini-2.0-flash`). On Gemini error it falls back to the rule-based brain.
- Live transcript, call timer, end-call button, text-input fallback
  (also used when SpeechRecognition is unsupported, e.g. Firefox).
- Clear on-page note: demo only; real Pakistani phone number comes in Phase 2.

## Deploy status (19 Dec 2026)
Deploy to Vercel was attempted twice via the Vercel connector
(`create_deployment`, project `urdu-call-center-demo`, target production,
team `team_bKH3Hh7xcVnMsEXavzNKZTBR`) and blocked both times:

    403 forbidden — Not authorized: Trying to access resource under scope
    "techbotincs-projects". You must re-authenticate to this scope...

`list_projects` returns the same 403. Connector status is "connected", but the
team scope is not authorized, and no `authorize_team_access` tool is advertised
by `vercel list-tools`. No native Vercel CLI is installed (only the connector
wrapper at /opt/hatch/bin/vercel).

Next step: Nouman re-authenticates/authorizes the `techbotincs-projects` team
scope in the Vercel connector consent flow, then retry the same
`create_deployment` call with this folder's index.html inlined. Expected URL
after success: https://urdu-call-center-demo.vercel.app (currently 404 —
nothing was deployed).

## Verified locally
- JS syntax check (`node --check`) passed.
- Rule-based brain unit-tested in Node: full booking flow
  (salaam → appointment → name → kal → shaam 5 baje → confirm → booked),
  plus fee/location/timings/goodbye replies in Urdu script.
- Local HTTP serve: 200, page contains call button and key elements.
- NOT tested (needs Nouman's phone): mic permission, Urdu speech recognition
  quality, Urdu TTS voice availability on his device.
