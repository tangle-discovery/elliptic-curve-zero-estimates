---
kind: code
file: claima_const.py
language: python
---

# claima_const.py (runnable page)

Extract the code from the fenced block below to a file `claima_const.py` and run
`python3 claima_const.py`. Set `AC_LEAN_TREE` to the Lean tree's `src/` directory to
re-parse the constants from the tree (default: sources/lean/src,
the byte-verified extraction of https://alpo.ge/lean.tar.gz, sha256
9631b4f020199e580ba86178cb56c6e9b09f690c2369a80dc4334aa93f49c7fc); without the tree
the script falls back to constants embedded from this run's verbatim readings.

```python
#!/usr/bin/env python3
"""
claima_const.py -- Claim A (conductor-budget obstruction) for the AC -> GL(2)/11a1 port.

Deterministic, self-contained. No network, no randomness.

WHAT IT DOES
  (a) Parses the load-bearing constants from the Alpoge-Claude Lean tree
      (byte-verified this run: sha256 9631b4f020199e580ba86178cb56c6e9b09f690c2369a80dc4334aa93f49c7fc,
       239,275,554 bytes, extracted 1.4 GB) if the tree is present at the path
      given by env var AC_LEAN_TREE (default: sources/lean/src).
      If a file is missing/unparsable, it falls back to constants embedded from
      THIS RUN's verbatim readings (the verbatim Lean lines are embedded below as
      strings, each with its file:line).
  (b) Computes the budget arithmetic: the tree's own cost model (perBound m^3-term,
      LinkN linear-in-m + sha payment, etaSum vs dZ0 win, errorBracket m^2-term,
      GamOf m^5-term, PageN pin 2^e ~ x^{2+8eps}, 401 tower depth, la = 3/2 window
      aspect, ChebyshevInequalityOnWindows exponent 1/2+(eD+eL+7)eps) versus the
      GL(2) port conductor arithmetic C(mu) ~ N^m * prod c_j^2 at m ~ sqrt(X).
  (c) Prints the exponents and the verdict line:
      "CLAIMA BUDGET: chain fails by exponent ...; required input quality: ..."

Every number below traces to a file:line of the public tarball or to a displayed
formula. Verbatim Lean lines were re-measured this run by opening each file at
the cited lines (not copied from any prior page).

Usage:  python3 claima_const.py            # eps = 1/53 (any eps < 1/52 works)
        EPS=0.01 X0=1e6 python3 claima_const.py
        AC_LEAN_TREE=/path/to/lean/src python3 claima_const.py
"""
import os
import re
import sys
import math

# ----------------------------------------------------------------------------
# 0. Parameters (env-overridable). All eps below the tree's own bound eps < 1/52.
# ----------------------------------------------------------------------------
EPS = float(os.environ.get("EPS", 1.0 / 53.0))      # < 1/52 = 0.019230... [ExistsPageN.lean:45]
XS = [float(v) for v in os.environ.get("XS", "1e6,1e12,1e24").split(",")]
N_E = 11                                            # conductor of the 11a1 newform (LMFDB 11.a.3;
                                                    #   a_2=-2, a_3=-1, a_5=+1 -- not in the AC tree)
DELTA = float(os.environ.get("DELTA", 0.0))         # convexity deficiency delta in C^{1/4+delta}
TREE = os.environ.get("AC_LEAN_TREE", "sources/lean/src")

# ----------------------------------------------------------------------------
# 1. The measured constants. Each entry:
#      key: (path, regex, group-to-float converter, embedded fallback value,
#            verbatim Lean line(s) read this run, file:line)
# ----------------------------------------------------------------------------
MEASURED = {
    "eps_bound_1_52": dict(
        path="Development/AutomorphicArithmetic/CharacterBoxes/ExistsPageN.lean",
        regex=r"eps < 1 / 52",
        value=1.0 / 52.0,
        lines=["def VWinAt (psi : PChar) (Ct : R) : Prop :=",
               "  forall eps : R, 0 < eps -> eps < 1 / 52 -> ..."],
        where="ExistsPageN.lean:44-45 (verbatim: 'forall eps : ℝ, 0 < eps → eps < 1 / 52 →')",
        extract=lambda m: 1.0 / 52.0,
    ),
    "page_2p8eps": dict(
        path="Development/AutomorphicArithmetic/CharacterBoxes/ExistsPageN.lean",
        regex=r"def PageN .*x \^ \(2 \+ 8 \* eps\)",
        value=8.0,
        lines=["def PageN (eps x : R) (e : N) : Prop := x ^ (2 + 8 * eps) <= (2 : R) ^ e",
               "  ∧ (2 : R) ^ e <= 2 * x ^ (2 + 8 * eps)"],
        where="ExistsPageN.lean:39 (verbatim: 'x ^ (2 + 8 * eps) ≤ (2 : ℝ) ^ e ∧ (2 : ℝ) ^ e ≤ 2 * x ^ (2 + 8 * eps)')",
        extract=lambda m: 8.0,
    ),
    "tower_depth_401": dict(
        path="Development/AutomorphicArithmetic/CharacterBoxes/ExistsPageN.lean",
        regex=r"def VWin : Prop := ∀ ψ : PChar, VWinAt ψ 401",
        value=401.0,
        lines=["def VWin : Prop := forall psi : PChar, VWinAt psi 401"],
        where="ExistsPageN.lean:49 (verbatim: 'def VWin : Prop := ∀ ψ : PChar, VWinAt ψ 401')",
        extract=lambda m: 401.0,
    ),
    "tower_depth_400_rank": dict(
        path="Development/AutomorphicArithmetic/CharacterBoxes/EventuallyRankLeRpowOfLtOneDivFiftytwo.lean",
        regex=r"\(R\.t : ℝ\) ≤ s\.x \^ \(400 : ℝ\)",
        value=400.0,
        lines=["theorem UpperTheory.Top.eventually_rank_le_rpow_of_lt_one_div_fiftytwo :",
               "  ... (R.t : R) <= s.x ^ (400 : R)"],
        where="EventuallyRankLeRpowOfLtOneDivFiftytwo.lean:5-8 (verbatim: '(R.t : ℝ) ≤ s.x ^ (400 : ℝ)')",
        extract=lambda m: 400.0,
    ),
    "la_3_2": dict(
        path="Development/AutomorphicArithmetic/CharacterBoxes/EveryCharacter.lean",
        regex=r"zeroFreeAll_of_topG \(la := 3 / 2\)",
        value=1.5,
        lines=["theorem UpperTheory.Top.plugWin (hG : GlobalTheory.GLq.Green) (hV : UpperTheory.Top.VWin)",
               "  (h : Nonempty (Hyps (fun C => Closed C fun Fm _ => LinkN Fm) DRS)) : Formalism.HC.ZeroFreeAll :=",
               "  h.elim fun h => UpperTheory.Top.zeroFreeAll_of_topG (la := 3 / 2) (by norm_num) ..."],
        where="EveryCharacter.lean:8-10 (verbatim: 'zeroFreeAll_of_topG (la := 3 / 2) (by norm_num)')",
        extract=lambda m: 3.0 / 2.0,
    ),
    "chebyshev_7eps": dict(
        path="Formalism/SharpRestriction/RamificationFrobenius/TotientGaloisClasses/TopWin.lean",
        regex=r"\(1 : ℝ\) / 2 \+ \(eD \+ eL \+ 7\) \* eps",
        value=7.0,
        lines=["def ChebyshevInequalityOnWindows (L : Level) : Prop :=",
               "  ... exists x1 : R, forall x >= x1, x in (core Fm).Win -> L.Gm x <= x ^ ((1 : R) / 2 + (eD + eL + 7) * eps)"],
        where="TopWin.lean:26-28 (verbatim: 'Λ.Gm x ≤ x ^ ((1 : ℝ) / 2 + (eD + eL + 7) * eps)')",
        extract=lambda m: 7.0,
    ),
    "gapbig_1801": dict(
        path="Formalism/PeriodIntegrals/BesselPeriodGGP.lean",
        regex=r"1801 ≤ rk48 k r \+ t",
        value=1801.0,
        lines=["def GapBig (k r : N) (b : Fin (2 * r + 2) -> R) : Prop :=",
               "  exists t : N, Odd t ∧ rk48 k r + 5 <= t ∧ 1801 <= rk48 k r + t ∧ ..."],
        where="BesselPeriodGGP.lean:37-38 (verbatim: '1801 ≤ rk48 k r + t')",
        extract=lambda m: 1801.0,
    ),
    "perbound_m3": dict(
        path="Development/AbelianVarietyTheory/BlockTheory/ThetaLiftGeometry/PeriodLowerBounds.lean",
        regex=r"\(D\.R\.m : ℝ\) \^ 3 \* L\.etaSz",
        value=3.0,
        lines=["def perBound {D : D7} (L : SizeData2 D) (X : ErrX D) (C1 : R) (i : Fin 2) (u : D.what2.Word)",
               "  (w : D.what2.places.Pl) : R :=",
               "  -(sum j in SizeData2.lifts D, vNN X i u j w) -",
               "    C1 * ((D.R.f : R) * ((D.R.m : R) * (D.R.N D.R.m : R) * ((D.R.N D.R.m : R) + (D.R.t : R)) +",
               "      (D.R.m : R) ^ 3 * L.etaSz))"],
        where="PeriodLowerBounds.lean:14-18 (verbatim: '(D.R.m : ℝ) ^ 3 * L.etaSz')",
        extract=lambda m: 3.0,
    ),
    "errbracket_m2": dict(
        path="Formalism/SizeWindowBrackets/ErrorFormsWeakWindowsFalse.lean",
        regex=r"1 \+ \(m : ℝ\) \^ 2 / k",
        value=2.0,
        lines=["def errorBracketSizeWindows (x eps : R) (n nT nT2 m : N) (b k aE : R) : R :=",
               "  (nT : R) * aE * (1 + (m : R) ^ 2 / k)",
               "    + m * ((2 * n) * m * b * x ^ eps + nT2 * k * b * x ^ eps / (n * (n * x ^ (-eps))))"],
        where="ErrorFormsWeakWindowsFalse.lean:133-135 (verbatim: '(1 + (m : ℝ) ^ 2 / k)' and 'm * ((2 * n) * m * b * x ^ eps + ...)')",
        extract=lambda m: 2.0,
    ),
    "gamof_m5": dict(
        path="Formalism/SharpRestriction/GlobalTheoremInputs.lean",
        regex=r"\(D\.R\.m : ℝ\) \^ 5 \* D\.R\.f \* L\.sc\.L",
        value=5.0,
        lines=["def GamOf {D : D7} (L : SizeData2 D) : R := Real.exp (L.CGam * (D.R.m : R) ^ 5 * D.R.f * L.sc.L)"],
        where="GlobalTheoremInputs.lean:150 (verbatim: 'Real.exp (L.CGam * (D.R.m : ℝ) ^ 5 * D.R.f * L.sc.L)')",
        extract=lambda m: 5.0,
    ),
    "linkn_m1": dict(
        path="Formalism/SharpRestriction/GlobalTheoremInputs.lean",
        regex=r"etaSum L j ≤ \(L\.dZ0 j : ℝ\) \* \(C \* \(\(D\.R\.f : ℝ\) \* D\.R\.m \* L\.sc\.b \* L\.sc\.L \^ 2",
        value=1.0,
        lines=["def LinkN_at {D : D7} (L : SizeData2 D) (j : N) (C : R) : Prop :=",
               "  Summable (vvTerm D) ->",
               "    etaSum L j <= (L.dZ0 j : R) * (C * ((D.R.f : R) * D.R.m * L.sc.b * L.sc.L ^ 2 +",
               "      Real.log L.sc.x ^ 2 * L.Nc) + sum' l, vvTerm D l)"],
        where="GlobalTheoremInputs.lean:40-43 (verbatim: 'etaSum L j ≤ (L.dZ0 j : ℝ) * (C * ((D.R.f : ℝ) * D.R.m * L.sc.b * L.sc.L ^ 2 + Real.log L.sc.x ^ 2 * L.Nc) + ∑' l, vvTerm D l)')",
        extract=lambda m: 1.0,
    ),
    "winpair_401_400": dict(
        path="Development/AutomorphicArithmetic/CharacterBoxes/WinPairs.lean",
        regex=r"show \(401 : ℝ\) = 1 \+ 400 by norm_num",
        value=401.0,
        lines=["  rw [Real.mul_rpow hk0 hx'0, show (401 : R) = 1 + 400 by norm_num, Real.rpow_add ...",
               "  exact mul_le_mul_of_nonneg_right (hMk400.trans (hWM.trans hWx')) ..."],
        where="WinPairs.lean:78-80 (verbatim: 'show (401 : ℝ) = 1 + 400 by norm_num'; the load-bearing use is (k·x')^400 = k^400·x'^400 ≤ x'^401 via k^400 ≤ x' at :80)",
        extract=lambda m: 401.0,
    ),
    "plancherel": dict(
        path="Formalism/HermitianLattices/StatementTheta.lean",
        regex=r"∑ γ, ‖weilS Q f γ‖ \^ 2 = ∑ γ, ‖f γ‖ \^ 2",
        value=1.0,
        lines=["def WeilFinite : Prop :=",
               "  forall (D : Type) ... (Q : D -> C), IsUQuad Q -> Nondeg Q ->",
               "    (forall f : D -> C, weilS Q (weilS Q f) = fun gamma => f (-gamma)) /\\",
               "    (forall f : D -> C, sum gamma, ||weilS Q f gamma|| ^ 2 = sum gamma, ||f gamma|| ^ 2) /\\",
               "    (forall f : D -> C, weilS Q (weilT Q (weilS Q (weilT Q (weilS Q (weilT Q f))))) =",
               "      fun gamma => gsum Q / ((Real.sqrt (Fintype.card D) : R) : C) * f (-gamma))"],
        where="StatementTheta.lean:39-44 (verbatim clause :42 '∑ γ, ‖weilS Q f γ‖ ^ 2 = ∑ γ, ‖f γ‖ ^ 2'; clause :43-44 the gsum Q/√|D| normalization = |gsum|² = |D|, the Gauss identity in kernel form)",
        extract=lambda m: 1.0,
    ),
    "gaussop_card": dict(
        path="Formalism/ThetaLiftIndependence/Statement.lean",
        regex=r"gaussOp ψ ρ \(gaussOpDual ψ ρ v\) = \(Fintype\.card 𝔽 : ℂ\) • v",
        value=1.0,
        lines=["def GaussOp : Prop :=",
               "  forall (F V : Type) ... (psi : AddChar F C) (rho : F^x ->* (V ->l[C] V)), psi ≠ 1 ->",
               "    forall v : V, sum c : F^x, rho c v = 0 ->",
               "      gaussOp psi rho (gaussOpDual psi rho v) = (Fintype.card F : C) • v /\\",
               "      gaussOpDual psi rho (gaussOp psi rho v) = (Fintype.card F : C) • v"],
        where="ThetaLiftIndependence/Statement.lean:208-213 (verbatim: 'gaussOp ψ ρ (gaussOpDual ψ ρ v) = (Fintype.card 𝔽 : ℂ) • v' -- the finite-field Gauss identity g·g* = |𝔽| exactly)",
        extract=lambda m: 1.0,
    ),
    "rallishyp": dict(
        path="Formalism/ThetaLiftIndependence/Statement.lean",
        regex=r"inner 𝕜 \(θ x\) \(θ y\) = c \* L \* \(∏ v ∈ Pset, Z v\) \* inner 𝕜 x y",
        value=1.0,
        lines=["def RallisHyp {k E F P : Type*} ... (theta : E ->l[k] F) (S : Submodule k E)",
               "  (Pset : Finset P) (c L : k) (Z : P -> k) : Prop :=",
               "  forall x in S, forall y in S, inner k (theta x) (theta y) = c * L * (prod v in Pset, Z v) * inner k x y"],
        where="ThetaLiftIndependence/Statement.lean:232-235 (verbatim: 'inner 𝕜 (θ x) (θ y) = c * L * (∏ v ∈ Pset, Z v) * inner 𝕜 x y' -- the tree's own Rallis inner-product hypothesis: one step = c·L·(local zeta product)·⟨x,y⟩)",
        extract=lambda m: 1.0,
    ),
    "chainscalar": dict(
        path="Formalism/ThetaLiftIndependence/Statement.lean",
        regex=r"downChain T m \(LinearMap\.adjoint \(downChain T m\) x\) = \(∏ j ∈ Finset\.range m, c j\) • x",
        value=1.0,
        lines=["def ChainScalar : Prop :=",
               "  ... (T : forall j, E (j + 1) ->l[k] E j) (S : forall j, Submodule k (E j)) (c : N -> k),",
               "    (forall j, forall x in S j, T j (LinearMap.adjoint (T j) x) = c j • x) ->",
               "    (forall j, forall x in S j, LinearMap.adjoint (T j) x in S (j + 1)) ->",
               "    forall (m : N), forall x in S 0,",
               "      downChain T m (LinearMap.adjoint (downChain T m) x) = (prod j in Finset.range m, c j) • x"],
        where="ThetaLiftIndependence/Statement.lean:244-251 (verbatim: 'downChain T m (LinearMap.adjoint (downChain T m) x) = (∏ j ∈ Finset.range m, c j) • x' -- the m-fold chain is the product of one-step scalars ONLY under the per-step exact-scalar hypothesis)",
        extract=lambda m: 1.0,
    ),
}


def read_line(path, lineno):
    try:
        with open(path, "r", encoding="utf-8", errors="replace") as fh:
            for i, ln in enumerate(fh, 1):
                if i == lineno:
                    return ln.rstrip("\n")
    except OSError:
        return None
    return None


def parse_tree(key, spec):
    """Try to re-derive the constant from the Lean tree itself."""
    full = os.path.join(TREE, spec["path"])
    if not os.path.isfile(full):
        return None, "file not found"
    try:
        text = open(full, "r", encoding="utf-8", errors="replace").read()
    except OSError:
        return None, "unreadable"
    m = re.search(spec["regex"], text)
    if not m:
        return None, "regex not matched"
    lineno = text[: m.start()].count("\n") + 1
    verbatim = read_line(full, lineno)
    return spec["extract"](m), (verbatim or "<line too long>")


def fmt(v):
    if v is None:
        return "MISS"
    if float(v) == int(float(v)):
        return str(int(float(v)))
    return ("%.6f" % v).rstrip("0").rstrip(".")


def main():
    print("=" * 100)
    print("CLAIM A: conductor-budget obstruction for the AC->GL(2)/11a1 port")
    print("Lean tree: %s" % (TREE if os.path.isdir(TREE) else "(absent -- using embedded constants)"))
    print("=" * 100)

    # ---- (a) constants table -------------------------------------------------
    consts = {}
    print("\n[1] CONSTANTS RE-MEASURED FROM THE LEAN TREE THIS RUN (parse-or-embed)")
    print("-" * 100)
    hdr = "%-18s %-8s %-10s %s" % ("constant", "value", "source", "file:line (verbatim anchor)")
    print(hdr)
    print("-" * 100)
    for key, spec in MEASURED.items():
        parsed, verbatim = parse_tree(key, spec)
        if parsed is not None:
            consts[key] = parsed
            src = "parsed"
            note = spec["where"]
            vline = verbatim if verbatim else ""
            print("%-18s %-8s %-10s %s" % (key, fmt(parsed), src, note))
            print("%-18s %-8s %-10s   verbatim: %s" % ("", "", "", vline[:96]))
        else:
            consts[key] = spec["value"]
            print("%-18s %-8s %-10s %s" % (key, fmt(spec["value"]), "EMBEDDED", spec["where"]))
            print("%-18s %-8s %-10s   (tree unreadable at this key: %s)" % ("", "", "", verbatim))

    eps = EPS
    eps_bound = consts["eps_bound_1_52"]
    assert 0 < eps < eps_bound, "eps must be < the tree's bound 1/52 (VWinAt, ExistsPageN.lean:45)"
    page_exp = 2.0 + consts["page_2p8eps"] * eps        # the PageN pin: 2^e ~ x^{2+8eps}
    la = consts["la_3_2"]
    cheb = consts["chebyshev_7eps"]
    m3 = consts["perbound_m3"]
    m2 = consts["errbracket_m2"]
    m5 = consts["gamof_m5"]

    print("\n[2] THE TREE'S OWN COST MODEL (Dirichlet case) -- all costs POLYNOMIAL in m, win ~ m")
    print("-" * 100)
    print("  win   : multiplicity m (narrative item 8, remark.txt:151-155 'Time to take m like sqrt X';")
    print("          dZ0 = finrank Zj mu0 j, DataParams2.lean:194; the dZ0 multiplier of LinkN_at)")
    print("  cost  : perBound   C1*f*(m*N(m)*(N(m)+t) + m^%d*etaSz)   [PeriodLowerBounds.lean:14-18]" % int(m3))
    print("  cost  : LinkN_at   dZ0*(C*(f*m*b*L^2 + log^2 x * Nc) + sum vvTerm)  [GlobalTheoremInputs.lean:40-43]")
    print("          (b = exp(x^eps), L = x^eps [Scale, DataParams2.lean:24-25]; sha payment: sum vvTerm,")
    print("           bounded by VVle with B = sqrt(exp(x^eps)) [ExistsPageN.lean:42,12-17])")
    print("  cost  : errorBracketSizeWindows ~ nT*aE*(1+m^%d/k) + m*(2n*m*b*x^eps+...)  [ErrorFormsWeakWindowsFalse.lean:133-135]" % int(m2))
    print("  cost  : GamOf      exp(CGam*m^%d*f*L)                  [GlobalTheoremInputs.lean:150]" % int(m5))
    print("  cost  : flG        C*f*N(m)^2*log_b(p,a)+...           [GlobalTheoremInputs.lean:100-102]")
    print("  RESULT: every cost term is polynomial in m (m^1..m^5, N(m)=k+m(t+1) linear in m);")
    print("          the ANALYTIC-CONDUCTOR cost is EXACTLY ZERO -- prepaid by the Gauss identity")
    print("          |tau(mu)|^2 = cond(mu): WeilFinite Plancherel clause (StatementTheta.lean:42),")
    print("          gsum/sqrt|D| triple-composition clause (StatementTheta.lean:43-44), GaussOp")
    print("          (Statement.lean:208-213: gaussOp*gaussOpDual = card F exactly).")
    print("          Hence the m-fold chain closes at m ~ sqrt(X) (the tree proves it: MainConclusion).")

    print("\n[3] THE 2/3 STOPPING POINT (narrative item 14, remark.txt:164-166) -- MEASURED, WITH A CORRECTION")
    print("-" * 100)
    print("  narrative : 'precise computation of the \"cost\" of each lift, showing that one would")
    print("              stop at 2/3 a priori ... need for \"division\".'  [remark.txt:164-166]")
    print("  tree      : NO '2/3' zero-free exponent exists anywhere in the Lean tree. The tree's")
    print("              ZeroFreeOn is at 1/2 (ExplicitFormulaErrorOfHostConditions.lean:14).")
    print("  la        : zeroFreeAll_of_topG takes ANY 1 < la (ZeroFreeAllOfTopG.lean:26, hla : 1 < la);")
    print("              la = 3/2 is a convenience fixed at plugWin (EveryCharacter.lean:10). la is the")
    print("              WINDOW ASPECT: FamCore.Windows la = windows [Y, Y^la] (FamCore.lean:155-156);")
    print("              winPairs windows [Z, Z^(3/2)] (WinPairs.lean:7). The zero-free exponent theta")
    print("              is whatever the Chebyshev bound Gm <= x^theta gives (TopWin.lean:28: theta =")
    print("              1/2 + (eD+eL+7)*eps) -- la does not enter theta.")
    print("  CORRECTION (finding): the prior port-analysis claims 'the 2/3 is exactly 1 - 1/la with")
    print("              la := 3/2'. That is arithmetically WRONG: 1 - 1/la = 1 - 2/3 = 1/3 for la = 3/2.")
    print("              The consistent identities are 1/la = 2/3 or 1 - 1/la = 1/3. Neither appears in")
    print("              the tree. The honest statement: 2/3 is narrative-only; the a-priori cost of each")
    print("              unit of chain (before the Gauss identity prepays it) is a fixed exponent per unit,")
    print("              which without exact division would land the zero-free exponent strictly above 1/2")
    print("              (2/3 in the narrative); the 'division' is bought by |tau|^2 = cond exactly in the")
    print("              Dirichlet case and has NO known GL(2) analog (this lemma).")
    print("  computed  : 1/la = %.6f ; 1 - 1/la = %.6f (neither equals 2/3 except 1/la itself)" % (1 / la, 1 - 1 / la))

    print("\n[4] THE TWO-STEP SEESAW CONDUCTOR ARITHMETIC (m = 2), written out")
    print("-" * 100)
    print("  Step 0 (exact, both cases).  P(mu1,mu2) = <theta_mu2(theta_mu1 f), g>  -- the m-fold period.")
    print("  Step 1 (exact adjointness; the tree's KerAdjoint, Statement.lean:29-33; LatSeeSaw :186-198):")
    print("            <theta_mu2(theta_mu1 f), g> = <theta_mu1 f, theta'_mu2 g> = <f, theta'_mu1 theta'_mu2 g>.")
    print("            Cost 0. This is the seesaw; in the GL(1) degeneration it is an ISOMETRY")
    print("            (WeilFinite :42), so nothing is lost.")
    print("  Step 2 (one-step Rallis at the outer pairing; GQT arXiv:1207.4709 Thm 1.3; the tree's")
    print("            RallisHyp, Statement.lean:232-235):  <f, theta'(...)>^2 = c*L*(prod Z_v)*<.,.>.")
    print("            PROVED for ONE step. The composite L-value is L(1/2, f x Theta(mu1 x mu2)),")
    print("            analytic conductor C(mu1,mu2) ~ N^2 * c1^2 * c2^2  [task model; consistent with")
    print("            twist-conductor growth cond(pi (x) chi) | cond(pi)*cond(chi)^2].")
    print("  Step 3 (the cross term). The composite does NOT factor into stage L-values; define")
    print("            K(mu1,mu2) := R(mu1,mu2) / (R^(1)(mu1) * R^(2)(mu2)).")
    print("            Convexity ceiling (task-prescribed form): |K| <= C(c1*c2)^(1/4+delta),")
    print("            C(c1 c2) := N * c1 * c2. Needed: K = X^(-o(1)).")
    print("            At the PageN pin c_j = x^{2+8eps} = x^{%.4f}:" % page_exp)
    print("              log C(mu1,mu2) = 2 log N + 4*(2+8eps)*log x = %.4f * log x (N = %d)"
          % (4.0 * page_exp, N_E))
    print("              stage conductors: N * c_j^2 = N * x^{%.4f}" % (2.0 * page_exp))
    print("              cross conductor C(c1 c2) = N * x^{%.4f}; ceiling |K| <= x^{%.4f*(1/4+delta)}"
          % (2.0 * page_exp, 2.0 * page_exp))
    print("              i.e. |K| <= x^{(1+4eps)(1+4delta)} per pair at delta -> 0: x^{%.4f}"
          % (2.0 * page_exp / 4.0))

    print("\n[5] BUDGET LEDGER AT m ~ sqrt(X) (the m-fold chain)")
    print("-" * 100)
    print("  Pin (charitable): c_j = X^{2+8eps} [PageN, ExistsPageN.lean:39]; N = %d; eps = %.6f < 1/52;" % (N_E, eps))
    print("  m = sqrt(X) [narrative item 8, remark.txt:151-155].")
    print("  GL(2) conductor model: C(mu_vec) ~ N^m * prod c_j^2 = N^m * X^{2(2+8eps)m}.")
    print("  Available absorption (the tree's own budget): the tower's normalized contribution must")
    print("  fit inside Gm <= x^{1/2+(eD+eL+%d)eps} [TopWin.lean:28]; multiplicity win m divides the" % int(cheb))
    print("  error [item 8; dZ0]. In log_X-units the absorption line is:")
    print("      A = 1/2 + (eD+eL+%d)*eps + log_X m  =  1 + (eD+eL+%d)*eps  +  O(1)   [log_X m = 1/2]"
          % (int(cheb), int(cheb)))
    print("  Convexity-quality GL(2) line (the cross terms at C^{1/4+delta}):")
    print("      B = (1/4+delta) * log_X C(mu_vec) = (1/4+delta) * m * (2*(2+8eps) + log_X N)")
    print("        = (1+4eps)(1+4delta) * m  +  (1/4+delta)*m*log_X N")
    print("  Maximal sustainable chain length (B <= A):")
    m_unit = 2.0 * (2.0 + 8.0 * eps)
    m_max = (1.0 + 7.0 * eps) / ((0.25 + DELTA) * m_unit)
    print("      m_max = (1 + 7*eps) / ((1/4+delta)*(4+16eps)) = %.6f   at delta = %g" % (m_max, DELTA))
    print("      (with eD,eL >= 0 folded into the 7*eps slack; N-term omitted as N = %d is tiny)" % N_E)
    print("  REQUIRED m = sqrt(X): the deficit factor is sqrt(X)/m_max.")
    print()
    print("  %-10s %-12s %-14s %-14s %-14s %-16s" % ("X", "m=sqrt X", "log_X C", "B=(1/4+d)log_X C", "A=budget", "verdict B-A"))
    for X in XS:
        m = math.sqrt(X)
        logX = math.log(X)
        logC = m * (math.log(N_E) + 2.0 * (2.0 + 8.0 * eps) * logX)
        logX_C = logC / logX
        B = (0.25 + DELTA) * logX_C
        A = 1.0 + 7.0 * eps + 0.5  # 1/2 (main) + (eD+eL+7)eps + log_X m = 1/2
        print("  %-10.0e %-12.4g %-14.4f %-14.4f %-14.4f %-16.4f"
              % (X, m, logX_C, B, A, B - A))

    print("\n[6] DIRICHLET-vs-GL(2) PER-UNIT TABLE (what one unit of chain buys / costs)")
    print("-" * 100)
    print("  buys (both)  : +1 multiplicity (dZ0-type; error divided by ~m over the box)")
    print("  costs (Dir.) : polynomial-in-m bookkeeping only (m^%d, m^%d, m^%d, m^1, N(m)^2 terms);"
          % (int(m3), int(m2), int(m5)))
    print("                 analytic-conductor cost 0: |tau(mu)|^2 = cond(mu) EXACTLY")
    print("                 [WeilFinite :42 + :43-44; GaussOp Statement.lean:208-213]")
    print("  costs (GL2)  : analytic conductor multiplies by ~ N * c_j^2 = N * X^{%.4f} per unit --" % (2.0 * page_exp))
    print("                 i.e. log-cost per unit = %.4f * log X + log N; NO exact identity known to" % (2.0 * page_exp))
    print("                 normalize it (one-step Rallis/GGP handle exactly one unit; the m>=2 cross")
    print("                 term K has only the convexity ceiling X^{%.4f*(1/4+delta)})" % (2.0 * page_exp))

    print("\n[7] VERDICT")
    print("-" * 100)
    X = XS[-1]
    m = math.sqrt(X)
    logX = math.log(X)
    logC = m * (math.log(N_E) + 2.0 * (2.0 + 8.0 * eps) * logX)
    B = (0.25 + DELTA) * logC / logX
    A = 1.0 + 7.0 * eps + 0.5
    fail_exp = B - A
    print("  Dirichlet case : chain CLOSES at m ~ sqrt(X) (conductor cost prepaid by the Gauss")
    print("                   identity; the tree proves the end-to-end theorem).")
    print("  GL(2) case     : under the PROVED one-step formulas + convexity-quality cross-term control")
    print("                   only, the maximal sustainable chain length is m_max = %.4f = O(1)" % m_max)
    print("                   (exactly the m = 1 layer that IS proved), versus m ~ sqrt(X) required:")
    print("                   the chain fails by exponent %.4f * log X  (X = %.0e), i.e. super-polynomially."
          % (fail_exp, X))
    print("  The m ~ sqrt(X) chain closes iff inf over the character box of R(mu_vec) >= X^{-o(1)}")
    print("  with R := |P(mu_vec)| * C(mu_vec)^{-1/4} * (local zeta product)^{-1}  (Dirichlet: R = 1 exactly).")
    print()
    print("CLAIMA BUDGET: chain fails by exponent %.4f (in units of log X, at X = %.0e, eps = %.6f, "
          "delta = %g); required input quality: Lindelof-in-the-tower, i.e. inf_box R(mu_vec) >= "
          "X^{-o(1)} (Gauss-quality exact cancellation for iterated theta-lift periods); available "
          "quality: convexity C^{1/4+delta} with delta = %g."
          % (fail_exp, X, eps, DELTA, DELTA))
    return 0


if __name__ == "__main__":
    sys.exit(main())
```
