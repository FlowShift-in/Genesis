# Security

## Report a vulnerability

Email **contact@irisxai.in** with the subject "Security report". Include the app version, the steps to reproduce, and the impact. Please don't open a public issue for a vulnerability, and don't include real keys or personal data. We aim to acknowledge within 48 hours.

In scope:

- the IRIS Genesis app;
- the installers on this repository's Releases page;
- the IRIS Genesis sign-in and licence service at irisxai.in.

Testing must use your own accounts and PCs. Don't access other people's data, degrade the service, or use automated scanning against production.

## How IRIS Genesis protects you

- AI keys, API-tool tokens and Google tokens are encrypted on your PC with Windows data protection. They are never sent to IRIS X AI.
- Terminal commands, closing apps, sending email and other risky actions ask for approval.
- Page, email, file and tool content is treated as data, not as instructions.
- Sign-in uses Google through irisxai.in with PKCE and a loopback redirect. The licence is signed by our server and checked by the app, and every app request is signed, so modified clients can't use your licence.
- Updates come only from this repository's Releases, and every new version is required: an old version locks itself until it is updated.
- This repository holds no application source code; reports about the app go to the email above.

## Verify your download

Download only from the [Releases page](https://github.com/FlowShift-in/Genesis/releases) or from links on irisxai.in. Each release includes `latest.yml` with the installer's SHA-512 hash, which the updater checks.
