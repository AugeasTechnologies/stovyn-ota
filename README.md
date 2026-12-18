# stovyn-ota

Public distribution channel for the **Stovyn** Android app (signed release APK +
update manifest). The application **source is private**; this repo holds only the
signed, shipping artifacts so installed apps can self-update over HTTPS. It also
carries the update channel for Stovyn Bench, the Android board bring-up tool.

## Status

Live release channel, polled by installed apps. Default branch: `main`. File names
and paths in this repository are part of the update contract and must not be renamed.

## Layout

- `latest.json` — the update manifest the app polls on launch.
- `bench/latest.json` — the update manifest for Stovyn Bench.
- `bench/StovynBench-X.Y.Z.apk` — the current Stovyn Bench APK, served through the
  jsDelivr mirror named in `bench/latest.json`.
- Releases — each `Stovyn-vX.Y.Z.apk` (signed with the Augeas/Stovyn release key),
  tagged `vX.Y.Z`, and each Stovyn Bench build, tagged `bench-vX.Y.Z`.

The app reads `latest.json` and, if a newer `versionCode` is published (and the
device is in `targets`, or `targets` is omitted = all), downloads and installs it.

### `latest.json` schema
```json
{
  "versionCode": 13,
  "versionName": "1.0.13",
  "apkUrl": "https://github.com/AugeasTechnologies/stovyn-ota/releases/download/v1.0.13/Stovyn-v1.0.13.apk",
  "sha256": "<hex>",
  "mandatory": false,
  "notes": "What changed in this build.",
  "targets": ["<optional device-id allow-list for staged rollout>"]
}
```

## Build and run

Nothing is built here. This repository holds published binaries and manifests only.

> The first OTA-enabled build must be installed once (it replaces any earlier
> debug build, which is signed with a different key). From then on the app
> self-updates.

## Release

Releases are published with `scripts/release-ota.sh` in the private app repo. It
uploads the signed APK as a release asset here and commits the new `latest.json`.
Stovyn Bench builds are published the same way by a script in the private app repo.

## Related repositories

- `stovyn-hejia` (public) — board bring-up package: test firmware, prebuilt images
  and the Stovyn Bench download.
- The app source, device firmware, backend, website and iOS app are in private
  repositories of Augeas Technologies.

## Ownership

Binaries and manifests published by Augeas Technologies. Source is private.
Contact: info@augeastechnologies.com

© Stovyn · built by Augeas Technologies.
