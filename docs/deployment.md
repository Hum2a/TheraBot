# Deployment

The API is written to sit behind a host that sets `PORT` and serves the built client from the same process.

## Build

```bash
npm install --prefix client
npm install --prefix server
npm run build --prefix client
```

`server/server.js` serves `client/build` and sends `index.html` for other GET paths, so client-side routes keep working.

## Process

```bash
NODE_ENV=production npm start --prefix server
```

Bind address is whatever Node's `app.listen(PORT)` uses. On Render, set the service port to the platform `PORT` variable. The app already reads `process.env.PORT`.

## Configuration

Required for a working chat deployment:

- `OPENAI_API_KEY`
- Firebase Admin credentials (`FIREBASE_PROJECT_ID` and `FIREBASE_PRIVATE_KEY_PATH`, or the environment-based initialization in `server/config/firebaseConfig.js`)
- `SESSION_SECRET`
- `CLIENT_URL` set to the browser origin you actually serve (the CORS list also contains two hard-coded Render hostnames)

The client bundle needs `REACT_APP_FIREBASE_*` at **build** time. Create React App inlines those variables when `npm run build` runs.

`client/src/services/ChatService.js` and `client/src/utils/api.js` contain hard-coded API hosts. A deployment that is not those hosts will not receive chat traffic until those constants match the API origin.

## Hosts referenced in code

`server/server.js` allows:

- `http://localhost:3000`
- `http://localhost:3001`
- `https://therabot-site.onrender.com`
- `https://therabot-9v4b.onrender.com`
- `process.env.CLIENT_URL`

As of December 2026 those two Render hostnames respond with a platform 404 (`x-render-routing: no-server`). Do not treat them as a live homepage.

## Logs

Winston writes `error.log` and `combined.log` in the server working directory. On an ephemeral filesystem those files disappear on restart. Ship logs elsewhere if you need to keep them.

## Health

`GET /health` returns HTTP 200 and JSON `{ "status": "ok", "service": "TheraBot API", "timestamp": "..." }`.
