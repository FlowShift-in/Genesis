<p align="center">
  <img src="assets/iris-genesis.png" alt="IRIS Genesis" width="96" height="96">
</p>

<h1 align="center">IRIS Genesis</h1>

<p align="center">
  The voice-first AI assistant for Windows 10 and 11, from IRIS X AI.<br>
  <a href="https://github.com/FlowShift-in/Genesis/releases/latest"><b>Download the latest release</b></a> ·
  <a href="https://irisxai.in/genesis">Get a licence</a> ·
  <a href="docs/GUIDE.md">Guide</a> ·
  <a href="https://irisxai.in/support">Support</a>
</p>

> [!IMPORTANT]
> **This repository is a public replica for releases and documentation only. It does not contain
> the source code of IRIS Genesis.**
>
> The app is built from a private repository owned by IRIS X AI. What you find here is the release
> channel (installers, update files and release notes on the [Releases](https://github.com/FlowShift-in/Genesis/releases)
> page), the user guides, sample configuration files and the security policy. Nothing in this
> repository can be built into IRIS Genesis, and the application is not open source. See
> [LICENSE](LICENSE).

## What IRIS Genesis does

- **Talk.** Real-time voice conversation through Gemini Live. Say "Hey IRIS", interrupt it while it speaks, and share your screen or camera when it helps.
- **Act on your PC.** Find, read and organise files. Open apps, manage windows, run approved terminal commands, and handle notes, weather, maps and more.
- **Agents** (AI Agents pack). IRIS Code for coding projects, Phantom Web for web tasks, Email & calendar, IRIS Desktop for Windows apps, IRIS Images, and Blender and OBS. Each agent has its own workspace, and IRIS notifies you when a task is done.
- **Offline mode** (add-on). Local speech recognition, a local language model and voices that work without internet.
- **Your rules.** Risky steps ask for your approval first. Notes and memory stay on your PC. You bring your own AI key.

## Get started

1. [Install IRIS Genesis](docs/INSTALL.md) from the [latest release](https://github.com/FlowShift-in/Genesis/releases/latest).
2. Sign in with Google and [add your AI key](docs/BYOK.md).
3. Say "Hey IRIS", or press the power button, and talk.

Coming from IRIS v1? Read [docs/MIGRATING-FROM-V1.md](docs/MIGRATING-FROM-V1.md).

## Plans

IRIS Genesis needs a licence from [irisxai.in](https://irisxai.in/genesis). Plans, add-ons and current prices are on the [pricing page](https://irisxai.in/pricing/genesis), which is always authoritative. Plans are one-time purchases; AI usage is billed by your AI provider to your own key.

## Updates

IRIS checks this repository's Releases every time it starts, and every hour while it runs.

- When a newer version is published, IRIS shows what changed and downloads it in the background.
- **Every new version is a required update.** Until it is installed, IRIS stays locked on the update screen: voice, chat and agents are turned off. Choose **Restart and update** when the download finishes.
- Your settings, chats, notes and downloaded models are kept.
- If the download keeps failing, the update screen links to the Releases page, where you can download the installer yourself.

Updates are free. The installer's SHA-512 hash in `latest.yml` is checked before it runs.

## In this repository

| Path                                                         | What it is                                              |
| ------------------------------------------------------------ | ------------------------------------------------------- |
| [Releases](https://github.com/FlowShift-in/Genesis/releases) | Installers, `latest.yml` update files and release notes |
| [docs/](docs)                                                | Install, setup, guide, v1 migration and FAQ             |
| [examples/rest-tools/](examples/rest-tools)                  | Sample API tools you can add in Settings                |
| [SECURITY.md](SECURITY.md)                                   | How to report a security issue                          |
| [LICENSE](LICENSE)                                           | Licence for these files, and for the app                |

There is no `src` folder, build script or package here, and pull requests with application code can't be accepted.

## Support

- Email contact@irisxai.in.
- Use the [support page](https://irisxai.in/support).
- Open an issue here for problems with the documentation or a release download. Please don't post keys, tokens or personal data in issues.

---

© 2026 IRIS X AI. IRIS Genesis is proprietary software. Documentation and examples in this repository are MIT licensed.
