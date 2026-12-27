---
kind: evidence
page_kind: evidence
written: 2026-11-26 ~08:15 UTC (rev. 08:25 UTC: page-number corrections for Rubin Thm 10.1 → p. 47, Rubin Thm 7.17 → p. 35, Yang Thm 2.15 → p. 24, typo)
companion_artifact: src/cm_anchor.py.md (verdict: CM-DIAG ANCHOR OK: 167/167 primes match)
status: complete deliverable
---

# CM diagnostic — the Alpöge–Claude theta-lift tower on a CM curve, and where it breaks

**The experiment (from the earlier study's port-analysis §6 Goal 3).** Run the AC
Dirichlet-proof mechanism with a CM bottom instead of the newform of 11a1. For a
CM curve the tower's periods should degenerate to products of GL₁-type central
values where the EXACT Gauss cancellation |τ|² = cond (the Dirichlet proof's
normalization) survives; the divisibility machine is the CM Chowla–Selberg
structure the AC proof itself uses; the m=1/m=2 period identities are (nearly)
theorems. If the CM port closes at every step where the 11a1 port has a gap —
except the quantitative Behrend-type supply, identical for both — then the
obstruction for 11a1 is localized to the GL(2) normalization (the earlier study's Claim A).
This page builds that controlled experiment as a degeneration table and pins the
CM case's honest status.

**Honesty header.** The AC theorem covers Dirichlet L-functions ONLY —
Sutherland's verification page (math.mit.edu/~drew/grh/, fetched 2026-11-26,
"updated 2026-11-25 22:05 UTC") says verbatim: *"Dirichlet L-functions: all
moduli and all characters. Dedekind zeta functions, Hecke L-functions and
automorphic L-functions in general are not among the statements that were
checked."* The remark (alpo.ge/remark.pdf, lines 7–8) expects the Extended RH
"with more time". **This page tests the MECHANISM, not a proof: nothing here
proves GRH for any Hecke L-function.** Every "theorem" label below carries a
citation; every gap is marked MISSING; the two interpretation-bearing
assemblies (the m=2 CM period identity, the H1 verdict) are marked as my
assembly of published results, not as published statements.

---

## 1. The CM object and the Deuring character ψ

**E₀ : y² = x³ − x.** LMFDB label **32.a.3** (isogeny class 32.a, 4 curves):
conductor 2⁵ = 32, rank 0, torsion Z/2⊕Z/2, j = 1728, CM by Z[i] with CM
discriminant −4 (data from LMFDB search results, fetched 2026-11-26; the curve
page itself is behind a browser check from the available environment — every datum used
below is re-derived by the anchor script, so the LMFDB citation is a label, not
a load-bearing input). K₀ = Q(i), O = Z[i], class number 1, |D_{K₀}| = 4.

**The Hecke character (Deuring's Grössencharacter).** Existence in general:
Rubin, *Elliptic curves with complex multiplication and the conjecture of Birch
and Swinnerton-Dyer* (Arizona/CIME notes, archive.math.arizona.edu/swc/aws/
1999/99RubinCM.pdf), **Theorem 5.15** (PDF p. 19): "There is a Hecke character
ψ = ψ_E : A_F^×/F^× → C^× with the following properties. (i) If x ∈ A_F^× and
y = N_{F/K}x ∈ A_K^×, then ψ(x)O = y_∞^{-1}(yO) ⊂ C. (ii) … [x, F^ab/F]P =
ψ(x)(N_{F/K}x)_p^{-1} P. (iii) ψ(U_q) = 1 ⇔ E has good reduction at q."
For E₀ the character is completely explicit:

> **ψ (pinned characterization).** For every ideal 𝔞 of Z[i] coprime to (1+i),
> **ψ(𝔞) = the unique generator of 𝔞 congruent to 1 modulo (2+2i) = (1+i)³**.
> Well-defined: Z[i]^× = {±1, ±i} surjects onto the unit group of the local
> ring Z[i]/(2+2i) (order 4), so the associate exists and is unique; the rule
> is multiplicative (ψ(𝔞)ψ(𝔟) ≡ 1·1 and generates 𝔞𝔟; uniqueness forces the
> homomorphism law). Conductor f_ψ = (1+i)³, N(f_ψ) = 8 — consistent with the
> conductor formula conductor(L(Ind ψ)) = |D_{K₀}|·N(f_ψ) = 4·8 = **32** = the
> conductor of E₀.
> Prime-by-prime (the form used by the anchor): p ≡ 3 mod 4 inert ⇒
> **ψ((p)) = −p** (the unique generator of (p) that is ≡ 1 mod (2+2i), since
> 4 | p+1); p ≡ 1 mod 4 split, p = a²+b² (a odd, b even), 𝔭 = (a+bi) ⇒
> ψ(𝔭) = u·π, u ∈ {±1, ±i} chosen by the congruence, and
> a_p = ψ(𝔭) + ψ(𝔭̄) = 2·Re ψ(𝔭). Equivalently the classical two-squares
> formula a_p = 2a(−1)^{b/2} with a ≡ 1 (mod 4).

**Verification status.** The congruence characterization is derived from
Deuring's Frobenius property (Rubin Cor. 5.16(iii): "ψ(q) ∈ O reduces modulo q
to the Frobenius endomorphism φ_q of Ẽ") plus the ramification at 2; it is
pinned by **cm_anchor.py** (this run): #E₀(F_p) by point counting matches
2·Re ψ(𝔭) at **all 167 odd primes p ≤ 1000** (80 split, 87 inert), with the
structural checks |ψ(𝔭)|² = N𝔭, ψ(𝔭̄) = conj ψ(𝔭), ψ ≡ 1 mod (2+2i), Hasse
bound, and the Euler-product identity below. A textbook reference for this
j = 1728 instance is Silverman, *Advanced Topics in the Arithmetic of Elliptic
Curves* II (GTM 151, §10) — **not verifiable in the available environment (no copy); the
formula stands here on derivation + 167/167 arithmetic.**

**Deuring's factorization (the primary).** M. Deuring, *Die Zetafunktion einer
algebraischen Kurve vom Geschlechte Eins*, Nachr. Akad. Wiss. Göttingen
Math.-Phys.-Kl., four parts: (I) 1953, 85–94; (II) 1955, 13–42; (III) 1956,
37–76; (IV) 1957, 55–80 (bibliographic data cross-checked from two independent
lists: V. K. Murty, Rocky Mountain J. Math. 15 (1985) and the bibliography of
Silverman's AEC course, math.brown.edu/johsilve/AEC/AECBibliography.pdf; the
original scans are not fetchable from the available environment). A quotable modern
statement — J. S. Milne, *The Work of John Tate* (jmilne.org/math/xnotes/
Tate.pdf, fetched 2026-11-26), §1 "Hecke L-series and the cohomology of number
fields", p. 4: *"The L-series of Hecke characters are of fundamental
importance. For example, Deuring (1953)³ showed that the L-series of an
elliptic curve with complex multiplication is a product of two Hecke
L-series."* (footnote 3 = Deuring I, loc. cit.)

**A precision the task phrasing needs (expert correction, stated plainly).**
The task states "L(E₀,s) = L(ψ,s)L(ψ̄,s)". The correct sharp statements are:

- **(D1) L(E₀/Q, s) = L(ψ, s)** — ONE Hecke L-function of K₀ (degree 2 over
  Q; equivalently L(Ind_{K₀/Q}ψ, s)). Euler factors: split p = 𝔭𝔭̄:
  (1 − ψ(𝔭)p^{-s})(1 − ψ(𝔭̄)p^{-s}) = 1 − a_p p^{-s} + p^{1−2s}; inert p:
  (1 − ψ((p))p^{−2s}) = 1 + p^{1−2s} (a_p = 0, ψ((p)) = −p); p = 2: both sides
  have trivial local factor (a₂ = 0, additive potentially good; ψ ramified at
  (1+i)). Anchor-verified numerically: partial Euler products over prime ideals
  of Z[i] (built from ψ-values) vs over rational primes (built from point
  counts) agree to rel. diff 1.8e-15 (s = 2) and 2.7e-15 (s = 1.5).
- **(D2) L(E₀/K₀, s) = L(ψ,s)·L(ψ̄, s)** — the "product of two Hecke
  L-series" of Milne's formulation, over the CM field itself.
- **(D3) L(ψ̄, s) = L(ψ, s) identically** — the modulus (2+2i) is
  conjugation-stable, so ψ(𝔭̄) = conj ψ(𝔭) and the Euler products of ψ and ψ̄
  coincide after reindexing 𝔭 ↔ 𝔭̄ (the inert factors are real: ψ((p)) = −p).
  So the task's "L(ψ)L(ψ̄)" is one factor squared, not a degree-4 object; the
  intended reduction is cleaner than stated.

## 2. The reduction lemma

> **Lemma (Reduction).** GRH for L(E₀, s) ⟺ GRH for the Hecke L-function
> L(ψ, s) of the imaginary quadratic field K₀ = Q(i) — i.e. every nontrivial
> zero of L(E₀,s) has Re = 1/2 iff every nontrivial zero of L(ψ,s) has
> Re = 1/2.
>
> **Proof.** By (D1) the two Dirichlet series coincide term-by-term at every
> odd prime and both local factors at 2 are 1; both converge absolutely for
> Re s > 1 and their analytic continuations (Hasse–Weil for the left, Hecke
> for the right) are therefore the same entire function up to the identical
> gamma factor. Zero sets coincide. (If one insists on the product form (D2):
> zeros of a product are the union of the zeros of the factors, and by (D3)
> both factors are the same function.) ∎

> **Corollary (the reframing — sharp and citable).** The CM target of the port
> is EXACTLY **GRH for a Hecke L-function of an imaginary quadratic field**
> (with algebraic, CM-type character ψ of conductor (1+i)³ and infinity type
> 1). This is *not* covered by the AC theorem: Sutherland's verification page
> lists only Dirichlet L-functions ("Dedekind zeta functions, Hecke
> L-functions and automorphic L-functions in general are not among the
> statements that were checked"), and the remark's lines 7–8 point exactly
> here: "…resolving the so-called Generalized Riemann Hypothesis, and I
> expect, with more time, the Extended Riemann Hypothesis too" — ERH being
> GRH for the Hecke L-functions of number fields. **The open neighbour of the
> AC result in the CM direction is a Hecke L-function GRH, not a GL(2)
> phenomenon: the GL(2) object "newform of E₀" is automorphically induced from
> GL(1) over K₀, and its L-function is literally L(ψ, s).**

---

## 3. THE DEGENERATION TABLE

Three columns. **Dirichlet GL₁/Q**: what the Lean tree proves (file:line —
quoted from an earlier archive review (omitted), whose pointers were byte-verified
against the sha256-verified tree 9631b4f0…244e; the available environment holds no Lean
tree, so these are inherited, not re-verified here). **CM bottom = ψ over
K₀**: what degenerates; what is a THEOREM (citation with page); what is
MISSING. **11a1 non-CM GL₂**: the earlier study's Claim A/B/C gaps (`evidence/
port-analysis.md` §5, §2.3, §3.2, §4).

| # | Ingredient | Dirichlet GL₁/Q (Lean tree) | CM bottom = Hecke ψ over K₀ | 11a1 non-CM GL₂ (earlier study) |
|---|---|---|---|---|
| 1 | **Green** (function-field labeling) | `GLq.Green`: degree-d primes of F_g[T] label the cuspidal characters, τ injective on primes, τP1 = ∏_{i<d}(g^i−1); `LabelDatum.lean:108-112`; proved `GreenCuspidalCharsByRegularCharsProof.lean:137` via `SumRangeEqRoots.lean:225`; consumed `ShapeWin.lean:48` (link_irr) and in VWin's automorphic route | **UNCHANGED — bottom-agnostic.** Green quantifies over finite fields F_g; no ψ-dependence. No CM-specific work, no obstruction. The Stepanov/Green multiplicity model is shared by every port. | Same — no obstruction (archive review). |
| 2 | **VWin/VVle** (Vandiver-weakening, Sha bounds) | `VWin := ∀ψ, VWinAt ψ 401` (`ExistsPageN.lean:44-49`); `VVle` = Sha-length finiteness + ∑ℓ log ℓ·shaLen ≤ √(e^{x^ε}) over chi-fields (`ExistsPageN.lean:12-17`; `shaLen` = ℤ_ℓ-length of Sha of Kummer H¹, `GaloisCohomology/Statement.lean:75-78`); proved from Row0b (`VwinOfRow.lean:4-5`) or counts (`JointWinOfCounts.lean:30-33`, ThmBab 401) | Chi-fields become **ray-class fields of the CM host E ⊇ K₀** (fields cut out by Hecke characters of E). Input = class-group/Sha ℓ-part bounds over CM ray-class towers at depth ⌊x^{Ct}⌋ — a Vandiver-type statement over CM fields: **MISSING (open)**. *Closer to the literature than 11a1:* (i) the ℓ-adic attachment at rank 1 is classical (algebraic Hecke character ↔ 1-dim ℓ-adic rep with Hodge–Tate weights — Weil/Serre; no modularity input); (ii) the relevant Iwasawa theory is theorem-shaped: main conjectures for imaginary quadratic fields (Rubin; Coates–Wiles — the notes' Thm 10.1: "If L(ψ̄,1) ≠ 0 then E(K) is finite", PDF p. 47 of rubin-cm.pdf). | **Claim C** (port-analysis §5(iv)): Bloch–Kato Selmer growth for twists of ρ_f in the anticyclotomic tower; Bloch–Kato itself open; positive µ-invariants the live refutation; ℓ = 11 exceptional-zero risk. |
| 3 | **Host existence** | `HostRaw`: CM field E ⊂ Q(ζ_{QS·q·d}), cyclotomic Artin map `art` with art_spec, 2^{e+2} \| QS, root-discriminant bounds (`ConjEMemHostFIff.lean:12-47`); `HostExW` (`ThinScalesIffHostBound.lean:120-123`); built from Artin reciprocity + Siegel–Weil + Casselman–Wallach (`NonemptyHypsOfAllRows.lean:14`, `LinkedBundlesOfCasselmanWallach.lean:52`) | Host = CM field E ⊇ K₀ with its 2-power ray-class tower. **Class field theory over number fields is uniform (THEOREM)** — ray class fields and global Artin reciprocity over E exist with the same formal properties. The quantitative `HostGood` conditions (2^{e+2}-tower, splitting of odd primes, rd-bounds) need re-derivation over E: **plausible, NOT done (MISSING)**. The tree's Row0b role (attachment proved *from* the theta lift) is replaced by the classical Hecke-character ↔ ℓ-adic correspondence: **THEOREM, strictly easier than 11a1.** | Host construction unproven; definite-U(2) descent has a citation gap (port-analysis §1(b)); modularity of tower lifts needed. |
| 4 | **Character box** (KerChi/TwistForm: μ_j = ψ^k·χ_q^i·χ_d^j) | `TwistForm.lean:9-17`: every tower Hecke character trivial on A₀ is ψ^k·χ_q^i·χ_d^j; `KerChi` = Artin-kernel intersection; pigeonhole on the 2-power tower `OrdGrp = (ZMod 2^{s+2})^×/⟨−1⟩` (`BehrendSets/Statement.lean:3`); 401 = 1+400 arithmetic `WinPairs.lean:74-81` | Box over **ray class groups of E/K₀**: μ_j = Hecke characters with finite-order part in ⟨μ₀⟩×(two quadratic Hecke characters). Group theory ports (2-power ray class quotients have the same (Z/2^{s+2})^×-shape). Prime-ideal supply in a fixed ray class = **THEOREM** (prime ideal theorem for ray classes, Hecke/Landau). **MISSING: the Behrend-quantitative window** — ≥ x^{cε} characters of conductor ~ x^{2+8ε} in the epsilon-compatible class; identical in shape to 11a1's gap (bottom-agnostic counting). Sign bookkeeping = Yang's local condition (0.6)/HKS dichotomy — explicit local ε-factors (Tate's thesis). | `VWin^f` supply (port-analysis §4.2): anticyclotomic μ with L^alg(½, f⊗μ) an ℓ-adic unit + divisibility — **not established**; Claim B constrains the class at 11 and ℓ. |
| 5 | **Tower construction** (iterated lifts π ↦ π⊞μ_j[t], m ~ √X) | `kerOp w K f`, `chainOp w K m` (`ThetaLiftIndependence/Statement.lean:10,24`); automorphic realization `SpectrumTieAt` + `KappaDegreeStatement` (`DefiniteFormInstances.lean:83,45`); rank growth R.nV per level | The tower of a GL₁-type bottom = **iterated theta series with characters** (theta series of hermitian lattices of growing rank with data ψ⊗μ₁⊗…). Automorphy **THEOREM** — Hecke's theta series; the archetype in print is Gross–Zagier, Invent. 84 (1986), §5, journal **p. 229**, (5.2): "define the theta-series … This series defines a modular form of weight 1 on Γ₁(D), with character (Z/DZ)^× → {±1} associated to the quadratic extension K/Q". One-step lift nonvanishing criterion: **THEOREM** — Yang Thm 0.4 (= Rogawski): θ(η,α) ≠ 0 ⟺ local conditions (0.6) ∧ L(½, χη̃) ≠ 0. Level growth = conductor arithmetic of ray-class characters: elementary. **MISSING:** only the m-fold packaging (as in the Dirichlet tree). | JL transfer + definite-U(2) descent + lift existence at growing rank with conductor control — representation-theoretic gaps, citation gaps (port-analysis §1–2). |
| 6 | **ChainInt divisibility** (∏D_j) | `ChainInt` (`Statement.lean:40`): kernel entries ∈ S ⇒ ∏_{j<m} D_j · (chainOp … f) ∈ S — the m-fold divisibility; cost model `perBound` (∝ m³, `PeriodLowerBounds.lean:14`), `LinkN_at`/etaSum level-growth (`GlobalTheoremInputs.lean:40-43`) | The divisibility slot is **the input the AC proof itself uses for CM** — remark item 2 (lines 110–111): "D_p ≡ 0 on a CM curve for p inert in K, D the invariant derivation, and D_a·θ(0)·Ω_a is divisible by p^{a_p + a_{p³} + ⋯ − O(log a)}". Periods of E₀ = Chowla–Selberg periods: the formula is a **THEOREM** (Chowla–Selberg; Gross, Invent. 45 (1978) 193–212 — bibliographic, PDF not obtained); the Hecke-L-value/period arithmetic is in print: Rubin notes Thm 7.17 (PDF p. 35): (d/dz)^k log Λ_{L,𝔞}|₀ = 12(−1)^{k−1}(k−1)!·𝔣^k(N𝔞 − ψ(𝔞)^k)Ω^{−k}L_𝔣(ψ̄^k, k). **MISSING:** the exact exponent statement of item 2 (not located in print) and its m-fold version (item 10, "sufficient lower bound on divisibility of the m-fold iterated lift" — open for BOTH ports). | (D1)/(D2) known at m = 1 (Hida periods; Vatsal, Duke 116 (2003) Thms 1.1/1.2); **(D3)/(D4) open, no literature**; ℓ = 11 exceptional zero (port-analysis §3.2). |
| 7 | **Period identity** (BesselId/seesaw/Rallis) | `BesselId` (`GlobalTheoremInputs.lean:65`): `Bu u φ F = a·besS u (Uφ)(VF)` — "the period of the iterated lift is a Bessel period independent of the Hecke characters, Rallis" (remark item 12); seesaw `KerAdjoint` (`Statement.lean:29`) | **m = 1: THEOREM — Yang, Crelle 485 (1997), Theorem 0.3 (Main Formula), pp. 27–28** (author PDF thetashort.pdf pp. 3–4; verbatim quote in §7). m = 1 positivity: Yang Thm 0.1 (PDF p. 2): L(½, χ) ≥ 0 for CM χ — the W^{(1)} ≥ 0 analog. Companions: Tunnell, Invent. 72 (1983) 323–334 (bibliographic; PDF not obtained); Gross–Zagier Thm (6.3), journal **p. 230** (heights = Rankin derivatives), combined with Waldspurger on **p. 231**. **m = 2: an iteration of one-step theorems — NOT published as a closed formula (MISSING as a citable theorem; my assembly, §4).** | m = 1 proved (Waldspurger 1985 / GGP–Zhang: |P_D|² = c·L(½, f⊗μ)/L(1, Ad)); **m ≥ 2: the period is L(½, f × Θ(μ₁⊠μ₂)) — Rankin–Selberg central value, no Bessel-period identity known** (port-analysis §2.2: "the port's shape survives m = 1 and deforms at m ≥ 2"). |
| 8 | **Normalization** (WeilFinite Gauss identity \|τ\|² = cond) | `WeilFinite` (`StatementTheta.lean:39`): (weilS)² = gsum Q/√\|D\| · reflection, Plancherel ∑‖weilS f‖² = ∑‖f‖²; for primitive μ: \|τ(μ)\|² = cond — the exact cancellation (remark item 5's footnote, line 134: "Gauss sum cancellation replaced by iterated Parseval") | **SURVIVES.** For primitive ray-class characters of K₀: \|τ(μ)\|² = N(𝔣_μ) (times the fixed field constant \|D_{K₀}\| = 4 in the inverse-different normalization — the *exactness* is the point; classical evaluation, Hecke/Weil). **ANCHOR-VERIFIED** (cm_anchor.py block E): \|τ(μ)\|² = 5^k exactly, 𝔣 = (2+i)^k, k = 2…5; k = 1 impossible (Cl((2+i)) trivial: Z[i]^× ↠ (Z/5)^×); Dirichlet mirror \|τ(χ)\|² = q for q = 3,5,7,11,13. | **NO ANALOG.** The m ≥ 2 normalization is the Rankin–Selberg conductor scale C(μ⃗)^{1/4} with no exact identity — **the core of Claim A** (port-analysis §5(i)). |
| 9 | **Landau/oscillation step** | `zeroFreeOn_of_tiedWin_cyc` (`TopWin.lean:90-93`): windowed Gm ≤ x^{1/2+O(ε)} ⇒ zero-free; `LandauWinAt`/`FormB` (`Window.lean:24-33`); `zero_free_of_Chebyshev_growth` (`Landau.lean:538`); the tree carries a `DedekindLFunctions/LandauTheorems` namespace; W-sums `Gm`/`gChi` = Weil–Guinand sums (`ExplicitFormulaErrorOfHostConditions.lean:38`, `Analytic.lean:14-24`) | The window→zero-free conversion is L-function-agnostic (explicit formula + Chebyshev windows). The W-sums must be built from **Hecke coefficients** a_𝔭 over prime ideals — the explicit formula for Hecke L-functions is **CLASSICAL (Hecke 1918/1920; cf. Milne's Tate notes §1, p. 4)**. MISSING: only the rewrite of the tree's Dirichlet-specific `Formalism/VW` layer for Hecke Euler products — formal work, **no known obstruction**. | Same shape; the GL(2) ψ_E-equivalence is folklore-with-standard-proof (unverified citation); port-analysis §5(v): "no obstruction". |
| 10 | **2/3-vs-1/2 la = 3/2 budget** | `plugWin … (la := 3/2)` (`EveryCharacter.lean:8`); `Windows la = ∀y, ∃Y≥y, ∀x∈[Y, Y^la], x ∈ Win` (`FamCore.lean:155-156`); remark item 14 (lines 164–166): "cost of each lift, showing that one would stop at 2/3 a priori … need for 'division'" | Budget arithmetic **identical** (bottom-agnostic). The **currency differs**: the CM port pays for each unit of division with an exact Gauss factor — normalization ≈ (∏_j N𝔣_j)^{1/2}·\|D\|^{m/2}-type, degree 1/2 per character in the conductor — **the same price structure as the Dirichlet proof** (row 8). So the 2/3 → 1/2 purchase is priced like Dirichlet. | **No currency — Claim A**: C(μ⃗) ≈ N^m∏c_j² ≫ x^{4m} vs von Mangoldt length X; convexity-quality input cannot sustain the chain; the required factor is Lindelöf/GRH-strength (port-analysis §5(i), §6 Goal 2). |

---

## 4. The acid test at m = 1 and m = 2 (CM column, ψ in place of f)

Mirrors port-analysis §2.3 (the Dirichlet case) line for line.

**m = 1 (THEOREM, in print).** Take the bottom character to be the unitary
avatar of ψ (a character of the idele class group of K₀ with infinity type 1)
and μ a ray-class character of K₀ (the tower's first auxiliary character).
Yang's Theorem 0.3, instantiated with E/F := K₀/Q (a CM extension in his
setting: "Let E be a CM field with F being its totally real subfield" — Thm
2.5/2.6), χ := the ψ-avatar normalized so χ\|_{A_Q^×} = ε_{K₀/Q}, and η := the
norm-one-torus character cut out by μ, gives

  **L(½, ψ·μ) / L(1, ε_{K₀/Q}) = c · ⟨θ_φ(η), θ_φ(η)⟩**,  c > 0 explicit
  (Yang (0.8); the lift θ_φ(η) is itself a character of the norm-one torus by
  his (2.15): "θφ(η)(g₀) = η(g₀)θφ(η)(1)").

Normalization factors, each named: (i) **c = meas([E¹])·Tam(E¹)·c(0)/2-type
constants** (Yang Thm 1.11 / Thm 2.6: c(s) = ∏_{v∈S₁}(1+q_v^{−2s−1})^{−1}·
∏_{v∈S₂}q_v^{−n_v}(1−q_v^{−1})^{−1}(1−q_v^{−2s−1})^{−1} over the inert/split
ramified places of μ) — **Euler-type factors of exact size, μ-dependent only
through the finitely many ramified places of μ, each of exact conductor
size**; (ii) **L(1, ε_{K₀/Q})** — a fixed field constant (class number
formula); (iii) the **Gauss sums of μ** in the local zeta integrals — each of
exact size (N𝔣_μ·\|D\|)^{1/2} (row 8, anchor-verified mechanism). The
μ-dependence sits only in the central Hecke L-value L(½, ψ·μ) and exact
conductor data. This is precisely the shape the tree demands (`BesselId`:
period = a(u)·(fixed functional)), and it is *published*.

**m = 2 (iteration of theorems; NOT a located closed formula — flagged as my
assembly).** The 2-fold period 𝔓(μ₁,μ₂) :=
⟨θ_{μ₂}(θ_{μ₁}(ψ)), θ_{μ₂}(θ_{μ₁}(ψ))⟩. Applying the seesaw/doubling identity
(Yang (2.17), the Rallis inner product for the dual pair, valid "for general
quadratic extensions" by his Theorem 2.15) at the second stage, then at the
first:

  𝔓(μ₁,μ₂) = (exact local constants at the μ₂-stage) · L(½, ψ·μ₁·μ₂-structure)
  = (products of one-step constants) · [GL₁-type central Hecke L-values],

with normalization = **product of the one-step Gauss factors** τ(μ₁)τ(μ₂),
each exactly of size (N𝔣_j·\|D\|)^{1/2} — the conductors multiply, the Gauss
normalizations cancel exactly, the *functional* is independent of the μ's.
**Contrast with 11a1 (port-analysis §2.3):** there the m = 2 period is
L(½, f × Θ(μ₁⊠μ₂)) — a GL₂×GL(2+…)-Rankin–Selberg central value whose
normalization is NOT a Gauss identity and whose conductor C(μ⃗) is beyond
convexity control (Claim A). **Status honestly: the m = 2 CM identity as
written is a composition of published one-step theorems (Yang Thm 2.15 at each
stage; GZ (5.2)-type automorphy for the lifted theta series), not a theorem I
can cite as a closed formula — I did not find "iterated Rallis/Yang" in
print.** The essential degeneration claim — every L-value in the CM tower is
a Hecke (GL₁-type) L-value, so every normalization factor is finite Gauss
data — is exactly what survives and what fails for 11a1.

---

## 5. The diagnostic verdict (falsifiable)

**The two hypotheses.**
- **(H1)** The CM port closes through m ≥ 2 (all steps available, or
  plausibly available, from published results) while the 11a1 port does not ⇒
  the obstruction for 11a1 is localized to the GL(2) normalization (Claim A).
- **(H2)** The CM port ALSO breaks before the chain closes (at the
  quantitative Behrend supply or the Vandiver input) ⇒ the obstruction is not
  GL(2)-specific.

**What the table says, row by row.** The rows where the 11a1 port breaks and
the CM port does not: **rows 5, 7, 8, 10** (tower representation theory —
classical theta series vs unproven lifts; period identity — Yang Thm 0.3 at
m = 1 in print vs nothing at m ≥ 2; normalization — exact Hecke Gauss
identity, anchor-verified, vs no analog; budget currency — conductor-degree-
1/2 pricing vs C(μ⃗)^{1/4+δ} with no identity) and **row 6 at m = 1** (the CM
divisibility is the AC proof's own input, item 2, with Chowla–Selberg +
Rubin's elliptic-units L-value arithmetic in print; 11a1 has only
Vatsal-type valuation control). The rows where the CM port does NOT close:
**row 2** (Vandiver-analog over CM ray-class towers — open, though
main-conjecture-adjacent and rank-1-attachment-classical) and **row 4** (the
Behrend-quantitative window — open). **Both of these are bottom-agnostic:
they are the same inputs the 11a1 port needs** (Claim C; VWin^f supply) — the
CM column breaks there *identically, not earlier*.

**Verdict: the evidence supports H1, with a qualification that must be stated.**
The GL(2)-specific gaps of the 11a1 port (Claim A: rows 7/8/10 at m ≥ 2, and
the m ≥ 2 layer of row 6) have CM counterparts that are theorems (m = 1 in
print, Yang Thm 0.3), iterations of theorems (m = 2, §4 — not packaged in
print), or the AC proof's own CM input (Chowla–Selberg divisibility, item 2).
The CM port's own breaks are at exactly the two bottom-agnostic inputs
(Behrend supply, Vandiver/Sha), which cannot localize the 11a1 obstruction
anywhere but the GL(2) normalization. So: **if the AC mechanism ever extends
beyond Dirichlet, the natural first target is the CM/Hecke case, and the
mechanism's GL(2)-specific obstruction is Claim A — the loss of the exact
Gauss cancellation |τ|² = cond, which the CM case retains (anchor: rows 8).**

**The qualification.** "Closes through m ≥ 2" is too strong as written: the
m-fold iterated period identity with exact constants is not in print (§4), the
m-fold divisibility lower bound is item 10 — open for the Dirichlet proof
itself — and the two bottom-agnostic inputs are open. And the diagnostic
tests the MECHANISM, not a proof: the AC theorem covers Dirichlet L-functions
only (Sutherland, verbatim above), ERH is "expected with more time" (remark
lines 7–8), and no assembly on this page proves GRH for L(ψ,s) or any Hecke
L-function.

**What would decide H1 vs H2 (falsifiable tests).**
1. **Prove or refute the m-fold iterated Yang/Rallis identity for GL₁-type
   towers with exact constants** (packaging of published one-step theorems).
   If the constants do NOT compose exactly (e.g. a tower-conductor factor
   survives with non-Gauss size), H2 gains a CM-specific break at rows 7/8
   and the AC mechanism itself would need re-examination. *Cheap, decisive,
   not yet done.*
2. **Prove or refute the Behrend-quantitative supply** for ray-class
   characters of a fixed imaginary quadratic host in windows x^{2+8ε} with
   epsilon-class constraints. Failure ⇒ H2 confirmed in the strong sense: the
   obstruction is supply combinatorics, present even for GL₁-type bottoms.
3. **Prove or refute the Vandiver-analog** (Sha/class-group ℓ-part bounds over
   the ray-class tower at depth ⌊x^{401}⌋ vs budget √(e^{x^ε})). A
   contradiction (e.g. systematic positive µ-invariants/Sha growth in the
   tower) ⇒ H2 confirmed.
If 1–3 all hold, the AC template would yield GRH for L(ψ,s) — i.e. for the
L-functions of all CM elliptic curves over Q with CM by Q(i) — and 11a1 would
still be blocked by Claim A. That asymmetry IS the diagnostic's answer.

---

## 6. The sharp new question for the handoff

**Q. Is GRH for Hecke L-functions of imaginary quadratic fields the right next
target after the AC result, and what exactly does the AC mechanism need added
to cover them?**

**A. Yes as the first CM case of ERH (the remark's own next step, lines 7–8),
and the mechanism needs exactly four inputs added — two are packaging, two are
open mathematics:**

1. **The Hecke VW layer** [not speculative — classical]: replace the tree's
   Dirichlet Gm/gChi sums (`ExplicitFormulaErrorOfHostConditions.lean:38`,
   `Analytic.lean:14-24`) by prime-ideal explicit-formula sums with Hecke
   coefficients; the explicit formula for Hecke L-functions over number fields
   is classical (Hecke 1918/1920). The Landau window→zero-free conversion
   (row 9) is L-function-agnostic.
2. **The m-fold iterated theta/period identity with exact constants**
   [packaging of published one-step theorems; the exactness of the composed
   constants is mildly speculative]: iterate Yang Thm 0.3/2.15 along the
   rank-growing tower; the normalization factors are products of ray-class
   Gauss sums, each exactly (N𝔣·\|D\|)^{1/2} (anchor-verified at the
   mechanism level).
3. **The Behrend-quantitative supply** [speculation that it is true]: ≥
   x^{cε} ray-class characters of a fixed imaginary quadratic host in
   conductor windows ~x^{2+8ε}, in the epsilon-compatible class. The group
   combinatorics ports (row 4); the analytic density with window constraints
   is the open part — the same input the 11a1 port needs (identical, not
   CM-specific).
4. **The Vandiver-analog** [speculation]: ℓ-part bounds for
   class/Sha groups over the ray-class tower of the CM host, depth
   ⌊x^{Ct}⌋, total ℓ-weight ≤ √(e^{x^ε}). Closest literature: Iwasawa main
   conjectures for imaginary quadratic fields (Rubin) — but the required
   uniformity-in-the-tower is open.

Plus, at the divisibility slot: the remark's item 2 CM statement
(D_a·θ(0)·Ω_a divisible by p^{a_p + a_{p³} + ⋯ − O(log a)}) must be *proved*
(currently a remark-only claim; its ingredients — Chowla–Selberg, Rubin's
elliptic units — are theorems). **Scope statement if 1–4 held: every
nontrivial zero of L(ψ,s) lies on Re = 1/2 for algebraic Hecke characters of
imaginary quadratic fields — equivalently, GRH for the L-functions of CM
elliptic curves over Q. That is the honest boundary of what the mechanism
could cover in the CM direction, and it is exactly the first case of ERH
beyond Dirichlet — while 11a1 (non-CM GL₂) would still wait on Claim A.**

---

## 7. PDF-source review (quotes, pages, sha256, fetch dates — all fetched 2026-11-26)

- **alpo.ge/remark.pdf** → sources/remark.pdf, sha256
  `3fc97784b71ddd44ff8aa0a177e99622a1c61b13cfa843a0989ee4a7a0cfeb8d`, 4 pages.
  Quotes (remark.txt line numbers from pypdf extraction): lines 7–8: "…the
  so-called Generalized Riemann Hypothesis, and I expect, with more time, the
  Extended Riemann Hypothesis too." Item 2 (lines 110–111): "10/9/26: Dp ≡ 0
  on a CM curve for p inert in K, D the invariant derivation, and Da·θ(0) Ωa
  is divisible by p^{a_p + a_{p3} +···−O(log a)}." Item 5 (lines 119–134),
  including line 134: "Gauss sum cancellation replaced by iterated Parseval."
  Items 8–10 (lines 151–158): "Iterated theta lifts U(X0) → U(X1) → · · · →
  U(Xm) between totally definite unitary groups, π ↦ π ⊞ µj[t], wins
  multiplicity m. Time to take m like √X…"; "Norms of the lifts and level and
  cancellation of order-m terms with proven divisibility via Chowla-Selberg,
  Weyl, and Siegel mass."; "Sufficient lower bound on divisibility of the
  m-fold iterated lift." Item 12 (lines 161–162): "Seesaw: the period of the
  iterated lift is a Bessel period independent of the Hecke characters,
  Rallis." Item 14 (lines 164–166): "…cost of each lift, showing that one
  would stop at 2/3 a priori… need for 'division'." Item 17 (lines 173–174):
  "…fight for a significant weakening of Vandiver."
- **T. Yang, "Theta liftings and Hecke L-functions", J. reine angew. Math.
  485 (1997), 25–53** — author's PDF
  https://people.math.wisc.edu/~tonghaiyang/thetashort.pdf, sha256
  `589bb89da43d71d5c2a34a63b529056dc5b29c07821e8d7e0474d37b45129fdf`, 29 pp.
  (author pagination = journal pagination − 24). **Theorem 0.3 verbatim
  (author PDF pp. 3–4 = journal pp. 27–28):** "Theorem 0.3. (Main Formula)
  Assume the root number ϵ(1/2, χ̃η) = 1 and let α ∈ F*/N E* be the unique
  element such that (0.6) ϵ(1/2, (χ̃η)v, 1/2ψEv)(χ̃η)v(δ) = ϵv(α) holds for
  every place v of F. Then there is a function φ = ∏φv ∈ S(FA) satisfying
  (0.7) ⟨ωα,χ(g,1)φ, φ⟩ = Φη̄(i(g,1),0) for every g ∈ G(A). For any such
  function φ, one has (0.8) L(1/2, χ̃η)/L(1, ϵE/F) = c⟨θφ(η), θφ(η)⟩ for an
  explicit constant c > 0." Also Theorem 0.1 (PDF p. 2): L(½, χ) ≥ 0; Thm
  0.4 (Rogawski's criterion); Thm 2.15 (PDF p. 24, general quadratic
  extensions).
- **J. S. Milne, "The Work of John Tate"** (jmilne.org/math/xnotes/Tate.pdf),
  sha256 `1e21cdb21f222e8f8ad4a53fb4fa90c03c26b1aea13908a44f301c94e8241fcb`.
  §1, p. 4: "The L-series of Hecke characters are of fundamental importance.
  For example, Deuring (1953)³ showed that the L-series of an elliptic curve
  with complex multiplication is a product of two Hecke L-series." (footnote
  3: "Deuring, Max, Die Zetafunktion einer algebraischen Kurve vom Geschlechte
  Eins. Nachr. Akad. Wiss. Göttingen. 1953, 85–94.")
- **K. Rubin, "Elliptic curves with complex multiplication and the conjecture
  of Birch and Swinnerton-Dyer"** (Arizona SWC 1999,
  archive.math.arizona.edu/swc/aws/1999/99RubinCM.pdf), sha256
  `dcb99254ea3042d1f0c81d0cd2383399188954402b8453ce36ec988a5df3f1c5`, 68 pp.
  Theorem 5.15 (PDF p. 19) — the Hecke character ψ_E and its conductor
  properties; Corollary 5.16(iii) (PDF p. 20) — ψ(q) reduces to Frobenius;
  Theorem 7.17 (PDF p. 35) — Hecke L-values as k-fold periods of CM elliptic
  units; Theorem 10.1 (Coates–Wiles, PDF p. 47): "If L(ψ̄, 1) ≠ 0 then E(K)
  is finite."
- **B. Gross, D. Zagier, "Heegner points and derivatives of L-series",
  Invent. Math. 84 (1986), 225–320** (people.mpim-bonn.mpg.de/zagier/files/
  doi/10.1007/BF01388809/fulltext.pdf), sha256
  `8afee839cdc0e2056c6dcbe348e39c0a6aa27344125d8c3b80dd735f2e6d9521` —
  **identical to the previously inspected copy.**
  §5, journal p. 229, (5.2): "define the theta-series … This series defines a
  modular form of weight 1 on Γ₁(D)"; Theorem (6.3), journal p. 230 (heights =
  Rankin L-derivatives); p. 231: "We will combine Theorem (6.3) with a theorem
  of Waldspurger to obtain the following result…"
- **Sutherland's verification page** (math.mit.edu/~drew/grh/), HTML fetched
  2026-11-26, sha256
  `5b7b45f729ab5be13b7d3a127bb567612116f2530095e16f8c8e8e000005aad1`,
  "updated 2026-11-25 22:05 UTC. All checks have finished." Scope quote
  verbatim in the honesty header.
- **LMFDB**: search-page data for class 32.a (fetched 2026-11-26 via search):
  "32.a3 | 32.a | 2⁵ | 0 | Z/2Z⊕Z/2Z | −4 | y²=x³−x". The individual curve
  page is behind a browser check from the available environment; **all LMFDB data used
  (equation, conductor, rank, torsion, CM disc −4) is re-verified by
  cm_anchor.py**, so nothing load-bearing rests on the blocked fetch.
- **Deuring I–IV (1953–1957)**: bibliographic only (two independent reference
  lists cross-checked); scans not fetchable from the available environment.
- **Tunnell, Invent. 72 (1983) 323–334** (EUDML doc 143024): bibliographic
  only — PDF inaccessible (Rutgers mirror 403 to the available environment; GDZ serves a
  JS app only). No page-verified quote; cited for the weight-3/2 coefficient
  criterion (the classical CM instance of the period identity).
- **Gross, "On the periods of abelian integrals and a formula of Chowla and
  Selberg", Invent. 45 (1978) 193–212** (EUDML doc 142544): bibliographic
  only (GDZ JS app; academia.edu copy requires login). No page-verified
  quote.

## 8. Honest limits (what I could NOT verify)

1. **No Lean tree in the available environment.** Every Lean file:line in the Dirichlet
   column is inherited from an earlier archive review (omitted) (byte-verified
   there against sha256 9631b4f0…244e). I re-read that page today but did not
   re-verify the pointers against the tree.
2. **The m = 2 / m-fold CM period identity is my assembly** of published
   one-step theorems (Yang Thm 2.15; GZ (5.2)-type automorphy), not a located
   closed formula — the single most important caveat on H1.
3. **The remark's item 2 CM divisibility exponent** (p^{a_p+a_{p³}+…−O(log a)})
   is stated only in the remark; I located the ingredients (Chowla–Selberg;
   Rubin's elliptic-units L-value arithmetic, Thm 7.17) but not the statement
   in print.
4. **Silverman AT II / Tunnell / Gross 1978 / Deuring originals**: not
   fetchable; cited bibliographically, no page-verified quotes.
5. **LMFDB's curve page** blocked (browser check); data re-verified by the
   anchor instead.
6. **The H1 verdict is an argument from the table** (§5), not a theorem: it
   rests on the row-by-row reading and on the flagged assembly in §4. The
   AC theorem covers Dirichlet only; ERH is expected, not established; the
   diagnostic tests the mechanism.
7. The 27a1 (CM by Z[ω]) variant is not treated; the congruence
   characterization of ψ for j = 0 (conductor (3), the character
   ψ(𝔞) = unique generator ≡ 1 mod (3) of Z[ω]… would need its own anchor;
   the table's structure is independent of this choice.

**Rerun the anchor**: `python3 src/cm_anchor.py` →
exit 0, last line `CM-DIAG ANCHOR OK: 167/167 primes match, psi-values
correct` (deterministic; byte-identical on re-run, checked twice).
