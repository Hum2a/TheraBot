# Security policy

## Supported versions

TheraBot is a single-maintainer app. Security fixes land on the default branch (`main`). Git tags exist (`v0.0.1`, `v1.0.0-Therababy`) but there is no long-term support branch.

| Line | Supported |
| --- | --- |
| `main` | Yes |
| Older tags | No |

## What the app actually does with data

- Account identity is Firebase Authentication.
- Chat text is sent to the OpenAI API and stored in Cloud Firestore under the user's id.
- The API applies Helmet, CORS, rate limits, HTML sanitization, and Firebase token checks on `/chat`. See [docs/architecture.md](docs/architecture.md).

There is no published HIPAA, SOC 2, or GDPR certification for this repository. Do not send crisis or highly sensitive information you would not want processed by those vendors.

## Reporting a vulnerability

Please do not open a public GitHub issue for a security report.

Use a private vulnerability report:

[https://github.com/Hum2a/TheraBot/security/advisories/new](https://github.com/Hum2a/TheraBot/security/advisories/new)

If private advisories are unavailable, contact [@Hum2a](https://github.com/Hum2a) directly and wait for a reply before disclosing details.

Include what you found, how to reproduce it, and the impact you expect. You should hear back within a week. Fixes are published on `main` when they are ready; there is no paid bounty programme.
