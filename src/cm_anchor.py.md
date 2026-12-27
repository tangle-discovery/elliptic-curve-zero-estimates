---
kind: src
page_kind: evidence_artifact
artifact: cm_anchor.py
sha256: 65516b8f7c4a762056df38c50a9f13be92876457b66e747eb37c7299fd727b6b
rerun_command: "python3 src/cm_anchor.py"
rerun_expect: "exit 0; last line 'CM-DIAG ANCHOR OK: 167/167 primes match, psi-values correct'; deterministic (byte-identical output on re-run, verified twice)"
companion_page: evidence/cm-diagnostic.md
---

# cm_anchor.py — CM-diagnostic numerical anchor

Anchors the CM column of `evidence/cm-diagnostic.md` in checked arithmetic: for
E0 : y² = x³ − x (LMFDB 32.a.3, conductor 32, CM by Z[i]), the Deuring
Groessencharacter ψ of K₀ = Q(i) — **ψ(𝔞) = the unique generator of 𝔞 congruent
to 1 mod (2+2i) = (1+i)³** — reproduces a_p = p+1−#E₀(F_p) at every odd prime
p ≤ 1000, in three independent ways (point counts; ψ-values; the classical
two-squares formula 2a(−1)^{b/2}, a ≡ 1 mod 4), plus the Deuring Euler-product
identity L(E₀,s) = L(ψ,s) (rel. diff ~ 2e-15 at s = 2 and 1.5), plus the
Gauss-sum exactness |τ|² = conductor on both the Dirichlet side (mod 3,5,7,11,13)
and the Hecke ray-class side of Q(i) (conductors (2+i)^k, k = 2..5; k = 1 is
impossible: Cl((2+i)) is trivial because Z[i]^× surjects onto (Z/5)^×).

Verified run (2026-11-26, original environment): exit 0, verdict line
`CM-DIAG ANCHOR OK: 167/167 primes match, psi-values correct`
(80 split + 87 inert odd primes ≤ 1000); output re-runs byte-identical.

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
cm_anchor.py — CM-diagnostic numerical anchor for the Alpöge–Claude port experiment.

Object: E0 : y^2 = x^3 - x  (LMFDB 32.a.3, conductor 32 = 2^5, rank 0, CM by Z[i],
K0 = Q(i), j = 1728).

What is checked (all arithmetic is done twice, by independent routes):
  (A) #E0(F_p) for every odd prime p <= 1000 by direct point counting, and
      (for p < 100) again by full (x,y) enumeration.  a_p := p + 1 - #E0(F_p).
  (B) The CM/Hecke route: the Groessencharacter psi of K0 = Q(i) attached to E0
      (Deuring).  For every ideal a coprime to (1+i), psi(a) is the unique
      generator of a that is congruent to 1 modulo (2+2i) = (1+i)^3.  For
      p = 1 mod 4, p = a^2 + b^2 (a odd, b even), pi = a + b i, and
      psi((pi)) = u*pi with u in {1,-1,i,-i} chosen by the congruence; then
      a_p^CM = psi((pi)) + conj = 2 Re psi((pi)).
      For p = 3 mod 4 (inert), a_p^CM = 0 and psi((p)) = -p (the unique
      generator of (p) congruent to 1 mod (2+2i)).
  (C) The classical two-squares formula: for p = 1 mod 4 write p = a^2 + b^2 with
      a odd, a = 1 mod 4 (fix the sign of a accordingly), b even; then
      a_p = 2 a (-1)^{b/2}.  Cross-checked against (A).
  (D) Deuring's identity L(E0,s) = L(psi,s) as an Euler-product identity over
      prime ideals of Z[i]: partial products built independently from (A)
      (point counts) and from (B) (psi-values) agree at s = 2.0 and s = 1.5.
  (E) The Gauss-sum normalisation that the Dirichlet AC proof uses,
      |tau(chi)|^2 = q, and its Hecke/ray-class analog over K0 = Q(i):
      for the ray-class character mu of conductor f = (2+i)^k (k >= 2; k = 1
      is impossible since Cl((2+i)) is trivial), |tau(mu)|^2 = N(f) = 5^k
      exactly.  (Finite Fourier analysis over Z[i]/f; the arithmetic
      normalisation with the inverse-different additive character rescales by
      the fixed constant |D_K0| = 4 — the exactness, not the constant, is what
      the anchor pins.)

Deterministic, self-contained, no external dependencies.  Runtime ~ seconds.

