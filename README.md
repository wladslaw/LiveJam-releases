# LiveJam releases

Public update channel for [LiveJam](https://github.com/wladslaw/LiveJam) (the source
repository is private). The app polls `latest.json` here and offers updates voluntarily.

This repository is managed automatically by CI (`publish.yml` in the source repo): on
every published release it updates `latest.json` and mirrors the `LiveJam.exe`,
`LiveJam-update.zip` and `LiveJam-source.zip` assets.

- `latest.json` - version, download URL and SHA-256 of the current release. It is
  created by the first release after a channel reset.
- release assets - the Windows binary, the single-exe update archive and the GPL
  source snapshot.
