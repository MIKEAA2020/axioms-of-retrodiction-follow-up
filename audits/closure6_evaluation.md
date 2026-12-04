# Evaluation of `closure 6.txt` (claimed proof of Conjecture PC)

Source: `audits/closure 6.txt` (single audit). Claim: **Proves Conjecture PC and
unconditionally closes** the purely continuous Type III case (`θ_α=id`, `R=RP`).
Checked against `retrodiction_nonfaithful_v11.tex` (52 pp).

## 0. Verdict

**The claimed proof is INVALID.** The case remains **OPEN**, consistent with the
previous five audit rounds. The proof is not applied to the manuscript (v11 stands).

## 1. What is valid (steelman)

- **Step 1 (coupling) is correct.** From `thm:intrinsicgauge` (17.1),
  `θ_α²=id`, central, tensor-compatible; for a II₁ factor `τ`, `R=RP`
  (`thm:nonhyperfinite` 15.1) ⇒ `θ_τ=id`. Hence
  `θ_{α⊗τ}=θ_α⊗id` is central in `Aut(M⊗N,α⊗τ)`:
  `(θ_α⊗id)∘Ψ=Ψ∘(θ_α⊗id)` for all `Ψ`. **(⋆) is correct.**
- **Step 2 is correct but insufficient.** By `prop:ancilla` (17.7),
  `(M⊗N)_{α⊗τ}=1⊗N`, so inner `Ad_W∈Aut(M⊗N,α⊗τ)` are only `1⊗u`, which
  commute with `θ_α⊗id`. The audit correctly notes inner couplings are useless and
  turns to outer/core automorphisms — but **never exhibits an outer `Ψ` violating
  (⋆)**. So (⋆) is established and never contradicted.
- The **strategy** (reduce to the abelian `C²`, where `R` is the unique classical
  Bayes map, `thm:classical` 11.3) is sound in spirit.

## 2. The fatal flaw — Step 4

Step 4 defines the **composite** channel `S = R[T_{x_+}] ∘ T_{x_+} : C² → C²` and
correctly shows `R[S]=S` (functoriality + `R²=id`) and hence `S=RP[S]`
(`thm:classical`). It then claims:

> "Since `S=RP[S]`, the two expressions must coincide:
> `S(1,0)=R[T_{x_+}](x_+)` (first comp `⟨⟨x_-,x_+⟩⟩/c`) and
> `RP[T_{x_+}](x_+)` (first comp `⟨⟨x_+,x_+⟩⟩/c`)."

**This is false.** `S=RP[S]` gives `S(1,0)=(RP[S])(1,0)` — a **tautology**. But
`(RP[S])(1,0)` is the Petz of the **composite** `S`, **not** `RP[T_{x_+}](x_+)`
(the Petz of `T_{x_+}`). There is no identity `RP[R[T]∘T]=RP[T]`; Petz does not
commute with composition. The audit conflates `(RP[S])(1,0)` with `RP[T_{x_+}](x_+)`.

Consequently the claimed `⟨⟨x_+,x_+⟩⟩=⟨⟨x_-,x_+⟩⟩`, and hence
`⟨⟨x,x⟩⟩=0 ⇒ x=0`, **do not follow**. The contradiction is spurious; `θ_α=id` is
not proved.

## 3. Step 3 is vacuous

Step 3 switches to the **free Araki–Woods** special case `M=Γ(H_R,U_t)` (not a
general purely continuous Type III factor, so it cannot prove the general theorem).
There it constructs `Ψ_ϑ=Γ(R_ϑ)` from an `SO(2)` rotation commuting with `U_t⊕U_t`,
but then computes `(J⊕J)R_ϑ=R_ϑ(J⊕J)` — the coupling **commutes** with
`θ_α⊗θ_α`. The marginal `E=id⊗α` and the depolarizing `Φ_s` both give
`F[Φ]=Φ` (consistent). **No contradiction is produced**, even in this special case.

## 4. What a correct proof would need

The reduction to `C²` is the right idea; the missing step is exactly what the audit
illegitimately assumes:
- either a direct proof that `R[T_e]=RP[T_e]` for every effect `e` (which would give
  `θ_α(e)=P[R[T_e]](1,0)=P[RP[T_e]](1,0)=e`, i.e. `θ_α=id`) — this is the whole
  problem, not a consequence of `S=RP[S]`;
- or an **outer** `Ψ∈Aut(M⊗N,α⊗τ)` (or of a correlated amplification) that does not
  commute with `θ_α⊗id`, contradicting (⋆). Step 2 shows the product centralizer is
  `1⊗N`, so such `Ψ` must be genuinely outer/correlated — not supplied.

## 5. Consistency with prior rounds

Rounds 1–5 all concluded **open** (eigenoperator gap, blind product ancillas, failed
spectral band, core descent, semifinite lemma, intrinsic gauge). This round's claimed
resolution contradicts none of those by construction — it fails at the same
elimination step (PC) they identify. The prior conclusion stands.

## 6. Status

- **Conjecture PC:** open (the `closure 6` proof is fallacious at Step 4).
- **Purely continuous Type III uniqueness:** open.
- **Manuscript:** v11 unchanged (correctly states the case open; PC the exact
  remaining problem; free Araki–Woods the decisive test).

No revision is warranted; applying a false proof would regress the manuscript.