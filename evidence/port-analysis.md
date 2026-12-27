---
kind: evidence
title: Port analysis — rebuilding the Alpöge–Claude theta-lift mechanism around the newform of E = 11a1
---

# Port analysis: the AC Dirichlet mechanism for L(E, s), E = 11a1

**Object.** E = 11a1: y² + y = x³ − x² − 10x − 20, conductor 11, rank 0, non-CM, split
multiplicative at 11 (a₁₁(f) = +1), weight-2 newform f with a₂ = −2, a₃ = −1, a₅ = +1
(LMFDB label). Port goal: prove GRH for L(E, s) by
rebuilding the Alpöge–Claude (AC) proof with f at the bottom of the definite-unitary
theta tower instead of a Dirichlet character.

**Ground rules.** Lean quotes are byte-verified against `sources/lean/`
(sha256 9631b4f0…244e, matches Sutherland; see the external archive map (omitted)). Narrative citations
are timeline item numbers in `remark.txt` (lines 111–181). Literature verified 2026-11-25.
Interpretation vs quoted fact is flagged; open steps say **not established here**.

---

## 0. The port in one paragraph (Simple)

The AC proof is: (i) an explicit-formula ("VW") sign problem for a von Mangoldt sum of
length X; (ii) a supply of auxiliary characters μ from an Iwasawa tower with counting
(Behrend); (iii) iterated theta lifts `π ↦ π ⊞ μ_j[t]` between totally definite unitary
groups converting one auxiliary character into one extra "multiplicity" (items 8, 11);
(iv) period identities (Rallis seesaw: the lifted period is a Bessel period, item 12)
plus divisibility (Chowla–Selberg, Weyl, Siegel mass, items 9–10) so the m-fold lift
carries p-power divisibility matching the multiplicity; (v) determinant/interlacing
positivity (items 5, 7); (vi) Galois-cohomological (Vandiver-weakening) bounds (item
17); assembled by `plugWin` with `la := 3/2`. The port replaces the bottom character χ
by the newform f. **Every item has a named GL(2) analog; (i) and (v)-soft have no
GL(2)-specific obstruction; the port breaks in (iii)/(iv) — the conductor budget of
iterated lifts of a GL(2) form — and in the Vandiver input (vi), a Bloch–Kato
Selmer-growth statement of unavailable strength.** Sections 5–6 make this precise.

---

## 1. The landing spots: putting f into the definite-unitary world

### 1(a). Jacquet–Langlands to the definite quaternion algebra B = B_{11,∞}

**Theorem (Jacquet–Langlands, *Automorphic forms on GL(2)*, LNM 114, 1970).**
Square-integrable representations at a finite place transfer bijectively between inner
forms. f has Steinberg component at 11 (split multiplicative), so f transfers to the
definite quaternion algebra B/Q ramified exactly at {11, ∞} — the unique such B.

**The finite automorphic quotient.** Automorphic forms on B^× of level M live on
Cls(𝒪) := locally principal right 𝒪-ideal classes of an Eichler order 𝒪 of level M,
N = 11·M; take M = 1, 𝒪 maximal of reduced discriminant 11. Cls(𝒪) is finite; the
Eichler mass formula gives mass = (11−1)/24 = 5/12, realized (Q(i), Q(√−3) embed since
11 ≡ 3 mod 4, 11 ≡ 2 mod 3) by h = 2 classes with unit groups of order 4 and 6
(1/4 + 1/6 = 5/12). The concrete object: the **Brandt module** on Cls(𝒪), Hecke
operators Θ(n)_{ij} = Γ_i\{α ∈ I_j I_i⁻¹ : nrd(α)q_iq_j⁻¹ = n\} (Best–Bober–Booker–
Costa–Cremona–Derickx–Lee–Lowry-Duda–Roe–Voight, arXiv:2002.04717, §5; Pizer 1980;
Kirschmer–Voight). Weight 2: rank 2 = S₂(Γ₀(11)) ⊕ Eisenstein(1); the new-at-11
eigenvector is f. Sage/Magma: `BrandtModule(11)`. The AC tree works the same way one
dimension down: definite spaces ⇒ finite quotient ⇒ periods are finite sums —
`IsDefiniteForm` (`NonGaloisCusps/DefiniteFormInstances.lean:16`).

### 1(b). Descent of f_K to a definite unitary group U(2)/Q

Fix an imaginary quadratic K with 11 split (Heegner hypothesis for f; e.g. K = Q(√−7):
(−7/11) = (−1/11)(7/11) = (−1)(−1) = +1 — the classical Gross setting; larger d with the
AC congruence conditions in §5(ii)). Let V/K be a 2-dimensional hermitian space,
positive definite at both real places, with level structure away from 11.

**What is required (the descent).** For π = BC(f_K) on GL₂(A_K):
1. **Galois-equivariance:** π^c ≅ π (c the nontrivial automorphism of K/Q) — holds since
   f is defined over Q.
2. **Central character condition:** ω_π|_{A_Q^×} trivial on norms — ω_π = 1 for f of
   trivial central character, so the descent carries trivial central character.
3. **Local conditions:** at split places U(V)(Q_v) ≅ GL₂(Q_v), data must match f_v
   (Steinberg at 𝔭₁, 𝔭₂ above 11); at inert places, local Langlands for U(2)
   (base-change/descent of Rogawski type, *Automorphic representations of unitary groups
   in three variables*, Ann. Math. Studies 123, 1990; Labesse's stabilization, 1990;
   L-indistinguishability bookkeeping: Labesse–Langlands, LNM 789, 1979).
**The automorphic quotient.** U(V)(Q) is compact at ∞ (totally definite), so
L²(U(V)(Q)\U(V)(A_f)/level) is finite-dimensional — functions on a finite double-coset
space, size ≤ class number × local indices (cf. `ClassNumImQ.lean`). **The definite-U(2)
descent is routine in the GGP literature but I found no single canonical citation —
not established here as a quotable theorem.** A citation gap, not a mathematical one.

### 1(c). The relation between the two realizations

Both are compact-at-∞ realizations of f, different groups, the *same* period theory:

