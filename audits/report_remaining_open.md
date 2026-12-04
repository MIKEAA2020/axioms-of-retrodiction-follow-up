# Audit Report: `remaining open.txt`

**Verdict:** The audit’s **Theorem 3.1** (exact limit set for arbitrary `dim c`, `dim r`, and mixed `ρ`) is **plausible and likely correct**, but the proof is a sketch with several estimates omitted. The audit’s **Theorem 6.1** (von Neumann algebras) is a **plausible reduction**, not a full proof: the direct-integral decomposition has a measurability gap. The audit correctly retracts the earlier conjecture and supersedes it with a much sharper characterization.

---

## 1. What the audit claims

1. **Theorem 3.1 (Exact Limit Set):** For arbitrary finite-dimensional `A`, `B`, arbitrary prior support rank `rank(p) ≥ 1`, arbitrary null-space dimension `dim(c) ≥ 1`, arbitrary impossible evidence dimension `dim(r) ≥ 1`, and arbitrary (pure or mixed) `ρ ∈ States(rBr)`, the limit set `L_ρ` is exactly the set of states of the form
  `σ = Σ_μ tr_{C^{m'}} |v_μ⟩⟨v_μ|`,
  where `v_μ = u_μ + w_{D,ψ_μ} + z_μ`, with `u_μ ∈ ker 𝔏`, `D > 0` on `H_c`, `S_0 ≥ 0` on `H_r`, `{ψ_μ}` satisfying the completeness condition, and `z_μ ∈ H_c ⊗ 𝓜^⊥`.
2. **Theorem 6.1 (von Neumann algebras):** Every retrodiction functor on the category of all von Neumann algebras with faithful normal states is the Petz functor, by central disintegration and fiberwise annihilation.

## 2. Verification of Theorem 3.1

**The setup is correct:**
- `𝔏: H_p ⊗ C^{m'} → H_q`, `𝔏(c) = Σ √a_k c_{k,i} Λ_i^k`, with `Λ_i^k = P_q K_i f_k`.
- `𝔏𝔏† = qβq = β` on `q`. Correct.
- `w_{D,φ} = (D^{1/2} ⊗ I) J_φ`, `‖w_{D,φ}‖² = ⟨φ|E(D)|φ⟩`. Correct.
- The completeness condition `Σ |ψ_μ⟩⟨ψ_μ| = (P_r E(D) P_r + S_0)^{-1/2} ρ (P_r E(D) P_r + S_0)^{-1/2}`. Correct.

**The proof of necessity (Steps 1–3) is correct in structure:**
- The normalization `α_ε = (1−ν_ε) α_p ⊕ ν_ε D_ε` and the block form of `β_ε` are valid.
- The Schur complement `S_ε = ν_ε(P_r E(D) P_r + S_0) + o(ν_ε)` is correct.
- The `p`-component `u_μ` lies in `ker 𝔏` up to `O(√ν_ε)`. Correct.
- The `c`-component `w_μ = w_{D,ψ_μ} + z_μ`. Correct.
- The total posterior `σ = Σ tr |v_μ⟩⟨v_μ|`. Correct.

**The proof of sufficiency (Step 4) is correct in structure:**
- The Stinespring perturbation `V_ε` is an isometry up to `O(ν)` because `u_μ ∈ ker 𝔏`.
- Gram–Schmidt completes it to an exact isometry, giving a CPTP `E_ε → E`.
- The limit posterior is `σ`. Correct.

**The gaps:**
- The estimates `O(√ν_ε)` and `o(ν_ε)` are not written out in full. The proof says "the error term is `O(√ν)`" and "the limit is independent of the subsequence", but these require a careful analysis of the resolvent and the pseudo-inverse. The audit should either fill in these estimates or state the theorem as **conditional on them**.
- The mixed `ρ` case: the decomposition `Σ |ψ_μ⟩⟨ψ_μ| = ...` is a valid decomposition of the modulated state, but the vectors `ψ_μ` are not necessarily orthogonal. The construction allows `K` arbitrary, so the Gram matrix is a valid state. Correct.

**Verdict on Theorem 3.1:** **Plausible and likely correct.** The proof is a sketch; the estimates should be filled in. The theorem is a **major strengthening** of the earlier Theorem Q2/Gram.

## 3. Verification of Theorem 6.1

**The reduction is plausible:**
- The center `Z(M)` is a commutative von Neumann algebra, and `R` restricted to `Z(M)` is the classical Bayesian inverse, which fixes the central projections.
- The residual gauge automorphism `M_α` decomposes centrally.
- Fiberwise, `M_{α,ζ} = id` by the finite-dimensional/hyperfinite/Type III results.
- Integrating gives `M_α = id`.

**The gap:**
- The direct integral decomposition `M = ∫^⊕ M_ζ dμ(ζ)` and the decomposition of `M_α` as `∫^⊕ M_{α,ζ} dμ(ζ)` require **measurability** of the field of automorphisms. The audit’s "proof outline" does not address this. The **measurable selection** of the unitaries and the **direct integral** of the gauge automorphisms are nontrivial.
- The theorem should be stated as a **reduction** to the hyperfinite case, not an unconditional resolution.

**Verdict on Theorem 6.1:** **Plausible reduction, not a full proof.** The direct-integral gap is real. The theorem should be stated as a **conditional reduction**.

## 4. Adjudication of conflicts

- **The earlier conjecture `L = conv(States(QAQ) ∪ {|χ⟩⟨χ| : χ ∈ c})` is correctly retracted.** The audit’s Theorem 3.1 supersedes it.
- **The `κ = 0` criterion vs `E*(Π) = 0`:** The audit’s Theorem 3.1 implies that `L_ρ = States(A)` iff `𝔏 = 0` and `P_r E(c) P_r = 0`, which is the correct generalization. The earlier `E*(Π) = 0` was a special case.
- **The relation to Theorem Q2/Gram:** Theorem 3.1 is the natural generalization to arbitrary `dim c`, `dim r`, and mixed `ρ`. The earlier results are special cases.

## 5. Strengthening and completion

- **Fill in the estimates:** The `O(√ν)` and `o(ν)` terms should be bounded explicitly. The key is the resolvent estimate for `β_ε^{-1/2}` and the pseudo-inverse `𝔏⁺`. The audit should add a lemma bounding `‖β_ε^{-1/2}‖` and `‖𝔏⁺‖`.
- **The direct integral:** The audit should add a **measurable selection** lemma for the field of automorphisms, or state the theorem as a reduction.
- **The non-hyperfinite case:** The audit’s Theorem 6.1 reduces the non-hyperfinite case to the hyperfinite case, but the reduction has a gap. The **measurable field of automorphisms** is the main issue.

## 6. Verdict

- **Theorem 3.1:** **Plausible, likely correct, but the estimates need to be filled in.** It is a major strengthening of the earlier results.
- **Theorem 6.1:** **Plausible reduction, not a full proof.** The direct-integral gap is real.
- **The audit is a significant advance.** It should be presented as a **conditional theorem** (Theorem 3.1) and a **reduction** (Theorem 6.1), with the gaps clearly stated.

**Recommendation:** Present Theorem 3.1 as the main result, with the estimates filled in. Present Theorem 6.1 as a reduction to the hyperfinite case, with the direct-integral gap noted. The non-hyperfinite case remains open.