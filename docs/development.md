# Development

## Setup

From the repository root:

```bash
npm install --prefix client
npm install --prefix server
cp client/.env.example client/.env
cp server/.env.example server/.env
```

Fill in Firebase and OpenAI values. See the tables in the [README](../README.md#environment-variables).

Run the API on port 3001 so it does not collide with Create React App:

```bash
PORT=3001 npm run dev --prefix server
npm start --prefix client
```

## Local chat

`ChatService` sends chat traffic to `https://therabot-9v4b.onrender.com`. For local work, change `API_URL` in `client/src/services/ChatService.js` to `http://localhost:3001` and restart the client. That file is application code; this guide only records the current behaviour.

Firebase Auth must be allowed to use `localhost` in the Firebase console (authorized domains), and Google sign-in needs the OAuth client configured for that origin.

## Tests

```bash
npm test --prefix client
```

Create React App runs Jest. The server script `npm test --prefix server` is a stub and exits 1. There is no integration or load-test script.

## Style

The client and server are JavaScript (not TypeScript). Match the surrounding file: semicolons, `const` when the binding does not change, functional React components, and CSS modules under `client/src/components/styles/`.

## Developer page

`/developer` is for checking the health endpoint, a Firebase user, session creation, and one chat message. `DeveloperPage` and `Navbar` only expose it on localhost.

## Releases

`./release.sh --current` prints the latest tag on `origin`. `./release.sh --patch` (the default) tags `HEAD` and pushes the tag. Existing tags `v0.0.1` and `v1.0.0-Therababy` are already in the repository history.