- B_{11,∞} ⊗_Q K ≅ M₂(K) exactly because 11 splits in K and K is imaginary — so there is
  no independent "U(1, D) over K" for this B (D = B ⊗ K is split). The useful object is
  the **torus K^× ⊂ B^×**: optimal embeddings of o_K-ideals into 𝒪, modulo 𝒪^× — a
  finite, computable set ("Heegner points on the definite quaternion", Vatsal/Gross).
  The toric period of f_B along K^× is the same period as the U(1)×U(2)-type Bessel
  period on the unitary side — the content of Waldspurger's trilogy (JMPA 60 (1981);
  Compositio 54 (1985); *Correspondance de Shimura et quaternions*, Forum 1991):
  L-values of twists ↔ half-integral-weight Fourier coefficients ↔ toric periods
  (Martin–Whitehouse; test vectors: Gross–Prasad, Invent. 89 (1991)).
- In AC language the quaternionic model realizes the bottom of the seesaw as U(1),
  matching the tree's host: theta kernels on hermitian lattices over the CM field
  (`thetaL`, `thetaN`, `StatementTheta.lean:23,28`), class-set indexing
  `ClassRepsDefinite.lean` (ThetaOrbitSums).

| Landing | Group | Finite object | Theorem |
|---|---|---|---|
| (a) quaternionic | B_{11,∞}^× | Cls(𝒪), Brandt module, h = 2 | Jacquet–Langlands 1970 |
| (b) unitary | U(2)/Q, 11 split | double coset U(V)(A_f)/K_f; Hecke algebra | descent (Rogawski/Labesse; citation gap) |
| (c) toric bridge | K^× ⊂ B^× | optimal-embedding classes (𝔞, ι) | Waldspurger 1981/1985/1991; Gross–Prasad 1991 |

---

## 2. The tower and its periods

### 2.1. What `π ↦ π ⊞ μ_j[t]` is in the Lean tree

The AC proof never defines a representation-theoretic boxplus; it formalizes a **chain of
weighted kernel operators with integrality** plus a **class-set/spectrum realization** of
the lifts. Ground truth:

