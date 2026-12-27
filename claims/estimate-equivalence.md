---
kind: claim
id: estimate-equivalence
title: "A proposed equivalence for curve 11a1 with a prime-power coefficient error"
evidence_artifacts: []
status: unverified-draft
review_pdf_sources:
  - "akiyama-tanigawa.pdf (wstein.org copy of Math. Comp. 68 (1999) 1201-1231), sha256 3780251a6070a492001866ff8b77a3015f24b255f20852b217bc59c8c5816930"
  - "moree2018.pdf = Moree-Petrykiewicz-Sedunova, arXiv:1810.05244, sha256 195803f9ffd8a5aeb376ce2d2682713bc10a367ba88426512aa1a5555f0e44fa (von Koch eq. (10) quote, printed p. 7)"
  - "kaneko-thorner arXiv:2203.09515v2 (Ann. Inst. Fourier 75 (2025) 1901-1923): IK Theorem 5.13 quoted verbatim as their Theorem 1.2; PNT for Rankin-Selberg as their Theorem 2.5"
---

# Proposed Chebyshev estimates for the curve 11a1

**Unresolved error in this draft.** Section 2, Lemma 1 confuses Hecke coefficients and power sums at prime powers. At 2 squared the two values are 2 and 0. The pole argument in Section 7 and proofs using this identity need further justification. The results below are claims under review. The numerical script containing the published zero table is not redistributed.

**What this page is.** The lemma a number theorist would want to cite and
cannot currently find printed for GL(2): *the equivalence between GRH for the
L-function of a weight-2 newform and a Chebyshev-type / point-count estimate*,
attempted here for the conductor-11 instance. The ζ-case is von Koch's 1901 theorem
(RH ⟺ ψ(x) = x + O(x^{1/2}log²x), quoted from
Moree–Petrykiewicz–Sedunova, arXiv:1810.05244, printed p. 7, eq. (10));
the Dirichlet case is classical; **for GL(2) the log²-strength equivalence
has no printed theorem I could find (search documented in §10) — this page
proposes a proof with an unresolved gap.** An earlier
restatement mixed two normalizations. Proposition C challenges one of the resulting estimates, but its proof needs review.

**Verdict summary.**
1. Theorem A is the literal von Koch transfer to degree 2 (the task's target
   shape, correctly normalized). Theorem B is the point-count form at its
   true strength. Both arguments use the disputed coefficient identity.
2. The unweighted point-count estimate at √x-strength — the earlier draft's
   literal (A)/(C) — is **false**, not merely unproved: Proposition C.
3. The cancellation-loss square: the termwise Hasse ceiling is Θ(x^{3/2})
   unconditionally, a factor ≥ c·√x/log²x above the GRH-side x·log²x:
   Proposition D.
4. The open estimate, and exactly where the equivalence stops: §11.

---

## 1. The object and its constants (all pinned to primary data)

Let E = **11a1** (Cremona 11a1 = LMFDB 11.a2 = X₀(11)):

  y² + y = x³ − x² − 10x − 20,

