# Releasing IRIS Genesis (maintainers)

The app source lives in the private IRIS Genesis repository. The public repository
[`FlowShift-in/Genesis`](https://github.com/FlowShift-in/Genesis) is a replica that receives only:

- the files in the private repository's `open-source/` folder;
- for each version, a GitHub release with the installer, its `.blockmap` and `latest.yml`.

Installed apps check `FlowShift-in/Genesis` releases on start and every hour (`RELEASES_REPO` in
`src/shared/app-update.ts`, matching `publish` in `electron-builder.yml`). **Every newer release is
required:** as soon as an app sees it, IRIS is locked on the update screen until it is installed.
Publish only a release you have tested.

## One-time setup

1. Copy the contents of `open-source/` to the root of the public repository. Keep it free of
   application code.
2. Create a fine-grained token with **Contents: read and write** on that repository only. Keep it
   in your shell environment as `GH_TOKEN`, never in a file in either repository.
3. In the private repository's `.env`, set:
   - `MAIN_VITE_IRIS_API_URL` and `MAIN_VITE_IRIS_WEB_URL`, the production backend and website;
   - `MAIN_VITE_GENESIS_LICENSE_PUBLIC_KEY`, the public half of the backend's `GENESIS_LICENSE_PRIVATE_KEY`;
   - `MAIN_VITE_GENESIS_APP_PRIVATE_KEY`, the private half of the backend's `GENESIS_APP_PUBLIC_KEY`.

   Each key is the base64 of a PEM (SPKI public, PKCS#8 private). These keys are for Genesis only.
   Don't reuse the IRIS v1 keys.

## Each release

1. Bump `version` in `package.json` (for example `2.0.0` → `2.0.1`). Apps update only to a higher
   version.
2. Run the checks: `npm run typecheck`, `npm run lint`, `npm test`.
3. Publish, either way:
   - **Automatic:** `npm run release:win`. It builds with `IRIS_RELEASE=1` (no development
     licence, main compiled to V8 bytecode) and uploads to a release tagged `v<version>`.
   - **By hand:** `npm run build:win`, then on GitHub create a release tagged `v<version>` (for
     example `v2.0.1`) and attach all three files from `dist/`:
     `iris-genesis-<version>-setup.exe`, `iris-genesis-<version>-setup.exe.blockmap` and
     `latest.yml`. Without `latest.yml` apps do not see the release.
4. Write the release notes in the GitHub release description. IRIS shows them on the update
   screen as "What’s new": use `##` headings, `-` bullet lists and short paragraphs. Links and
   images are shown as plain text.
5. Publish it as a normal release, not a draft or pre-release; apps ignore both.
6. If the release needs a new add-on, add it to `GENESIS_ADDONS` in the backend catalog and deploy
   the backend first. Founder and Full owners receive new add-on IDs automatically.

## Withdrawing a release

Deleting a broken release unlocks apps that have not installed it yet: on their next check they
see the previous release, which they already have. Apps that installed it stay on it until a
higher version is published, so fix forward with a new version.
