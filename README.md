# Teak-Tech Mobile — Releases

Public **[GitHub Releases](https://github.com/Adadstructures/teak-tech-mobile-releases/releases)** for **Android beta** builds of **Teak-Tech Mobile** (Expo / EAS).

This repository holds **release notes and downloadable APKs** for testers. It is **not** the application source code.

## Latest download

- Open **[Releases](https://github.com/Adadstructures/teak-tech-mobile-releases/releases)** and download the newest **`.apk`** under *Assets*.

For production installs, the app will be published on **Google Play** when ready.

## Installing the beta APK (Android)

1. Download the APK from the release page.
2. On your device, allow installation from your browser or file manager if prompted (*Install unknown apps*).
3. Open the downloaded file and complete installation.
4. Prefer **uninstalling any previous beta** first if the install fails or icons behave oddly after an icon update.

## Release tagging convention

Suggested tags (adjust to your cadence):

| Tag example        | Meaning                    |
|--------------------|----------------------------|
| `v0.1.0-beta.1`    | Pre-release / beta         |
| `v0.1.0`           | Stable alignment with app  |

Mark Android-only betas as **Pre-release** in GitHub when applicable.

## Maintainer workflow

1. Build with **EAS** (e.g. Android `install` profile → APK).
2. Download the artifact from the Expo build page.
3. **[Draft a new release](https://github.com/Adadstructures/teak-tech-mobile-releases/releases/new)**: choose a new tag, attach the APK, add short release notes, check **Set as a pre-release** if needed, then **Publish release**.
4. Point your website’s beta download button at the new **Assets** link or at the release page URL.

## Links

- **Releases:** [github.com/Adadstructures/teak-tech-mobile-releases/releases](https://github.com/Adadstructures/teak-tech-mobile-releases/releases)
- **EAS / Expo:** builds are produced from the main Teak-Tech app project (not stored in this repo).

## Disclaimer

Beta builds are for **testing only**. Report issues through your usual project channel. Use the Play Store build once it is available for day-to-day reliance.
