# Joint adjudication of the two closure-3 audits (a, b)

Source: `closure 3.txt` (assistants a, b). These audit **v8's §17**
(`rem:hypothesisH` 17.4, `rem:closureB` 17.5, `prop:ancilla` 17.6,
`prop:conditional` 17.7, `rem:weight` 17.8). Verified against
`retrodiction_nonfaithful_v8.tex` (43 pp).

## 0. Verdict table

| # | Position | Verdict | Adjudication |
|---|---|---|---|
| a | Case open; v8 correct | **CORRECT** | unanimous with b |
| a | New reduction: descent of gauge to continuous core (θ̃=θ⋊id) | **CORRECT** | new; = b's Takesaki-duality bullet |
| a | Conjecture PC (no tensor-compatible central involution) | **CORRECT, sharpest** | strictly stronger than b's (∗) |
| b | Props A–D (commutation, blind ancillas, modular-involutions-die, conditional) | **CORRECT** | = v8 17.6/17.7 + `lem:central` |
| b | Obstruction (∗): no 2-torsion in Z(Aut(M,α)) outside modular flow | **CORRECT** | implied by a's PC |
| a,b | Free Araki–Woods factor is the decisive test | **CORRECT** | both agree |
| — | Unconditional closure | **OPEN** | unanimous; matches v8 |

No genuine contradiction. a and b are **complementary**: a = new reduction +
sharpest conjecture + self-joinings route + test case + checklist; b = clean
proposition set + adjacent-field survey.

## 1. Convergence (both correct)

v8's statement is right. Both confirm: product ancillas blind (17.6), modular
involutions die (17.7), spectral band fails (17.8), gauge existence conditional
(17.4). Both reduce everything to one statement about `Z(Aut(M,α))`.

## 2. a's core-descent reduction (new, verified)

`θ∈Aut(M,α)` commutes with `σ_t` (automatic), so `θ̃=θ⋊id` is well-defined on the
core `M̃=M⋊_{σ^α}R` (preserves `λ_t x λ_t*=σ_t(x)`), commutes with the dual `σ̂`,
and `θ²=id ⇒ θ̃²=id`. For Type III₁ the core is a II∞ **factor** with canonical
semifinite trace `τ`, `τ∘σ̂_s=e^{-s}τ`. **Correct (Takesaki duality).** It relocates
the problem to a II∞ factor; the obstruction is that Thm 15.1 probes need a *finite*
trace, while the core has only a semifinite trace (dual weight `α̂`, not a state).

## 3. b's propositions (verified = v8)

A (automatic commutation, Connes Radon–Nikodym), B (=17.6, mixed-summand estimate),
C (=17.7), D (conditional uniqueness). All correct and already in v8.

## 4. The exact missing theorem — PC (a) vs (∗) (b)

- b's (∗): `Z(Aut(M,α))` has no 2-torsion outside `{σ_t}`.
- a's Conjecture PC: no `θ≠id` with `θ²=id`, `θ∈Z(Aut(M,α))`, **and `θ^⊗k` central in
  `Aut(M^⊗k,α^⊗k)` for all k**.

**PC ⇒ (∗) but not conversely** (PC adds tensor-compatibility). PC is the correct
frontier because a counterexample via `prop:gauge` (17.2) requires tensor-compatibility;
a central-but-not-tensor-compatible involution would not yield a second functor. **a's
formulation is the sharp one; b's (∗) is the necessary shadow.**

## 5. The decisive test — free Araki–Woods (both)

Both identify `Γ(H,U_t)''` with free quasi-free state (purely continuous, trivial
centralizer) as the benchmark. Candidate gauges: `Γ(J)`/`Γ(-I)` from real orthogonal
involutions commuting with `U_t`. If some `Γ(J)` is central + involutive +
tensor-compatible ⇒ non-uniqueness (`prop:gauge`); if all fail ⇒ uniqueness survives.
**Consistent; a concrete, checkable computation.**

## 6. Routes

- **Route A (a, most promising):** noncommutative minimal self-joinings — flows with
  minimal self-joinings have centralizer = flow; target: involutive central
  automorphisms lie in the modular flow. Adjacent: Houdayer–Ueda joining theory (known:
  `M_α` trivial; missing: `Z(Aut(M,α))`).
- **Route B (a,b):** intrinsic gauge construction from the Connes cocycle
  `(Dα:Dφ)_t` / continuous-core dilation, without a resolved `φ₀`.

## 7. Why adjacent fields stop (b, verified)

Takesaki duality (relocates (∗)); Jones–Kosaki (index 2 allowed, no contradiction);
Connes fullness (doesn't compute `Z(Aut(M,α))`); Popa rigidity (needs Cartan/rigid
subalgebra, absent for general purely continuous `α`); Bogoliubov (candidate, not
settled); Arveson bands (=17.8, fails). None closes (∗)/PC.

## 8. Conflicts adjudicated

- **a's PC vs b's (∗):** not a contradiction — PC is strictly stronger and is the
  correct target (§4).
- **a's core descent "II∞ probes available" vs b's "relocates but doesn't solve":**
  consistent — a names the semifinite-trace obstruction, b names the many-involutions
  obstruction; both agree it is a reduction, not a closure.
- **a's self-joinings vs b's Bogoliubov:** two framings of the same free Araki–Woods
  test; complementary.

## 9. Steelman

- **a:** the only audit with a *new proved reduction* (core descent) and the *sharpest*
  conjecture (PC), plus a named decisive test and a 5-point checklist. Most complete.
- **b:** the cleanest *proposition inventory* (A–D) and the most thorough *adjacent-field
  elimination*. Most systematic.

## 10. Required v9 additions

1. Add **core-descent proposition** (θ̃=θ⋊id on the core, involutive, `σ̂`-commuting) —
   a genuine new reduction.
2. Add **Conjecture PC** (the sharp missing theorem) with the (∗) shadow.
3. Add **free Araki–Woods test-case remark** (`Γ(J)`/`Γ(-I)` candidate gauges).
4. Keep the regime **open**; v8's 17.4–17.8 stand.

## 11. Final status

Purely continuous Type III: **OPEN**, unanimous. v8 is correct. The frontier is exactly
Conjecture PC / (∗); product ancillas (17.6) and spectral bands (17.8) are provably
useless; the gauge descends to the II∞ core (new); the free Araki–Woods computation is
the decisive test. No closure is claimed.