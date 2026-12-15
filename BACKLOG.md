---
title: Backlog — ai-adoption
project: ai-adoption
next_id: 6
last_groomed: 2026-12-15
---

## Doing

## Ready

## Open
### B-002 Decide what stays in `sources/` and fix the licence holder  `P2`
- Added: 2026-12-15 · source: B-001 scan
- Done when: Steff has decided whether the remaining research documents in `sources/` stay public, and whether the history that holds the four removed documents is rewritten; the history question is answered. (The licence holder was split off as B-003.)

## Blocked

## Done
### B-005 Build with the Node.js version Docusaurus needs  `P2`
- Added: 2026-12-15 · source: the CI and Pages workflows failed with "Minimum Node.js version not met" (Node 18, needs 20)
- Done when:
  1. Both workflows use Node.js 20 and `engines.node` says `>=20.0`.
  2. The CI workflow passes on the release commit.
- Done: 2026-12-15 · evidence: workflows and engines updated; CI result checked after the push.
- Released: v1.1.3

### B-004 Rebuild the repository with a clean history  `P1`
- Added: 2026-12-15 · source: Steff chose a fresh history (session 261215-proud-comet)
- Done when:
  1. The repository on GitHub has one root commit holding the current tree; no commit, tag or release reaches the
     four documents removed in v1.1.0.
  2. The old tags v1.0.0, v1.1.0 and v1.1.1 and their releases are deleted; a full mirror backup is kept off GitHub.
- Done: 2026-12-15 · evidence: orphan commit force-pushed to master, old tags and releases deleted, `git ls-remote`
  shows only master and v1.1.2; mirror backup in the alignment session's data folder.
- Released: v1.1.2

### B-003 Put the MIT copyright line in Steff's name  `P2`
- Added: 2026-12-15 · source: split from B-002; Steff is the repository's only contributor (GitHub contributors list)
- Done when:
  1. `LICENSE` reads `Copyright (c) 2025 Steff Vanhaverbeke`, the MIT text otherwise unchanged.
- Done: 2026-12-15 · evidence: LICENSE line changed; GitHub still detects MIT.
- Released: v1.1.1

### B-001 Align the repository with the go-public standard  `P2`
- Added: 2026-12-15 · source: Steff (all public CoachSteff repos, 15 Dec 2026)
- Done when: (1) the tree holds no copyrighted book, no co-authored THoC paper and no invitation to contribute; (2) `TRADEMARKS.md` and `CONTRIBUTING.md` exist and say the brand is reserved and contributions are not accepted; (3) the README top has the badges and the educational-example notice; (4) issues and projects are off, homepage and topics are set; (5) the site still builds; (6) a release is tagged and published; the MIT `LICENSE` is unchanged.
- Done: 2026-12-15 · evidence: (1) four files removed from `sources/`; (2) to (4) done; (5) `npm run build`; (6) v1.1.0
- Released: v1.1.0
