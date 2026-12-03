# Integrity verification

The client verifies, in order (with channel-specific trusted key and endpoint):

1. HTTPS and the configured manifest host.
2. Manifest schema, channel, expected key ID and Ed25519 signature.
3. Publication and expiry window plus monotonic revision.
4. Engine package identity, target platform and architecture.
5. Artifact byte size and SHA-256.
6. Executable health using the engine-specific version command.

A production build trusts only the production key and production endpoint; a
staging build trusts only the staging key and staging endpoint. A manifest is
published only after all referenced release assets return anonymous HTTPS
success. The feed repository stores signed manifests and non-sensitive
metadata only; private keys never appear here.

Production manifests are limited to 30 days and should be renewed 7 days
before expiry. Staging retains its separate 7-day policy. Signature and
revision checks are still required when a manifest is renewed.
