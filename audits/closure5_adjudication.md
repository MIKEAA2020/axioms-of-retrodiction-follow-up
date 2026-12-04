# Joint adjudication of the two closure-5 audits (A, B)

Source: `closure 5.txt` (assistants A, B). These audit **v10's §17**
(`rem:hypothesisH` 17.4, `conj:PC` 17.10, `prop:semifiniterigidity` 17.12).
Verified against `retrodiction_nonfaithful_v10.tex` (48 pp).

## 0. The "conflict" is duplication

**A and B are verbatim identical** (the same "Intrinsic gauge theorem", word for
word). There is no A-vs-B disagreement to adjudicate; the task is to verify one
theorem and its consequence.

## 1. Verdict table

| # | Claim | Verdict | Adjudication |
|---|---|---|---|
| A≡B | Intrinsic gauge theorem: `F[Φ]=θ_α∘Φ∘θ_β^{-1}` with `θ_α²=id`, central, tensor-compatible | **CORRECT** | verified (3 steps) |
| A≡B | Hypothesis H (resolved reference `φ₀`) is removed; Lemma 14.3 not used | **CORRECT** | gap 1 closed |
| A≡B | `θ_α` has exactly PC's properties ⇒ PC ⟺ uniqueness | **CORRECT** | equivalence now exact |
| A≡B | Rigidity (PC) still open | **CORRECT** | case stays open |
| — | Unconditional closure | **OPEN** | unanimous |

## 2. The intrinsic gauge theorem (verified)

Premise: `F=P∘R` fixes all finite-dimensional morphisms (finite-dim uniqueness,
Thm 11.1: `R=P` on finite dim, `P` involutive ⇒ `F=id` there). Then for every
`(M,α)` there is a normal `α`-preserving `*-automorphism θ_α` with
`F[Φ]=θ_α∘Φ∘θ_β^{-1}`, `θ_α²=id`, `θ_α∈Z(Aut(M,α))`, `θ_{α⊗β}=θ_α⊗θ_β`.

- **Step 1 (construction).** `θ_α(e)=F[T_e](1,0)` for the binary test
  `T_e(z)=z_1e+z_2(1-e)`. `F[T_e](1,0)∈[0,1]` (unital + positivity) and
  `α(θ_α(e))=α(e)` (state-preserving). Additivity from POVM two-outcome tests;
  order isomorphism (positive inverse) ⇒ normal. **Correct.**
- **Step 2 (naturality + CP).** `Φ∘T_e=T_{Φ(e)}` ⇒ `F[Φ]∘θ_β=θ_α∘Φ`, i.e. (1).
  Tensor identity `θ_{α⊗β}(e⊗f)=θ_α(e)⊗θ_β(f)` from joint tests; `θ_{τ_n}=id`
  ⇒ `θ_{α⊗τ_n}=θ_α⊗id` positive ∀n ⇒ `θ_α` CP (and inverse CP) ⇒ `*-isomorphism`.
  **Correct.**
- **Step 3 (involutive + central).** `P∘F∘P=F`, `R=P∘F`, `R²=id` ⇒ `F²=id` ⇒
  `θ_α²=id`. `U∈Aut(M,α)` inverted by `R,P` ⇒ `F[U]=U` ⇒ `U=θ_αUθ_α^{-1}`.
  **Correct.**

## 3. Consequence 1 — hypothesis H is removed

The construction uses only finite-dimensional uniqueness + the faithful-normal Petz
functor; it does **not** use Lemma 14.3 or any resolved reference `φ₀`. Hence the
gauge `θ_α` exists at **every** object, including purely continuous Type III.
**Gap 1 (gauge construction) is closed; v10's `rem:hypothesisH` (17.4) is superseded.**

## 4. Consequence 2 — PC ⟺ uniqueness is now exact

The constructed `θ_α` is central, involutive, and tensor-compatible
(`θ_α^{⊗k}=θ_{α^{⊗k}}` central in `Aut(M^{⊗k},α^{⊗k})`). These are **exactly** the
properties in Conjecture PC. Therefore:
- PC ⇒ `θ_α=id` ⇒ `R=P` (uniqueness).
- ¬PC ⇒ `θ_α≠id` ⇒ `R[Φ]=P[θ_α∘Φ∘θ_β^{-1}]` is a non-Petz functor
  (`prop:gauge` 17.2 applies, its centrality/tensor hypotheses met).

So the earlier "sufficient target, not exact reduction" qualification (closure-4 A)
is **resolved**: the construction + naturality are now established, and
**PC ⟺ uniqueness exactly** (subject to Thm 11.1 + Petz existence).

## 5. What remains

**Gauge rigidity = Conjecture PC** is the sole remaining problem: must `θ_α=id` at a
purely continuous Type III object? `prop:ancilla` (17.6) forbids product-centralizer
proofs; modular covariance gives only `θ_α` commutes with the flow, not that `θ_α`
is in it; `prop:conditional` (17.7) kills the modular case. Endpoint qualification:
eliminating `θ` at one endpoint does not give `F[Φ]=Φ` unless the other endpoint is
also eliminated or `Φ` intertwines.

## 6. Steelman

A≡B: a genuinely new, correct **intrinsic construction** that removes the
reference-state hypothesis via finite classical probes (not continuous-core
dilation), and correctly reduces the problem to the single rigidity question PC.
The only weakness is that both copies are identical, so there is no independent
cross-check — but the theorem stands on its own proof.

## 7. Required v11 changes

1. **Add the intrinsic gauge theorem** (`thm:intrinsicgauge`) with its 3-step proof,
   as a new subsection at the start of §17.
2. **Supersede `rem:hypothesisH` (17.4)** — the gauge is now constructed
   intrinsically; H is removed (keep the remark only as a historical note or delete).
3. **Strengthen `conj:PC` (17.10)** — now the **exact** remaining problem
   (PC ⟺ uniqueness), not merely a sufficient target.
4. Keep the regime **open** (rigidity unproved); 17.5–17.9, 17.11–17.12 stand.

## 8. Final status

Purely continuous Type III: **OPEN**, unanimous. The intrinsic gauge theorem closes
the construction gap (H removed) and makes **Conjecture PC ⟺ uniqueness exact**. The
sole remaining problem is gauge rigidity (PC); product ancillas and spectral bands
are provably useless; the free Araki–Woods test (17.11) is the decisive computation.