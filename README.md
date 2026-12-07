# LiveJam releases

Public update channel for [LiveJam](https://github.com/wladslaw/LiveJam) (the source
repository is private). The app polls `latest.json` here and offers updates voluntarily.

This repository is managed automatically by CI (`publish.yml` in the source repo): on
every published release it updates `latest.json` and mirrors the `LiveJam.exe`,
`LiveJamUpdater.exe` and `LiveJam-source.zip` assets.

- `latest.json` - version, download URL and SHA-256 of the current release.
- release assets - the Windows binary, the updater helper and the GPL source snapshot.
