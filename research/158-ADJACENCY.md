# 158 adjacency — what we actually have

## What `lindstrom` gives

`Svyable/erdos-30` @ `380b1aa` proves the Lindström bound: a Sidon set in
`{1, …, N}` has size at most `√N + N^{1/4} + 1` (`Erdos30.lean:417`,
`Challenge.lean:110`). It is a finite-N counting bound: order the set,
count distinct step-`r` differences, telescope.

A B₂[2] set is the same shape with multiplicity 2 instead of 1: at most two
representations of each integer as a sum of two elements. The counting
machinery (distinct differences, telescoping sums) ports to B₂[2] with
constants changed. That is the entire adjacency: the *ingredients* are
familiar, not the argument.

## Why finite bounds don't touch liminf

The target is `liminf (A(N) / √N) = 0`: the counting function must dip to
`o(√N)` infinitely often. A finite-N upper bound of the form
`A(N) ≤ √N + O(N^{1/4})` is an *upper* envelope — it says the set is never
much *bigger* than `√N`. The liminf claim needs the set to be infinitely
often much *smaller* than `√N`. An upper bound cannot produce a dip; it
bounds the wrong side. What would produce a dip is either:

- a structural theorem forcing sparse blocks (a gap/density argument), or
- an explicit construction of a B₂[2] set with `liminf = 0` (but the
  statement is universal — a construction proves nothing about all sets),
  or
- a counterexample: an infinite B₂[2] set with `liminf > 0` (disproving
  the statement — the counterexample task competes for the same bounty).

Our three-defect identity and bulk-cluster budget (unsolved-math-lab,
`research/sidon-three-defect/`) are finite-N upper-bound tools of the same
kind: they sharpen the envelope, they do not force dips.

## The fc lemmas (public, no advantage)

`elementary_difference_count` and `distinct_sums_card` in fc `30.lean`
(lines 143, 166) are proved textbook counting lemmas in the public
formal-conjectures repo. Anyone attacking 158 can use them. They are not
Svyable results and they do not shorten our path relative to anyone else's.

## The fc 158.lean material (public, not ours)

Source: `FormalConjectures/ErdosProblems/158.lean` in formal-conjectures
(local vendored copy at
`~/workspace/erdos-palomar/fc-1218-link/FormalConjectures/ErdosProblems/158.lean`).
96 lines, exactly 2 sorries. What is in it:

- `def B2 (g : ℕ) (A : Set ℕ)` — the exact B₂ API: for every `n`, the
  encard of `{(x₁, x₂) | x₁ + x₂ = n ∧ x₁ ≤ x₂ ∧ x₁ ∈ A ∧ x₂ ∈ A}` is `≤ g`.
- `lemma b2_one` — **proved, no sorry**: `B2 1 A ↔ IsSidon A`. Our Sidon
  counting machinery therefore applies at `g = 1` as-is; the gap is `1 → 2`.
- `theorem erdos_158` (main) — sorry.
- `theorem erdos_158.variants.isSidon'` — sorry, despite the `research
  solved` category label (labels are not proof). It states the ESS94 bound:
  for infinite Sidon `A`,
  `liminf |A ∩ {1,…,N}| · N^(−1/2) · (log N)^(1/2) < ∞`.
- `theorem erdos_158.variants.isSidon` — the proof is real Lean, but it
  depends on sorry-marked `isSidon'`, so the chain has a sorry at its base.
  What it gives us is the **reduction template**: from a liminf<∞ bound
  with a log factor, derive `liminf = 0` by contraposition — assume a
  uniform positive lower bound `c` eventually, then `c · log N^(1/2) → ∞`
  contradicts the finiteness of the liminf.

## The refined missing lemma

The attack's one lemma is therefore concrete: **prove the B₂[2] analogue
of the ESS94 bound** — for infinite B₂[2] `A`,
`liminf |A ∩ {1,…,N}| · N^(−1/2) · (log N)^(1/2) < ∞`. Feed that into the
`isSidon` reduction template (with `B2 2` in place of `IsSidon`) and
`liminf = 0` follows. The bound is the whole hard part — it is the
statement that B₂[2] sets cannot stay uniformly dense — but at least the
target is now one lemma with a known reduction, not an amorphous "whole
open argument".

## The unverified piece

The first mine claimed a 39-lemma contrib piece ("counting and liminf
interface for B₂[g] sets") already exists. The verification pass (Dec 10)
could not find it in our repos or the workspace, and the 158 page names no
piece. Treat it as UNVERIFIED until someone produces the file. If it turns
up, its natural home is the pieces track (contributions pay only if the
problem later closes) — Sven's call.

## Attack shape (when someone has the idea)

1. Pin the exact fc statement (`Erdos158.B2`, `liminf` API) — the catalog
   statement above is the contract. The `B2` def and `b2_one` bridge are
   already in fc `158.lean`; reuse them, do not redefine them.
2. The missing lemma is the dip-forcing step, now concretely: the B₂[2]
   analogue of the ESS94 liminf<∞ bound (see above). Candidates to test
   first: a block-decomposition / gap argument for the bound, or a B₂[2]
   extremal construction with `liminf > 0` for the counterexample task.
3. Only then do `Challenge.lean` / `Solution.lean` / `comparator.json`
   land here. Do not write them first: a statement file with no proof idea
   is scaffolding, not progress.