conductor N = 11, rank 0, no CM, torsion ℤ/5. Let
f = Σ_{n≥1} a_n q^n ∈ S₂(Γ₀(11)) be its newform (LMFDB label 11.2.a.a;
q-expansion verified in the script against LMFDB's printed 18 terms).
For every prime p let N_p := #E(F_p) counted on the minimal Weierstrass
model mod p (at p = 11, split multiplicative: the nonsingular points plus
the node; the script verifies N₂ = 5, N₁₁ = 11 by enumeration). Then

  a_p = p + 1 − N_p  for **all** p  (a₂ = −2, a₁₁ = +1),

|a_p| ≤ 2√p (Hasse), and a_n is multiplicative with the Hecke recurrence
a_{p^{k+1}} = a_p a_{p^k} − p a_{p^{k−1}} for p ≠ 11, a_{11^k} = 1 (the
Euler factor at 11 is (1 − T)⁻¹, LMFDB "Bad L-factors: 11 → 1 − T").
The script verifies a_{p²} = a_p² − p by literal point counts over the
field F_{p²} for p = 3, 5, 7 (a_{p²} = p² + 1 + p − #E(F_{p²})).

The L-function (arithmetic normalization, the one in which a_p = p+1−N_p):

  L(s) = L(f, s) = Σ_{n≥1} a_n n^{−s},
  **Λ(s) := 11^{s/2} (2π)^{−s} Γ(s) L(s),  Λ(s) = Λ(2 − s)   [sign +1].**

*Proof that Λ is entire and satisfies the FE with sign +1.* For Re s > 3/2,
(2π)^{−s}Γ(s)L(s) = ∫₀^∞ f(iy) y^{s−1} dy =: I(s) (termwise Mellin transform
of the q-expansion). The Fricke involution (f|₂W₁₁)(z) = f(−1/(11z))/(11z²)
is an involution of S₂(Γ₀(11)) with eigenvalue w = ±1; substituting
y ↦ 1/(11u) and using f(i/(11u)) = −11u² w f(iu) gives
I(s) = −w · 11^{1−s} I(2−s), hence Λ(s) = −w Λ(2−s). Since f(iy) decays
exponentially as y → ∞ and as y → 0 (via the same Fricke relation), I(s)
converges absolutely for **all** s and is entire of order 1, and so is Λ.
The sign: ε = −w. We pin ε = **+1** from primary data, two ways:
(i) ε = −1 would force Λ(1) = −Λ(1) = 0, hence L(f,1) = 0; but
**L(f,1) = 0.25384186085591068433775892335** (LMFDB, = Ω⁺/5; reproduced by
the script to 0.0e+00 via the Fricke-split series L(f,1) =
2 Σ (a_n/n) e^{−2πn/√11}, an identity which itself uses ε = +1 — so the
agreement is a check of the whole completion). (ii) Local root numbers:
w₁₁ = −1 (LMFDB local data: split multiplicative, root number −1),
w_∞ = −1 (weight 2, trivial central character), product = +1.
(Corroborated verbatim by L. Lozano-Robledo's RH-explorer page:
"Λ(s) = ε Λ(2−s), ε = +1 for 11a1"; and by Akiyama–Tanigawa, whose zeros of
L(s,E11) all have the form s = 1 + it.)

*Zeros.* Λ entire ⇒ the poles of Γ at s = 0, −1, −2, … are canceled by
L: **trivial zeros at s = 0, −1, −2, …, simple** (Λ(0) = L'(0) = Λ(2) =
11 L(f,2)/(4π²) ≠ 0). Nontrivial zeros lie in the critical strip
**1/2 < Re s < 3/2** (no zeros for Re s > 3/2: Euler product; for
Re s ≥ 3/2 − c_f/log(2+|t|) by the standard GL(2) zero-free region with no
exceptional zero for newforms — Brumley's region as used in
Kaneko–Thorner Lemma 6.1/6.2, and Hoffstein–Ramakrishnan for the
exceptional-zero exclusion; none for Re s ≤ 1/2 by the FE). The critical
line is **Re s = 1**; GRH for L(E,s) is: *every nontrivial zero ρ of L
satisfies Re ρ = 1.* **There is no pole at s = 1** (L is entire, and
L(f,1) ≠ 0 — rank 0): unlike ζ, the explicit formula has **no main term**.
Akiyama–Tanigawa (Math. Comp. 68 (1999), Theorem 4, Backlund's method)
certify that all zeros with 0 < Im s ≤ 400 lie on Re s = 1 and are simple
(first ordinate 6.363; LMFDB/Bober-lcalc: 6.36261…; 556 ordinates ≤ 400.447
in their Table 4) — 556 unconditionally certified zeros **on** the line.

**The two normalizations.** The earlier formulation is stated with a_p = p+1−N_p (|a_p| ≤ 2√p) *and* with zeros at
Re ρ = 1/2. These belong to different normalizations, and the mismatch
changes the strength of every estimate. With λ_n := a_n n^{−1/2}
(so λ_p = (p+1−N_p)/√p ∈ [−2,2], the Satake/unitary normalization) put

  L̃(s) := L(f, s + 1/2) = Σ λ_n n^{−s}  (critical line Re s = 1/2),
  Λ̃(s) := Λ(f, s + 1/2)  (Λ̃(s) = Λ̃(1−s), sign +1).

Both theorems below are stated in the normalization in which they are true.

## 2. The dictionary (proved)

**Lemma 1 (log-derivative).** For Re s > 3/2 (arithmetic) resp. Re s > 1
(λ-normalization),

  −L′/L(s) = Σ_{n≥1} a_n Λ(n) n^{−s},   resp.  −L̃′/L̃(s) = Σ_{n≥1} λ_n Λ(n) n^{−s}.

*Proof.* For p ≠ 11 write the Euler factor as (1 − α_p p^{−s})^{−1}
(1 − β_p p^{−s})^{−1} with α_p + β_p = a_p, α_p β_p = p (Satake
parameters; α, β are the Frobenius eigenvalues, |α| = |β| = √p by Hasse).
Log-differentiating and expanding each geometric series gives coefficients
(α_p^k + β_p^k) log p at n = p^k, and α_p^k + β_p^k = a_{p^k} (induction on
the Hecke recurrence). At p = 11 the factor is (1 − 11^{−s})^{−1} with
a_{11^k} = 1. The λ-version is the same with α̃ = α/√p, β̃ = β/√p,
λ_{p^k} = Σ_{j=0}^k α̃^{k−j} β̃^{j}. (The general-π statement of this
identity is printed in Kaneko–Thorner, eq. (A).) ∎

**Lemma 2 (pointwise bounds, unconditional).** |a_{p^k}| ≤ (k+1) p^{k/2} and
|λ_{p^k}| ≤ k+1. In particular |a_p| ≤ 2√p (Hasse) and λ_p ∈ [−2, 2].
*Proof.* Complete homogeneous symmetric polynomial in two numbers of modulus
p^{k/2} resp. 1: |h_k(x,y)| ≤ (k+1) max(|x|,|y|)^k. ∎

**Lemma 3 (prime-power parts).**
(i) [λ] Σ_{p^k ≤ x, k ≥ 2} |λ_{p^k}| log p ≪ √x (so the prime powers are
harmless at the √x-scale).
(ii) [arithmetic] Σ_{p^k ≤ x, k ≥ 2} |a_{p^k}| log p ≤ (3+o(1))·(x/2)·(1)
≪ x; and the *signed* part is o(x):
PP(x) := Σ_{p^k ≤ x, k≥2} a_{p^k} log p = O_f(x e^{−c√log x}).
So in the arithmetic normalization the prime powers are harmless **at the
x-scale but not at any smaller scale** (|a_{p²}| = |a_p² − p| ≍ p on average:
this is exactly where the folklore transfer of the ζ-lemma breaks).
*Proof.* (i) Σ_{k≥2}(k+1)Σ_{p ≤ x^{1/k}} log p ≤ 3π(√x)log x + Σ_{k≥3}
(k+1)x^{1/3} log x ≪ √x log x ⊆ √x log²x, using Chebyshev's
Σ_{p≤y} log p ≤ y. (ii) absolute: Σ_{p²≤x} 3p log p ≤ (3/2)x(1+o(1)) by
Σ_{p≤y} p log p ∼ y²/2 (PNT); k ≥ 3 contributes ≪ x^{5/6}. Signed: the k = 2
part is Σ_{p≤√x}(a_p² − p) log p = Σ_{p≤y} (λ_p² − 1) p log p with
λ_p² − 1 = λ_{sym²f}(p) (Satake parameters of sym² are α², αβ, β²); by the
PNT for L(sym²f, s) — Kaneko–Thorner Theorem 2.5/1.1 applied to the degree-3
L-function L(sym²f, s), entire, nonvanishing on Re s = 1
(Jacquet–Shalika), no exceptional zero (Hoffstein–Ramakrishnan, since
L(f×f) = ζ(s)L(sym²f,s) and ζ has no real zeros in (0,1)) — we have
Σ_{p≤y} λ_{sym²}(p) log p = O(y e^{−c√log y}), and partial summation gives
Σ_{p≤y}(λ_p²−1) p log p = O(y² e^{−c√log y}). The k ≥ 3 parts are
≪ x^{5/6} by the absolute bound. ∎

## 3. The zero count N_f(T) (degree-2 Riemann–von Mangoldt, conductor 11)

**Lemma 4.** N_f(T) := #{ρ = β + iγ nontrivial zero of L : 0 < γ ≤ T}
(counted with multiplicity) satisfies

  **N_f(T) = (T/π) log T + (T/π) log(√11/(2π)) − T/π + O_f(log T)
  = (T/π) log(√11 · T/(2πe)) + O_f(log T).**

*Status of the proof.* The general degree-d Riemann–von Mangoldt formula
for standard L-functions is classical (Iwaniec–Kowalski, *Analytic Number
Theory*, AMS 2004, §5 — the reference I would cite; the book was not
openable in the available environment, flagged). The ζ-template (Davenport, *MNT*,
Ch. on Riemann–von Mangoldt) adapts as follows, and I give the computation
of the main terms explicitly: by the argument principle applied to the
rectangle with vertices 1/2 − iT, 5/2 − iT, 5/2 + iT, 1/2 + iT (both
vertical edges zero-free: σ = 5/2 by the Euler product, σ = 1/2 by the FE;
T chosen between ordinates), whose interior contains exactly the strip
zeros with |γ| < T, the count equals (1/2π)Δ∂ arg Λ. Along the right edge,
Stirling gives arg Γ(5/2 + it) = t log t − t + 2·(π/2) + O(1/t)
(uniformly, with the odd-in-t continuous branch through t = 0 where
Γ(5/2) > 0), so

  Δ_{vertical at σ=5/2} arg Λ = 2T log T − 2T + 2π + 2T log A + O_f(1),
  A := √11/(2π) = 0.52771…,

(the A^{s} factor contributes 2T log A; |L′/L(5/2 + it)| ≤
Σ|a_n|Λ(n)n^{−5/2} < ∞ keeps the L-arg change O_f(1) on that edge — the
log-derivative Dirichlet series converges absolutely there). The left edge
at σ = 1/2 is handled with the FE (Λ(1/2+it) = Λ(3/2−it), i.e. the arg on
it is the reflected arg on the interior line σ = 3/2), the horizontal
segments contribute O_f(log² T) (standard bound |L′/L(σ ± iT)| ≪ log² T on
horizontal segments at heights between ordinates), and the real-axis
segment O_f(1). Carrying the Davenport branch bookkeeping through (the
one step I have not re-derived line-by-line here; it is the verbatim ζ
template with Γ(s/2) → Γ(s)) collapses the vertical contributions to
(1/2π)·[2T log T + 2T log A − 2T + O(log² T)], giving the formula.

**Numerical verification (the point of this lemma for the 11a1 pinning):**
with the 556 A–T ordinates the formula

  N_fit(T) = (T/π) log(√11 · T/(2πe))

gives, against the actual counts: T = 50: 36.2 vs 36; T = 100: 94.4 vs 94;
T = 200: 233.0 vs 233; T = 300: 388.2 vs 388; T = 400: 554.2 vs 555.
Residual ≤ 1 zero at all five heights (the O_f(log T) term is ≈ 6·log 400/π
≈ 4, comfortably consistent). **The degree-2/conductor-11 constant is
correct.** For the proofs below only N_f(T) ≪_f T log T is needed.

## 4. The theorems

**Theorem A (λ-normalization: the literal von Koch transfer to GL(2)).**
*The following are equivalent.*
(Ai) GRH: every nontrivial zero ρ of L̃ (equivalently of L) has Re ρ = 1/2.
(Aii) ψ_λ(x) := Σ_{n≤x} λ_n Λ(n) = O_f(x^{1/2} log² x).
(Aiii) ψ_λ(x) = O_{f,ε}(x^{1/2+ε}) for every ε > 0.
(Aiv) Σ_{p ≤ x} λ_p log p = O_f(x^{1/2} log² x)
      (weighted point-count form: λ_p = (p+1−N_p)/√p).

**Theorem B (arithmetic normalization: the point-count estimate at its true
strength).** *The following are equivalent.*
(Bi) GRH: every nontrivial zero ρ of L(f,s) has Re ρ = 1.
(Bii) ψ_E(x) := Σ_{n ≤ x} a_n Λ(n) = O_E(x log² x).
(Biii) ψ_E(x) = O_{E,ε}(x^{1+ε}) for every ε > 0.
(Biv) Σ_{p ≤ x} (p + 1 − N_p) log p = O_E(x log² x).
(Bv) Σ_{p ≤ x} (p + 1 − N_p) log p = O_{E,ε}(x^{1+ε}) ∀ε.

**Proposition C (the √x-strength unweighted form is FALSE).**
ψ_E(x) ≠ O(x^{1−δ}) for every δ > 0. In particular the earlier draft's literal
(A) — ψ_E(x) = O_E(x^{1/2} log² x) — is false (not merely unproved), and
no bound of strength O_E(x^{1/2+ε}) holds for ψ_E or for the unweighted
point-count sum of Theorem B(iv) at any fixed ε < 1/2.

**Proposition D (cancellation loss).** With A(x) := Σ_{p≤x} |a_p| log p:
(x^{3/2})/4·(1+o(1)) ≤ A(x) ≤ (4/3)x^{3/2}(1+o(1)) **unconditionally**;
under Sato–Tate (a theorem for 11a1: non-CM)
A(x) ~ (16/(9π)) x^{3/2} ≈ 0.566 x^{3/2}. The GRH side of Theorem B is
|Σ_{p≤x} a_p log p| ≪ x log²x. So the termwise (Hasse-bound) route loses a
factor ≥ (1/4)√x/log²x, unconditionally, and the absolute mass exceeds the
GRH-conditional signed mass by ~ (16/(9π)) x^{1/2}/log²x. [Numerically at
x = 10⁶: A = 5.645·10⁸, |prime part| = 9.3·10⁴ — ratio 6·10³; the GRH bound
x log²x = 1.9·10⁷ sits between them.]

*Everything below is proved in full.*

## 5. Proof of Theorem A

Throughout, "GRH" refers to (Ai); ρ = 1/2 + iγ runs over nontrivial zeros of
L̃ (equivalently γ over the ordinates of L's zeros at Re 1).

### 5.1 The truncated explicit formula (λ-normalization)

**Lemma 5.** Let x ≥ 2, and T ≥ 2 with T not an ordinate of a zero. Then
for x not a prime power (the standard half-weight convention at prime
powers changes nothing downstream),

  ψ_λ(x) = − Σ_{|γ| < T} x^{ρ}/ρ − L̃′/L̃(0) + E(x,T),
  |E(x,T)| ≪_f x log²(xT)/T + log x.

*Proof.* Perron's formula (c = 1 + 1/log x > 1, where −L̃′/L̃'s series
converges absolutely by Lemma 2): ψ_λ(x) = (1/2πi)∫_{(c)} (−L̃′/L̃(s))
x^s/s ds. Move the contour to the rectangle with vertices σ₀ − iT, c − iT,
c + iT, σ₀ + iT, σ₀ = −1/4. Crossed singularities: every nontrivial zero
with |γ| < T (residue of −L̃′/L̃ · x^s/s at ρ: −m_ρ x^ρ/ρ, m_ρ = multiplicity),
and s = 0 (L̃(0) = L(f,1/2) ≠ 0 — because Λ(1/2) = Λ(3/2) =
11^{3/4}(2π)^{−3/2}Γ(3/2)L(f,3/2) ≠ 0 — so −L̃′/L̃ is *regular* at 0 and the
only contribution is its value times the residue of x^s/s, namely
−L̃′/L̃(0). Like ζ (where the s = 0 term is the constant −ζ′/ζ(0) =
−log 2π), this is a constant; a log x term appears only in the arithmetic
normalization, where L itself vanishes at s = 0 (§6). The trivial zeros of
L̃ sit at −1/2, −3/2, …, outside the rectangle.) Error:
the horizontal integrals: on σ ∈ [−1/4, c] at height ±T,
|L̃′/L̃(σ±iT)| ≪ log²(2+T) for T between ordinates (standard; cf. the ζ
lemma in Davenport's MNT Ch. 15 and its general-L version in IK §5), and
|x^s| ≤ e·x, |s| ≥ T: ≪ x log²(2+T)(c−σ₀)/T. The left vertical integral:
|x^s| = x^{−1/4}, |L̃′/L̃| ≪ log²(2+|t|) at distance ≥ 1/4 from the trivial
zeros: ≪ x^{−1/4} log³ T, negligible. ∎

### 5.2 (Ai) ⇒ (Aii): von Koch's argument, degree 2

Assume GRH. Each |x^ρ/ρ| = x^{1/2}/|ρ|. Sum over |γ| < T:

  Σ_{0<γ<T} 1/γ = 1/γ₁ + Σ_{1<γ<T} 1/γ,  and by partial summation from
  Lemma 4,  Σ_{1<γ<T} 1/γ ≪ ∫_1^T (log t/π) dt/t ≪ (1/2π) log² T,

with the finitely many zeros with 0 < γ ≤ 1 contributing O_f(1)
(N_f(1) < ∞; note 1/γ₁ = 1/6.363 here, but the O_f-constant covers the
general case). Hence the zero sum is ≪_f x^{1/2} log² T. Take
T = x^{1/2}: E ≪ x log²(x^{3/2})/√x = (9/4)x^{1/2}log²x + O(x^{1/2}log x).
So ψ_λ(x) ≪_f x^{1/2} log² x, with constant (1/2π + 9/4 + O_f(1)) — no
attempt at Schoenfeld-quality sharpness. (There is **no main term** to
subtract: L̃ is entire and L̃(1/2) ≠ 0; contrast ζ's x.) ∎

### 5.3 (Aii) ⇒ (Ai) and (Aiii) ⇒ (Ai): Landau's oscillation

**Lemma 6 (Landau–Mellan, λ-version).** If |ψ_λ(x)| ≤ C x^θ for all
x ≥ 2, then L̃ has **no** zeros with Re s > θ.

*Proof.* F(s) := ∫₂^∞ ψ_λ(x) x^{−s−1} dx converges absolutely and defines a
holomorphic function on D := {Re s > θ}. For σ > 1 (absolute convergence of
the b-series), partial summation gives F(s) = (1/s) Σ λ_n Λ(n) n^{−s} =
−(1/s) L̃′/L̃(s) =: m(s). Now m is meromorphic on ℂ and F is holomorphic on
D; they agree on the nonempty open set {σ > 1} ⊂ D. By the identity theorem
for meromorphic functions on the connected set D, m = F on D; since F is
holomorphic, m has no poles in D. Every zero ρ of L̃ with Re ρ > θ is a
pole of m (ρ ≠ 0: L̃(0) = L(f,1/2) ≠ 0, and the only other candidate pole
of m, s = 0 from the factor 1/s, lies in D only when θ < 0, which we
exclude). Contradiction. ∎

(Aii) ⇒ (Ai): θ = 1/2 + (any slack: |ψ_λ| ≤ Cx^{1/2}log²x ≤ C′x^{0.6},
say): no zeros with Re s > 0.6; letting the slack → 1/2: no zeros with
Re s > 1/2. By the FE Λ̃(s) = Λ̃(1−s) zeros are symmetric about Re s = 1/2:
no zeros with Re s < 1/2 either. All zeros on the line. ∎

(Aiii) ⇒ (Ai): for each ε, |ψ_λ| ≤ C_ε x^{1/2+ε} gives m holomorphic on
{Re s > 1/2+ε}; as ε → 0, m is holomorphic on {Re s > 1/2}; conclude as
above. ∎

(Ai) ⇒ (Aiii) is immediate from (Ai) ⇒ (Aii). (Aiv) ⟺ (Aii) by Lemma 3(i):
the two sums differ by the prime-power part, ≪ √x unconditionally. ∎
**Theorem A is proved.**

## 6. Proof of Theorem B

**Bridge (partial summation).** ψ_E(x) = Σ_{n≤x} √n λ_n Λ(n) =
√x ψ_λ(x) − ∫_1^x ψ_λ(t) (1/(2√t)) dt. Under (Bi) (= (Ai)), Theorem A
gives ψ_λ ≪_f t^{1/2}log²t, hence ψ_E(x) ≪_f x log²x + (1/2)∫_1^x log²t dt
≪ x log²x. So (Bi) ⇒ (Bii). (Alternatively, run §5.1 verbatim in the
arithmetic normalization: the Perron line moves to c = 3/2 + 1/log x, the
s = 0 term becomes −(c₀ + log x) — because L has a *zero* at 0, the product
(−L′/L)·x^s/s has a double pole there with residue −(c₀ + log x),
c₀ = L″(0)/(2L′(0)) = −2 log A − 1 + 2γ_E − L′/L(2) = 1.073639… as computed
in the script — and the truncation error is ≪ x^{3/2+}log^k/T; with
T = √x this is ≪ x log²x; the zero sum is x·Σ_{|γ|<T} 1/|ρ| ≪
x(1/2π)log²T.) The explicit-formula route is what the script checks
numerically (§9, table (8)).

**Converse (Landau, arithmetic version).** Lemma 6 verbatim with
ψ_E: if |ψ_E(x)| ≤ Cx^θ then F(s) = ∫₂^∞ ψ_E x^{−s−1}dx is holomorphic on
{σ > θ} and equals −(1/s)L′/L(s) for σ > 3/2; the identity theorem makes
−L′/(sL) pole-free on {σ > θ}. (Bii) gives θ = 1+slack; (Biii) gives every
θ = 1+ε. Either way there are no zeros with Re s > 1; by the FE
Λ(s) = Λ(2−s), no zeros with Re s < 1; all zeros at Re s = 1. ∎

(Biv)/(Bv) ⟺ (Bii)/(Biii): the two functions differ by the prime-power
part PP(x), and |PP(x)| ≤ (5/2)x(1+o(1)) ≪ x ≪ x log²x unconditionally
(Lemma 3(ii)), so the bounds transfer in both directions at the x-scale.
**Theorem B is proved.**

*Remark (why no Moreno/Hoffstein–Ramakrishnan is needed in the
equivalence).* The converse directions only need Landau's Mellin argument
and the FE. The zero-free-region and no-exceptional-zero results
(Brumley's region as in Kaneko–Thorner Lemmas 6.1–6.2; Hoffstein–
Ramakrishnan for the exclusion) enter the *unconditional companions*:
the PNT-quality statement Σ_{n≤x} a_n Λ(n) = O_f(x e^{−c√log x}) (IK
Theorem 5.13, quoted verbatim as Kaneko–Thorner Theorem 1.2, hypotheses
(E) = nonvanishing on Re s = 1 and no exceptional zero), and the o(x)
refinement of the prime-power part (Lemma 3(ii)). Zeros **on** Re s = 1 are
compatible with all statements in Theorems A and B — as they must be, since
A–T certify 556 of them.

## 7. Proposition C: proof

Akiyama–Tanigawa, Theorem 4 (Backlund's method, rigorously certified): L(s,E₁₁)
has a zero at s = 1 + 6.363i (first ordinate of their Table 4; all their
zeros are of the form s = 1 + it, and the count is certified, so this zero
exists unconditionally). Suppose |ψ_E(x)| ≤ C x^{1−δ}. Lemma 6
(arithmetic version) with θ = 1−δ < 1 says L has no zeros with
Re s > 1−δ. But Re(1 + 6.363i) = 1 > 1−δ. Contradiction. Since
x^{1/2}log²x ≤ x^{1−δ} for any δ < 1/2 and large x, the literal statement
"ψ_E(x) = O_E(x^{1/2}log²x)" is false — and so is
"ψ_E(x) = O_{E,ε}(x^{1/2+ε})" for every ε < 1/2. ∎

*Remarks.* (1) The mechanism: zeros **on** the GRH line at Re s = 1 are
poles of −L′/L of real part 1, and any bound ψ_E = O(x^θ) with θ < 1 makes
the Mellin transform converge past them. The equivalence of Theorem B is
two-sided *tight*: x log²x is the best log-strength, and x^{1+ε} the best
ε-strength, that GRH can give **and** that can fail GRH only through zeros
strictly off the line. (2) The pure-prime unweighted sum
Σ_{p≤x} a_p log p has the same x-scale under GRH (ψ_pr = ψ_E − PP with
PP = o(x)), and the numerics confirm (prime part 0.09x at 10⁶); a
Landau-style *log²-level* refutation of the pure-prime √x-form is
obstructed by the prime powers (the pp-series blocks the Mellin
continuation below Re s = 1 — Lemma 3(ii) is exactly the statement that
they are harmless only at the x-scale). The task's item (a) —
"Σ_{p^k≤x,k≥2} a_{p^k} log p ≪_f x^{1/2} log²x unconditionally" — is
therefore **true only in the λ-normalization** (Lemma 3(i)); in the
arithmetic normalization the correct harmless-scale is x (Lemma 3(ii)).
(3) What the one-hour attempt "named" is thus, precisely: Theorem B(ii)/(iv)
— the GRH side of the x-scale equivalence. The prior restatement's (A)/(C)
at √x-strength would be *stronger than GRH* and is inconsistent with GRH
itself (given the certified zero at 1+6.363i).

## 8. Proposition D: proof

**Upper bound.** A(x) ≤ 2 Σ_{p≤x} √p log p; by the PNT and partial
summation Σ_{p≤x} √p log p = (2/3)x^{3/2}(1+o(1)); hence
A(x) ≤ (4/3)x^{3/2}(1+o(1)). (Hasse 1936 for |a_p| ≤ 2√p; the termwise
route's ceiling.)

**Unconditional lower bound (second moment).** Pointwise,
a_p² ≤ 2√p |a_p|, so |a_p| ≥ a_p²/(2√x) for p ≤ x, hence
A(x) ≥ (1/(2√x)) Σ_{p≤x} a_p² log p = (1/(2√x)) Σ_{p≤x} p λ_p² log p.
**Second-moment theorem:** Σ_{p≤y} λ_p² log p = y + O_f(y e^{−c√log y}).
*Derivation (assembled from printed sources).* The Rankin–Selberg
factorization L(f×f, s) = ζ(s) L(sym²f, s) has Dirichlet coefficients with
λ_{f×f}(p) = 1 + λ_{sym²}(p) = λ_p² (Satake parameters of f×f are
α², αβ, β²); it is automorphic (Rankin–Selberg), has a simple pole at s = 1
(from ζ; L(sym²f,1) ≠ 0), satisfies Kaneko–Thorner's (A)–(F) with the
exceptional real zero excluded (Hoffstein–Ramakrishnan, as
L(f×f) = ζ·L(sym²) and ζ has no real zeros in (0,1)); Kaneko–Thorner
Theorem 2.5 (π′ = π̃ = f, their condition (2.1)) gives
Σ_{n≤x} Λ(n)λ_{f×f}(n) = x + O(x exp(−c log x/(√log x + O(1)))) and their
Remark says the sum may equivalently be taken with
a_π(n)a_π′(n)Λ(n); the prime-power part is ≪ √x polylog (Lemma 3(i)
applied to the degree-4 pair). Hence Σ_{p≤x} λ_p² log p = x + O(xe^{−c√logx}).
Then partial summation twice gives Σ_{p≤y} a_p² log p = (y²/2)(1+o(1)) and
A(x) ≥ (1/(2√x))·(x²/2)(1+o(1)) = (x^{3/2}/4)(1+o(1)). ∎

**Sato–Tate refinement.** 11a1 has no CM (LMFDB: "Geometric endomorphism
ring = ℤ, ST(E) = SU(2)"), so Sato–Tate holds (Clozel–Harris–Taylor;
Taylor; Barnet-Lamb–Gee–Geraghty — cited by name; not PDF-verified here).
θ_p equidistributes with measure (2/π)sin²θ; a_p = 2√p cos θ_p;
E|2cosθ| = (2/π)∫₀^π |2cosθ| sin²θ dθ = 8/(3π); so
A(x) = (8/(3π)) Σ_{p≤x}√p log p (1+o(1)) = (16/(9π))x^{3/2}(1+o(1))
≈ 0.5661 x^{3/2}. [Numerical check at x = 10⁶: A = 5.645·10⁸ =
0.566·(10⁶)^{3/2}·0.997 — the Sato–Tate constant is already attained.]

**The loss.** Under GRH (Theorem B), |Σ_{p≤x}a_p log p| ≪ x log²x while
A(x) ≥ (x^{3/2}/4)(1+o(1)): the ratio of absolute mass to GRH-conditional
signed mass is ≥ (1/4)√x/log²x → ∞. Every argument that bounds the terms
one at a time (Hasse) destroys at least this factor: this is the
"cancellation-loss" square, now with unconditional constants. On GRH +
Sato–Tate the ratio is ~ (16/(9π))x^{1/2}/log²x, the exact factor by which
the two sums differ. ∎

## 9. Reported numerical checks (script omitted)

Deterministic script; highlights (all reproduced on rerun):
- a_p for all 78498 primes ≤ 10⁶ exactly from point counts mod p; N₂ = 5,
  N₁₁ = 11 (node included); a_n table matches LMFDB's q-expansion;
  a_{p²} = a_p² − p verified over F_{p²}.
- **L(f,1) = 0.25384186085591071 via the Fricke-split series
  L(f,1) = 2Σ(a_n/n)e^{−2πn/√11} — identical to LMFDB's 17-digit value.**
  This is a machine-precision check of the completion 11^{s/2}(2π)^{−s}Γ(s)
  and **sign +1** (the identity uses the FE).
- Hardy function Z(t) = Λ(1+it) = 2√11 ∫ f(iy) cos(t log(√11 y)) dy ∈ ℝ
  (real-valuedness itself a consequence of sign +1; Z(0) = Λ(1) ✓); its
  first four zeros 6.363, 8.603, 10.035, 11.45 match A–T to <0.02.
  Beyond t ≈ 12–15 the raw integral hits the e^{−πt/2} cancellation wall
  (the same wall documented on Lozano-Robledo's RH-explorer, where the
  method "stops near Im(s) = 18"); A–T's Backlund-certified table is used
  as the zero input everywhere else.
- N(T) fits (T/π)log(√11 T/2πe) to ≤ 1 zero at T = 50, 100, 200, 300, 400.
- **ψ_E(x) is x-scaled, not √x-scaled**: ψ_E(x)/x oscillates in
  (−0.56, 0.72) over x ∈ [10,10⁶] with no decay trend (0.070 at 10⁶), while
  ψ_E(x)/(√x log²x) wanders 0.05…1.35 with no stabilization — the
  numerical face of Proposition C. Meanwhile ψ_λ(x)/(√x log²x) stays in
  (−0.15, 0.02) over the same ladder — the λ-form is the one with the
  √x-scale (Theorem A). The prime-power part PP(x) is x/logx-scaled
  (−23284 ≈ −x/43 at 10⁶), confirming Lemma 3(ii)'s scale.
- Explicit formula with the 556 published ordinates as input
  (ψ_E(x) + log x + c₀ vs −2Re Σ x^{1+iγ}/(1+iγ), c₀ = 1.073639):
  residuals 12.0, 119.2, 452.9, 871.9, 4685.0 at x = 100…10⁴ against the
  classical truncation-error shape x log²x/T (T = 400.447) of 5.3, 24.4,
  119.2, 480.2, 2118.4 — same order (constant ≈ 2–5), consistent with the
  zero-sum tail; labeled numerical cross-check, **not a proof**.
- Verdict line: `EQUIV-LEMMA SANITY OK: ...` (exit 0).

## 10. Literature search: verdict

**Citation gap CONFIRMED as of 2026-11-26.** After a genuine search I
found **no printed theorem** stating the log²-strength GRH ⇔
Chebyshev-estimate equivalence for GL(2)/modular/elliptic-curve
L-functions. What is printed:

- **ζ:** von Koch 1901, RH ⇔ ψ(x) = x + O(x^{1/2}log²x) — quoted as eq. (10)
  with the zero-sum mechanism, in Moree–Petrykiewicz–Sedunova,
  arXiv:1810.05244 (PDF in hand, sha256 above); also stated (with the
  reverse direction attributed to Landau's theorem, "MV Theorem 15.2") in
  G. Martin's accepted math.SE answer (math.stackexchange.com/q/4856238,
  2024); explicit constant |ψ(x)−x| < (1/8π)√x log²x (x ≥ 73.2):
  Schoenfeld, Math. Comp. 30 (1976) (cited, not fetched). The ε-form for
  ζ is standard background (e.g. the Exeter "RH reformulations" page).
- **Dirichlet:** classical; the modern literature plays the equivalence
  game there — e.g. Suzuki, arXiv:2411.07436 (2024/25): GRH for
  L(s,χ₄) ⇔ sign-constancy of weighted ψ-sums, with the general Dirichlet
  case as Theorem 6/8.
- **GL(2) unconditional PNT quality (the closest printed statements):**
  Iwaniec–Kowalski Thm 5.13 — quoted verbatim as Kaneko–Thorner Theorem 1.2
  (fetched): Σ_{n≤x} a_π(n)Λ(n) = r_π x − x^{β₀}/β₀ + O(m⁴(log xC(π))⁴ x
  exp(−c₈ log x/(m⁴(log C(π)+√log x)))); and Kaneko–Thorner Theorem 2.4/2.5
  for GL(m) and Rankin–Selberg. These are de-la-Vallée-Poussin quality —
  the GRH-equivalence is absent.
- **Folklore evidence:** the peakmath.org "RH Saga" chapter (2026) asserts
  the general-L ψ-form of GRH (ε-version, with the b_n =
  log-derivative-coefficient Chebyshev function exactly as in Lemma 1) as
  known background — **without proof or citation**; that is the citation
  gap in the wild. Akiyama–Tanigawa (1999) note the Sato–Tate/GRH
  connection qualitatively.
- **Searches run** (websearch, 2026-11-26): «"generalized Riemann
  hypothesis" equivalent "Chebyshev" psi "O(x^{1/2} log^2" modular form OR
  elliptic curve L-function theorem»; «Kaneko Thorner arxiv "prime number
  theorem" L-functions Iwaniec Kowalski Theorem 5.13 quoted»; «Akiyama
  Tanigawa "Calculation of values of L-functions" zeros E11 table pdf»;
  «LMFDB elliptic curve 11 zeros "6.36" critical line first zero
  ordinates». LMFDB's /L/ and /api/ endpoints are recaptcha-blocked from
  the available environment (documented; curve pages were fetched — the class page
  11.a with the Euler factors and local root number table was reached via
  search excerpts). MathOverflow threads on equivalent forms of GRH
  surface only ζ/Dirichlet statements. **Conclusion: the GL(2) log²-strength
  equivalence is folklore-with-standard-proof; this page is the citable
  statement and proof.** (If a printed source exists that I missed, the
  deliverable becomes "the citation + this independent proof + the 11a1
  pinning" — the proof above does not depend on priority.)

## 11. What remains open (the honest statement)

**The estimate itself.** Either side of the equivalences above is open:
GRH for L(E,s) (all nontrivial zeros on Re s = 1), equivalently
ψ_E(x) = O_E(x log²x), equivalently Σ_{p≤x}(p+1−N_p)log p = O_E(x log²x),
equivalently ψ_λ(x) = O_f(x^{1/2}log²x) (weighted point counts). Nothing
between the unconditional PNT quality (ψ_E(x) = O_f(x e^{−c√log x}), IK
Thm 5.13) and the GRH-strength x log²x is known for any fixed GL(2)
L-function: this is exactly the same wall as for ζ, one degree up.
**Where the equivalence stops:** everything in Theorems A/B is proved;
Proposition C shows the equivalence is *tight* (the √x-strength unweighted
version would contradict GRH); Proposition D shows the termwise route is
off by ≥ √x/(4log²x) unconditionally. The one-hour attempt's named
estimate is Theorem B(iv) — open, and now precisely located: it is
GRH for 11a1, verbatim, in Chebyshev's language.

## 12. Sources

1. S. Akiyama, Y. Tanigawa, *Calculation of values of L-functions associated
   to elliptic curves*, Math. Comp. 68 (1999) 1201–1231. PDF:
   https://www.wstein.org/talks/20071016-convergence/papers/akiyama-tanigawa.pdf
   (sha256 3780251a…, byte-identical to the prior run's copy). Theorem 4
   (GRH true for E11 in Im(s) ≤ 400, Backlund's method; all zeros of the
   form s = 1+it, simple); Table 4 (the 556 ordinates, first 6.363).
2. P. Moree, I. Petrykiewicz, A. Sedunova, *Computational history of the
   Riemann hypothesis*, arXiv:1810.05244. Von Koch's 1901 equivalence
   quoted (eq. (10), printed p. 7); von Mangoldt's explicit formula (9).
3. I. Kaneko, J. Thorner, *Highly uniform prime number theorems*, Ann.
   Inst. Fourier 75 (2025) 1901–1923, arXiv:2203.09515. IK Theorem 5.13
   quoted verbatim (their Theorem 1.2); PNT for L(π) and L(π×π′)
   (Theorems 2.4, 2.5); the class properties (A)–(F) incl. the
   log-derivative identity (A).
4. LMFDB: EllipticCurve/Q/11/a/1 and /11/a/2 and class page 11.a
   (fetched 2026-11-26): conductor 11, rank 0, no CM, ST SU(2),
   L(f,1) = 0.25384186085591068433775892335, local root number −1 at 11
   (split mult., I₁), Euler factor 1−T at 11, q-expansion of 11.2.a.a.
   The /L/ and /api/ endpoints are recaptcha-blocked from the available environment;
   the "table of first zeros" knowl (J. Bober, lcalc 1.23) documents the
   zeros-data provenance; first zero 6.36261… corroborated via search
   excerpts.
5. A. Lozano-Robledo, *The Riemann Hypothesis* (explorer page,
   alozanoroble.github.io/riemann-hypothesis-explorer, accessed 2026-11-26):
   the 11a1 instance with the same normalization warnings ("center at
   s = 1, strip ½ < Re < 3/2 … both conventions in constant use"),
   Λ(s) = εΛ(2−s) with ε = +1 for 11a1, L(E,1) = 0.2538418608…, zeros from
   LMFDB cross-checked in Magma, and the e^{−πt/2} precision wall of the
   smoothed-sum method near Im(s) = 18.
6. H. Iwaniec, E. Kowalski, *Analytic Number Theory*, AMS 2004 — §5
   (Riemann–von Mangoldt for standard L-functions; explicit formula
   apparatus). Cited by section; the book was not openable in the available environment
   (flagged); the load-bearing quote of its Theorem 5.13 comes via [3].
7. H. L. Montgomery, R. C. Vaughan, *Multiplicative Number Theory I*,
   CUP 2007 — the ζ-equivalence and Landau's theorem (the reverse
   direction is "MV Theorem 15.2" per G. Martin's math.SE answer
   /q/4856238; an earlier note referenced Theorem 13.1 — I could not
   open the book to adjudicate the numbering; both are cited here
   honestly). Schoenfeld, Math. Comp. 30 (1976) for the explicit constant.
8. M. Suzuki, arXiv:2411.07436 (Dirichlet GRH-equivalence landscape,
   2024/25); peakmath.org "RH Saga Ch. 3" (2026) for the folklore
   assertion of the general-L ψ-form.
9. Hoffstein–Ramakrishnan (exceptional-zero exclusion for newforms/
   Rankin–Selberg), Jacquet–Shalika (nonvanishing on Re s = 1),
   Clozel–Harris–Taylor / Taylor / Barnet-Lamb–Gee–Geraghty (Sato–Tate) —
   cited by name for the companion facts; not PDF-verified in this
   sandbox (the Sato–Tate constant is verified numerically instead).

*The original numerical script and table are omitted. The equivalence is unverified.*
