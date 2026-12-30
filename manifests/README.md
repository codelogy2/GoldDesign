# Manifests

Manifests describe platform-specific update contents and must be cryptographically signed before a client may trust them.

Expected layout:

- `stable/windows-7.json`
- `stable/windows-10-11.json`
- `beta/windows-7.json`
- `beta/windows-10-11.json`

Do not place private signing keys here. Do not publish unsigned manifests as production releases. Package files belong in GitHub Release assets, not in this directory.
