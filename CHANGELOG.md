# Changelog

All notable changes to TheraBot are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
The app does not publish a single npm version for the whole repo (`client` is `0.1.0`, `server` is `1.0.0`). Entries below follow git history on `main`. Older marketing changelog text is kept in [docs/archive/previous-changelog.md](docs/archive/previous-changelog.md) and does not match the commits.

## [Unreleased]

### Changed

- Firebase Admin initialization can use environment configuration or a service-account file, and it reuses an existing Firestore instance (January 2026).
- OpenAI client setup logs a missing API key, and chat errors distinguish quota problems from invalid keys.
- Auth middleware returns clearer Firebase token errors.

## [1.0.0-Therababy] - 2025

Tag `v1.0.0-Therababy` exists on the repository. It is a git tag from `release.sh`, not a separate product release with its own notes.

## [0.0.1] - 2024-12

Tag `v0.0.1` marks an early snapshot. Work landed on `main` through December 2024 and January 2025 includes:

### Added

- React client (login, dashboard, chat, profile, conversation history, settings, 404) and Express API.
- Firebase email/password and Google sign-in, with profiles stored in Firestore.
- Chat sessions: initialize, send, list history, and delete, with Firebase ID tokens on `/chat`.
- OpenAI replies that follow the user's saved tone, role, and nickname.
- Settings page for theme, language, accessibility flags, and personalization.
- Developer page (localhost only) for health, auth, session, and message checks.
- `GET /health`, Helmet, CORS allow-list, rate limits, HTML sanitization, sessions, and Winston logging.
- `client/.env.example` and `server/.env.example`.
- `release.sh` for semver git tags.
- MIT licence and the first documentation set (README, contributing, security, support, roadmap, governance).

### Changed

- Client chat client pointed at the Render API host, with credentials enabled on CORS.
- SEO and social meta tags in `client/public/index.html`.
- Input styling on chat, login, profile, and settings.
- Dependencies including Firebase 11.10.0 and OpenAI SDK 6.15.0.

[Unreleased]: https://github.com/Hum2a/TheraBot/compare/v1.0.0-Therababy...HEAD
[1.0.0-Therababy]: https://github.com/Hum2a/TheraBot/releases/tag/v1.0.0-Therababy
[0.0.1]: https://github.com/Hum2a/TheraBot/releases/tag/v0.0.1
