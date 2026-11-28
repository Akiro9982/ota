# ota

Updater feed for Galaxy A13 4G (SM-A135F / SM-A135M). Devices fetch `a13/<incremental>.json` and fall back to `a13.json` for full updates.

Publishing a release with `lineage-*.zip` assets updates the feed through the `feed` workflow. Releases tagged `target-files-*` are ignored by the workflow. Manual use:

```
./release.py <full zip> [--incremental <incremental zip>] [--recovery <lineage-a13-recovery.tar.md5>]
```

Releases are tagged `a13-<incremental>` and titled with the device name. No release is marked latest.

Downloads: https://github.com/Akiro9982/ota/blob/main/download/a13.md
Installation: https://github.com/Akiro9982/android_device_samsung_a13/wiki/Installation-A13
