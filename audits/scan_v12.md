# Deep line-level scan of `retrodiction_nonfaithful_v12.tex`

## Clean
- Duplicate sentences (>70 chars): **0**.
- Unused `\newcommand` macros: **0**.
- Undefined `\ref` (referenced, no `\label`): **0**.
- Stale phrases from earlier rounds ("sufficient target", "fails in general",
  "would close", "closed unconditionally", "prior-state continuity", "{±I}"
  commutant): **0 remaining**.

## Finding 1 — Notation collision on `θ_α` (real, from v11)
The residual gauge is denoted by **two different symbols for the same object**, and
`θ_α` denotes **two different objects**:
- §14 (`lem:compression`, lines ~1238–1253): `θ_α := Π_A∘J_α` is a **CPTP map**,
  and the gauge `*-`-automorphism is `M_α := θ_α^{-1}`.
- §17.1 (`thm:intrinsicgauge`, line 2259+) and `conj:PC` (17.11): `θ_α` **is** the
  gauge `*-`-automorphism.
- §17.2–17.4 (`lem:central`, `prop:gauge`, `thm:closureA`): the gauge is `M_α`.

So within §17 alone the gauge is `θ_α` in 17.1/17.11 but `M_α` in 17.2–17.4, and
`θ_α` means a CPTP map in §14. **Fix:** rename §14's CPTP map `θ_α` (e.g. `ϑ_α`) to
free `θ_α` for the gauge, then use `θ_α` uniformly (or `M_α` uniformly).

## Finding 2 — Redundant H-dependent route (real, from v11)
`thm:intrinsicgauge` (17.1) constructs the gauge **without** hypothesis H and proves
centrality + involutivity (its Step 3). But `thm:closureA` (17.4) still proves the
same via the **H-dependent** `lem:compression` (14.3) + `lem:central` (17.2):
- `lem:central` (17.2) is **subsumed** by `thm:intrinsicgauge` Step 3.
- `thm:closureA` could invoke `thm:intrinsicgauge` directly, dropping H.
**Fix:** re-derive `thm:closureA` from `thm:intrinsicgauge`; then `lem:central` is
redundant and `rem:hypothesisH` can be shortened.

## Finding 3 — Hardcoded theorem numbers (minor)
Prose/tables cite hard-coded numbers instead of `\ref`:
- Line 3369 ("Related work"): "Theorems 11.2, 11.3", "Theorem 13.1", "Theorem 12.2".
- `tab:dictionary` (lines 206–209): "Definition 4.1", "Theorem 12.2", "Theorem 5.2".
  (Note: 5.2 is `rem:nogo`, a **remark**, so "Theorem 5.2" is mislabeled.)
**Fix:** replace with `\ref{...}`.

## Finding 4 — Repeated "purely continuous open" statement (acceptable)
Stated 5× (abstract, intro roadmap, §17 intro, `rem:closureB`, Discussion). Each is
in a valid context; not redundant, but could be trimmed to 3–4 if desired.

## Finding 5 — Orphan labels (not a problem)
~60 labels are defined but never `\ref`'d (mostly `def:*`, `ex:*`, `rem:*`,
`cor:*`). These are stated results/definitions not cross-referenced elsewhere —
normal in a paper, not redundancy.

## Priority
1. Finding 1 (notation) and Finding 2 (redundant H-route) are the substantive
   remnants; both stem from adding `thm:intrinsicgauge` in v11 without refactoring
   §14/§17.
2. Finding 3 is cosmetic robustness.
3. Findings 4–5 need no action.