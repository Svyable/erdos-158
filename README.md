# Erdős 158 — B₂[2] sets: liminf thinness

## Problem (one line)

Must an infinite set `A ⊆ ℕ` with at most 2 representations of each integer
as a sum of two elements (a B₂[2] set) be thin — `A(N) = o(√N)` — infinitely
often?

## Conjectures.io

- https://conjectures.io/problems/erdos158-erdos-158

**Live bounty (verified firsthand Dec 10 ~02:45 UTC): $1,975** (the
earlier mine's $2,287 was corrected by the verification pass; bounties float
with TAO). 0 attempts, open.

**Nothing here is submitted or claimed on conjectures.io.** Sven signs up
later himself; any claim needs his explicit per-action approval.

## Exact statement (verbatim from the live problem page)

`True ↔ ∀ (A : Set ℕ), A.Infinite → Erdos158.B2 2 A → Filter.liminf (fun N => ↑(A ∩ Set.Iio N).ncard * ↑N ^ (-1/2)) Filter.atTop = 0`

## Adjacency — thin, and corrected

Our adjacency here is thematic only, and the first mine overstated it — the
verification pass corrected the record:

- **Ours:** `lindstrom` — the Lindström counting bound, `Svyable/erdos-30`
  @ `380b1aa` (`Erdos30.lean:417`, `Challenge.lean:110`). It is a natural
  ingredient: a finite counting bound on Sidon-type sets.
- **NOT ours:** `distinct_sums_card` and `elementary_difference_count`
  are formal-conjectures' own proved textbook lemmas in fc `30.lean`
  (lines 143, 166 — real proofs, no sorry). They are public material,
  available to anyone; they confer no advantage.
- **No B₂/liminf material exists in our repos.** Grep is clean across
  erdos-30 and the workspace. Our three-defect identity and bulk-cluster
  budget are finite-N upper-bound tools and do not touch liminf.
- **Public fc material (not ours):** fc `158.lean` defines `B2`, proves
  `b2_one` (B₂[1] ↔ IsSidon), and proves `isSidon` from the sorry-marked
  `isSidon'` — the reduction template that reframes the attack. See
  `research/158-ADJACENCY.md`.
- **The "39-lemma contrib piece" is UNVERIFIED.** The first mine claimed a
  39-lemma piece ("counting and liminf interface for B₂[g] sets") already
  exists; the verification pass could not find it in our repos, and the 158
  page's static HTML names no piece (it shows "1 piece from 1 person, last
  one 3 months ago"). Do not claim it until someone produces it.

## The missing step

**The entire open argument** — turning a finite counting bound into
`liminf = 0` (or a counterexample construction). Finite bounds do not touch
liminf. This is not low-hanging. The fc file does refine the target,
though: the one lemma the attack needs is the B₂[2] analogue of the ESS94
liminf<∞ bound — the reduction from that bound to `liminf = 0` already
exists (see `research/158-ADJACENCY.md`).

## Status

**WATCHLIST — not attack-ready.** This repo is a landing pad: the attack
starts only when someone has an idea for the liminf step. Until then there
is no proof content here on purpose — no placeholders, no sorry-marked
stubs.

## Files

- `Erdos158.lean` — scaffold root, containing only a scaffold marker (see its header).
- `research/158-ADJACENCY.md` — what `lindstrom` gives, why finite bounds
  don't touch liminf, and the shape of the missing argument.
- `formalization.yaml` — DRAFT Palomar metadata (fill repo/commit on tap).
- `lakefile.toml`, `lean-toolchain` — v4.35.0-rc2, Mathlib v4.35.0-rc2.
