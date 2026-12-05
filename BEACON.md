# BEACON — root beacon and precise time signal

This file is the root beacon of the constitutional package: it states
exactly what was published, from which canonical source, at what time,
and under which hashes — so any reader can verify the package without
trusting any single host.

## Time signal

- Published: **2026-12-05 18:38:41 UTC / 10:38:41 PST** (America/Los_Angeles)
- IPFS pin of `CONSTITUTION.md`: same time, Darwin Kubo

## Canonical source

- Repository: `pasha/agency` (agency.git),
  `https://darwin.tail94aa6c.ts.net:3001/pasha/agency` (Tailscale-only)
- File: `README.md` (the Constitution is the repo README)
- Last change to the Constitution text:
  `a8e0d6fd4f5fda00345a52fefda8d5c0fa6b51c4` (2026-11-12 20:34:14 -0800)
- Live `main` HEAD at verification: `bff68562bb003d5f5166fe53f54a2a23979abab4`
  — served `README.md` byte-identical to `CONSTITUTION.md` in this package
  (verified 2026-12-05 via the Darwin relay)

## Hashes

- `CONSTITUTION.md` SHA-256:
  `cdc9189b8b77062f0df73b8c136f43a21f6f6e25903f539f42c17f01b4828ff5`
- All files: see `manifest.sha256` (`sha256sum -c manifest.sha256`)

## IPFS

- `CONSTITUTION.md` CID (v1, pinned recursive on Darwin Kubo):
  `bafkreignzemjxc3xayxq35z3rqjw6q5cd5xw4jmqh5jz6qwbp4a3jaup6u`
- Kubo peer: `12D3KooWL5RhphFwxkubGcyBkxnNg6YGHjzmM43GHBarmdumbuWv`
- Verify: `ipfs cat bafkreignzemjxc3xayxq35z3rqjw6q5cd5xw4jmqh5jz6qwbp4a3jaup6u`
  or any public gateway `/ipfs/<CID>`
- Pinata: upload **blocked** 2026-12-05 — the Pinata account has surpassed
  its plan limits (HTTP 403, "Unable to perform this action due to account
  surpassing plan limits"). Pinata is the fleet's primary per canon; retry
  when there is plan room. Kubo is the fallback pin used here.
- Package-folder CID: recorded in the publication report and the GitHub
  repo description (it cannot live inside the folder it addresses).

## Status

- Bill of Rights: **ABSENT** — no standalone document exists in agency.git
  (see `README.md`). It will be added only when adopted, never invented.
- Placement: GitHub `pashamango/constitution`, GitLab `minutta1/constitution`,
  Darwin staging `~/constitutional-package/`, IPFS (above).
