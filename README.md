# ND Image Converter Engine Feed

This public repository hosts signed **staging and production** Media Engine
metadata plus immutable, non-sensitive release assets for ND Image Converter.

The production manifest is available at:

`https://raw.githubusercontent.com/duongtruongdp/ND-ImgConverter-Engine-Feed/refs/heads/main/manifests/production/manifest.json`

The staging manifest is available at:

`https://raw.githubusercontent.com/duongtruongdp/ND-ImgConverter-Engine-Feed/refs/heads/main/manifests/staging/manifest.json`

The application retrieves engine artifacts anonymously from immutable GitHub
Release URLs. No GitHub login or token is required. Private signing material
and publisher controls remain in
[`ND-ImgConverter-Engines`](https://github.com/duongtruongdp/ND-ImgConverter-Engines).

## Release rules

- Every release tag is immutable and identifies one reviewed engine set.
- Artifacts are uploaded and publicly verified before the manifest is updated.
- The manifest is signed with the channel-specific Ed25519 identity and
  published last. Production and staging keys are not interchangeable.
- Manifest revisions are monotonic and expire after the documented validity window.
- Production manifests use the approved 30-day validity policy and should be
  renewed 7 days before expiry. Staging retains its separate 7-day policy.
- This repository never contains private keys, passphrases or publisher
  credentials. It is not the application release repository.

See `docs/production-feed.md`, `docs/staging-feed.md`, `docs/integrity-verification.md` and
`docs/third-party-notices.md`.
