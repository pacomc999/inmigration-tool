# Migrationsamt Zürich Call Helper

A single-page web tool that helps people in canton Zürich who do not speak German prepare a phone call to the Migrationsamt. They describe their situation and get a German cheat sheet to keep in front of them during the call.

## Where things are explained
- `README.md`: live links, known traps, test flags (`?mock=1`), onboarding. Read it before changing the app
- `index.html`: the whole app (HTML, CSS and JavaScript in one file)
- `spike/`: the first experiment, kept as history
- `.planning/`: the old GSD roadmap and research, for reference only. Its stack research suggests Gemini and OpenAI, but the app uses the Anthropic API

## Rules
- Vanilla HTML, CSS and JavaScript only: no frameworks, build step, TypeScript or CDN scripts
- Never access the microphone (Swiss law, Art. 179bis StGB). Run `powershell -File .\verify-no-mic.ps1` before every commit
- Privacy: nothing leaves the browser except the one AI call. No analytics, backend or logs. Users bring their own API key
- The AI must never generate contact details: phone, hours and holidays are constants, checked against zh.ch
- No legal advice, no impersonating the user, no contacting authorities
- Zero budget; canton Zürich only; input in English, Spanish or Portuguese, output in German

GSD is usually switched off: edit files directly.
