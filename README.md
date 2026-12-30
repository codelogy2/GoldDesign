# GoldDesign Update Repository

This repository hosts public update metadata, signed manifests, and release documentation for GoldDesign.

> Initial scaffold only. No customer binaries, production endpoints, or signing secrets are included.

## Layout

- `metadata/` — stable and beta channel pointers served as static JSON.
- `manifests/` — platform-specific manifest documents; production manifests must be signed.
- `schemas/` — JSON schemas for metadata and manifests.
- `docs/` — architecture and release operations documentation.
- GitHub Releases — immutable update packages and their downloadable assets; binaries are not committed to Git history.

See [release architecture](docs/release-architecture.md).
