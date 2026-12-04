# Joint adjudication of the three closure audits (A, B, C)

Source: `audits/closure.txt` (assistants A, B, C), on the **purely continuous
Type III** case. Verified against `retrodiction_nonfaithful_v6.tex` (38 pp).
v6 already retracted the false unconditional closure (`thm:closureB` → `rem:closureB`,
17.4) and marks the regime open. All three audits are consistent with that.

## 0. Verdict table

| # | Position | Verdict | Adjudication |
|---|---|---|---|
| A | Conditional closure: θ modular + involutive ⇒ θ=id | **CORRECT** | verified |
| B | Conditional band theorem: axioms extend to operator-valued weights ⇒ uniqueness | **CORRECT (conditional)** | verified; strongest spectral result |
| C | Product ancillas (finite *or* continuous) give scalar centralizer; θ outer ⇒ order-2 subfactor | **CORRECT** | verified; genuine negative result |
| — | Unconditional closure of purely continuous Type III | **OPEN** | **A, B, C unanimous**; matches v6 |

No audit claims unconditional closure. The only "contradiction" is **apparent**
(B says the band method works, C says ancillas fail) and is resolved in §4.

## 1. Shared bottom line (unanimous)

The purely continuous Type III case (`M_α=C1`, no point spectrum) is **open**.
The qubit/eigenoperator argument cannot be repaired by smearing, because exact
centralizer membership is an eigenvalue condition. This is exactly v6's `rem:closureB`.

## 2. A — conditional closure (verified)

Claim: if the residual gauge satisfies `θ_α=σ_t^α` and `θ_α²=id`, then `θ_α=id`.

Proof check: `σ_{2t}=id` ⇒ (since `Δ^{is}xξ=σ_s(x)ξ`, `Mξ` dense) `Δ^{2it}=I` ⇒
the spectral measure of `log Δ` is supported on `{λ: e^{2itλ}=1}={πk/t}`, a
countable (pure-point) set — contradicting pure continuity on `Cξ^⊥`. Hence `t=0`.
**Valid.** A's two qualifications are also correct: Lemma 14.3 is conditional on a
mutually bounded reference `φ₀`; `prop:gauge` (17.2) needs global naturality across
isomorphisms and tensor splittings to be a counterexample.

## 3. B — spectral-band theorem (verified, strongest)

Claim: tensor with `M̃ = M ⊗ L∞(R)`, `σ̃_t=σ_t^α⊗τ_t`, and use the Arveson
spectral multiplier `E_Δ(X)=∫g(s)σ̃_s(X)ds` onto a compact band `M̃(Δ)`. If the
categorical axioms treat `E_Δ` (a normal operator-valued conditional expectation)
as a morphism and `F` commutes with it, then `M_α=id`.

Key identity `E_Δ(x⊗f)=σ^α(g)(x)⊗(g*f)` is a standard Fourier fact; with `ĝ≡1` on
`Δ` and `f` band-limited, `g*f=f`. **Valid conditional on the operator-valued-weight
extension.** This is genuinely stronger than A: it covers continuous spectral bands,
not just eigenoperators (e.g. `1⊗e12` lies in a band with no off-diagonal eigenoperator).
The unproved step is precisely: *the axioms cover tensor products with **states**, not
with an infinite measure space / operator-valued weight* (no faithful normal trace in
Type III). B identifies the correct missing categorical input.

## 4. C — obstruction + subfactor reduction (verified)

Two parts, both correct:

1. **Product-ancilla obstruction.** For a finite ancilla `ω=diag(r_i)`,
   `(M⊗M_n)_{α⊗ω}=1⊗(M_n)_ω` (off-diagonals need eigenoperators; diagonals need `M_α=C1`).
   For a continuous-spectrum ancilla, `log Δ_{α⊗ω}=H_α⊗I+I⊗H_ω` and the fixed space is
   `C(Ω_α⊗Ω_ω)` because the "matching frequencies" lie on the measure-zero diagonal
   `s+t=0` (verified: diagonal mass ≈ 0.0002 = (2ε)/range). **No product ancilla detects
   the continuous spectrum.**
2. **Subfactor reduction.** A nontrivial gauge `θ` is outer (inner ⇒ `u∈M_α=C1` ⇒ id),
   so `N=M^θ` is a factor and `E_θ=½(id+θ)` is an index-2 conditional expectation;
   `θ` is an order-two symmetry of `M=N⊕M_-`. Crossed-product: `θ` extends to the core
   but uniqueness on finite corners ⇏ `θ̃=id`. **Correct reformulation.**

## 5. Adjudication of conflicts / contradictions

- **B vs C (apparent):** B's band method "works", C's ancilla "fails". **Not a
  contradiction.** C's obstruction is for amplification by a **state** (finite or
  continuous-spectrum factor). B's amplification is by an **operator-valued weight**
  `α⊗dx` on `L∞(R)`, then restriction to a finite band — not a state product, so C's
  measure-zero-diagonal argument does not apply. B's extra input (weight compatibility)
  is exactly what C's negative result says is needed.
- **A vs C:** A assumes `θ=σ_t` (modular); C shows `θ` outer if nontrivial. Consistent:
  a nontrivial modular `σ_t` is outer here (`M_α=C1`), and A rules out `θ=σ_t` unless
  `θ=id`. Together: `θ` is either `id` or outer — A kills the modular case, C reframes
  the outer case as a subfactor obstruction.
- **All vs the manuscript's old claim:** unanimous refutation of "closed
  unconditionally"; matches v6.

## 6. Steelman of each

- **A:** cleanest *rigorous conditional* — a one-line spectral argument that fully
  eliminates the gauge **if** it is modular. Best "if-then" reduction.
- **B:** most *constructive* — the correct continuous replacement for the qubit trick
  (Arveson bands + operator-valued weights), and it pinpoints the exact missing axiom
  (operator-valued expectation compatibility). The most promising route.
- **C:** most *rigorous negative* — proves no product ancilla can work (joint spectral
  measure), and reframes the obstruction as finite-index subfactor theory. Best
  "why it's hard" result.

## 7. Completion — the single missing input

The three results compose into one clean statement:

> Purely continuous Type III uniqueness follows from **either**
> (A) `θ_α` is modular, **or** (B) the retrodiction axioms extend to normal
> operator-valued conditional expectations (Arveson band multipliers).
> Absent these, the obstruction is (C) an outer order-two symmetry / index-2
> subfactor, which no product ancilla can detect.

The one genuinely open problem is therefore: **rule out (or construct) the outer
order-two gauge `θ`** — equivalently, prove the operator-valued-weight extension of
tensoriality, or prove `θ` modular. None of A/B/C does this; all three correctly
stop short.

## 8. Recommended additions to the paper (v7)

1. Add **A's conditional lemma** as a proposition in §17 (θ modular + involutive ⇒ id).
2. Add **C's product-ancilla obstruction** as a proposition (finite + continuous,
   measure-zero diagonal), strengthening `rem:closureB`.
3. Add **B's operator-valued-weight reduction** as a remark: uniqueness follows if the
   axioms extend to Arveson band multipliers — the identified missing input.
4. Qualify `prop:gauge` (17.2): the gauge assignment needs global naturality to be a
   genuine counterexample.
5. Keep the regime **open** (v6 `rem:closureB` already does this).

## 9. Final status

Purely continuous Type III: **OPEN**, unanimous. v6 is consistent with all three
audits. The audits strengthen the *conditional* theory (A, B) and the *negative*
theory (C) but do not close the case; the missing input is a rigidity theorem for the
order-two gauge (or the operator-valued-weight extension of the axioms).