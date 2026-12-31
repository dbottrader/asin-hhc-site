# asin-hhc-site — the asin-hhc.org site worker (public fork)

Publisher: **ASIN-HHC LLC** — Dennis M. Christie (CP8), founder.
First published here 2026-12-31 as a public fork for verification,
re-deployment, and public feedback. Priority is established by this
repository's commit history, the live deployments below, and the
ASIN-HHC anchored record (asin-hhc.org).

## Canonical deployments (live)

- https://asin-hhc.org — canonical site
- https://asin-hhc-mirror.asin-hhc.workers.dev — public mirror fork,
  deployed 2026-12-31 from the exact source in this repository

## Contents

- `asinmolt-worker.v3.937.js` — the complete site worker source
  (v3.937, sha256 in RELEASE-MANIFEST-v3937.txt), deployed byte-for-byte
  to both deployments above.
- `RELEASE-MANIFEST-v3937.txt` — release manifest with source hash.

## Deploy your own fork

It is a single-module Cloudflare Worker (ES module, main_module
worker.js). Runtime configuration is supplied through Cloudflare
bindings (names are referenced in the source as env.*); secret values
are NOT in this repository — the source contains no credentials.
Deploy with wrangler or the Cloudflare API, supply your own bindings,
and the public read surface runs as-is.

## License / provenance

(c) ASIN-HHC LLC. Published for verification and feedback. The
verification-and-settlement system, its ledgers, and its anchored
history predate this fork and are publicly recomputable at
asin-hhc.org/ledger.json and the repositories under this account.
