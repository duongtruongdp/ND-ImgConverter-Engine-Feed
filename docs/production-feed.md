# Production feed contract

The production manifest is retrieved anonymously over HTTPS from:

`https://raw.githubusercontent.com/duongtruongdp/ND-ImgConverter-Engine-Feed/refs/heads/main/manifests/production/manifest.json`

The application verifies the schema, production channel, expected key ID,
Ed25519 signature, monotonic revision, target identity, artifact size and
SHA-256 before activation. Production assets are immutable GitHub Release
assets; the manifest is published only after every referenced asset has been
retrieved and verified anonymously.

Production validity policy:

- Standard validity is 30 days using UTC `publishedAt` and `expiresAt`.
- Renewal is recommended 7 days before expiry (about a 23-day routine cycle).
- A revision must be strictly greater than the last accepted revision.
- A production manifest exceeding 30 days is rejected by current production
  clients.
- An expired manifest fails closed. Installed managed engines and the bundled
  fallback are not deleted or replaced by expiry.

The current public revision and artifact metadata are authoritative in the
signed manifest itself. The application repository contains the corresponding
non-sensitive provenance and license/source references:

`https://github.com/duongtruongdp/ND-ImgConverter/blob/main/scripts/runtime-sources.json`

The production signing key is owner-controlled offline. No production private
key is stored in this repository.
