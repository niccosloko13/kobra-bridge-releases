# KOBRA Bridge Releases

This public repository is the distribution and update channel for the Windows KOBRA Bridge. The application source remains in the private `niccosloko13/kobra` repository.

## Release contract

Each published GitHub Release must include the Windows executable with this exact asset name:

`KobraBridge.exe`

When a release is published, the workflow in `.github/workflows/publish-release-manifest.yml`:

1. Downloads the release asset.
2. Calculates its SHA-256 checksum.
3. Publishes `latest.json` on the default branch.

The updater manifest is available at:

`https://raw.githubusercontent.com/niccosloko13/kobra-bridge-releases/main/latest.json`

## Manifest fields

- `version`: release version without the leading `v`.
- `download_url`: direct GitHub Release asset URL.
- `sha256`: SHA-256 checksum of the executable.
- `mandatory`: whether the update is mandatory.
- `release_url`: human-readable release page.
- `notes`: release notes.

## Important

This repository hosts releases and update metadata. It does not, by itself, add self-update behavior to an already installed Bridge. The Windows Bridge must implement the updater client: check this manifest, compare versions, download to a temporary file, verify SHA-256, replace the executable through a separate updater process, and restart only after the replacement succeeds.

Do not publish pairing codes, device tokens, admin tokens, API secrets, or customer data in releases or release notes.
