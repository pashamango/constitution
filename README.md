# Constitutional Package — root beacon

This package is the public root beacon of the agency's Constitution: the
canonical text, published verbatim, with hashes and a precise time signal,
so anyone can verify what the law of the swarm says and when it was
published.

## Contents

- `CONSTITUTION.md` — the Constitution, Articles 1–8, **verbatim** from the
  canonical source (see below). No paraphrase, no improvements.
- `BILL-OF-RIGHTS.md` — **ABSENT.** No standalone Bill of Rights document
  exists in agency.git. An analysis of 2026-11-13
  (`discussions/2026-11-13-marquis-carabas-expansion.md`) records:
  "Bill of Rights как файл — 404, в Agency.git такого файла нет;
  отображение: Charter = Статьи 1–8, Bill of Rights = права из Статей 1, 5,
  6 + новые". This file will be added only when a standalone Bill of Rights
  is adopted — never invented.
- `BEACON.md` — the root beacon and precise time signal: publication
  timestamps, canonical source commit, file hashes, IPFS CID.
- `manifest.sha256` — SHA-256 of every file in this package.

## Canonical source

- Repository: `pasha/agency` (agency.git), Forgejo at
  `https://darwin.tail94aa6c.ts.net:3001/pasha/agency` (Tailscale-only).
- File: `README.md` — the Constitution is the repo README.
- Last change to the Constitution text: commit
  `a8e0d6fd4f5fda00345a52fefda8d5c0fa6b51c4` (2026-11-12 20:34:14 -0800,
  "Статья 8: применение аудита hard-coded HOW").
- Verified 2026-12-05: live `main` HEAD `bff68562bb003d5f5166fe53f54a2a23979abab4`
  serves a `README.md` byte-identical to the snapshot used here
  (checked via the Darwin relay; this VM cannot reach Forgejo directly).

## How to verify

```sh
sha256sum -c manifest.sha256
```

Compare `CONSTITUTION.md` against agency.git `README.md` at the commit
above. Compare the IPFS CID in `BEACON.md` against the pinned content.

## Placement

- GitHub (public): `https://github.com/pashamango/constitution`
- IPFS: see `BEACON.md` for the CID (pinned on Darwin Kubo; Pinata blocked — plan limits).
- GitLab mirror: `https://gitlab.com/minutta1/constitution`
- Darwin staging holds the master copy of all GitHub representation.

## Publication authority

Published 2026-12-05 by Pavel Cherkashin's tap in chat
("Готовим конституционный пакет и размещаем через staging и GitHub на все
доступные нам платформы, как корневой маяк и сигнал точного времени").
