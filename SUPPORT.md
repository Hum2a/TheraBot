# Support

TheraBot is maintained by [Humza Butt](https://github.com/Hum2a) in their spare time. There is no support desk, phone line, or status page.

## Where to look

- [README](README.md) — install, environment variables, scripts
- [docs/development.md](docs/development.md) — day-to-day local work
- [docs/architecture.md](docs/architecture.md) — how the client, API, and Firestore fit together
- [docs/deployment.md](docs/deployment.md) — building and hosting
- [SECURITY.md](SECURITY.md) — how to report a vulnerability

## Questions and bugs

- Usage and setup questions: open a [GitHub issue](https://github.com/Hum2a/TheraBot/issues) on Hum2a/TheraBot.
- Bugs: use the bug report template and include whether you were on localhost and which API host `ChatService` was calling.
- Feature ideas: use the feature template.
- Security: private advisory only. See [SECURITY.md](SECURITY.md).

## Things that often block local chat

1. The API and the Create React App dev server both want port 3000. Start the API with `PORT=3001`.
2. `client/src/services/ChatService.js` calls `https://therabot-9v4b.onrender.com`, which is not serving the app. Point `API_URL` at your local server if you need local replies.
3. Firebase web config must be in `client/.env` before `npm start`, and the Firebase project must allow `localhost`.
4. `OPENAI_API_KEY` and Firebase Admin credentials must be set on the server or session creation fails.
5. `npm test --prefix server` is a stub and always exits with an error. Client tests are `npm test --prefix client`.

## Mental health

TheraBot is a software project. If you need help now, contact local emergency services or a crisis line where you live. The chatbot is not a clinician.
