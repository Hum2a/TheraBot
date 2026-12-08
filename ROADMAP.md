# Roadmap

TheraBot is a personal project by [Humza Butt](https://github.com/Hum2a). There is no public user count, uptime target, or funded milestone list. Ideas below are the gaps visible in the current code. Comment on [issues](https://github.com/Hum2a/TheraBot/issues) if you want to pick one up.

## Near term

- Use `API_URL` / `REACT_APP` configuration in `ChatService` instead of a hard-coded host.
- Finish or remove the stubbed `/auth` login, register, password-reset, and `/otp` handlers so the routes match what they claim to do.
- Read rate-limit and CORS settings from the environment, matching `server/.env.example`.
- Give the server a real test script.

## Later

- Conversation export from the history page.
- A short in-app note that the bot is not a substitute for professional care.
- Deployment notes kept in sync when a host is actually running again.

Earlier roadmap drafts described voice chat, translations, and a mobile app. That text is in [docs/archive/previous-roadmap.md](docs/archive/previous-roadmap.md). It is not a commitment.
