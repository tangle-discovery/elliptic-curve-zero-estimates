---
kind: result
evidence_artifacts: [src/claima_const.py.md]
rerun_command: ["bash", "-c", "awk '/^```python$/{f=1;next}/^```$/{f=0}f' src/claima_const.py.md > claima_const.py && python3 claima_const.py"]
rerun_expect: "CLAIMA BUDGET: chain fails by exponent"
---

# Claim A as a precise, falsifiable lemma — the conductor budget of the AC→GL(2)/11a1 port

**Materials.** Lean tree re-downloaded and byte-verified this run:
`https://alpo.ge/lean.tar.gz` (14 parts), sha256
`9631b4f020199e580ba86178cb56c6e9b09f690c2369a80dc4334aa93f49c7fc`, 239,275,554 bytes,
extracted 1.4 GB at `sources/lean`. Every file:line below was
re-measured by me this run by opening the file at the cited lines. `remark.txt` was
re-extracted from `https://alpo.ge/remark.pdf` this run; narrative items are cited by
`remark.txt` line. Companion code: `src/claima_const.py.md` (all 16 constants re-parse
from the tree when `AC_LEAN_TREE` points at it; verdict line reproduced below).

---

## 0. Verdict (one paragraph)

The AC Dirichlet proof's m-fold theta-lift chain (narrative items 8–12) closes because its
per-unit **analytic-conductor cost is exactly zero**: the Gauss identity |τ(μ)|² = cond(μ)
— present in the tree as the Plancherel clause of `WeilFinite`
(`Formalism/HermitianLattices/StatementTheta.lean:42`) and in finite-field form as `GaussOp`
(`Formalism/ThetaLiftIndependence/Statement.lean:208-213`, `gaussOp ψ ρ (gaussOpDual ψ ρ v) =
(Fintype.card 𝔽 : ℂ) • v` exactly) — prepays it, leaving only polynomial-in-m bookkeeping
(`perBound` m³-term, `LinkN_at` m-term, `errorBracketSizeWindows` m²-term, `GamOf` m⁵-term;
all measured below). The GL(2) port with f = the 11a1 newform pays, per unit of chain, a
**multiplicative** conductor factor N·c_j², and the only available normalization of the
resulting Rankin–Selberg central values is convexity, C^{1/4+δ}. The budget ledger (§4,
computed by the companion script with the tree's own constants) shows the maximal
sustainable chain length under that input is m_max = (1+(eD+eL+7)ε)/((1+4ε)(1+4δ)) = 1+O(ε)
— exactly the m = 1 layer that *is* proved (Waldspurger/GGP) — while the template requires
m ~ √X (remark.txt:151–155). The chain fails by exponent (1+4ε)(1+4δ)·√X·log X −
(1+(eD+eL+7)ε)·log X, i.e. **super-polynomially, for every fixed δ ≥ 0 including δ = 0**.
Closing it requires inf over the character box of the normalized period R(μ⃗) ≥ X^{−o(1)}
— a Lindelöf-in-the-tower statement for L(1/2, f×Θ(μ⃗)) — for which no mechanism is known
(not derivable from GRH either; GRH supplies the density/nonvanishing side, not this size
statement). **Expert decision from this evidence: the port is not "missing a plausible
lemma" at m ≥ 2; it is missing an input of GRH-comparable strength or a Gauss-quality exact
identity for iterated theta-lift periods of GL(2) forms (§6). At current knowledge the AC
template cannot be ported to 11a1 beyond the m = 1 layer.**

**Correction of the prior run (prominent finding):** the prior `evidence/port-analysis.md` §5(i)
claims "the '2/3' is exactly 1 − 1/la with the master reduction's `la := 3/2`". This is
arithmetically wrong (1 − 1/la = 1/3 for la = 3/2) and there is **no 2/3 anywhere in the
Lean tree** (the tree's zero-free exponent is 1/2, `ExplicitFormulaErrorOfHostConditions.lean:14`;
`la` is an arbitrary window aspect > 1, and the exponent is set by
`ChebyshevInequalityOnWindows`, not by `la`). See §5.

---

## 1. The lemma (registered as the run's second lemma)

### 1.0 Objects

Fix f = the newform of E = 11a1 (y²+y = x³−x²−10x−20): GL₂/ℚ, weight 2, trivial central
character, conductor N = 11, a₂ = −2, a₃ = −1, a₅ = +1. Fix K/ℚ imaginary quadratic with
11 split (e.g. K = ℚ(√−7)). For m ≥ 1 let μ₁,…,μ_m be ray-class (anticyclotomic ℓ-power)
characters of K of conductors c₁,…,c_m, and let 𝔓(μ₁,…,μ_m) denote the m-fold iterated
theta-lift period of f — the tree's `Bu`-period in the sense of `BesselId`
(`Formalism/SharpRestriction/GlobalTheoremInputs.lean:65-67`:
`D.what₂.Bu u φ F = a * D.besS u (U φ) (V F)`, the μ-dependence sitting in the scalar a).
Let Z(μ⃗) be the product of the local zeta-integral normalizations of the Rallis-type
identories at the m stages (the tree's `∏ v ∈ Pset, Z v`, `RallisHyp`,
`Formalism/ThetaLiftIndependence/Statement.lean:232-235`). Let

Λ(μ⃗) := L(1/2, f × Θ(μ₁⊠⋯⊠μ_m)) (for m = 2: L(1/2, f × Θ(μ₁⊠μ₂))),

and let C(μ⃗) be its analytic conductor, with the conductor **model** (task-fixed,
consistent with twist-conductor growth cond(π⊗χ) | cond(π)·cond(χ)²):

**C(μ⃗) ≍ N^m · ∏_{j=1}^m c_j²** (m = 2: N²c₁²c₂²).

**Definition (calibrated normalization ratio).**

**R(μ⃗) := |𝔓(μ⃗)| · C(μ⃗)^{−1/4} · Z(μ⃗)^{−1}.**

*Calibration check (GL(1) degeneration):* the iterated-lift period of GL(1)-data is the
Gauss product 𝔓 = ∏_j τ(μ_j), Z ≡ 1, C = ∏c_j² (N = 1), and |τ(μ_j)|² = c_j gives
|𝔓| = (∏c_j)^{1/2} = (∏c_j²)^{1/4} = C^{1/4}, so **R ≡ 1 exactly**. This is the identity
the GL(2) case lacks.

### 1.1 Lemma A.2 (Claim A, precise falsifiable form)

With the above objects and the AC-template parameters measured from the tree
(ε ∈ (0, 1/52) [ExistsPageN.lean:45]; window aspect la = 3/2 [EveryCharacter.lean:10,
FamCore.lean:155-156, WinPairs.lean:7]; characters pinned at the PageN scale
c_j ≍ X^{2+8ε} [ExistsPageN.lean:39]; m = ⌊√X⌋ [remark.txt:151-155]; Chebyshev budget
Gm ≤ X^{1/2+(eD+eL+7)ε} [TopWin.lean:28]):

**(i) Factorization.** For m = 2, R(μ₁,μ₂) = R^{(1)}(μ₁)·R^{(2)}(μ₂)·K(μ₁,μ₂), where
R^{(j)} are the one-step ratios (each an exact identity by the proved one-step theorems:
Gan–Qiu–Takeda Rallis inner product formula, arXiv:1207.4709 Thm 1.3; W. Zhang,
Ann. of Math. 180 (2014) + JAMS 27 (2014); Boisseau–Lu–Xue, arXiv:2601.01738 (2026),
"Bessel periods on unitary groups … now completely settled") and

K(μ₁,μ₂) := R(μ₁,μ₂) / (R^{(1)}(μ₁)·R^{(2)}(μ₂))

is the **cross term**: the ratio of the composite period's normalization to the product of
the stage normalizations. All non-factorization content of the m ≥ 2 port sits in K. (The
seesaw adjointness moves that isolate the stages are exact and free — `KerAdjoint`,
Statement.lean:29-33; `LatSeeSaw`, Statement.lean:186-198 — the analogue of the GL(1)
situation where the whole seesaw is an isometry, WeilFinite :42.)

**(ii) Convexity ceiling.** From the proved one-step formulas and convexity only,
|K(μ₁,μ₂)| ≤ C(c₁c₂)^{1/4+δ} for every δ > 0, with C(c₁c₂) := N·c₁·c₂. At the pin this is
|K| ≤ X^{(1+4ε)(1+4δ)}.

**(iii) Budget (the falsifiable core).**

**(B)** *The m ~ √X chain closes ⟺ inf over the character box of R(μ⃗) ≥ X^{−o(1)}*
(jointly with the sup-side R(μ⃗) ≤ X^{o(1)}; the inf-side is the detection/nonvanishing
requirement, the sup-side the error-budget requirement).

**(C)** *Under (ii)-quality input only, the maximal sustainable chain length is*
m_max = (1+(eD+eL+7)ε)/((1+4ε)(1+4δ)) = 1+O(ε) *— the m = 1 layer — and the required
m ~ √X fails by exponent* (1+4ε)(1+4δ)·√X·log X − (1+(eD+eL+7)ε)·log X, *i.e.
super-polynomially, for every fixed δ ≥ 0, including δ = 0 (exact convexity).*

**(iv) Dirichlet degeneration (why the template closes at GL(1)).** In the GL(1) case the
Gauss identity |τ(μ)|² = cond(μ) — in the tree: the Plancherel clause `∑ γ, ‖weilS Q f γ‖
^ 2 = ∑ γ, ‖f γ‖ ^ 2` (StatementTheta.lean:42), the triple-composition clause
`weilS Q (weilT Q (weilS Q (weilT Q (weilS Q (weilT Q f))))) = fun γ => gsum Q /
((Real.sqrt (Fintype.card D) : ℝ) : ℂ) * f (-γ)` (StatementTheta.lean:43-44, i.e. the
kernel prefactor is gsum/√|D| with |gsum|² = |D| exactly), and the finite-field identity
`gaussOp ψ ρ (gaussOpDual ψ ρ v) = (Fintype.card 𝔽 : ℂ) • v` (Statement.lean:212) —
gives R ≡ 1 and per-unit analytic-conductor cost 0. The tree's whole cost model is then
polynomial in m against the linear multiplicity win (measured terms below), and the tree
closes it by construction (it proves the theorem end-to-end; MainConclusion.lean:10-11).

*Quality of the needed input:* inf_box R ≥ X^{−o(1)} at C(μ⃗) ≍ X^{(4+16ε)√X} is a
Lindelöf-quality statement for L(1/2, f×Θ(μ⃗)) **uniform in the tower** (subconvexity with
exponent o(1) uniform as the conductor grows like exp((4+16ε)√X·log X)). It is strictly
stronger than anything known unconditionally, is not implied by GRH (GRH controls the
zeros/density side; pointwise central-value size of this precision is open even under
GRH), and is the exact GL(2) analog of what the Gauss identity gives for free at GL(1).
Equivalently: any proof of the port's m ≥ 2 layer of AC strength would yield this
Lindelöf-in-the-tower corollary — a fair reading of "equivalent in strength to what GRH
itself gives" is: *the needed input and the target theorem are of the same order of
difficulty; neither is known to imply the other, and both are far beyond current methods
for Rankin–Selberg central values in growing-conductor towers.*

---

## 2. Verification table (prior-run quotes re-measured this run)

Statuses: CONFIRMED (I opened the file and read the quoted content at the cited lines),
CORRECTED (the prior claim is wrong in content or arithmetic — details given), NOT FOUND.
My file:line and the verbatim line are given for each. Tree root: `…/sources/lean/src/`.
`remark.txt` line numbers from this run's re-extraction of `alpo.ge/remark.pdf`.

| # | Prior-run claim | Status | My measurement (file:line, verbatim) |
|---|---|---|---|
| 1 | `plugWin` consumes Green + VWin + host abstractly, with `la := 3/2` (EveryCharacter.lean:8) | **CONFIRMED** | EveryCharacter.lean:8-11; :10 `h.elim fun h => UpperTheory.Top.zeroFreeAll_of_topG (la := 3 / 2) (by norm_num)` |
| 2 | `EveryCharacter` def (EveryCharacter.lean:13-14) | **CONFIRMED** | :13-14 `def UpperTheory.EveryCharacter : Prop := ∀ (N : ℕ) [NeZero N] (χ : DirichletCharacter ℂ N) (s : ℂ), 1 / 2 < s.re → …` |
| 3 | `plugAll` (EveryCharacter.lean:16-18) | **CONFIRMED** | :16-18 verbatim |
| 4 | `TopG` def (ZeroFreeAllOfTopG.lean:12-14) | **CONFIRMED** | :12-14 `def TopG : Prop := ∀ (la : ℝ) (G : FReq), 1 < la → HostExW la G.req → …` |
| 5 | `zeroFreeAll_of_topG` (ZeroFreeAllOfTopG.lean:26) | **CONFIRMED** | :26 `theorem zeroFreeAll_of_topG {la : ℝ} (hla : 1 < la) (h : TopG) (hS : ∀ ψ : PChar, HostExW la (GChi ψ).req) : ZeroFreeAll` — **la is arbitrary > 1** |
| 6 | `VVle` = shaLen finiteness + ℓ-weighted sum bound (ExistsPageN.lean:12-17) | **CONFIRMED** | :12-17 verbatim, incl. `∑ l ∈ S, Real.log (l : ℕ) * ∑ e ∈ Finset.Ico 1 t, …shaLen… ≤ B` |
| 7 | `IsChiField` Jacobi/2-power conditions (ExistsPageN.lean:19-25) | **CONFIRMED** | :19-25 verbatim incl. `2 ^ (e + 2) ∣ N ∧ ψ.N ∣ N ∧ q ∣ N ∧ d ∣ N` and the `a ≡ 1 [MOD 2 ^ (e + 2)] ∨ …` Jacobi conditions |
| 8 | `WinPair`: q ≡ 3 mod 8, log q ~ Y^{ε/5}; d ≡ 7 mod 16, log d ~ Y^{ε/5}·log²Y; q ∣ d+1; small primes ∣ d+1 (ExistsPageN.lean:27-37) | **CONFIRMED** | :27-37 verbatim incl. `q_lo : Y ^ (eps / 5) / 2 < Real.log q` |
| 9 | `PageN`: 2^e ≍ x^{2+8ε} (ExistsPageN.lean:39) | **CONFIRMED** | :39 `def PageN (eps x : ℝ) (e : ℕ) : Prop := x ^ (2 + 8 * eps) ≤ (2 : ℝ) ^ e ∧ (2 : ℝ) ^ e ≤ 2 * x ^ (2 + 8 * eps)` |
| 10 | `VAt` reduces to IsChiField + VVle at ⌊x^Ct⌋, √(exp(x^ε)) (ExistsPageN.lean:41) | **CONFIRMED** | :41-42 verbatim |
| 11 | ε < 1/52 (ExistsPageN.lean:44) | **CONFIRMED** | :44-45 `∀ eps : ℝ, 0 < eps → eps < 1 / 52 → …` |
| 12 | `VWin := ∀ ψ, VWinAt ψ 401` (ExistsPageN.lean:49) | **CONFIRMED** | :49 `def VWin : Prop := ∀ ψ : PChar, VWinAt ψ 401` |
| 13 | `perBound` cost ∝ m³·etaSz + m·N(m)·(N(m)+t) (PeriodLowerBounds.lean:14) | **CONFIRMED** | :14-18 verbatim: `… C1 * ((D.R.f : ℝ) * ((D.R.m : ℝ) * (D.R.N D.R.m : ℝ) * ((D.R.N D.R.m : ℝ) + (D.R.t : ℝ)) + (D.R.m : ℝ) ^ 3 * L.etaSz))` |
| 14 | `PerGe_vw`: `y = 0 ∨ s ≤ vAdd … y` (PeriodLowerBounds.lean:20) | **CONFIRMED** | :20-23 verbatim incl. `D.what₂.embLL y = D.what₂.perCol u μ (D.jN u φ) F` |
| 15 | `PeriodBound` (PeriodLowerBounds.lean:29) | **CONFIRMED** | :29-33 verbatim |
| 16 | `LinkRam` (PeriodLowerBounds.lean:35) | **CONFIRMED** | :35-38 verbatim |
| 17 | `LinkNu` (PeriodLowerBounds.lean:40) | **CONFIRMED** | :40-43 verbatim |
| 18 | lifts = m stages (PeriodLowerBounds.lean:125) | **CONFIRMED** | :125 `have hcard : (SizeData₂.lifts D).card = D.R.m := by simp [SizeData₂.lifts]`; and DataParams₂.lean:208 `def lifts (D : D7) : Finset ℕ := Finset.Icc 1 D.R.m` |
| 19 | `vvTerm` = shaLen-weighted (GlobalTheoremInputs.lean:31) | **CONFIRMED** | :31-32 verbatim |
| 20 | `etaSum` = ∑ over w with `muAt w ≠ mu0` of lwP·ramIdx·etaJ (GlobalTheoremInputs.lean:36) | **CONFIRMED** | :36-38 verbatim |
| 21 | `LinkN_at`: etaSum ≤ dZ0·(C·(f·m·b·L² + log²x·Nc) + ∑vvTerm) (GlobalTheoremInputs.lean:40) | **CONFIRMED** | :40-43 verbatim: `etaSum L j ≤ (L.dZ0 j : ℝ) * (C * ((D.R.f : ℝ) * D.R.m * L.sc.b * L.sc.L ^ 2 + Real.log L.sc.x ^ 2 * L.Nc) + ∑' l, vvTerm D l)` |
| 22 | `LinkN` family form (GlobalTheoremInputs.lean:45) | **CONFIRMED** | :45-47 verbatim |
| 23 | `BesselId`: Bu = a·besS (GlobalTheoremInputs.lean:65) | **CONFIRMED** | :65-67 verbatim: `D.BuRational ∧ ∃ V …, ∀ u, ∃ a : ℂ, a ≠ 0 ∧ ∃ U …, ∀ φ F, D.what₂.Bu u φ F = a * D.besS u (U φ) (V F)` |
| 24 | `LinkG_at` von-Mangoldt-class-sum with m·flG cost (GlobalTheoremInputs.lean:122-140) | **CONFIRMED** | :132-135 verbatim incl. `(L.vonMangoldtClassSum j t … - loG L C bo …) - (D.R.m : ℝ) * flG L C … ≤ ((∑ j ∈ SizeData₂.lifts D, L.gain j w) - L.tau w)`; flG at :100-102 `C * (D.R.f : ℝ) * (D.R.N D.R.m : ℝ) ^ 2 * Real.logb p L.sc.a + …` (an f·N(m)² cost) |
| 25 | `WeilFinite` Plancherel + gsum/√\|D\| (StatementTheta.lean:39) | **CONFIRMED** | :39-44 verbatim; clause :42 `∑ γ, ‖weilS Q f γ‖ ^ 2 = ∑ γ, ‖f γ‖ ^ 2`; clause :43-44 the `gsum Q / ((Real.sqrt (Fintype.card D) : ℝ) : ℂ) * f (-γ)` normalization |
| 26 | `thetaL`/`thetaN`/`weilS` (StatementTheta.lean:16,23,28) | **CONFIRMED** | :16-18 (weilS with `√(Fintype.card D)⁻¹` prefactor), :23-26 (thetaL), :28-31 (thetaN) verbatim |
| 27 | `kerOp`/`wip` (Statement.lean:10,18) | **CONFIRMED** | :10-12 `fun j => ∑ i, w i * f i * K i j`; :18-19 `∑ i, w i * star (f i) * g i` |
| 28 | `chainOp` (Statement.lean:24) | **CONFIRMED** | :24-27 verbatim (0 = f; m+1 = kerOp (w m) (K m) (chainOp …)) |
| 29 | `KerAdjoint` seesaw adjointness (Statement.lean:29) | **CONFIRMED** | :29-33 verbatim: `wip w' (kerOp w K f) g = wip w f (kerOp w' (kerAdj K) g)` under `star (w i) = w i` |
| 30 | `ChainInt` divisibility (Statement.lean:40) | **CONFIRMED** | :40-45 verbatim: `(∏ j ∈ Finset.range m, D j) * chainOp w K m f y ∈ S` |
| 31 | `ChainIntM` module version (Statement.lean:59) | **CONFIRMED** | :59-67 verbatim (Λ-submodules version) |
| 32 | `GapBig` 1801 (BesselPeriodGGP.lean:37) | **CONFIRMED** | :37-40 verbatim incl. :38 `1801 ≤ rk48 k r + t` and :40 the gap bound `2 * ((rk48 k r + (2 * r + 2) * t : ℕ) : ℝ) ^ 3 + (t : ℝ) + 3 < b ⟨j.val + 1, hj⟩ - b j`; `GapC :42-44` `C * (rk48 k r : ℝ) ^ 3 < b ⟨j.val + 1, hj⟩ - b j` |
| 33 | `InterlacingCondition`/`HalfIntegralDifference` (BesselPeriodGGP.lean:27,32) | **CONFIRMED** | :27-30, :32-33 verbatim |
| 34 | `ChebyshevInequalityOnWindows`: Gm ≤ x^{1/2+(eD+eL+7)ε} (TopWin.lean:26-28) | **CONFIRMED** | :26-28 verbatim: `Λ.Gm x ≤ x ^ ((1 : ℝ) / 2 + (eD + eL + 7) * eps)` |
| 35 | `zeroFreeOn_of_tiedWin_cyc` with `1 < la` (TopWin.lean:90) | **CONFIRMED** | :90-93 verbatim |
| 36 | `winPairs` windows [Z, Z^{3/2}] (WinPairs.lean:5-8) | **CONFIRMED** | :7 `∀ x : ℝ, Z ≤ x → x ≤ Z ^ ((3 : ℝ) / 2) → …` |
| 37 | 401 = 1+400 arithmetic (WinPairs.lean:74-81) | **CONFIRMED** (precision note) | :78 `rw [Real.mul_rpow hk0 hx'0, show (401 : ℝ) = 1 + 400 by norm_num, Real.rpow_add …]`; :80 `exact mul_le_mul_of_nonneg_right (hMk400.trans (hWM.trans hWx')) …`. The load-bearing inequality is (k·x')^{400} = k^{400}·x'^{400} ≤ x'^{401} via k^{400} ≤ x' — the VWin tower depth 401 covers the WinDatum exponent 400 with one unit of slack |
| 38 | `An.G`/`An.gChi` W-sums (Analytic.lean:14-24) | **CONFIRMED** | :9 `abbrev abelian₂ (n : ℕ) : ℝ := (ArithmeticFunction.vonMangoldt n : ℝ)`; :14-16 G; :18-19 sumLamChi; :23-24 gChi with pole correction `(y : ℂ) * logDerivativeAtOne χ`; :11-12 logDerivativeAtOne |
| 39 | `wt` = 1/(3o+1) / 1, `Gm` (ExplicitFormulaErrorOfHostConditions.lean:36-38) | **CONFIRMED** | :36 `def wt (ψ : PChar) : ℝ := if Λ.psK = some ψ then 1 else (3 * (Λ.o : ℝ) + 1)⁻¹`; :38 `def Gm (y : ℝ) : ℝ := Formalism.Gz y + ∑ ψ ∈ Λ.Nt, Λ.wt ψ * (An.gChi ψ.χ y).re`; :32 `def Nt : Finset PChar := Λ.KEPT.erase PChar.one` |
| 40 | `ZeroFreeOn`/`ZeroFreeAll` at 1/2 (ExplicitFormulaErrorOfHostConditions.lean:11-18) | **CONFIRMED** | :14 `def ZeroFreeOn (Q : PChar → Prop) : Prop := ∀ ψ : PChar, Q ψ → ψ.ZeroFreeAbove (1 / 2)`; :18 ZeroFreeAll |
| 41 | `LandauWinAt`/`FormBAt` window-to-zero-free conversion (Window.lean:24-33) | **CONFIRMED** | :24-26 `∃ y : ℝ, Y ≤ y ∧ y ≤ Y ^ la ∧ y ^ θ < Λ.Gm y`; :30-31 `def FormBAt (la : ℝ) : Prop := ∀ θ : ℝ, 0 < θ → θ < 1 → HasWindows {x | Λ.Gm x ≤ x ^ θ} la → Λ.ZeroFreeAbove θ` |
| 42 | `GChi` request (Supply.lean:42) | **CONFIRMED** | :42-43 `def GChi (ψ : PChar) : FReq := fun s _ H TT t => EAtH (Level.cyc ψ) H.toHostRaw TT s.x s.eps 4 ∧ VVle H.E t (Real.sqrt s.b)` |
| 43 | `supplyChi`: VWinAt ψ 401 → HostExW (3/2) (SupplyChi.lean:9) | **CONFIRMED** | :8-9 verbatim `theorem UpperTheory.Top.supplyChi : ∀ ψ : PChar, VWinAt ψ 401 → HostExW (3 / 2) (GChi ψ).req` |
| 44 | `HypV`/`vvRecord` sha-side (DivinNOfHypV.lean:10-18) | **CONFIRMED** | :10-11 HypV; :13-15 FamilyClassConnected; :17-18 `vvRecord … : ShaFinOdd D ∧ Summable (vvTerm D) ∧ ∑' l, vvTerm D l ≤ B` |
| 45 | `FamCore.Windows la` = [Y, Y^la] windows (FamCore.lean:155-156) | **CONFIRMED** | :155-156 `def FamCore.Windows … : Prop := ∀ y : ℝ, ∃ Y : ℝ, y ≤ Y ∧ ∀ x : ℝ, Y ≤ x → x ≤ Y ^ la → x ∈ Fm.Win` |
| 46 | narrative item 8: m ~ √X (remark.txt:151-155) | **CONFIRMED** | :151-155 "Iterated theta lifts U(X0) → U(X1) → ··· → U(Xm) between totally definite unitary groups, π ↦ π ⊞ µj [t], wins multiplicity m. Time to take m like √X . . ." |
| 47 | narrative item 14: "stop at 2/3 a priori" (remark.txt:164-166) | **CONFIRMED** (as narrative text) | :164-166 "precise computation of the 'cost' of each lift, showing that one would stop at 2/3 a priori, attempt to get a main term and transfer constant to a function field or kill via twisting, need for 'division'." |
| 48 | **"the '2/3' is exactly 1 − 1/la with la := 3/2"** (port-analysis §5(i), and handoff "the 2/3 stopping point of the narrative = 1 − 1/la") | **CORRECTED — double error** | (a) Arithmetic: 1 − 1/la = 1 − 2/3 = **1/3** ≠ 2/3 for la = 3/2 (the consistent identities are 1/la = 2/3 or 1 − 1/la = 1/3). (b) Anchoring: **no 2/3 zero-free exponent exists anywhere in the Lean tree** — the tree's exponent is 1/2 (ExplicitFormulaErrorOfHostConditions.lean:14); `la` never enters the exponent (it is an arbitrary window aspect, ZeroFreeAllOfTopG.lean:26 `hla : 1 < la`; the exponent comes from ChebyshevInequalityOnWindows, TopWin.lean:28). The 2/3 is narrative-only (remark.txt:164-166). See §5. |
| 49 | `supplyOfAdmOf` chain (ShortNorms/supplyOfAdmOf.lean:13; uses `eventually_rank_le_rpow_of_lt_one_div_fiftytwo`) | **CONFIRMED** | supplyOfAdmOf.lean:13 `theorem UpperTheory.T3.supplyOfAdmOf : …`; :38 `obtain ⟨x0T, hT⟩ := UpperTheory.Top.eventually_rank_le_rpow_of_lt_one_div_fiftytwo eps heps heps'` |
| 50 | `windowInequality_of_artinInputs` / `core_gm` exponent pipeline | **CONFIRMED** | WindowInequalityOfArtinInputs.lean:17-19; CoreGm.lean:12-15 (the 1/2+(eD+eL+7)ε assembly); LevelGmLeOnFamilyScales.lean:28-30 `level_gm_le_on_family_scales := windowInequality_of_artinInputs …` |

**New findings this run (present in the tree, not quoted in the prior pages; load-bearing
for the lemma):**

| # | Object | My measurement |
|---|---|---|
| N1 | **`RallisHyp`** — the tree's own Rallis inner-product hypothesis | Statement.lean:232-235 `∀ x ∈ S, ∀ y ∈ S, inner 𝕜 (θ x) (θ y) = c * L * (∏ v ∈ Pset, Z v) * inner 𝕜 x y` — one step = c·L·(local zeta product)·⟨x,y⟩; the exact shape Lemma A.2(i) uses |
| N2 | **`ChainScalar`** — the m-fold chain as a product of one-step scalars | Statement.lean:244-251 `downChain T m (LinearMap.adjoint (downChain T m) x) = (∏ j ∈ Finset.range m, c j) • x` — **but only under the hypothesis** `∀ j, ∀ x ∈ S j, T j (LinearMap.adjoint (T j) x) = c j • x` (per-step exact-scalar on the right subspace): the tree's own formalization of exactly what fails at GL(2) m ≥ 2 |
| N3 | **`GaussOp`** — the finite-field Gauss identity, exact | Statement.lean:208-213 `gaussOp ψ ρ (gaussOpDual ψ ρ v) = (Fintype.card 𝔽 : ℂ) • v ∧ gaussOpDual ψ ρ (gaussOp ψ ρ v) = (Fintype.card 𝔽 : ℂ) • v` |
| N4 | **`LatSeeSaw`** — the seesaw in the lattice model | Statement.lean:186-198 `latIp h' s' (fun L' => latLift h s f (fun L => k L L')) g = latIp h s f (fun L => latLift h' s' g (fun L' => star (k L L')))` |
| N5 | **`FFPlancherel`** | Statement.lean:220-225 `∑ e : U, star (∑ f, ψ (f e) * φ f) * (∑ f, ψ (f e) * φ' f) = (Fintype.card U : ℂ) * ∑ f, star (φ f) * φ' f` |
| N6 | **`Ranks`** (tower shape) | LocalRingCardinality/Params.lean:6-23: `m` = chain length; `two_le_m : 2 ≤ m`; `three_m_lt_t : 3 * m < t`; :28-36 `n := ord`, `f := 2 * n`, `r := k + m - 1`, `nV := r + t`, `N j := k + j * (t + 1)` (rank grows linearly in the stage j) |
| N7 | **`Scale`** (the ε-slack scale constants) | DataParams₂.lean:9-46: `eps_lt : eps < 1 / 52`; :22-30 `L := x ^ eps`, `b := Real.exp s.L` (= exp(x^ε) — the sha/b window payment scale), `a := x * b`, `X' := exp(x^{ε/3})`; :33 `A : ℝ := 26` |
| N8 | **`SizeData₂` fields** | DataParams₂.lean: :145 `etaSz` (spread of the weights wj, `etaSz_pos : 0 < etaSz`); :172 `t_win : 1 ≤ t ≤ x ^ Ct` (tower depth vs the 401); :176 `Gam_eq : log GamP = CGam * m ^ 5 * f * sc.L` (an m⁵ gamma bookkeeping); :194 `def dZ0 … := Module.finrank ℂ (D.what₂.Zj D.what₂.mu0 j)` — **the multiplicity win is a dimension**; :208 `lifts := Finset.Icc 1 D.R.m`; :230 `Nc := budgetNc …` (= T2card·k·bSize·x^{2ε}/n², DataArith.lean:204-209); :232-234 `MAIN u := ∑ t : TT, (m * (phF (aT t) − aT t * logOm) − aT t * log …)` (the m-weighted explicit-formula main term; aT ~ x·exp(x^ε) by :80 `aT_win`) |
| N9 | **`errorBracketSizeWindows`** — m² cost | SizeWindowBrackets/ErrorFormsWeakWindowsFalse.lean:133-135 `(nT : ℝ) * aE * (1 + (m : ℝ) ^ 2 / k) + m * ((2 * n) * m * b * x ^ eps + nT2 * k * b * x ^ eps / (n * (n * x ^ (-eps))))` |
| N10 | **tower depth vs 400** | EventuallyRankLeRpowOfLtOneDivFiftytwo.lean:5-8 `∀ eps < 1/52 … (R.t : ℝ) ≤ s.x ^ (400 : ℝ)` — the tree's own depth bound at exponent **400** (VWin's 401 = 400 + 1 slack, cf. #37) |
| N11 | **`rG` carries the PageN scale** | GlobalTheoremInputs.lean:104 `def rG (eps : ℝ) : ℕ := ⌈8 * ((2 + 8 * eps) + 2) / eps⌉₊ + 1` — the 2+8ε of PageN reappears in the growth constants |
| N12 | **`LinkS_at` near-orthogonality** | GlobalTheoremInputs.lean:145-148 `hsSq u u' ≤ (1 + eta0) * duS u * duS u' / Dstar` with eta0, eta1 ≤ exp(−x^{ε/8}) — the "approximate orthogonality of the columns of the integral structure" (narrative item 16) |
| N13 | **host tower level is small** | DataParams₂.lean:132 `QS_tie : (D.host.QS : ℝ) ≤ 4 * D.R.n * sc.x ^ (sc.eps / 100)` — the host's own 2-power level is pinned at x^{ε/100}·n, NOT at the PageN scale; the large conductor scale lives in the chi-field level (IsChiField's N ⊇ 2^{e+2}, 2^e ≍ x^{2+8ε}). For the port budget I used the charitable (smaller) pin; the WinPair q,d factors (log q ~ Y^{ε/5}) would only enlarge it |

**Summary: 50 targeted prior-run quotes: 49 CONFIRMED, 1 CORRECTED (the 1 − 1/la = 2/3
claim, #48), 0 NOT FOUND. 13 new findings (N1–N13).**

---

## 3. The two-step seesaw conductor arithmetic, written out (m = 2)

**Step 0 (both cases).** The m-fold period is
𝔓(μ₁,μ₂) = ⟨θ_{μ₂}(θ_{μ₁} f), g⟩
for the θ-lifts of the tower and a fixed test vector g (the tree: `kerOp`/`chainOp`,
Statement.lean:10-27; the period realization `BesselId`, GlobalTheoremInputs.lean:65-67).

**Step 1 (exact; cost 0).** Apply the seesaw adjointness twice (the tree's `KerAdjoint`,
Statement.lean:29-33; `LatSeeSaw`, Statement.lean:186-198):

⟨θ_{μ₂}(θ_{μ₁}f), g⟩ = ⟨θ_{μ₁}f, θ′_{μ₂}g⟩ = ⟨f, θ′_{μ₁}θ′_{μ₂}g⟩.

In the GL(1) degeneration this is literally an isometry (`WeilFinite` clause :42:
∑‖weilS f‖² = ∑‖f‖²), which is why the Dirichlet proof's "iterated Parseval"
(remark.txt:119-132, item 5 footnote: "Gauss sum cancellation replaced by iterated
Parseval") loses nothing per step. At GL(2) the moves are still exact adjointness — **the
seesaw itself is not the obstruction**.

**Step 2 (one-step Rallis at the outer pairing; PROVED).** The outer pairing
⟨f, θ′_{μ₁}θ′_{μ₂}g⟩ is a pairing of one theta lift against a fixed vector; the Rallis
inner product formula (Gan–Qiu–Takeda arXiv:1207.4709 Thm 1.3; the tree's own hypothesis
shape `RallisHyp`, Statement.lean:232-235) evaluates inner products of theta lifts as
c·L·(∏_v Z_v)·⟨·,·⟩. The composite L-value produced is

Λ(μ₁,μ₂) = L(1/2, f × Θ(μ₁⊠μ₂)),  analytic conductor C(μ₁,μ₂) ≍ N²·c₁²·c₂².

**Step 3 (the cross term; NOT PROVED).** The composite does **not** factor into stage
L-values. Define K(μ₁,μ₂) := R(μ₁,μ₂)/(R^{(1)}(μ₁)·R^{(2)}(μ₂)). Then:

- **Dirichlet degeneration:** K ≡ 1 identically (each stage's normalization is the exact
  Gauss identity |τ(μ)|² = cond(μ); Plancherel `WeilFinite` :42; kernel prefactor
  gsum/√|D| with |gsum|² = |D|, `WeilFinite` :43-44; `GaussOp` Statement.lean:208-213).
- **GL(2), convexity only:** |K(μ₁,μ₂)| ≤ C(c₁c₂)^{1/4+δ}, C(c₁c₂) := N·c₁·c₂ —
  the ceiling the task prescribes. At the PageN pin c_j ≍ X^{2+8ε}:
  |K| ≤ X^{(1+4ε)(1+4δ)}, versus the needed K = X^{−o(1)}.

**Conductor ledger at the pin (X = 10¹², ε = 1/53, N = 11, δ = 0; computed by the script):**

```
c_j                  = X^{2+8ε}          = X^{2.1509}
stage conductor      = N·c_j²            = N·X^{4.3019}
composite C(μ₁,μ₂)  = N²·c₁²·c₂²         = N²·X^{8.6038}
cross conductor      = N·c₁·c₂           = N·X^{4.3019}
convexity ceiling    |K| ≤ (N·c₁c₂)^{1/4} = X^{1.0755}
```

**m-fold generalization (the chain):** C(μ⃗) ≍ N^m·X^{2(2+8ε)m}; each unit of chain
multiplies the conductor by N·X^{2(2+8ε)} = N·X^{4.3019}. The tree's Dirichlet chain pays
**no** such factor (Gauss prepays it); the GL(2) chain pays it multiplicatively with no
known exact normalization. That polynomial-vs-exponential mismatch in m is the obstruction.

---

## 4. The budget computation (what the script prints, and why)

The companion script `src/claima_const.py.md` (i) re-parses 16 load-bearing constants
from the tree (all 16 parsed this run; each printed with its verbatim line), then (ii)
computes:

**The tree's own cost model (Dirichlet).** Win: multiplicity m (remark.txt:151-155;
`dZ0 = finrank`, DataParams₂.lean:194; the dZ0 multiplier in LinkN_at, GTI:42). Costs, all
**polynomial in m**: perBound C₁·f·(m·N(m)·(N(m)+t) + m³·etaSz) [PLB:14-18]; LinkN_at
dZ0·(C·(f·m·b·L² + log²x·Nc) + ∑vvTerm) [GTI:40-43] with b = exp(x^ε), L = x^ε
[DataParams₂.lean:22-25] and the sha payment ∑vvTerm ≤ √(exp(x^ε)) [VVle,
ExistsPageN.lean:12-17,42]; errorBracketSizeWindows ~ nT·aE·(1+m²/k) + m·(2n·m·b·x^ε+…)
[EFW:133-135]; GamOf exp(CGam·m⁵·f·L) [GTI:150]; flG C·f·N(m)²·log [GTI:100-102]. **The
analytic-conductor cost is exactly zero** — prepaid by |τ(μ)|² = cond(μ)
[StatementTheta.lean:42,43-44; Statement.lean:208-213]. Hence the tree closes at
m ~ √X by construction (it proves the end-to-end theorem).

**The GL(2) line.** With the proved one-step formulas + convexity-quality cross control:

- Available absorption (log_X-units): A = 1/2 (main term) + (eD+eL+7)·ε [TopWin.lean:28]
  + log_X m = 1/2 (the multiplicity win) ⇒ **A = 1 + (eD+eL+7)ε + O(1)**.
- Convexity line: B = (1/4+δ)·log_X C(μ⃗) = (1/4+δ)·m·(2(2+8ε) + log_X N)
  = **(1+4ε)(1+4δ)·m + (1/4+δ)·m·log_X N**.
- Maximal sustainable chain: B ≤ A ⇒ **m_max = (1+(eD+eL+7)ε)/((1+4ε)(1+4δ)) = 1.0526
  at ε = 1/53, δ = 0** — the m = 1 layer, exactly what is proved.
- Required m = ⌊√X⌋; the deficit is √X/m_max ~ √X, and in log_X-units the failure
  exponent is B − A:

```
X = 1e6   : m = 10^3    log_X C = 4475      B = 1119     A = 1.63   fail by 1117
X = 1e12  : m = 10^6    log_X C = 4.39e6    B = 1.10e6   A = 1.63   fail by 1.097e6
X = 1e24  : m = 10^12   log_X C = 4.35e12   B = 1.09e12  A = 1.63   fail by 1.086e12
```

**Verdict line (reproduced from the script):**

```
CLAIMA BUDGET: chain fails by exponent 1086319538581.9736 (in units of log X, at X = 1e24,
eps = 0.018868, delta = 0); required input quality: Lindelof-in-the-tower, i.e. inf_box
R(mu_vec) >= X^{-o(1)} (Gauss-quality exact cancellation for iterated theta-lift periods);
available quality: convexity C^{1/4+delta} with delta = 0.
```

Every number traces to: ε < 1/52 [ExistsPageN.lean:45]; 2+8ε [ExistsPageN.lean:39];
m = √X [remark.txt:151-155]; A's slack (eD+eL+7)ε [TopWin.lean:28]; the C^{1/4+δ} ceiling
[task-prescribed; the RS conductor model C(μ⃗) ≍ N^m·∏c_j²]; the per-unit polynomial costs
[PLB:14-18, GTI:40-43,50,100-102, EFW:133-135]. The absorption line treats the multiplicity
win as an error division by m (model of items 8 + `dZ0`); the tree implements it via the
weights wt = 1/(3o+1) [EFEHC:36] and the equidistribution shares — the conclusion is
insensitive to this modeling choice because any polynomial-in-m win fails against the
exponential-in-m conductor cost.

---

## 5. The "2/3 stopping point" — corrected

**What the narrative says** (remark.txt:164-166, item 14): "precise computation of the
'cost' of each lift, showing that one would stop at 2/3 a priori, attempt to get a main
term and transfer constant to a function field or kill via twisting, need for 'division'."

**What the tree says:** there is **no 2/3 anywhere** in the zero-free logic. The theorem's
exponent is 1/2 (`ZeroFreeOn`, ExplicitFormulaErrorOfHostConditions.lean:14). `la` is the
window aspect: `zeroFreeAll_of_topG` takes any `1 < la` (ZeroFreeAllOfTopG.lean:26), 3/2 is
fixed at `plugWin` (EveryCharacter.lean:10), windows are [Y, Y^{la}]
(FamCore.lean:155-156; WinPairs.lean:7 [Z, Z^{3/2}]), and the exponent is set by
`ChebyshevInequalityOnWindows` (TopWin.lean:28: 1/2 + (eD+eL+7)ε). `la` never enters the
exponent.

**The prior run's claim** ("the '2/3' is exactly 1 − 1/la with la := 3/2") is a double
error: 1 − 1/la = 1/3 (not 2/3), and there is no Lean anchor for 2/3 at all. **This
correction changes what port-analysis §5(i) asserts** about where the stopping point
lives: it is a narrative-only statement about the cost of each lift, not a tree-anchored
identity.

**What each unit of chain buys and costs (the corrected statement).**
- Buys (both cases): one multiplicity (dZ0-type; error divided by ~m over the box;
  narrative item 8: "wins multiplicity m").
- Costs (Dirichlet): polynomial-in-m bookkeeping only (m³·etaSz [PLB:17-18], m·f·b·L²
  [GTI:42], m²·b·x^ε [EFW:134-135], m⁵·f·L [GTI:150], f·N(m)² [GTI:100-102]) — all
  absorbed by the ε-slack and the sha payments; the analytic-conductor cost is 0, prepaid
  by |τ(μ)|² = cond(μ) exactly [WeilFinite :42,:43-44; GaussOp Statement.lean:208-213].
- Costs (GL(2)): the analytic conductor multiplies by N·c_j² ≍ N·X^{4.3019} per unit,
  with no exact identity to normalize it (the one-step identities handle exactly one
  unit; the m ≥ 2 cross term K has only the convexity ceiling X^{(1+4ε)(1+4δ)}).
  Without an exact "division" (the narrative's word), each unit of chain leaves a fixed
  exponent of X un-cancelled, which is precisely the sense in which one "would stop at
  2/3 a priori": a bounded number of units lands the Chebyshev exponent strictly above
  1/2 (2/3 in the narrative's arithmetic), and only exact cancellation (Gauss at GL(1))
  drives it to 1/2 + O(ε). At GL(2) no cancellation mechanism of any quality between
  convexity and Lindelöf is known — that is Lemma A.2.

---

## 6. Falsifiability

**The falsifiable form (Lemma A.2(iii)(B)):** the m ~ √X chain closes **iff**
inf over the character box of R(μ⃗) = |𝔓(μ⃗)|·C(μ⃗)^{−1/4}·Z(μ⃗)^{−1} is ≥ X^{−o(1)}
(jointly with sup_box R ≤ X^{o(1)}). Dirichlet: R ≡ 1 (Gauss) — closes. GL(2) with
convexity-quality input: m_max = 1 + O(ε) — fails by §4's exponent.

**What would REFUTE the obstruction** (i.e., un-block the port's m ≥ 2 layers):
a Gauss-quality exact cancellation identity for iterated theta-lift periods of GL(2)
forms — concretely, any of:
1. an "iterated Rallis/Plancherel" identity K(μ₁,μ₂) = 1 (or ≥ (c₁c₂)^{−o(1)}) for the
   composite (U(2)×U(2) → U(4)) dual-pair kernel — the GL(2) analog of `WeilFinite`'s
   isometry clause (StatementTheta.lean:42) / the tree's `ChainScalar`
   (Statement.lean:244-251) with the per-step exact-scalar hypothesis actually proved for
   GL(2) periods;
2. an exact formula for the iterated local zeta product Z(μ₁,…,μ_m) as a product of
   stage factors (the normalization the Dirichlet kernel's gsum/√|D| prefactor provides);
3. a Lindelöf-in-the-tower theorem for L(1/2, f×Θ(μ⃗)) at C(μ⃗) ≍ X^{(4+16ε)√X}.

Any of these, iterated m times, gives inf_box R ≥ X^{−o(1)} and converts this page's
verdict from "blocked" to "missing lemma, now supplied". (The port would still face the
independent Claim C Selmer-growth input and the quantitative supply/interlacing layers —
see the prior port-analysis §5(iii), §5(iv).)

**What would ESTABLISH the obstruction unconditionally:**
1. prove that some character box in the anticyclotomic tower has
   inf R(μ⃗) ≤ X^{−c} for a fixed c > 0 (periods genuinely decay below the convexity
   scale — e.g., via ℓ-adic valuation growth of iterated-lift periods, the ℓ-adic side
   being where m = 1 discreteness does exist, per Vatsal's 0-or-unit theorem); or
2. prove the reduction: "inf_box R ≥ X^{−o(1)} in the tower ⟹ a currently open
   Lindelöf-quality statement for Rankin–Selberg central values at super-polynomial
   conductors" — making the missing input provably as hard as the target.

**The experiment that would settle it (feasible, decisive at the diagnostic level):**
compute R(μ₁,μ₂) (equivalently K) numerically for 11a1 over anticyclotomic μ's of
K = ℚ(√−7) at ℓ = 3 — the m1-lemma setting (Brandt module of level 11, 2×2; ray-class
characters of conductor 3ⁿ, n = 1…5) — by evaluating the two-step period via the Brandt
optimal-embedding sums and comparing with the product of the two one-step (Waldspurger)
periods. Signature of NO exact identity: K fluctuates like a normalized central value
(lognormal-ish, GRH/random-wave heuristics) rather than clustering at 1; signature of a
hidden identity: K = 1 to numerical precision for all pairs, as happens in the GL(1)
degeneration (where the same computation returns τ(μ₁)τ(μ₂)/√(c₁c₂) = 1 exactly). Caveat:
small n (conductors ≤ 3⁵·7²·11) can only be suggestive, not decisive; the decisive range
needs conductors where the convexity-vs-Lindelöf gap is visible (n ≥ 6–8, at the edge of
feasibility for exact Brandt theta sums).

---

## 7. Honest limits (what I did NOT check)

1. **Unpublished iterated-Rallis formulas.** I searched the Lean tree (the Rallis-shaped
   objects there are hypotheses/Props: `RallisHyp`, `ChainScalar`, `RallisAdj`,
   Statement.lean:232-251 — the tree proves them for its finite kernel model, not for
   GL(2) forms over ℚ) but I did NOT search arXiv/preprints beyond the prior run's
   literature review for an iterated/m-fold Rallis formula. Boisseau–Lu–Xue (arXiv:2601.01738)
   settle Bessel periods on unitary groups and their refinements; as far as the prior
   literature review verified, the *iterated m-fold composite* period is not among the settled
   cases. An unpublished exact formula would refute this page — flag, not theorem.
2. **The RS conductor model.** C(μ⃗) ≍ N^m·∏c_j² is the task's model. I verified its
   consistency with twist-conductor growth (cond(π⊗χ) | cond(π)·cond(χ)²) but did not
   compute the exact Rankin–Selberg conductor of f × Θ(μ₁⊠μ₂) (which would require
   pinning the isobaric type of Θ(μ₁⊠μ₂), a GL(2)- or GL(4)-valued object). The budget
   arithmetic is insensitive to constant-factor changes in C: only the exponent
   2·(2+8ε)·m per unit matters, and that is robust.
3. **The pin.** I used the charitable pin c_j ≍ X^{2+8ε} (the PageN 2-part of the
   chi-field level, ExistsPageN.lean:39). The full tower-character conductor also carries
   the q,d factors (log q ~ Y^{ε/5}, ExistsPageN.lean:30-31 — subexponential, so the true
   pin is larger and the failure worse). I also did not fully reconcile the host-level
   bookkeeping (QS ≤ 4n·x^{ε/100}, DataParams₂.lean:132, vs the chi-field 2^e ≍ x^{2+8ε}):
   the port's c_j is a modeling choice, made charitably.
4. **The absorption line.** The conversion "multiplicity win m ⇒ error divided by m" is
   my model of items 8 + `dZ0` (the tree implements the win through the weights
   wt = 1/(3o+1) [EFEHC:36] and the Frame.Shares equidistribution, not a literal division
   by m). The conclusion is insensitive (any polynomial win loses to the exponential
   conductor cost), but the exact constant m_max = 1.0526 is model-dependent.
5. **The 2/3.** Its derivation is narrative-only and not recoverable from the tree; my §5
   reconstruction ("without exact division, a bounded number of units lands the exponent
   strictly above 1/2") is an interpretation, flagged as such.
6. **m ~ √X.** Narrative (remark.txt:151-155), not a Lean constant; the tree's own
   constraint is 3m < t ≤ x^{400} (Params.lean:17; EventuallyRank…:5-8), i.e. m ≤ x^{400}/3,
   and √X is far inside it. I did not attempt to derive √X from the tree's constants.
7. **The literature citations** (GQT, W. Zhang, BLX, Vatsal, Waldspurger) are taken from
   the prior run's verified literature review; I did not re-verify the sources this run.
8. **The one-step formulas' exact shapes** at GL(2) (which L-value, which local factors)
   are used at the level of "exact identity with all μ-dependence in L and Z" — the
   factorization Lemma A.2(i) needs only that much; I did not track adjoint L-factors
   (L(1,Ad) normalizations), which are m-independent constants absorbed in Z.

---

## 8. Reproduction

```
# byte-verify the tree (from sources/):
for i in 01 02 03 04 05 06 07 08 09 10 11 12 13 14; do
  curl -sL -o lean.tar.gz.part$i https://alpo.ge/lean.tar.gz.part$i & done; wait
cat lean.tar.gz.part?? > lean.tar.gz && sha256sum lean.tar.gz
# expect 9631b4f020199e580ba86178cb56c6e9b09f690c2369a80dc4334aa93f49c7fc
tar xzf lean.tar.gz   # -> lean/src

# run the budget script (extracts from this page, re-parses the tree):
awk '/^```python$/{f=1;next}/^```$/{f=0}f' src/claima_const.py.md \
  > claima_const.py && python3 claima_const.py
# expect (verbatim): "CLAIMA BUDGET: chain fails by exponent ..."
# (all 16 constants print 'parsed' when AC_LEAN_TREE default resolves;
#  without the tree the same values are used from the embedded verbatim readings)
```