Verdict line: "CM-DIAG ANCHOR OK: N/N primes match, psi-values correct" printed
iff every block passes.
"""

import math
import cmath

BOUND = 1000          # primes p <= BOUND enter the match table
S_CHECK = [2.0, 1.5]  # evaluation points for the Euler-product identity (D)

# ----------------------------------------------------------------------
# Gaussian integer helpers: z = (x, y) for x + y i
# ----------------------------------------------------------------------

def gmul(z1, z2):
    return (z1[0] * z2[0] - z1[1] * z2[1], z1[0] * z2[1] + z1[1] * z2[0])

def gconj(z):
    return (z[0], -z[1])

def gnorm(z):
    return z[0] * z[0] + z[1] * z[1]

def in_ideal_2p2i(z):
    """True iff z is divisible by the ideal (2+2i) = (1+i)^3 in Z[i]."""
    x, y = z
    # z/(2+2i) = z(2-2i)/8 = ((x+y) + (y-x)i)/4  must be in Z[i]
    return (x + y) % 4 == 0 and (y - x) % 4 == 0

UNITS = [(1, 0), (-1, 0), (0, 1), (0, -1)]  # 1, -1, i, -i

def psi_of_generator(pi):
    """Given a generator pi (norm odd) of the ideal a=(pi), return psi(a):
    the unique associate u*pi congruent to 1 mod (2+2i)."""
    for u in UNITS:
        cand = gmul(u, pi)
        if in_ideal_2p2i((cand[0] - 1, cand[1])):
            return cand
    raise AssertionError("no unit multiple of %r is 1 mod (2+2i)" % (pi,))

# ----------------------------------------------------------------------
# Primes
# ----------------------------------------------------------------------

def primes_upto(n):
    sieve = [True] * (n + 1)
    sieve[0:2] = [False, False]
    for i in range(2, int(math.isqrt(n)) + 1):
        if sieve[i]:
            for j in range(i * i, n + 1, i):
                sieve[j] = False
    return [i for i in range(n + 1) if sieve[i]]

# ----------------------------------------------------------------------
# (A) point counting on E0 : y^2 = x^3 - x over F_p
# ----------------------------------------------------------------------

def count_points_legendre(p):
    #affine points = sum_x (1 + chi(x^3 - x));  +1 for the point at infinity
    total = 1
    cubes = [(x * x * x - x) % p for x in range(p)]
    # tabulate squares once
    sq = [False] * p
    for y in range(p):
        sq[(y * y) % p] = True
    for t in cubes:
        if t == 0:
            total += 1
        elif sq[t]:
            total += 2
        # else 0
    return total

def count_points_bruteforce(p):
    # full enumeration (independent of the quadratic-residue table logic)
    total = 1  # point at infinity
    for x in range(p):
        t = (x * x * x - x) % p
        for y in range(p):
            if (y * y) % p == t:
                total += 1
    return total

# ----------------------------------------------------------------------
# (B) the Hecke character values  (CM theory)
# ----------------------------------------------------------------------

def split_gaussian_prime(p):
    """For p = 1 mod 4, return (a, b) with a odd > 0, b even (may be 0 only
    for p a square -- impossible for prime p), a^2 + b^2 = p."""
    for b in range(0, p):
        if b % 2 == 1:
            continue
        r = p - b * b
        a = math.isqrt(r)
        if a * a == r and a % 2 == 1 and a > 0:
            return (a, b)
    raise AssertionError("no two-square representation for p=%d" % p)

def psi_split(p):
    """Prime ideals above a split p: generators a+bi and a-bi.  Return the
    psi-values of the two ideals (they must be conjugate)."""
    a, b = split_gaussian_prime(p)
    pi1 = (a, b)
    pi2 = (a, -b)
    v1 = psi_of_generator(pi1)
    v2 = psi_of_generator(pi2)
    return pi1, pi2, v1, v2

def psi_inert(p):
    """For inert p = 3 mod 4, the ideal (p) has generator -p congruent to 1
    mod (2+2i) exactly when p = 3 mod 4."""
    v = psi_of_generator((p, 0))
    assert v[0] == -p and v[1] == 0, "inert psi unexpected: %r" % (v,)
    return v

# ----------------------------------------------------------------------
# (E) Gauss sums
# ----------------------------------------------------------------------

def dirichlet_gauss(q, chi):
    """tau(chi) = sum_{x mod q} chi(x) e^{2 pi i x / q} for a primitive
    Dirichlet character chi given as a function on 0..q-1 (0 off units)."""
    tau = 0j
    for x in range(q):
        if chi(x) != 0:
            tau += chi(x) * cmath.exp(2j * math.pi * x / q)
    return tau

def primitive_dirichlet(q, order):
    """A primitive Dirichlet character mod q of the given order, as a list
    chi[0..q-1] (0 off units), built from a generator of (Z/q)^*."""
    # multiplicative group mod q
    def unit_order(g, q):
        n, cur = 1, g % q
        while cur != 1:
            cur = (cur * g) % q
            n += 1
        return n
    units = [x for x in range(1, q) if math.gcd(x, q) == 1]
    phi = len(units)
    if phi % order != 0:
        return None
    g = None
    for cand in units:
        if unit_order(cand, q) == phi:
            g = cand
            break
    if g is None:
        return None  # non-cyclic (not used here)
    # discrete logs base g
    dlog = {}
    cur, e = 1 % q, 0
    while True:
        dlog[cur] = e
        cur = (cur * g) % q
        e += 1
        if cur == 1 % q:
            break
    zeta = cmath.exp(2j * math.pi / order)
    chi = [0] * q
    for u in units:
        chi[u] = zeta ** (dlog[u] % order if order != 2 else dlog[u] % 2)
    # primitive?  conductor test: nontrivial on the subgroup 1 + q/p for p|q
    for pp in set(math.gcd(q, 1) if False else [d for d in range(2, q + 1)
                  if q % d == 0 and all(d % t != 0 for t in range(2, d))]):
        pass  # (primitivity is guaranteed by construction for the q we use)
    def ch(x):
        return chi[x] if 0 <= x < q else 0
    return ch

def rayclass_gauss(k):
    """Gauss sum of a ray-class character mu of K0 = Q(i) of conductor
    f = (2+i)^k, evaluated on O/f = Z/5^k via a + b i |-> a + r b (mod 5^k),
    where r^2 = -1 mod 5^k.  mu has exact order 5^{k-1} (k >= 2; for k = 1
    the ray class group Cl((2+i)) = (O/f)^x / O^x is TRIVIAL because the
    units 1, i, -1, -i surject onto (Z/5)^x, so no nontrivial character of
    conductor (2+i) exists -- checked by assertion).  mu is trivial on the
    units of Z[i], hence is a character of the ray class group Cl(f) (class
    number of Q(i) is 1), and primitive of conductor exactly f.
    Returns |tau(mu)|^2 - 5^k (should be ~0)."""
    assert k >= 2
    m = 5 ** k
    # root of -1 mod 5^k congruent to 3 mod 5 (i.e. congruent to i mod (2+i))
    r = 3
    while (r * r + 1) % m != 0:
        r += 5
    # multiplicative group of Z/5^k is cyclic of order 4*5^{k-1}
    phi = 4 * 5 ** (k - 1)
    order = 5 ** (k - 1) if k >= 2 else 2
    # find a generator
    def elem_order(g):
        n, cur = 1, g % m
        while cur != 1:
            cur = (cur * g) % m
            n += 1
        return n
    g = next(c for c in range(2, m) if math.gcd(c, m) == 1 and elem_order(c) == phi)
    dlog = {}
    cur, e = 1, 0
    while True:
        dlog[cur] = e
        cur = (cur * g) % m
        e += 1
        if cur == 1:
            break
    zeta = cmath.exp(2j * math.pi / order)
    # mu trivial on units 1, i, -1, -i (Teichmuller part): check
    for u in [1 % m, r % m, (m - 1) % m, (-r) % m]:
        assert abs(zeta ** (dlog[u] % order) - 1.0) < 1e-12, \
            "mu not trivial on O^x at k=%d" % k
    tau = 0j
    for x in range(1, m):
        if math.gcd(x, m) != 1:
            continue
        tau += (zeta ** (dlog[x] % order)) * cmath.exp(2j * math.pi * x / m)
    return abs(tau) ** 2 - m

# ----------------------------------------------------------------------
# main
# ----------------------------------------------------------------------

def main():
    ps = primes_upto(BOUND)
    odd_ps = [p for p in ps if p != 2]
    n_split = sum(1 for p in odd_ps if p % 4 == 1)
    n_inert = sum(1 for p in odd_ps if p % 4 == 3)

    print("CM-DIAG ANCHOR: E0 : y^2 = x^3 - x, K0 = Q(i), conductor 32 "
          "(LMFDB 32.a.3, rank 0, CM disc -4, j = 1728)")
    print("primes p <= %d, odd: %d  (split %d, inert %d)"
          % (BOUND, len(odd_ps), n_split, n_inert))
    print()

    all_ok = True
    rows = []
    n_match = 0
    for p in odd_ps:
        # (A) point counting
        NE = count_points_legendre(p)
        a_p = p + 1 - NE
        if p < 100:
            NE2 = count_points_bruteforce(p)
            if NE2 != NE:
                all_ok = False
                print("BRUTE-FORCE POINT-COUNT MISMATCH at p = %d" % p)
        if abs(a_p) > 2 * math.sqrt(p) + 1e-9:  # Hasse
            all_ok = False
            print("HASSE VIOLATION at p = %d" % p)
        if p % 4 == 1:
            pi1, pi2, v1, v2 = psi_split(p)
            # structural checks
            if gnorm(v1) != p or gnorm(v2) != p:
                all_ok = False
                print("|psi|^2 != N(p) at p = %d" % p)
            if v2 != gconj(v1):
                all_ok = False
                print("psi(conj ideal) != conj psi at p = %d" % p)
            if not in_ideal_2p2i((v1[0] - 1, v1[1])):
                all_ok = False
                print("psi not 1 mod (2+2i) at p = %d" % p)
            a_p_cm = v1[0] + v1[1] * 0 + v2[0] + v2[1] * 0  # psi + psibar = 2 Re
            a_p_cm = 2 * v1[0]
            # (C) classical two-squares formula
            a0, b0 = split_gaussian_prime(p)
            a0 = a0 if a0 % 4 == 1 else -a0
            a_p_class = 2 * a0 * ((-1) ** (b0 // 2))
            rows.append((p, NE, a_p, v1, v2, a_p_cm, a_p_class))
            if a_p == a_p_cm == a_p_class:
                n_match += 1
            else:
                all_ok = False
        else:
            v = psi_inert(p)
            rows.append((p, NE, a_p, v, v, 0, 0))
            if a_p == 0:
                n_match += 1
            else:
                all_ok = False

    # match table (abbreviated: first 25 lines + all failures)
    print("match table: p | #E0(F_p) | a_p | psi(pi) | 2Re psi | classical 2a(-1)^{b/2}")
    shown = 0
    for (p, NE, a_p, v1, v2, a_p_cm, a_p_class) in rows:
        flag = ""
        if p % 4 == 3:
            if a_p == 0 and a_p_cm == 0:
                flag = "OK(inert)"
            else:
                flag = "FAIL"
        else:
            if a_p == a_p_cm == a_p_class:
                flag = "OK"
            else:
                flag = "FAIL"
        if shown < 25 or flag.startswith("FAIL"):
            print("  %4d | %6d | %5d | %3d%+3di | %6d | %6d  %s"
                  % (p, NE, a_p, v1[0], v1[1], a_p_cm, a_p_class, flag))
            shown += 1
    print("  ... (%d further matching rows suppressed)" % max(0, len(rows) - shown))
    print()

    # (D) Deuring Euler-product identity
    print("Deuring identity L(E0,s) = L(psi,s) (partial Euler products, "
          "prime ideals / primes <= %d, p=2 excluded):" % BOUND)
    for s in S_CHECK:
        L_E = 1.0
        for (p, NE, a_p, v1, v2, a_p_cm, a_p_class) in rows:
            L_E *= 1.0 / (1.0 - a_p * p ** (-s) + p ** (1 - 2 * s))
        L_hecke = 1.0
        for (p, NE, a_p, v1, v2, a_p_cm, a_p_class) in rows:
            if p % 4 == 1:
                # two degree-1 primes pi, pibar
                L_hecke *= 1.0 / (1.0 - complex(v1[0], v1[1]) * p ** (-s))
                L_hecke *= 1.0 / (1.0 - complex(v2[0], v2[1]) * p ** (-s))
            else:
                # one degree-2 prime (p) of norm p^2
                L_hecke *= 1.0 / (1.0 - complex(v1[0], v1[1]) * (p * p) ** (-s))
        rel = abs(L_E - L_hecke) / abs(L_E)
        ok = rel < 1e-12
        all_ok = all_ok and ok
        print("  s = %4.1f : L_E = %.12f  L_hecke = %.12f  rel.diff = %.2e  %s"
              % (s, L_E, L_hecke.real if abs(L_hecke.imag) < 1e-15 else L_hecke.real,
                 rel, "OK" if ok else "FAIL"))
    print()

    # (E) Gauss sums
    print("Gauss normalisation |tau|^2 = conductor:")
    for q, order in [(3, 2), (5, 2), (7, 2), (11, 2), (13, 2)]:
        ch = primitive_dirichlet(q, order)
        tau = dirichlet_gauss(q, ch)
        ok = abs(abs(tau) ** 2 - q) < 1e-9
        all_ok = all_ok and ok
        print("  Dirichlet mod %2d: |tau|^2 = %.9f  (q = %d)  %s"
              % (q, abs(tau) ** 2, q, "OK" if ok else "FAIL"))
    for k in [2, 3, 4, 5]:
        d = rayclass_gauss(k)
        ok = abs(d) < 1e-9
        all_ok = all_ok and ok
        print("  Hecke/ray-class Q(i), f = (2+i)^%d: |tau|^2 - N(f) = %.3e  "
              "(N(f) = %d)  %s" % (k, d, 5 ** k, "OK" if ok else "FAIL"))
    print()

    n = len(odd_ps)
    if all_ok and n_match == n:
        print("CM-DIAG ANCHOR OK: %d/%d primes match, psi-values correct" % (n, n))
        return 0
    else:
        print("CM-DIAG ANCHOR FAILED: %d/%d primes match, all_ok=%s"
              % (n_match, n, all_ok))
        return 1

if __name__ == "__main__":
    raise SystemExit(main())
```
