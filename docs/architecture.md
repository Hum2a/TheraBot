# Architecture

TheraBot is two Node projects in one repository. There is no API gateway, no separate auth microservice, and no message queue.

## Request path

1. The React app (Create React App) renders routes in `client/src/navigation/navigation.js`.
2. Sign-in uses the Firebase client SDK in `client/src/firebase/firebase.js` (`signInWithPopup` or email/password). A profile document is written to `users/{uid}`.
3. Chat calls go through `client/src/services/ChatService.js`. Each request attaches the current user's Firebase ID token.
4. Express (`server/server.js`) applies Helmet, cookies, sessions, CORS, body limits, a global rate limiter, HTML sanitization, and request logging.
5. `server/middleware/auth.js` verifies the ID token with Firebase Admin and sets `req.user`.
6. `server/controllers/chatController.js` reads `users/{uid}/settings/preferences`, appends the user message under `users/{uid}/conversations/{sessionId}`, calls OpenAI, and stores the assistant reply.
7. History and delete use the same Firestore path and check `userId`.

## Data

Firestore layout used by the app:

- `users/{uid}` — profile (`name`, `email`, `createdAt`)
- `users/{uid}/settings/preferences` — theme, language, accessibility flags, chat UI flags, personalization (`nickname`, `tone`, `role`)
- `users/{uid}/conversations/{sessionId}` — `startedAt` and `messages`

Session ids are ISO timestamps generated when a session starts.

## Routes in the UI

| Path | Page | Notes |
| --- | --- | --- |
| `/` | redirect | Sends the browser to `/dashboard` |
| `/login` | Login | Email/password and Google |
| `/dashboard` | Dashboard | Links into the other pages |
| `/chat` | Chat | Widget talks to the chat API |
| `/history` | History | Lists stored conversations |
| `/profile` | Profile | Profile fields in Firestore |
| `/settings` | Settings | Preferences document above |
| `/developer` | Developer tools | Navbar hides this off localhost; the page redirects away |
| anything else | 404 | `NotFoundPage` |

## What is only partly built

- `server/routes/authRoutes.js` login, register, and password-reset handlers audit-log and return without creating users. The working login path is the client Firebase SDK.
- `server/routes/otpRoutes.js` validates phone and code, then audit-logs. Twilio is constructed in `server/config/twilioConfig.js` and required by the chat controller, but these routes do not send a message.
- `client/src/utils/api.js` points Axios at an ngrok host. `ChatService` does not use that module; it uses its own base URL.
- Several server env vars (`JWT_SECRET`, `RATE_LIMIT_*`, `LOG_LEVEL`, `CORS_ORIGIN`) are documented in `server/.env.example` and are not read by the current `server.js` limiters.

## Security controls that exist

- Firebase ID tokens on `/chat`.
- Helmet, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`.
- `express-rate-limit` on all routes, with a stricter limiter on `/auth` and `/otp`, plus `chatLimiter` in `server/middleware/security.js`.
- `sanitize-html` on string body fields.
- Express session cookie: `httpOnly`, `secure` when `NODE_ENV` is `production`, 24-hour `maxAge`.
- JSON body limit of 10kb.
- Winston error and combined log files, plus console logging outside production.
- Production error handler returns a generic message.

These controls are application hygiene. They are not a certification, and chat text is sent to OpenAI and stored in Firestore.
