# DROPLET Android releases

This public repository distributes signed Android APKs only. The application source remains in the private [`Droplet-ai-`](https://github.com/kamalsahu82431-wq/Droplet-ai-) repository.

## Release prerequisites

Before running **Actions → Build and publish DROPLET APK → Run workflow**, add these repository Actions secrets here:

| Secret | Value |
| --- | --- |
| `SOURCE_REPO_READ_TOKEN` | Fine-grained token with read-only Contents access to the private `Droplet-ai-` source repository |
| `GOOGLE_SERVICES_JSON_BASE64` | Base64-encoded production `app/google-services.json` for this app's Firebase project |
| `ANDROID_KEYSTORE_BASE64` | Base64-encoded, already-configured release keystore; do not generate or replace the production key |
| `STORE_PASSWORD` | Existing keystore password |
| `KEY_PASSWORD` | Existing `upload` alias key password |
| `ANDROID_SIGNING_CERT_SHA256` | SHA-256 certificate fingerprint for that existing `upload` key |

Encode the existing files locally with `base64 -w0 app/google-services.json` and `base64 -w0 my-upload-key.jks`, then enter the output directly into the corresponding secret field. Never paste these values into an issue, commit, workflow input, or chat. The signing certificate fingerprint can be read locally with `keytool -list -v -keystore my-upload-key.jks -alias upload`; do not share the keystore passwords.

The workflow runs unit tests, builds the release APK with the existing key, checks package/version/signature, installs and launches it on an Android emulator, computes a SHA-256 checksum, publishes the APK and checksum, and verifies that the asset downloads without authentication. Any failed verification prevents publication.

The current source version is `1.0` (version code `1`); the initial release tag is `v1.0.0`. Increase the Android `versionCode` in the private source before publishing an update.

## Install

Download the APK from the [latest release](https://github.com/kamalsahu82431-wq/Droplet-ai-releases/releases/latest) on an Android device running Android 7.0 (API 24) or later. Open the downloaded APK and approve installation from that source if Android asks. To check the download, download the `.sha256` file beside the APK and run `sha256sum -c DROPLET-1.0.0.apk.sha256` in the directory containing both files.
