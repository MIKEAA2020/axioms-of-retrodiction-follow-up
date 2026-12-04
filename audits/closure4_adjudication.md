# Joint adjudication of the two closure-4 audits (A, B)

Source: `closure 4.txt` (assistants A, B). These audit **v9's §17**
(`prop:coredescent` 17.9, `conj:PC` 17.10, `rem:FAW` 17.11). Verified against
`retrodiction_nonfaithful_v9.tex` (46 pp).

## 0. Verdict table

| # | Position | Verdict | Adjudication |
|---|---|---|---|
| A | `conj:PC` (17.10) is **not** an exact reduction | **CORRECT** | v9 overclaims — LIVE defect |
| A | "uniqueness fails in general" (from `prop:gauge`) unsupported | **CORRECT** | v9 overclaims — LIVE defect |
| A | `rem:FAW` commutant `{±I}` is impossible | **CORRECT** | v9 error — LIVE defect |
| B | Semifinite rigidity lemma (central ⇒ id) | **CORRECT** | new; does **not** close the case |
| B | Two gaps: gauge construction (H) + gauge elimination | **CORRECT** | = A's diagnosis |
| — | Unconditional closure | **OPEN** | unanimous; v9 statement otherwise right |

No genuine A-vs-B contradiction; both correct v9 and agree on the two gaps.

## 1. Convergence

Both A and B: the case is **open**; v9's partial results (17.6, 17.7, 17.9) are
correct; closure needs **both** gauge construction (hypothesis H) and gauge
elimination/rigidity. A and B are complementary (A = corrections + sufficient-target
framing; B = new lemma + why it stops).

## 2. A's three corrections (all verified, all LIVE in v9)

1. **`conj:PC` is not an exact reduction.** Even if proved, one must still construct
   the residual gauges and prove compatibility + the gauge formula; conversely, failure
   of PC would not automatically yield a global non-Petz functor. PC is a **sufficient
   target after** those steps, not equivalent to the uniqueness problem. v9's "would
   close the purely continuous case" is too strong.
2. **"uniqueness fails in general" does not follow.** A central involution on one
   object — even with central tensor powers — does not establish a globally well-defined
   gauge across all objects, isomorphisms, and tensor decompositions. `prop:gauge`
   (17.2) gives only the local half; the global counterexample needs naturality. v9's
   Discussion overclaims.
3. **`rem:FAW` commutant error.** The commutant of `{U_t}` contains `U_t` itself, so it
   cannot equal `{±I}` for nontrivial `U_t`. v9's parenthetical is wrong; the correct
   hypotheses are `U_t` weakly mixing (no fixed vectors) and multiplicity-free
   (commutant `C1`), with the sign flip `Γ(-I)` from `J=-I` (which always commutes).

## 3. B's semifinite rigidity lemma (new, verified)

Lemma: if `(N,τ)` is a semifinite factor and `γ∈Aut(N,τ)` is central in the **full**
`Aut(N,τ)`, then `γ=id`. Proof: centrality ⇒ `Ad_{γ(u)}=Ad_u` ⇒ `γ(u)u*∈C1`; for a
finite projection `p`, `γ(p)=p+c1` with `(p+c1)²=p+c1` ⇒ `c(c-1)=0` and `c(c+1)=0` ⇒
`c=0`; finite projections span finite corners, and `q_i↑1` + normality gives `γ=id`.
**Correct.**

Application: `θ` lifts to `θ̃` on the core (II∞ factor), but the categorical argument
gives centrality only among lifts of state-preserving `θ` (which fix every `λ_t`);
arbitrary trace-preserving automorphisms of the core need not. The available inner
probes `u=vλ_s` fixing `λ_t` force `v∈M_α=C1`, i.e. `Ad_u|_M=σ_s` — the modular flow.
So the lemma's decisive probes are unavailable, and it **does not close** the case. B is
honest about this.

## 4. Conflicts adjudicated

- **A vs B:** complementary, not contradictory. Both require gauge construction (H) +
  elimination. A stresses PC is sufficient-not-equivalent; B supplies a lemma that would
  settle elimination **if** full centrality held, but shows it does not.
- **v9 vs audits:** v9's "PC would close," "fails in general," and "{±I}" are the three
  live overclaims; A is right on all three.

## 5. Steelman

- **A:** catches three concrete overclaims (including a factual FAW error) and correctly
  downgrades PC to a sufficient target. Most accurate on scope.
- **B:** proves a genuine new rigidity lemma and pinpoints exactly why the core route
  stalls (probes reduce to the modular flow). Most rigorous new content.

## 6. Completion — the two gaps

Closure requires **both**:
1. **Gauge construction (H):** build `M_α` without a resolved reference `φ₀`.
2. **Gauge elimination:** prove the gauge is trivial — via PC (sufficient, not
   equivalent), or a rigidity theorem. B's lemma shows full centrality in `Aut(core,τ)`
   would suffice but is unavailable; the categorical centrality reduces to the modular
   flow, which `prop:conditional` (17.7) already kills.

No closure; PC is a sufficient target, not the problem itself.

## 7. Required v10 changes

1. **Qualify `conj:PC`** — sufficient target conditional on gauge construction +
   rigidity, not an exact reduction / equivalence.
2. **Soften "uniqueness fails in general"** — `prop:gauge` is local; a global
   counterexample needs naturality across all objects.
3. **Fix `rem:FAW`** — remove the `{±I}` commutant error; state weak mixing +
   multiplicity-free, `Γ(-I)` from `J=-I`.
4. **Add B's semifinite rigidity lemma** as a proposition, with the honest caveat that
   its probes reduce to the modular flow (so it does not close the case).
5. Keep the regime **open**; 17.4–17.8 stand.

## 8. Final status

Purely continuous Type III: **OPEN**, unanimous. v9's 17.4–17.9 are correct; v9's
17.10–17.11 and the Discussion carry three overclaims to fix. The frontier is the
two-gap problem (construction H + elimination); PC is a sufficient target, not an
equivalence; B's semifinite lemma is a genuine but non-closing rigidity result.