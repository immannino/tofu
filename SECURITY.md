# Security

Report a vulnerability privately through
[GitHub's security advisories](https://github.com/immannino/tofu/security/advisories/new).
Please do not open a public issue for it.

Fixes go into a new release of the latest version only. `tofu` is early software for a
pre-alpha language (`Blood 0.0.30`). It is pure Blood with zero FFI; `std.crypto.sha256` is used
for migration and manifest checksums, and the optional PostgreSQL CLI driver relies on Blood's
unaudited pre-alpha TLS and cryptography (`pkg/sql.pg` / `pkg/tls` / `pkg/crypto`, provided as
`tls.Unaudited` and `crypto.Unaudited` at the CLI root) — do not use it over untrusted production
networks. Callers of the full CLI helpers may instead provide `tls.awslc` / `crypto.awslc`, which
are also unaudited and introduce FFI plus pinned native archives.

Problems in Blood itself belong with [`anomalyco/blood`](https://github.com/anomalyco/blood/blob/dev/.github/SECURITY.md).
