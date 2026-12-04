# Joint adjudication of the two closure-2 audits (A, B)

Source: `closure 2.txt` (assistants A, B). These audit **v7's §17 additions**
(`prop:ancilla` 17.5, `prop:conditional` 17.6, `rem:weight` 17.7). Verified
against `retrodiction_nonfaithful_v7.tex` (42 pp).

## 0. Verdict table

| # | Position | Verdict | Adjudication |
|---|---|---|---|
| A | Retract the spectral-band argument; `commutation ⇏ fixation` | **CORRECT** | v7 `rem:weight` (17.7) is **invalid** — LIVE defect |
| A | General product-ancilla no-detection: `(M⊗N)_{α⊗ω}=1⊗N_ω` for **any** `N,ω` | **CORRECT** | strengthens v7 `prop:ancilla` (17.5) |
| B | Upstream gap: gauge `M_α` not constructed (Lemma 14.3 hypothesis H) | **CORRECT** | `thm:closureA` inherits the condition |
| B | Fixed algebra `N=M^θ` factoriality needs a separate check | **CORRECT** | corrects earlier "N is a factor" assertion |
| — | Unconditional closure | **OPEN** | **A, B unanimous**; matches v7 |

## 1. The central correction — v7 `rem:weight` (17.7) is invalid

A retracts the spectral-band reduction, and the retraction is correct. For
`T_g(x)=∫g(t)σ_t(x)dt`:

- `σ_s T_g = T_g σ_s` for every `s` (verified: error 0), **yet** `σ_s` acts
  nontrivially on `ran T_g`. Hence `F` commuting with `T_g` does **not** imply
  `M_α` fixes `ran T_g`. v7's Remark 17.7 asserts exactly this invalid inference.
- `T_g` is not CP/unital for arbitrary `g`; a spectral band is generally not an
  algebra, so `E_Δ` is not a conditional expectation; `ĝ≡1` on a band does not
  make `T_g` an idempotent projection.

**Adjudication:** A is right; v7's `rem:weight` must be retracted. The
"operator-valued-weight reduction" is not a valid conditional theorem.

## 2. A's general product-ancilla theorem (strengthens 17.5)

A proves: if `Δ_α` has no eigenvectors in `ξ_α^⊥` (atomless spectral measure of
`A=log Δ_α` there), then for **any** `N` and **any** faithful normal `ω`,
`(M⊗N)_{α⊗ω}=1⊗N_ω` (verified, including atomic `B=log Δ_ω`: the integrand
`μ_η({-t})=0` vanishes even where `ν_ζ` has atoms). Proof: `ker(A⊗I+I⊗B)=Cξ_α⊗ker B`;
for `X` in the product centralizer, `X(ξ_α⊗ξ_ω)=ξ_α⊗η` with `η∈ker B`; setting
`y=(α⊗id)(X)` gives `yξ_ω=η`, so `(X-1⊗y)(ξ_α⊗ξ_ω)=0`, and separability yields
`X=1⊗y∈1⊗N_ω`. **Correct and strictly stronger than v7's 17.5** (which only
treated `N=M_n` and continuous `N`). v7's `prop:ancilla` should be replaced by this.

## 3. B's upstream gap (gauge existence is conditional)

B's point is correct and was under-weighted in v7: Lemma 14.3 needs a factor
`(M,φ₀)` with `F=id` at `φ₀⊗τₙ` and `m⁻¹φ₀≤α≤Mφ₀`. For purely continuous `α` no
such `φ₀` is produced by the axioms, so **the gauge `M_α` is not constructed** —
its existence is hypothesis H. Consequently `thm:closureA` (17.3) is conditional on
H, and Lemma 14.3 Step 7 ("two-ancilla flattening") is asserted without proof.
v7 should state this dependency explicitly.

## 4. Contradiction adjudicated — "N is a factor"

Earlier (closure.txt) assistant C asserted `N=M^θ` is a factor. Here B correctly
demurs: factoriality of the fixed algebra of an involution needs a separate check
(proper outerness / irreducibility of `N⊂M`). **B is right; the earlier assertion
was too strong.** v7 must not assume `N` is a factor.

## 5. What is rigorous and retained (B)

- Automatic modular commutation via Connes' Radon–Nikodym (`σ^{α∘θ}=θ^{-1}σ^αθ`).
- Centrality `M_α∈Z(Aut(M,α))` (Lemma 17.1 / v7 `lem:central`).
- Outer case: `θ=Ad_u ⇒ u∈M_α=C1 ⇒ θ=id`; index-2 inclusion `E_θ=½(id+θ)`.
- Conditional: `M_α` exists (H) + modular ⇒ id (v7 `prop:conditional` 17.6, correct).

## 6. Adjacent fields — what they give (B)

Index 2 is allowed (`2=4cos²(π/4)` ∈ Jones set) so subfactor theory does not by
itself exclude the gauge; the continuous core has many involutions (moves the
question); Popa rigidity needs a central-sequence hypothesis not available for
arbitrary purely continuous `α`; the swap/controlled-swap circuits give no
contradiction. None closes the case.

## 7. Steelman

- **A:** delivers the strongest *negative* result (general no-detection for arbitrary
  product-state ancillas) **and** the crucial *correction* that kills the invalid
  band inference. Most rigorous.
- **B:** identifies the *upstream* gap (gauge existence H) that the spectral
  arguments presuppose, and surveys adjacent fields honestly. Most structurally
  careful.

## 8. Completion — the two-part remaining target

Unconditional closure requires **both**:
1. **Gauge existence (H):** construct `M_α` (equivalently `F[Φ]=θ_α∘Φ∘θ_β^{-1}`)
   without a resolved reference `φ₀` — e.g. via Connes' cocycle / continuous-core
   dilation.
2. **Rigidity:** show an involutive central gauge is modular or trivial (ruled out
   by `prop:conditional` if modular; outer case needs index-2 gauge realized
   compatibly with all tensor products and isomorphisms).

Neither A nor B supplies (1) or (2); the case stays open.

## 9. Required v8 changes

1. **Retract `rem:weight` (17.7)** — replace with a remark recording A's correction
   (commutation ⇏ fixation; `E_Δ` not a conditional expectation).
2. **Replace `prop:ancilla` (17.5)** with A's general version (arbitrary `N,ω`,
   atomic `B`).
3. **Add B's hypothesis-H remark** — gauge existence conditional; `thm:closureA`
   inherits it; Lemma 14.3 Step 7 unproved.
4. **Qualify factoriality** of `N=M^θ` (not assumed).
5. Keep the regime **open**.

## 10. Final status

Purely continuous Type III: **OPEN**, unanimous. v7's `rem:weight` is withdrawn;
`prop:ancilla` is superseded by A's general theorem; the open problem is the
two-part target (gauge existence H + rigidity), with the outer order-two gauge as
the precise obstruction.