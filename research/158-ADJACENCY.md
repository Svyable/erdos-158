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

## The unverified piece

The first mine claimed a 39-lemma contrib piece ("counting and liminf
interface for B₂[g] sets") already exists. The verification pass (Dec 10)
could not find it in our repos or the workspace, and the 158 page names no
piece. Treat it as UNVERIFIED until someone produces the file. If it turns
up, its natural home is the pieces track (contributions pay only if the
problem later closes) — Sven's call.

## Attack shape (when someone has the idea)

1. Pin the exact fc statement (`Erdos158.B2`, `liminf` API) — the catalog
   statement above is the contract.
2. The missing lemma is the dip-forcing step. Candidates to test first:
   a block-decomposition / gap argument, or a B₂[2] extremal construction
   with `liminf > 0` for the counterexample task.
3. Only then do `Challenge.lean` / `Solution.lean` / `comparator.json`
   land here. Do not write them first: a statement file with no proof idea
   is scaffolding, not progress.
