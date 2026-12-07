# HANDOFF — dcsa-library-rebuilder

Last updated: 2026-12-07 by Claude

## Current State
2026-12-07, on `main` (PR 4 merged as `32cd0ce`; main checkout pulled): the
vendored Archivist modules are re-copied from Archivist `fix/voi-naming-rule` at
`58bf330`, the branch every live release since 2026-11-14 was published from
(Archivist `main` has not moved since 2026-10-10). Owner decision 2026-12-06: vendor
from `fix/voi-naming-rule` ("Yes, use that branch"). Updated `authority`, `chunks`,
`common`, `enrich`, `doha`; added `doha_era`, `doha_release`, `runcache`, which they
now import. Every vendored copy is pinned `-text` in `.gitattributes` (doha,
directive_splits and wiki were not, so a fresh Windows clone made them CRLF). Rebuilt
DOHA stores now rank decisions by SEAD 4 era (100/25/10) as the Custodian does,
where they ranked every decision 0. 44 tests pass; ruff clean.

`workspace_health.py check` passes for all 12 copies since 2026-12-07 (owner: "Fix the
check"; root backup `6298739`): it compares with CRLF folded to LF, because the
Archivist checkout has no `.gitattributes` and `core.autocrlf` re-checks-out changed
files as CRLF; it reports a copy here that is not LF; `sync` writes LF; and VENDORED
now lists `doha_era`, `doha_release`, `runcache`.

2026-09-18: census also reads official URLs the Custodian published after a byte-match
provenance decision (DOCUMENTS_ENRICHED.jsonl, source_url_basis
reacquired_bytes_identical) and reports provenance_recovered. Nothing else in the
enriched manifest is trusted as provenance.

Canonical standalone empty-destination Rebuilder. No runtime dependency on
Librarian/Archivist. Mandatory unmaintained-snapshot notice remains on every
command and generated library. Existing source acquisition/config/template edits
from the previous assistant were preserved.

Reviewed DOHA reconstruction is now supported: case metadata and taxonomy are
required, case/topic/path stores preserve exact robot text, and release integrity
binds stores and metadata. Cases remain precedent, never current guidance.
Shared doha.py joins the byte-identical Archivist modules checked by workspace_health.
43 offline tests pass, including from an isolated copy without sibling repositories. A separate workspace integration runs actual Question Bot
and Adverse Assistant retrieval against a synthetic standalone build, verifying
default hearing filters and explicit historical/exact-case access.
No real-network download or full-library rebuild was performed.

Verified SEAD/ISL section splitting and the shared robot-wiki graph/lint rules
are included. Broken or noncurrent directives cannot publish current sections.
Retrieval remains lexical-only. Historical census totals belong to the prior run; DOHA is no
longer an unsupported route. Sources without provenance still need review.

## Next
1. Use a confirmed destination and bounded source scope for a real rebuild.
2. Preserve the unmaintained-snapshot notice and all source-review gates.
3. Keep shared rule modules synchronized through workspace_health, from Archivist
   `fix/voi-naming-rule` (owner, 2026-12-06), as LF.

## Open Questions
A live rebuild still needs a confirmed destination and bounded acquisition scope.

## Log
2026-12-07 Claude — Owner: "Fix the check". The workspace check (root, not this repo)
now folds CRLF and checks all 12 copies; README and AGENTS rule 3 say so.
2026-12-07 Claude — Owner: "Yes, merge it". PR 4 merged at the CI-green head
(`--match-head-commit a22d19c`, merge `32cd0ce`); main checkout fast-forwarded.
2026-12-06 Claude — Cleared the five-module vendored drift by re-copying from the
Archivist's committed blobs (not its CRLF working tree, and not by `sync`, which
writes every repo's main checkout). Cause was both content (Policy Watch roles in
authority, parallel reads in chunks/common/enrich, era ranking in doha from 2026-09-28)
and line endings. New test pins the era ranking. Owner chose `fix/voi-naming-rule` as
the source; PR 4 marked ready. Merge is the owner's.
2026-11-09 Claude — Added GitHub Actions test workflow (Ubuntu and Windows, Python 3.12), minimal
ruff config (E9, F) with a lint step, and monthly Dependabot for actions. Removed one unused
test import. 44 tests pass; not pushed, so the workflow has not run on GitHub.
2026-09-18 Claude — Wired census to Librarian/Archivist byte-verified provenance, the
route for the 749 retained-bytes-only records to become rebuildable from official URLs.
2026-09-16 Codex — Closed directive-section and robot-navigation gaps; verified consumer section
selection, isolated standalone execution, metadata tamper rejection and all 43 tests.
2026-09-16 Codex — Added reviewed DOHA recipe/build support, publication integrity, census
routing and real-consumer verification. The separate legacy-regenerator ownership
question is resolved by workspace routing; new rebuilds come here.
2026-09-15 23:00 Claude — User directed independence from Archivist too, with a
use-time warning that the result is not autonomously maintained. Chose byte-identical
copies of Archivist's rule modules over reimplementation so classification, eligibility,
chunk locators and index schema cannot silently diverge; added them to
workspace_health drift checks. Wrote the standalone build/validate/evaluate/publish
path around them and gated publication on the consumers' own `approved_release`.
Dropped semantic vectors (no embedding runtime in stdlib) and directive splits
(Archivist-specific, 17 KB of SEAD parsing); both recorded as limits. Warning is on
stderr so JSON stdout stays parseable, and in the library so later readers see it.
2026-09-15 21:00 Claude — User directed that the agent work independently of
Librarian. Added `acquire` (explicit official URLs, not a crawler). HTTPS-only, no
http upgrade or mirror substitution; robots per RFC 9309; `matches_recorded_bytes`
flags changed sources. `recipe` mirrors every Archivist intake check.
2026-09-15 19:30 Claude — Created the repository at the user's request for a
dedicated rebuild agent, initially orchestrating Archivist's `regenerate` engine.
Vendored `release_contract.py` byte-identically. Private GitHub repository.
