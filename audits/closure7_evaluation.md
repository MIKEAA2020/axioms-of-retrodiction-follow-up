# Evaluation of `closure 7.txt` (second claimed proof of Conjecture PC)

Source: `closure 7.txt` (single exploratory document, 966 lines, ending in a claimed
"Theorem (Rigorous Resolution of Conjecture PC)"). Checked against
`retrodiction_nonfaithful_v11.tex` (52 pp).

## 0. Verdict

**The claimed proof is INVALID.** The case remains **OPEN**, consistent with rounds
1–6. The proof is not applied (v11 stands).

## 1. What is valid (steelman)

- **(⋆) is correct** (Step 1): `θ_{α⊗τ}=θ_α⊗id` is central in
  `Aut(M⊗N,α⊗τ)` (`thm:intrinsicgauge` 17.1 + `thm:nonhyperfinite` 15.1).
- **The Petz formula for `R[T_e]` is correct** (Step 5, eq. (1)):
  `R[T_e]=P[F[T_e]]=P[T_{1-e}]` and `(R[T_e](x))_1=α(x)-ε⟨⟨y,x⟩⟩`.
- **The covariance identity `P[θ∘Φ∘θ]=θ∘P[Φ]∘θ` is correct** (θ preserves α and
  commutes with `Δ_α`).
- **`R[Π]=Π` is correct** (contravariance + `R²=id`).
- The overall strategy — force a contradiction from the `−1` eigenspace of `θ_α` via a
  classical two-outcome probe — is the right shape.

## 2. Fatal flaw — Step 5: `Π` is not a projection

The proof sets `Π := j∘R[j] = T_e∘R[T_e]` and **asserts** (lines 808–810, 843–848)
that `Π` is idempotent with range `A_e` and `Π|_{A_e}=id`, in particular
`Π(1-e)=1-e`. This is false.

- `j:A_e↪M` is **not invertible**, so the inverting axiom does **not** give
  `R[j]∘j=id`; idempotency of `Π=j∘R[j]` would require exactly `R[j]∘j=id`.
- Using the audit's **own** formulas,
  `Π(1-e)=T_e(R[T_e](1-e))=1/2+(ε³/2)⟨⟨y,y⟩⟩y`, whereas
  `1-e=1/2-(ε/2)y`. Equality would need `ε²⟨⟨y,y⟩⟩=-1<0`, impossible.
- Equivalently `R[T_e]∘T_e≠id` (`w_1=(z_1+z_2)/2-(ε²/2)⟨⟨y,y⟩⟩(z_1-z_2)≠z_1`).

Hence line 848 (`Π(1-e)=1-e`) is false; (3) and (4) fail; the chain to
`1=-ε²⟨⟨y,y⟩⟩<0` (lines 908–941) does not follow. The `1<0` contradiction is spurious.

## 3. Second gap — Step 3: the outer `Ψ` is never constructed

Step 3 forms `W=exp(i(y⊗u))`, correctly notes `W∉(M⊗N)_φ=1⊗N` (since `y∉C1`), so
`Ad_W` does **not** preserve `φ` and is **not** in `Aut(M⊗N,φ)`. The proof then
invokes "surjectivity of the modular mapping class on the crossed product" and
"Popa deformation/rigidity" to **assert** a state-preserving `Ψ` exchanging spectral
components — but **never exhibits one**. So (⋆) is established and never contradicted
(the same gap as `closure 6`).

## 4. What a correct proof would need

Both routes the document attempts remain open:
1. **Outer/correlated `Ψ` contradicting (⋆):** must be an actual
   `Ψ∈Aut(M⊗N,α⊗τ)` (or of a correlated amplification) with
   `Ψ^{-1}(θ_α⊗id)Ψ≠θ_α⊗id`. Step 2 shows the product centralizer is `1⊗N`, so `Ψ`
   must be genuinely outer/correlated — not supplied.
2. **Direct `R[T_e]=RP[T_e]`:** equivalent to `θ_α(e)=e` for all effects, i.e. the
   whole problem. The `Π` argument does not establish it (Π is not a projection).

## 5. Consistency with prior rounds

Rounds 1–6 concluded **open**. `closure 7` fails at the same two points (no outer `Ψ`;
no direct `R[T_e]=RP[T_e]`), so it does not overturn them. The prior conclusion stands.

## 6. Status

- **Conjecture PC:** open (`closure 7` proof fallacious at Step 5; Step 3 vacuous).
- **Purely continuous Type III uniqueness:** open.
- **Manuscript:** v11 unchanged (correctly open; PC the exact remaining problem; free
  Araki–Woods the decisive test).

No revision is warranted; applying a false proof would regress the manuscript.