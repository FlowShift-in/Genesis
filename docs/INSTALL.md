# Install IRIS Genesis

## You need

- Windows 10 or 11 (64-bit).
- A microphone. Speakers or headphones are recommended.
- An internet connection for sign-in and for the cloud voice.
- An IRIS account with a Genesis plan, or an IRIS v1 Desktop Pro licence for the free trial.
- A Gemini API key. See [BYOK.md](BYOK.md).

Local features download their own models when you turn them on: IRIS Images, the local coding model, and Offline mode. These need several GB of disk space and run best with 16 GB of RAM.

## Steps

1. Download `iris-genesis-<version>-setup.exe` from the [latest release](https://github.com/FlowShift-in/Genesis/releases/latest). Only use this page or links from irisxai.in.
2. Run the installer. If Windows SmartScreen shows a warning, check that the publisher and file came from the official release, then choose **More info → Run anyway**. Don't turn off your antivirus.
3. Open IRIS Genesis. Tick each box to accept the Terms, Privacy Notice and Refund Policy and to confirm your age, then choose **Sign in with Google**.
4. Your browser opens irisxai.in. Sign in with the Google account you bought Genesis with. Return to the app when the page says so.
5. Add your Gemini key when the app asks.

## Two PCs

A licence covers two PCs. Signing in on a third PC is refused until you remove one in your [dashboard](https://irisxai.in/dashboard). After you remove a PC, the next removal is possible after 90 days.

## Updates

IRIS Genesis checks this repository's releases when it starts and every hour. A new version is required: IRIS shows what changed, downloads it, and stays locked until you choose **Restart and update**. Your settings, chats, notes and models are kept. If the download fails, choose **Try again**, or **Download from GitHub** and run the new installer over the old one.

## Uninstall

Use **Windows Settings → Apps → Installed apps → IRIS → Uninstall**. Your settings and downloaded models stay in `%APPDATA%\iris-genesis` until you delete that folder.
