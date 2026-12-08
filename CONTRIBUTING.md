# Contributing to TheraBot

Thanks for helping improve TheraBot. The project is maintained by [Humza Butt](https://github.com/Hum2a).

## Code of Conduct

Participation follows the [Code of Conduct](CODE_OF_CONDUCT.md). Report behaviour that breaks it to [@Hum2a](https://github.com/Hum2a) (open a GitHub issue only if it is safe to do so in public; otherwise use the contact on that profile).

## Bugs and features

Use the issue templates:

- Bug reports: what you did, what you expected, what happened, Node version, browser, and whether the API and client were local.
- Feature requests: the problem you want solved, and how you would use it in this app.

Please look through open issues first.

## Pull requests

1. Fork [Hum2a/TheraBot](https://github.com/Hum2a/TheraBot) and branch from `main`.
2. Keep the change focused. Do not commit `.env` files, service-account JSON, or API keys.
3. Match existing JavaScript style (functional components, CSS modules on the client).
4. Run `npm test --prefix client` when you touch the client.
5. Fill in the pull request template, including how you tested.
6. Document user-facing behaviour in the README or `docs/` when it changes.

Commit messages in the imperative mood work well ("Add session delete check"). Keep the subject line under 72 characters.

## Project layout

See [docs/architecture.md](docs/architecture.md) and [docs/development.md](docs/development.md).

```
client/     React app
server/     Express API
docs/       Guides
```

## Security

Do not file public issues for vulnerabilities. Follow [SECURITY.md](SECURITY.md).
