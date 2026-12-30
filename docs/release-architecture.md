# GoldDesign Update Architecture

## Components

1. **Metadata host** serves the small channel pointer documents at `metadata/stable.json` and `metadata/beta.json`. GitHub Pages may serve these files after Pages is explicitly configured.
2. **GitHub Releases** in this repository host immutable versioned update packages and manifest assets. The updater downloads packages directly from GitHub Release asset URLs.
3. **GoldDesign Updater** reads metadata, downloads the platform manifest, verifies its Ed25519 signature using the embedded verification public key, validates package hashes and sizes, and only then applies an update.

## Repository layout

- `metadata/`: channel pointers; disabled until a release is intentionally published.
- `manifests/stable/` and `manifests/beta/`: per-platform manifests.
- `schemas/`: machine-readable document schemas.
- `docs/`: operator documentation.
- GitHub Release assets: versioned ZIP/package payloads. Do not commit binaries to Git history.

## Security boundaries

- This repository is public. Anything committed here and all public Release assets are publicly readable.
- Never commit private keys, credentials, customer data, or personal access tokens.
- The updater manifest signing private key must remain with the owner/release environment. Only the corresponding verification public key belongs in the client.
- QR encryption keys are a separate keypair and must never be reused for manifest signing or verification.
- A valid hash does not establish authenticity; the updater must verify the manifest signature before trusting URLs or file instructions.
- Public GitHub assets do not enforce customer subscription entitlements. If access control is required, add a server-side authorization/download design; never embed a personal GitHub token in the client.

## Release conventions (proposed)

- Use immutable tags: `v<version>-stable` or `v<version>-beta`.
- Publish separate platform manifests and packages for `windows-7-x64` and `windows-10-11-x64`.
- Include version, platform, package size, SHA-256, and operation/path details in each manifest.
- Sign the exact canonical manifest bytes with Ed25519 and publish the detached signature as a separate Release asset (for example, `manifest-windows-7.json.sig`). The exact canonicalization and signature envelope must match the updater implementation before production use.
- Update channel metadata only after all release assets and signatures have been uploaded and independently verified.

## Current state

This repository is an initial scaffold. Both channels are disabled, versions and URLs are null, and no release packages or production manifests have been published. The schema and naming conventions are proposals to align with the existing updater implementation; validate them against the actual client parser before enabling a channel.
