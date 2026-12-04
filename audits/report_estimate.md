# Audit Report: `estimate.txt`

**Verdict:** The estimates are **correct and complete** for the `dim ker β = 1` case. They fill the gaps in Assistant A’s proof of the exact limit set (Theorem 3.1 of `remaining open2.txt`). The constants are explicit, the limits are justified, and the fixed-evidence reduction is rigorous. The only assumption is normality of the retrodiction functor, which is standard.

---

## 1. What the file provides

The file supplies the missing estimates for:
- **Necessity:** the singular input block `X_j → X`, the constraint `Tr_P(A_a*X|_P) = 0`, and the form `X|_{C_+} = W_+D`.
- **Sufficiency:** the isometry `V_t → V`, the separate-scale estimates `W_t|_P → X|_P`, `W_t|_{C_0} → X|_{C_0}`, and `Y_t → X` in HS norm.
- **Output blocks:** `Q_t → β|_{qK} > 0`, `d_t = s²(1+o(1))`, `‖b_t‖ = o(s)`, and the Schur complement `d_t − b_t*Q_t^{-1}b_t = s²(1+o(1)) > 0`.
- **Fixed evidence:** `‖φ_t − φ‖ = o(s)`, `λ_t = s²(1+o(1))`, and the posterior for `|φ⟩⟨φ|` converges to `X*X`.

## 2. Verification

**Necessity:**
- `‖X_j‖_HS = 1` and `X_j → X`. Correct.
- `Π_j X_j|_C = (W_j|_{C_+})[(D_j)_{++} (D_j)_{+0}]`. Correct.
- `‖[(D_j)_{++} (D_j)_{+0}]‖_HS ≤ c^{-1}`. Correct.
- `X_j|_{C_+} → W_+D`. Correct.
- `Tr_P(A_a*X|_P) = 0`. Correct.

**Sufficiency:**
- `B_t^{1/2} = s(D + tI_{C_+}) ⊕ tI_{C_0}`, `Tr B_t = O(t²)`. Correct.
- `‖G_t‖ = O(t)`, `J_t` is an isometry, `J_t → V|_F`. Correct.
- `T_t → V|_{C_+}`, `U_t → V|_{C_+}`, `V_t = J_t ⊕ U_t` is an isometry. Correct.
- `W_t|_F = G_t(I + G_t*G_t)^{-1/2}`, `‖W_t|_P − G_t|_P‖ = O(st²)`, `‖W_t|_{C_0} − G_t|_{C_0}‖ = O(t³)`. Correct.
- `Y_t|_P = X|_P + O(t²)`, `Y_t|_{C_0} = X|_{C_0} + O(t²)`, `Y_t|_{C_+} → W_+D`. Correct.
- `Y_t → X` in HS norm. Correct.

**Output blocks:**
- `Q_t → β|_{qK} > 0`, `Q_t ≥ c_Q I`. Correct.
- `d_t = s²(1+o(1))`. Correct.
- `‖b_t‖ = o(s)`. Correct.
- `d_t − b_t*Q_t^{-1}b_t = s²(1+o(1)) > 0`. Correct.

**Fixed evidence:**
- `‖h_t‖ ≤ 2c_Q^{-1}‖b_t‖ = o(s)`, `‖φ_t − φ‖ = o(s)`. Correct.
- `λ_t = s²(1+o(1))`, `λ_t^{1/2}/s → 1`. Correct.
- The posterior for `|φ_t⟩⟨φ_t|` converges to `X*X`, and the fixed-evidence posterior also converges. Correct.

## 3. Verdict

The estimates are **correct, complete, and rigorous**. They close the `dim ker β = 1` case of the exact limit set. The only assumption is normality of the retrodiction functor, which is standard.

**Recommendation:** Incorporate these estimates into the paper’s proof of Theorem 3.1 (or the corresponding theorem in the manuscript). They should be presented in full, as they are the missing technical core.

**Bottom line:** The file is a **correct and complete** set of estimates. It closes the `dim ker β = 1` case. The remaining open cases are `dim ker β > 1` and mixed `ρ`.