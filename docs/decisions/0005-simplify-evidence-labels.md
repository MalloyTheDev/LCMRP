# 0005. Simplify evidence labels to the E0 to E3 levels alone

- **Status:** Accepted
- **Date:** 2026-12-31
- **Deciders:** Maintainer
- **Affects:** `METHOD.md` §1 and §3.6, `studies/`, `impl/`, `formal/`, document
  headers in `docs/taxonomy/`, wording in ADRs 0002 to 0004

## Context

`METHOD.md` §1 paired the E0 to E3 evidence levels with an orthogonal tag that
described how an artifact was drafted. The tag was not a level: it never raised
or lowered what a claim could say. It was repeated in headers, study cards, and
READMEs, together with short tool notes that supported it.

## Decision

Drop the tag, and let the evidence levels carry the weight alone. What was
removed is a tag and tool notes: the tag itself wherever it appeared, and the
per-document notes on drafting tools that went with it. The two journal-policy
links that supported the tag in `METHOD.md` §1, and their mention in ADR-0002,
went with it. An authorship note in `METHOD.md` §1, a descriptor of the earlier
governance apparatus (ADR-0002, ADR-0004, `CHANGELOG.md`), and the tag in the H4
card header were removed as well.

Unchanged: the E0 to E3 levels, the E2 cap on solo work, every study's decision
rule and result, and the rule that automated review never lifts E2 to E3.

ADRs 0002 to 0004 mentioned the tag or related wording and were edited in place.
This is a one-time exception to the append-only rule in ADR-0001, limited to that
wording; the decisions they record are the same. The H1 and H2 study cards were
also edited in place, including wording in their plan sections, and each carries a
dated amendment note.

Alternatives considered: keep the tag (rejected: it repeats across the repository
without changing what any claim may say).

## Consequences

Headers and study cards are shorter, and a reader has one scale to interpret. The
cost is that the documents say less about how they were drafted: the H1 and H2
cards now list only their hashing and version-control tools, not every tool used.

The H2 card pins `METHOD.md` and the study-card template by SHA-256, and the
current copies no longer match those two pins. The pinned originals stay
retrievable by git blob id, as described in the note under the
[H2 pin table](../../studies/h2-axis-orthogonality/README.md#2-inputs-pinned).
The taxonomy, case, rule, and hypothesis files that the studies pin were not
changed.
