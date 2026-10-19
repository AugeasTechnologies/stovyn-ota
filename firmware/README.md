# Device firmware channel

Firmware for the Stovyn device is published from this repository. Cut a GitHub
release whose tag starts with `fw-` and the workflow in
`.github/workflows/publish-firmware.yml` uploads the image to the fleet and
records the release. The phone apps (Android and iOS) and devices on Wi-Fi then
offer it on their next check. Nothing else has to be touched.

## How to ship a build

1. Build the firmware with `STOVYN_FW_VERSION` set, for example `s3-phase1-0.6.26`.
2. Rename the image to `stovyn-s3-0.6.26.bin` (the version without the `s3-phase1-` prefix).
3. Create a release here with tag `fw-s3-phase1-0.6.26`, attach the `.bin`, and
   write what changed in the release body. That text is shown to customers in the app.
4. Optionally attach `release.json` to control the rollout:

```json
{ "channel": "stable", "rollout_pct": 10, "publish": true }
```

   `rollout_pct` under 100 is a canary: a stable hash of each device decides who
   updates first. The nightly auto-promote job raises it when the failure rate stays
   low, or halts it if failures appear. `"publish": false` uploads without releasing.

5. Watch the Fleet and OTA tab in the admin dashboard: it shows the published version,
   how many devices are on it, how many still need it, and how many have not reported.

The tag version must equal the version compiled into the image. If they differ,
devices will download the update, boot, report the compiled version, and be offered
the same update again.
