# Third-party notices

The feed may distribute both staging and production artifacts. Every signed
manifest records engine version, target, byte size and SHA-256. The
application repository maintains the full non-sensitive provenance index:

`https://github.com/duongtruongdp/ND-ImgConverter/blob/main/scripts/runtime-sources.json`

Current production engine records are:

- `yt-dlp` `2026.11.21.232659`, generated from upstream commit
  `91361cca6ed4313d4ff5516cf150512da6209ba2`, under the Unlicense plus the
  upstream ISC/MIT and other bundled notices.
- `gallery-dl` `1.32.21`, from Codeberg tag `v1.32.21` and source commit
  `43819a93d146a8bee6325df79e839a92e699dfeb`, under GPL-2.0-only and its
  dependency notices.

Exact license/source URLs and hashes are pinned in the application provenance
index and are not replaced with generic project homepages. Managed artifacts
are immutable release assets. The public feed does not contain private keys or
passphrases.

The signed manifest records publisher, license, version, target and artifact
hash metadata. The distributor must retain the applicable upstream license
and corresponding-source materials for the exact asset; this documentation is
not a legal opinion.