- `Formalism/ThetaLiftIndependence/Statement.lean`:
  - `kerOp w K f = fun j => ∑ i, w i * f i * K i j` (line 10) — one theta step: K = the
    theta kernel between finite index sets ι (level j) and κ (level j+1), w = the weight
    (measure/mass) vector; `wip w f g = ∑ i, w i * star (f i) * g i` (line 18) — the
    weighted inner product;
  - `KerAdjoint` (line 29): `wip w' (kerOp w K f) g = wip w f (kerOp w' (kerAdj K) g)`
    under `star (w i) = w i` — the **seesaw adjointness** (narrative item 12);
  - `chainOp w K m` (line 24) — the m-fold chain; `ChainInt` (line 40): if `D j * w j
    i ∈ S` and `K j a b ∈ S` and `f i ∈ S` then `(∏_{j<m} D j) * chainOp w K m f y ∈ S`
    — **the divisibility of the m-fold iterated lift** (narrative items 10, 15: "glue an
    integral structure across Hecke characters for a gcd"); module version `ChainIntM`
    (line 59) = the same with values in modules (the periods).
  - The theorem `final_gaussOp : GaussOp` (`FinalThetaLiftAMFKIndep.lean`) assembles the
    chain-independence from `ThetaOrbitSums/{OrbitSum, ChainScalar, LatLiftIndep, GaussOp,
    ClassRepsDefinite, EigenSwap, FFPlancherel, DetSwap}` — Gauss sums (`GaussOp`,
    `FFPlancherel`), class-set representatives for definite groups
    (`ClassRepsDefinite`), and a determinant swap (`DetSwap`).
- The theta functions: `thetaL h L γ τ = ∑'_{x ∈ L} exp(πi τ Tr_{K/Q}(h(γ+x, γ+x)))`, the
  genus-n `thetaN` (`StatementTheta.lean:23,28`) — theta series of hermitian lattices
  over K; the finite part is `weilS` (line 16), with `WeilFinite` (line 39): (weilS)² =
  reflection, **Plancherel isometry** `∑‖weilS f‖² = ∑‖f‖²`, triple composition =
  `gsum Q/√|D|·f(−γ)` — the Gauss-sum normalization. The tower's µ-dependence sits in
  the weights w and ramified data, *not* in the kernel K (entries in the integral
  structure S).
- The definite-unitary host: `DefiniteFormInstances.lean` — `D7` carries a CM field pair
  (F ⊂ E) with `cmStar`, hermitian spaces `Vsp D j` of rank `R.nV` for each level j ≤ m
  (`Hyp`, line 19: `CMData ∧ 2 ≤ finrank ∧ … ∧ IsDefiniteForm ∧ IsUnimodularAt`);
  `SpectrumTieAt` (line 83): for each j an "automorphic instance" `AutInst` (a group
  `I.Gf`, Haar measure, right-regular ρ on L², a surjection from irreducible closed
  ρ-subspaces to `D.nbc.AU j`) — **the finite automorphic quotient of the definite
  unitary group at level j, realized**; `IsBaseChange j π Pa` (line 34): π at level j is
  base change of multipart data with `rankIso = R.nV` and matching Frobenius eigenvalues
  (`frobEig … = ubc …`); `KappaDegreeStatement` (line 45) = "every spherical π at level
  j admits such a decomposition" = `KudlaFamilyStatement` (line 49) — the *theta lift
  step* (the name Kudla is in the source); closedness: `ClosedAbsoluteShare` (line 52).
- The **period = Bessel period** identity: `BesselId`
  (`Formalism/SharpRestriction/GlobalTheoremInputs.lean:65`): `D.BuRational ∧ ∃ V …,
  ∀ u, ∃ a ≠ 0, … Bu u φ F = a * D.besS u (U φ) (V F)` — the period Bu of the lift is a
  nonzero scalar (depending on u, i.e. on the character) times a *fixed* Bessel
  functional `besS`: the formalized form of narrative item 12.
- Period divisibility: `PerGe_vw`, `PeriodBound`, `LinkRam`, `LinkNu`
  (`ThetaLiftGeometry/PeriodLowerBounds.lean:20,29,35,40`): periods y = `perCol u μ …`
  satisfy `y = 0 ∨ s ≤ vAdd … y`, with cost `perBound` (line 14) `= −(∑ vNN …) −
  C₁·(f·m·N(m)·(N+t) + m³·etaSz)` — note the **m³ cost term** (narrative items 9–10).
  Cancellation of order-m terms: `RootMultiplicityCancellation.lean` (`DeltaOrder`,
  `TypeAtQDelta`, `Cancel`); `ThetaLiftOfEachRow.lean:10` (`EachRowHasThetaLift`);
  `TeichmullerFactorisation.lean` (Gauss-sum/Teichmüller factorization, `laZ`,
  `BetaProps`).

So: `π ⊞ μ_j[t]` = the theta lift from level j to level j+1 implemented by `kerOp (w j)
(K j)` where `w j` carries the Hecke character μ_j (values on the class set, through the
ray-class data) and `[t]` is the level/conductor marker of the tower index. The
multiplicity won is m because `chainOp` composes m steps and the rank of the host
hermitian space grows by m (`R.nV` at levels 1..m; `SizeData₂.lifts`).

### 2.2. The GL(2)-with-f analog

**The tower.** Start with f on U(2) (or f_B on B^×; §1). Fix ℓ and the anticyclotomic
ℤ_ℓ-tower K_∞/K (the tree's own tower data: the characters `TwistShape` of
`SelmerCrystallineCocycles.lean:214` — homomorphisms ψ: G_E → (O/ℓ^k)^× ramified exactly
at a conjugation-stable set of *split* places, trivial on wild inertia, trivial on
decomposition at ℓ). For μ_1, …, μ_m ray-class characters of K of ℓ-power conductor, form
the m-fold iterated theta lift θ_{μ_1,…,μ_m}(f) on the totally definite U(2+m) (each
step: the seesaw dual pair (U(2+j) × U(1), U(W)) with the μ_{j+1}-twisted Weil
representation; the hermitian space gains one dimension, the level gains the conductor of
μ_{j+1} — the `⊞` of the narrative).

**What the Rallis inner product / seesaw gives.**
- *One step (m = 1).* **Rallis inner product formula in full generality**: Gan–Qiu–
  Takeda, *The regularized Siegel–Weil formula (the second term identity) and the Rallis
  inner product formula* (arXiv:1207.4709, 2014), Theorem 1.3: ⟨θ(φ₁,f₁), θ(φ₂,f₂)⟩ =
  [E:F]·Val_{s=s_{m,n}}(L(s+½, π)·Z*(s, φ₁⊗φ̄₂, f₁,f₂)), and when the local lifts are
  nonzero this is [E:F]·L(s_{m,n}+½, π)·Z*(s_{m,n}, …). For the seesaw shape used here
  (U(1)×U(2)-type bottom), the companion is Waldspurger (Compositio 54, 1985), explicit
  form (Martin–Whitehouse): |P_D(φ)|²/(φ,φ) = (explicit local constants)·L^{S}(½,
  π_K⊗Ω)/L^{S}(1, π, Ad) for the Gross–Prasad test vector φ ∈ π_D. **Applied to f:** the
  period of the μ-twisted lift is a(μ)·L(½, f⊗μ)^{1/2}, a(μ) a Gauss-sum-like
  normalization.
- *Bessel period identification, general rank.* The GGP conjecture (Gan–Gross–Prasad,
  *Symplectic local root numbers, central critical L-values, and restriction problems in
  the representation theory of classical groups*, 2012) for the Bessel period of
  U(n+1)×U(n) is now a **theorem** in the unitary Bessel case: W. Zhang, *Fourier
  transform and the global Gan–Gross–Prasad conjecture for unitary groups*, Ann. of
  Math. 180 (2014) (Jacquet–Rallis RTF + Yun's fundamental lemma), with the Ichino–Ikeda
  refinement |P(φ)|² = (explicit)·L(½, BCπ₁×BCπ₂)/L(1, …) in W. Zhang, JAMS 27 (2014)
  541–612. Per Boisseau–Lu–Xue (arXiv:2601.01738, 2026): "The cases of Bessel periods on
  unitary groups, together with their refinements, are now completely settled" (local
  GGP: Jacquet–Rallis 2011, Beuzart-Plessis 2016). So for m = 1 the AC "period = Bessel
  period × L-value" step has a *proved* GL(2) analog: `BesselId` (Lean) ↔ Zhang's
  period formula.
- *m ≥ 2.* The iterated lift's inner product is the Rankin–Selberg central value
  L(½, BC(θ_{μ_1,…,μ_m}) × BC(f)) — the L-value of the *whole tower top against f* —
  with normalization factors from the local zeta integrals at each stage. **No published
  "iterated Rallis formula" packages this as (fixed Bessel functional of f) × (controlled
  character-sum normalizations). Not established here.** The one-step formula iterates in
  principle (GQT apply at each stage), but the constants accumulate tower-conductor
  factors whose control is exactly §5(iii).

### 2.3. The acid test: m = 1 and m = 2 in the Dirichlet case

The port must degenerate to the GL(1) story; here is the concrete degeneration.

**m = 1.** Take the bottom character on the U(1)-side and μ a ray-class character of K.
The theta lift of μ is the Hecke theta series θ_μ; by **T. Yang, *Theta liftings and
Hecke L-functions*, Crelle 485 (1997) 25–53**, Theorem 0.3: for good φ,
L(½, χ·η̃)/L(1, η_{E/F}) = c·⟨θ_φ(η), θ_φ(η)⟩, c > 0 explicit (η a norm-one-torus
character, η̃ its GL₁(E)-avatar). This is the Rallis inner product formula *for
U(1)×U(1)*, exhibiting exactly the AC structure: the period (norm of the lifted form) =
positive constant × central L-value, with µ-dependence only through the L-value. In the
tree this is the finite part: `WeilFinite` (`StatementTheta.lean:39`):
weilS∘weilS = gsum(Q)/√|D|·(reflection) — the **Gauss sum gsum Q is the m = 1 "period"
in the kernel model**, and Plancherel (∑‖weilS f‖² = ∑‖f‖²) is the exact cancellation.
For a class-group character μ (conductor 1), the first coefficient of θ_μ is τ(μ)/√|D_K|
with |τ(μ)|² = |D_K| — Gauss: the normalization is *exactly* the conductor. This is
narrative item 5's footnote ("Gauss sum cancellation replaced by iterated Parseval"):
in the Dirichlet case the tower's normalization step is the identity |τ(μ)|² = cond(μ).

**m = 2.** Compose: `kerOp (kerOp f) = kerOp (kerMul …)` (`KerComp`) and `KerAdjoint`
moves the inner step across the pairing: ⟨θ(θ(η)), g⟩ = ⟨θ(η), θ(g)⟩ (the seesaw). For
GL(1)-data both sides are toric pairings of class-group characters, so the m = 2 period
= (Gauss factors)·(product of two GL₁ central values) whose conductors multiply but
whose Gauss normalizations again cancel exactly. The µ-dependence sits only in L-values
and Gauss sums, and the *functional* is independent of the μ's — matching `BesselId`'s
shape `Bu u φ F = a(u)·besS u (Uφ)(VF)`.

**Verdict on shape.** At m = 1 the port has the same shape and is *proved*
(Waldspurger/Zhang/Yang). At m = 2 the GL(2) period is L(½, f × Θ(μ₁⊠μ₂)) — a
GL₂×GL(2+…)-Rankin–Selberg central value whose normalization is **not** a Gauss
identity; the exact cancellation |τ|² = cond is replaced by nothing known (§5(iii)). The
port's shape survives m = 1 and deforms at m ≥ 2: the deformation is the obstruction.

---

## 3. The divisibility machine

### 3.1. Where it sits in the Dirichlet proof (Lean + narrative)

- The CM-curve divisibility: narrative item 2 — "D_p ≡ 0 on a CM curve for p inert in K,
  D the invariant derivation, and D_a·θ(0)·Ω_a divisible by p^{a_p + a_{p³} + … − O(log
  a)}": the derivation vanishes on the CM curve; θ(0) and the period Ω_a
  (Chowla–Selberg) supply the p-divisibility from the ramification of the CM field. (In
  the tree via `TeichmullerFactorisation.lean`, `ThetaConstantWeber.lean`,
  `ExponentialEtaPeriod.lean` in `BlockTheory/CMModuli/`.)
- Items 9–10 (norms, level growth, cancellation of order-m terms; "sufficient lower
  bound on divisibility of the m-fold iterated lift") are formalized as `ChainInt`
  (kernel entries in S; ∏D_j clears denominators — the product of D_j *is* the
  divisibility), `PerGe_vw` (`y = 0 ∨ s ≤ vAdd y`), with the cost model `perBound`
  (∝ m³·etaSz) and `LinkN_at` (`GlobalTheoremInputs.lean:40`): `etaSum ≤ dZ0·(C·(f·m·b·L²
  + log²x·Nc) + ∑ vvTerm)`, where `etaSum` (line 36) sums ramification-index-weighted
  level contributions over places with `muAt w ≠ mu0` — **the level-growth cost of the
  tower** — and `vvTerm` (line 31) is the Galois-cohomological (shaLen) contribution.
  The budget: etaSum (cost) vs dZ0 (the zero-density win), the difference paid by the
  sha-terms — where "Siegel mass" (the weights w = masses of classes:
  `Formalism/PeriodIntegrals/UnitaryGroupMassFormula/`, `UJClassMass.lean`) and "Weyl"
  (cancellation of order-m terms: `WeylForU.lean`, `WeylForK.lean`,
  `RootMultiplicityCancellation.lean`) enter.

### 3.2. The GL(2) analog needed

For the iterated lifts of f one needs: **an integral structure on the Bessel/toric
periods of f × μ whose ℓ-adic valuations are bounded below by the tower-cost, with
constants compatible with m ~ √X.** Precisely:

(D1) *Algebraicity.* L(½, f⊗μ) ∈ \overline{Q}·Ω_f^{±} (Hida's canonical period Ω_f);
  the algebraic part L^alg(½, f⊗μ) := L(½, f⊗μ)/(Ω_f·C_μ) (C_μ = conductor/Gauss
  normalization) is an algebraic integer. — **Known** (Vatsal's framework, Duke 116
  (2003) §1, built on Hida's periods; central values of self-dual twists are outside
  Shimura's critical-value algebraicity and enter through the toric-period side).
(D2) *Valuation control in the tower.* |L^alg(½, f⊗μ)|_λ = |C²_csp·C_Eis|_λ for all but
  finitely many μ of ℓ-power conductor (ℓ ≠ residue char of λ; in the limit for λ|ℓ if f
  is λ-ordinary). — **Known for m = 1**: Vatsal, Duke 116 (2003), Theorems 1.1/1.2 (the
  µ-invariant of the Bertolini–Darmon p-adic L-function; C_csp, C_Eis measure
  congruences with lower-level forms and Eisenstein series). *Eventual exact valuation*,
  the GL(2) analog of "divisible by p^{a_p+a_{p³}+…−O(log a)}" with O(log a) replaced by
  "eventually constant".
(D3) *Divisibility of the m-fold lift.* v_ℓ(𝔓(μ_1,…,μ_m)) ≥ (tower cost) − O(log), the
  analog of `ChainInt` with ∏D_j. — **Not established here; no literature.** One-step
  ingredients exist (Vatsal's valuation control; Hida's congruence control), but nothing
  controls the valuation of an m-fold iterated theta-lift period as m grows with the AC
  constants (the tree's own cost model is m³-inclusive: `perBound` line 14).
(D4) *Siegel-mass normalization.* The weights w_j are the masses of the definite-unitary
  hermitian classes (hermitian lattices over K of rank growing with j). Local mass
  formulas exist (the tree's `UnitaryGroupMassFormula/`; classical Siegel mass; modern
  hermitian-lattice mass citations **not pinned here**), but the *uniformity in j and in
  the character* that `ChainInt` needs is open.

**Open, marked:** (D3), (D4) open; (D1), (D2) known at m = 1. Concrete warning: at
ℓ = 11 (the multiplicative prime of f) the p-adic L-function of 11a1 has the
**exceptional zero** (Mazur–Tate–Teitelbaum, Invent. 1986 — 11a1 at 11 is the motivating
example): the naive divisibility machine at ℓ = 11 meets a systematic extra vanishing;
the port must avoid ℓ = 11 or absorb the exceptional zero. **Not established here.**

---

## 4. The arithmetic supply (VWin / character box)

### 4.1. What VWin is in the Lean tree (reconstructed precisely)

`UpperTheory.Top.VWin := ∀ ψ : PChar, VWinAt ψ 401`
(`CharacterBoxes/ExistsPageN.lean:49`), where `VWinAt ψ Ct` (line 44): for every
0 < ε < 1/52 and every 2-power page function `PageN ε x e` (line 39: 2^e ≍ x^{2+8ε}),
there exist J, X₀ such that for all X ≥ X₀ and all q, d with `WinPair ε X^{1/J}` (line
27: q ≡ 3 mod 8, d ≡ 7 mod 16, q | d+1, log q, log d in windows ∼ X^{ε/5}·log²), there
is Y with X^{1/J} ≤ Y ≤ Y² ≤ X such that `VAt ψ ε Ct q d (e x) x` holds throughout
Y ≤ x ≤ Y². `VAt` (line 41) reduces to `IsChiField` (line 19: a number field E ⊂ Q(ζ_N),
N divisible by 2^{e+2}, ψ's conductor, q, d, whose Galois-fixed subfield is cut out by
a ≡ ±1 mod 2^{e+2}, ψ(a) = 1, (a/q) = 1, (a/d) = 1 — the **epsilon-dichotomy sign
bookkeeping** on the character) and `VVle E ⌊x^{Ct}⌋ √(e^{x^ε})` (line 12: finiteness
`shaLen ≠ ⊤` for 0 < e < t, and ∑_ℓ log ℓ·∑_e shaLen ≤ B — the Vandiver-type input).
The tower is the 2-power cyclotomic one: `BehrendSets/Statement.lean`:
`OrdGrp s := (ZMod 2^{s+2})^×/⟨−1⟩` (line 3), `frob` (line 12), `SumSq/SumLin/
ShortOrdLarge/ShortOrdSq` — Behrend counting of primes with small cyclotomic order
supplies the characters (narrative items 11, 19). `VWin` is *proved* from
`PoitouTateDuality + LocalFinitenessK + LocalTateDualityK + LemmaK + ThmBab 401 +
CountI/II/III/V/Z` (`HeightAndVanishing/JointWinOfCounts.lean`, `vwin_of_counts`) —
the ray-class/cohomology counting over the CM tower (`CMFieldExponentialBounds/`,
`CountI.lean` with K^×/pK quadratic-field bookkeeping). Then `supplyChi`
(`SupplyChi.lean:9`): `VWinAt ψ 401 → HostExW (3/2) (GChi ψ).req`, with `GChi ψ`
(`Supply.lean:42`) = ψ enters the host only through its cyclotomic level
(`Level.cyc ψ`) and the sha-bound. Host existence: `hostWW` (`HostWW.lean:27`) from
`exists_famP_of_kits` (line 73).

### 4.2. The port's supply statement

**VWin^f (the needed statement).** Fix K (11 split) and ℓ (or 2) for the tower. For
every 0 < ε < ε₀ and every window Y ≤ x ≤ Y² with conductor pinned at x^{2+8ε}-scale,
there exist ≥ x^{c·ε} characters μ of the anticyclotomic ray-class groups of conductor
ℓ^n(x), constrained to the epsilon-dichotomy sign class at 11 and ℓ (the analog of the
Jacobi conditions in `IsChiField`), such that (i) L^alg(½, f⊗μ) is an ℓ-adic unit (or has
valuation exactly the congruence constant), and (ii) the m-fold iterated-lift periods
built from such tuples satisfy the divisibility bound of §3(D3). The "401" becomes a
constant Ct^f such that the Selmer bound (`VVle`-analog) holds with ⌊x^{Ct^f}⌋ and
√(e^{x^ε}).

### 4.3. What is known about the distribution of these periods

- **Nonvanishing in the anticyclotomic tower (m = 1): proved.** Vatsal, *Uniform
  distribution of Heegner points* (2001/02): if ℓ is ordinary for f (or supersingular
  with class-number coprime conditions), L(g, χ, 1) ≠ 0 for all but finitely many χ of
  ℓ-power conductor — via equidistribution of Heegner points on the definite quaternion
  (Ratner) + Gross's special value formula. Cornut, *Mazur's conjecture on higher
  Heegner points* (Invent. 2002): nonvanishing/nondegeneracy in towers. Vatsal, Duke
  116 (2003): valuation control (§3(D2)) and sign −1 via Jochnowitz congruences.
- **Distribution/mean values.** For quadratic-twist families the mean of L(½, f⊗χ_d) is
  known asymptotically (classical; the Blomer–Fouvry–Kowalski–Michel–Milićević moment
  program; Soundararajan for quadratic Dirichlet). For anticyclotomic ℓ-power towers the
  equidistribution input is Vatsal's Ratner argument; a *quantitative density with
  Behrend-type bookkeeping* (counting characters with Frobenius-order constraints — the
  analog of `SumSq`/`ShortOrdSq`) is **not established here**.
- **What Waldspurger + equidistribution give:** positivity (L(½, f⊗μ) ≥ 0 — Guo 1996,
  Jacquet–Chen 2001 by RTF; Yang 1997 by theta norms) and qualitative abundance
  (Vatsal/Cornut). The quantitative supply — *positive proportion in a conductor window
  with sign constraints and unit valuations* — is the gap: in the Dirichlet case `VWin`
  is *proved* with numerical constants (401; ε < 1/52) because GL₁ class-field theory
  makes the tower combinatorial.

**Verdict.** The supply at m = 1 exists in weak form (cofinitely many nonvanishing,
eventual valuation constancy); at m ≥ 2 with the AC quantitative shape (window + Behrend
density + divisibility) it is the second sharp break.

---

## 5. The obstruction, sharply

I examine each candidate; confirmations are stated as self-contained claims.

### 5(i). The conductor/multiplicity budget ("stop at 2/3 a priori") — **CONFIRMED as the
deepest obstruction**

**Claim A (budget obstruction).** Let f be a GL₂/Q cusp form of conductor N, K
imaginary quadratic, μ₁, …, μ_m characters of K of conductors c₁, …, c_m ≥ 2, and
𝔓(μ₁,…,μ_m) the period of the m-fold iterated theta lift of f. Any proof following the
AC template must control |𝔓| against the von Mangoldt length X, with m ~ √X and the c_j
pinned to the window (PageN-analog c ~ x^{2+8ε}). In the Dirichlet case the
normalization is the Gauss identity |τ(μ)|² = c (exact cancellation; `WeilFinite`'s
Plancherel + `gsum`). In the GL(2) case the normalization is the zeta-integral factors
of L(½, f × Θ(μ₁⊠…⊠μ_m)), governed by the analytic conductor C(μ⃗) ≈ N^m·∏c_j². For
m ~ √X and c_j ≥ x^{2+8ε}, C(μ⃗) ≫ x^{4m}: the tower's L-values live at conductor
super-polynomially beyond X. The Dirichlet proof balances its budget with etaSum vs dZ0
and the Sha terms (`LinkN_at`, `perBound`: cost ∝ m³); no GL(2) mechanism is known that
cancels conductor growth of iterated Rankin–Selberg L-values against a linear-in-m
multiplicity win. **To prove the obstruction: show any AC-shape period-normalization
identity forces |𝔓(μ⃗)| ≫ (C(μ⃗))^{1/4−δ}, making the m ~ √X chain fail; to refute it:
exhibit a cancellation identity for iterated theta-lift periods of GL(2) forms with
Gauss-quality exactness.** Not established here — my analysis, grounded in: `perBound`
(PeriodLowerBounds.lean:14, m³ cost), `LinkN_at` (GlobalTheoremInputs.lean:40,
linear-in-m cost with sha-payment), narrative item 14 ("cost of each lift, showing that
one would stop at 2/3 a priori … need for division") and item 5's footnote. The "2/3"
is exactly 1 − 1/la with the master reduction's `la := 3/2` (EveryCharacter.lean:8,
zeroFreeAll_of_topG at ZeroFreeAllOfTopG.lean:26 with `la := 3/2`): without the m-fold
chain the argument lands a zero-free exponent of 2/3, not 1/2; each unit of chain must
be *bought* by division/cancellation, and GL(2) has no known currency for that purchase.

### 5(ii). Local vanishing of theta lifts — **CONFIRMED but tractable; constrains the
character box, does not kill the port**

**Claim B (epsilon-dichotomy constraint).** Harris–Kudla–Sweet, *Theta dichotomy for
unitary groups*, JAMS 9 (1996), Theorem 6.1: for π of G(W) outside the boundary, dim_E W
= n, hermitian V of the same dimension, Θ^χ(π, V) ≠ 0 ⟺ ε(½, π, χ, ψ; W) =
ε_{E/F}((−2)^n·det V). Hence the lift of f's local components to a fixed definite V
exists only when the local epsilon signs match everywhere. At p = 11, f_11 is Steinberg;
the sign condition at 11 fixes the local component of μ at the places above 11. The
Dirichlet proof encodes exactly this bookkeeping in `IsChiField`'s Jacobi conditions
(`ExistsPageN.lean:19-25`): characters supplied must be compatible with the quadratic
characters of q and d. **The port must add: μ in the epsilon-compatible class at 11, ℓ,
and the level places; a controlled shrinkage of the supply, handled in the Dirichlet
case by the same Jacobi-type conditions.** Prove/refute: purely local (epsilon factors
of Steinberg twists are explicit — Tunnell–Saito; HKS op. cit.). A constraint on
VWin^f, not an obstruction to it.

### 5(iii). The bootstrap W^{(1)} ≥ 0 / determinant / interlacing step — **PARTIALLY
CONFIRMED: soft positivity ports; the load-bearing 0/1-interlacing is open**

Narrative item 5 ("W^{(1S)} ≥ 0 via a determinant …; bootstrap") and item 7 ("determinants
for W's containing GGP periods, values 0, 1 meaning interlacing"). In the tree the soft
positivity steps are `hsq_nonneg` (`HsqNonneg.lean`), `sum_nonneg`/`decay_TK`
(`SumNonneg.lean`), `gk_nonneg` (`HostWW.lean:11`), `DelpNonneg` (`LinkIRR`); the
interlacing statements are combinatorial: `InterlacingCondition`,
`HalfIntegralDifference` (`BesselPeriodGGP.lean:27,32`) — interlacing of weight data
with half-integral gaps, `GapBig` (line 37: the constant 1801) forcing gaps; `DetSwap`
(ThetaOrbitSums) — the determinant swap in the kernel model. The needed input: the
*values* of the period-determinants live in {0,1} up to controlled scalars — the periods
form a discrete set with interlacing gaps, the GL(2) analog of "Stepanov multiplicity".
**What exists: Vatsal's 0-or-unit theorem mod λ** (|L^alg(½, f⊗χ)|_λ = |C²_csp·C_Eis|_λ
eventually — genuine 0/1-type discreteness at m = 1). **What does not exist: the
interlacing determinant for m ≥ 2 iterated lifts.** What it needs from the representation
is not Galois-invariance or central-character sign but *discreteness of the period
spectrum with gap structure* (`GapBig`-type: gaps > C·rank³), which in the Dirichlet case
comes from Green's theorem (`GLq.Green`, `LabelDatum.lean:108`: cuspidal characters of
GL_d(F_g) parametrized by prime polynomials via `thetaOf` — the function-field model of
the whole mechanism). **The port has no Green-model replacement: over Q that slot is
occupied by actual automorphic representations, whose period-spectrum discreteness is
only ℓ-adic (Vatsal), not archimedean-combinatorial. Not established here.** (A gap, not
a refutation: ℓ-adic discreteness could suffice if the §3 machine were in place.)

### 5(iv). The Vandiver-type input — **CONFIRMED as a second hard obstruction**

**Claim C (Selmer-growth input).** The tree's input is `VVle` (`ExistsPageN.lean:12`):
for the CM host E, all ℓ: finiteness `shaLen(ld ℓ)(e) ≠ ⊤` for 0 < e < t, and
∑_ℓ log ℓ·∑_{e<t} shaLen ≤ B — plus `SelmerBound`
(`SelmerCrystallineCocycles.lean:226`): `selLen … ≤ cycCost + ε`, `cycCost` (line 222)
= the ℓ-adic multiplicity of (cycZ(g)^{t·r} − 1) — the **cyclotomic cost**. The GL(2)
analog replaces the cohomology classes H¹(o_E[1/ℓ], Q_ℓ/Z_ℓ(−e)) (narrative item 17:
"a significant weakening of Vandiver") by the **Bloch–Kato Selmer groups
H¹_f(Q, ρ_f ⊗ μ^{±1}) and higher-twist variants** in the anticyclotomic tower of K.
Required: for twists of ρ_f by tower characters of conductor ℓ^n, Selmer lengths grow
at most like the cyclotomic cost, with total ℓ-weight ≤ B ~ √(e^{x^ε}).
**What is known:** in the trivial direction this is Iwasawa theory: Mazur's control
theorem and Mazur–Rubin's study of Selmer growth in ℤ_p-towers of imaginary quadratic
fields; the anticyclotomic control for elliptic curves is governed by the main
conjectures in the Bertolini–Darmon/Vatsal framework. Finiteness of Sha itself
(`shaLen ≠ ⊤`) for twists of a fixed ρ_f is the Bloch–Kato conjecture — **open in
general** (known in rank-0 ordinary cases via Kato, Skinner–Urban). **What would refute
the analog:** a positive µ-invariant of the relevant anticyclotomic p-adic L-function
(Vatsal Theorem 1.1: µ is *usually* zero but **not always** — the refutation mechanism
exists in nature), or Selmer growth linear-in-tower-level (level-raising congruences:
the arithmetic source the Dirichlet proof fights with its C_csp/C_Eis constants). For
11a1 the ℓ = 11 exceptional zero (§3) is a live risk. **Verdict: the item-17 analog is
plausible in the ordinary-ℓ, µ = 0 case as a main-conjecture corollary, and is not a
theorem for the tower the m ≥ 2 chain needs. Not established here.**

### 5(v). Master reduction compatibility — **no obstruction**

`plugWin` (EveryCharacter.lean:8) consumes Green + VWin + host-existence abstractly:
`FReq`, `HostExW`, `Hyps … DRS` are representation-agnostic containers (`Supply.lean:42`,
`HostWW.lean:27`). The conversion layer (`Formalism/VW`, `rh_of_every`, `critLine`) is
Dirichlet-specific but has an obvious GL(2) explicit-formula analog (Λ(n)-coefficients
weighted by a_n(f); the tree's `ExplicitFormula.lean`). The `la := 3/2` and strip
arithmetic carry over verbatim. No GL(1)-specific input hides in the reduction; the
specificity is all in Green/VWin/host — the three slots analyzed above.

---

## 6. The fork decision: three sub-goals for the next 30 hours

Ranked by (expected verified output) × (feasibility in 30 h) / risk.

### Goal 1 (rank 1). The m = 1 period-and-positivity lemma for 11a1 — the W^{(1)} ≥ 0
analog, the first *proved* new lemma of the port.

**Lemma (statement).** Let K = Q(√−d), d ≡ 7 mod 16, 11 split in K (e.g. d = 7; or
d = 151, q = 19 satisfying the full `WinPair` pattern q ≡ 3 mod 8, q | d+1), ℓ split in
K, ℓ ∤ 11, ordinary for f. For every anticyclotomic μ of ℓ-power conductor in the
epsilon-compatible class at 11 and ℓ:
(i) (identity) the toric period on B_{11,∞}: 𝔓(μ) = ∑_{optimal embeddings} μ(𝔞)·
⟨f_B, φ_𝔞⟩ satisfies |𝔓(μ)|²/(f_B, f_B) = (explicit local constants)·L^{S}(½, f⊗μ)/
L^{S}(1, f, Ad) (Waldspurger 1985 + Gross–Prasad test vectors, form of
Martin–Whitehouse);
(ii) (positivity — the W^{(1)} ≥ 0 analog) L(½, f⊗μ) ≥ 0, vanishing only in the forced
epsilon-sign cases [Guo 1996, Jacquet–Chen 2001; Vatsal cofinite nonvanishing];
(iii) (integrality) L^alg(½, f⊗μ) ∈ O_{ℚ(μ)}[1/S], an ℓ-adic unit for all but finitely
many μ [Vatsal 2003].
**What it buys:** the port's m = 1 layer, fully proved — the exact GL(2) avatar of the
tree's `BesselId` + `hsq_nonneg` + `ChainInt` at m = 1; "the port's first step is a
theorem," and the constants the m ≥ 2 steps must match.
**Method:** assemble the citations into a Lean-style statement; verify numerically for
11a1, K = Q(√−7), ℓ = 3 (Brandt module of level 11 = 2×2 matrices; ray-class characters
of conductor 3^n; L-values to n = 4–5).
**Risk:** (i) needs the Gross–Prasad optimal-embedding normalization explicit for disc
11 — classical but fiddly; (ii) must be pinned to Guo/Jacquet–Chen's hypotheses
(disjoint ramification).

### Goal 2 (rank 2). The obstruction document: Claim A (budget) as a checkable lemma
with its constants measured.

**Lemma (statement).** In the AC template with a GL(2)-bottom tower, define the
normalization ratio R(μ⃗) = |𝔓(μ⃗)|·C(μ⃗)^{−1/4}·(local zeta product)^{−1}. The m ~ √X
chain closes iff inf over the character box of R(μ⃗) ≥ X^{−o(1)}.
**Claim to prove or refute (30 h):** under the *proved* one-step formulas only (GQT,
Zhang), R(μ⃗) for m = 2 equals a product of two one-step ratios times a new factor
bounded via convexity by C(c₁c₂)^{1/4+δ}, δ > 0 — convexity-quality input cannot sustain
the chain; the required factor is a Lindelöf-quality bound for L(½, f×Θ(μ₁⊠μ₂)) in the
tower, equivalent in strength to what GRH gives. Document with the tree's constants:
`perBound` m³-cost, `LinkN` linear cost + sha payment, PageN window x^{2+8ε}, the 401,
1/52, 1801 constants, `la := 3/2` ↔ the 2/3 stopping point (item 14).
**What it buys:** the load-bearing blocker as a self-contained claim; the decision
"port blocked vs. missing lemma" becomes evidence-based.
**Method:** write the two-step seesaw for the chain (U(2) × U(2) → U(4)); compute the
conductor arithmetic; compare with the Gauss-identity cancellation (§2.3). An analysis
deliverable — no new theorem needed.
**Risk:** low; mis-measuring the tree's cost model is the main risk — mitigated by
quoting `perBound`/`LinkN_at` verbatim and marking interpretive steps.

### Goal 3 (rank 3). The CM diagnostic: run the port on a CM curve to locate the break.

**Lemma (statement).** For E₀ CM by o_{K₀}, L(E₀, s) = L(ψ, s)L(ψ̄, s) with ψ a Hecke
character of K₀; the AC template with bottom = ψ realizes: (i) m = 1 periods = Yang's
theta norms L(½, ψμ)/L(1, η) — *theorems*; (ii) m = 2 periods = products of GL₁-central
values with exact Gauss cancellation (§2.3) — *theorems*; (iii) the divisibility slot is
the CM Chowla–Selberg machine — the *very input the Dirichlet proof itself uses*
(narrative item 2: D_p ≡ 0 on a CM curve). Hence the CM port closes at every step where
the 11a1 port has a gap, *except* the quantitative Behrend supply, identical for both.
**What it buys:** a controlled experiment: if the CM port also fails at the
quantitative-supply level, the obstruction is in the supply combinatorics; if CM closes
at m = 1 while 11a1 does not, the obstruction is genuinely the GL(2) normalization
(Claim A). **Note:** CM was excluded as a *target*; this uses it as a *diagnostic*,
which the commission allows.
**Method:** literature assembly + the §2.3 degenerations written with ψ in place of f.
**Risk:** the AC proof covers Dirichlet L-functions only (Sutherland: "Dedekind zeta
functions, Hecke L-functions … are not among the statements that were checked",
source notes, omitted); ERH is announced as expected (remark.txt line 7) but not
established here — the diagnostic tests the mechanism, not a proof.

---

## Appendix: source anchors

**Lean (file:line, byte-verified today).** `CharacterBoxes/EveryCharacter.lean:8,13`;
`CharacterBoxes/ZeroFreeAllOfTopG.lean:12,26`; `CharacterBoxes/ExistsPageN.lean:12,19,27,
39,41,44,49`; `CharacterBoxes/{Supply.lean:42, SupplyChi.lean:9, HostWW.lean:11,27,73,
HostOfField.lean:18}`; `Formalism/ThetaLiftIndependence/Statement.lean:10,18,24,29,40,52,
59` + `FinalThetaLiftAMFKIndep.lean`; `Formalism/HermitianLattices/StatementTheta.lean:
16,23,28,39`; `Formalism/BehrendSets/Statement.lean:3,12,24`; `NonGaloisDescent/
LabelDatum.lean:108` (Green); `NonGaloisCusps/DefiniteFormInstances.lean:16,19,34,45,49,
52,83,93`; `ThetaLiftGeometry/{PeriodLowerBounds.lean:14,20,29,35,40,45,
ThetaLiftOfEachRow.lean:10, RootMultiplicityCancellation.lean, TeichmullerFactorisation.
lean}`; `TorsionBlocks/SelmerCrystallineCocycles.lean:205,214,222,226,231,236`;
`SharpRestriction/GlobalTheoremInputs.lean:22,25,31,36,40,45,65`; `GaloisCohomology/
Statement.lean:78,141`; `PeriodIntegrals/BesselPeriodGGP.lean:27,32,37`;
`ThetaBesselIsometries/{SumNonneg,HsqNonneg}.lean`; `HeightAndVanishing/
JointWinOfCounts.lean` (vwin_of_counts); `PrimePairSizeCondition.lean:7` (PChar).
Paths under `src/` are relative to `Development/AbelianVarietyTheory/BlockTheory/` and
`Formalism/` respectively, abbreviating the module names of the external archive map (omitted).

**Narrative (remark.txt timeline items).** 2 (CM divisibility), 5 + footnote lines
119–134 (W^{(1S)} ≥ 0; Gauss cancellation ↔ iterated Parseval; multiplicity 2 on
O(2,n)), 7 (0/1 interlacing), 8 (iterated lifts, m ~ √X), 9–10 (divisibility), 11
(Iwasawa tower), 12 (seesaw/Bessel/Rallis), 13 (Bost), 14 (cost, 2/3, division), 15
(integral gcd), 16 (RTF sixfold GL₅), 17 (Vandiver weakening), 19 (Behrend), 20 (GRH).

**Literature (verified 2026-11-25).** Jacquet–Langlands LNM 114 (1970); Rogawski,
Ann. Math. Studies 123 (1990); Labesse–Langlands LNM 789 (1979); Labesse (1990);
Gross–Prasad, Invent. 89 (1991); Waldspurger, JMPA 60 (1981), Compositio 54 (1985),
Forum (1991); Guo (1996); Jacquet–Chen (2001); Martin–Whitehouse (toric periods for
GL(2)); Yang, Crelle 485 (1997); Harris–Kudla–Sweet, JAMS 9 (1996); Gan–Gross–Prasad
(2012); Gan–Qiu–Takeda, arXiv:1207.4709 (2014); W. Zhang, Ann. 180 (2014) + JAMS 27
(2014); Jacquet–Rallis (2011); Beuzart-Plessis (2016); Boisseau–Lu–Xue, arXiv:
2601.01738 (2026) ("completely settled"); Pizer (1980); Kirschmer–Voight; Best et al.,
arXiv:2002.04717 (2020); Gross, *Heegner points on X_0(11)* (Rankin ed., 1984);
Mazur–Tate–Teitelbaum, Invent. (1986); Vatsal, *Uniform distribution of Heegner points*
(2001/02) and Duke 116 (2003); Cornut, Invent. (2002); Hida (canonical periods);
Michel–Venkatesh, Publ. Math. IHES 111 (2010).
