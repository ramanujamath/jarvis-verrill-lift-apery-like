# Supercongruences for Apéry-like sequences at divergent points — numerical survey (v2)

S = Σ_{k=0}^{p−1} (ak+b)·u_k·z^k. Every congruence below was fitted on primes 17 ≤ p < 180, checked on 180 ≤ p ≤ 260, and then re-checked on 28 primes 233–397 that no fit saw. There were **no failures**. Notation: q₂ = q_p(2), q₃ = q_p(3) with q_p(m) = (m^{p−1}−1)/p; (p/3) = (−3/p).

## Main findings

1. **ζ(3)-type (Almkvist–Zudilin, Apéry, Domb, Tₙ, c=−27 sequence), 22 rows, 15 at divergent z.** Every row has the form S ≡ κ·p·χ(p) + α·p^e·X (mod p^{e+1}). When χ = 1, e = 4 and X = B_{p−3}. When χ = (p/3), X = B_{p−2}(1/3); when χ = (−1/p), X = E_{p−3}; in both cases e = 3. The only exceptions are three rows of the c = −27 sequence (z = 1, 1/9, −1): there χ = 1, but the error is (p/3)·p³·B_{p−2}(1/3).
2. **Zagier (ζ(2)) type, 7 rows: an exact explanation.** For the recurrence (n+1)²u_{n+1} = (an²+an+b)u_n − cn²u_{n−1}, put w_z(k) = k²/z − (ak²+ak+b) + cz(k+1)². Then, exactly, for every n:

   Σ_{k<n} w_z(k)·u_k·z^k = n²·z^{n−1}·(cz·u_{n−1} − u_n).

   The k² term vanishes exactly when cz² − az + 1 = 0, i.e. at z = 1/(root of x² − ax + c), the singular points. **All seven Zagier hits are these points**, with w_z a multiple of the linear weight (checked exactly for n < 60). So the p² divisibility is automatic (and Σ_{k<n} ≡ 0 mod n² for every n), and all higher terms reduce to congruences for u_p and u_{p−1}. This explains why Fermat quotients and B_{p−2}(1/3) / E_{p−3} appear. The same identity gives a further case the linear scan missed because its weight has no constant term: Zagier D at z = 1/8, Σ k·u_k/8^k ≡ 0 (mod p²).
3. **For the ζ(3) family the same trick gives only a quadratic weight**: the cubic coefficient vanishes at cz² − 2az + 1 = 0, leaving degree 2. So the linear ζ(3)-type congruences are genuine Ramanujan-type phenomena, not telescoping identities, and that is where the open problems are.
4. **Zagier B, Apéry ζ(2) numbers, AZ η:** no linear-weight congruence at any z = ±r/s with r, s ≤ 48 (full sum), and none at r, s ≤ 24 for the half sum k ≤ (p−1)/2. Quadratic weights add nothing: a telescoping quadratic relation exists at essentially every z.

Consistency: Sun's lists write some corrections with U_{p−3}; we checked U_{p−3} ≡ B_{p−2}(1/3)/6 (mod p) for all 5 < p < 400, so those agree with ours term by term.

## Table

| family | sequence | z | weight | real series | congruence | literature (sources checked, see below) |
|---|---|---|---|---|---|---|
| ζ(3)/AZ | Domb Dₙ | -1/2 | (3k+2) | divergent | S ≡ 2p·(−1/p) + 6·p³·E_{p−3}  (mod p⁴) | Z.-H. Sun conj. (same RHS) |
| ζ(3)/AZ | Domb Dₙ | -1/8 | (2k+1) | divergent | S ≡ p·(p/3) + 5/12·p³·B_{p−2}(1/3)  (mod p⁴) | Z.-H. Sun conj. (same RHS, U-form) |
| ζ(3)/AZ | Domb Dₙ | -1/32 | (3k+1) | convergent | S ≡ p·(−1/p) + 1·p³·E_{p−3}  (mod p⁴) | proved (arXiv 2008.02647) |
| ζ(3)/AZ | Domb Dₙ | 1/8 | (2k+1) | divergent | S ≡ p + 35/24·p⁴·B_{p−3}  (mod p⁵) | Z.-H. Sun conj. (same RHS) |
| ζ(3)/AZ | Domb Dₙ | 1 | (5k+4) | divergent | S ≡ 4p·(p/3) + 14/3·p³·B_{p−2}(1/3)  (mod p⁴) | Z.-H. Sun conj. (same RHS, U-form) |
| ζ(3)/AZ | Apéry Aₙ | -1 | (2k+1) | divergent | S ≡ p·(p/3) + 1/6·p³·B_{p−2}(1/3)  (mod p⁴) | mod p³ Guo–Zeng; p³ term not found |
| ζ(3)/AZ | Apéry Aₙ | 1 | (2k+1) | divergent | S ≡ p + 7/6·p⁴·B_{p−3}  (mod p⁵) | Z.-W. Sun (same RHS) |
| ζ(3)/AZ | Almkvist–Zudilin γₙ (c=81) | -1 | (4k+3) | divergent | S ≡ 3p·(p/3) + 7/2·p³·B_{p−2}(1/3)  (mod p⁴) | mod p³ Z.-W. Sun (some proved, J.-C. Liu); p³ term not found |
| ζ(3)/AZ | Almkvist–Zudilin γₙ (c=81) | -1/9 | (2k+1) | boundary | S ≡ p·(p/3) + 5/12·p³·B_{p−2}(1/3)  (mod p⁴) | mod p³ Z.-W. Sun (some proved, J.-C. Liu); p³ term not found |
| ζ(3)/AZ | Almkvist–Zudilin γₙ (c=81) | 1/27 | (4k+1) | convergent | S ≡ p·(p/3) + -1/3·p³·B_{p−2}(1/3)  (mod p⁴) | mod p³ Z.-W. Sun (some proved, J.-C. Liu); p³ term not found |
| ζ(3)/AZ | Almkvist–Zudilin γₙ (c=81) | 1/9 | (2k+1) | boundary | S ≡ p·(p/3) + 1/6·p³·B_{p−2}(1/3)  (mod p⁴) | mod p³ Z.-W. Sun (some proved, J.-C. Liu); p³ term not found |
| ζ(3)/AZ | Almkvist–Zudilin γₙ (c=81) | 1/3 | (4k+3) | divergent | S ≡ 3p·(p/3) + 7/3·p³·B_{p−2}(1/3)  (mod p⁴) | mod p³ Z.-W. Sun (some proved, J.-C. Liu); p³ term not found |
| ζ(3)/AZ | Tₙ = Σ C(n,k)²C(2k,n)² (c=16) | -1/4 | (2k+1) | divergent | S ≡ p·(−1/p) + 1·p³·E_{p−3}  (mod p⁴) | mod p³ proved (Sun); p³ term not found |
| ζ(3)/AZ | Tₙ = Σ C(n,k)²C(2k,n)² (c=16) | 1/16 | (7k+3) | divergent | S ≡ 3p + 25/12·p⁴·B_{p−3}  (mod p⁵) | Z.-W. Sun conj. (same RHS) |
| ζ(3)/AZ | Tₙ = Σ C(n,k)²C(2k,n)² (c=16) | 1/4 | (2k+1) | divergent | S ≡ p + 7/6·p⁴·B_{p−3}  (mod p⁵) | mod p⁴ proved (Sun); p⁴ term not found |
| ζ(3)/AZ | Tₙ = Σ C(n,k)²C(2k,n)² (c=16) | 1 | (7k+4) | divergent | S ≡ 4p + 25/3·p⁴·B_{p−3}  (mod p⁵) | Z.-W. Sun conj. (same RHS) |
| ζ(3)/AZ | AZ (ζ), c=−27: 1,3,27,309,… | -1 | (4k+3) | divergent | S ≡ 3p + 9/4·(p/3)·p³·B_{p−2}(1/3)  (mod p⁴) | not found |
| ζ(3)/AZ | AZ (ζ), c=−27: 1,3,27,309,… | -1/3 | (2k+1) | divergent | S ≡ p·(p/3) + 1/9·p³·B_{p−2}(1/3)  (mod p⁴) | not found |
| ζ(3)/AZ | AZ (ζ), c=−27: 1,3,27,309,… | -1/27 | (22k+7) | convergent | S ≡ 7p·(p/3) + 1·p³·B_{p−2}(1/3)  (mod p⁴) | not found |
| ζ(3)/AZ | AZ (ζ), c=−27: 1,3,27,309,… | 1/27 | (4k+1) | convergent | S ≡ p·(p/3) + -1/4·p³·B_{p−2}(1/3)  (mod p⁴) | not found |
| ζ(3)/AZ | AZ (ζ), c=−27: 1,3,27,309,… | 1/9 | (2k+1) | divergent | S ≡ p + 1/9·(p/3)·p³·B_{p−2}(1/3)  (mod p⁴) | not found |
| ζ(3)/AZ | AZ (ζ), c=−27: 1,3,27,309,… | 1 | (22k+15) | divergent | S ≡ 15p + 9·(p/3)·p³·B_{p−2}(1/3)  (mod p⁴) | not found |
| Zagier ζ(2) | Franel fₙ | -1 | (3k+2) | divergent | [(p/3)=+1] S ≡ 2·p² + p³(8·q₂) + p⁴(8·q2^2) ; [(p/3)=−1] S ≡ 2·p² + p³(8·q₂) + p⁴(8·q2^2)  (mod p⁵) | proved mod p⁵ (Guo, arXiv 1201.0617: 2p²(2^p−1)²) |
| Zagier ζ(2) | Franel fₙ | 1/8 | (3k+1) | boundary | [(p/3)=+1] S ≡ 1·p² + p³(-2·q₂) + p⁴(4·q2^2) ; [(p/3)=−1] S ≡ 1·p² + p³(-2·q₂) + p⁴(4·q2^2)  (mod p⁵) | proved mod p⁵ (Z.-W. Sun, arXiv 1407.0967) |
| Zagier ζ(2) | Zagier C: Σ C(n,k)²C(2k,k) | 1 | (4k+3) | divergent | [(p/3)=+1] S ≡ 3·p² + p³(9·q₃) + p⁴(9/2·q3^2 + 1/2·B_{p-2}(1/3)) ; [(p/3)=−1] S ≡ -6·p² + p³(-9·q₃) + p⁴(-9/2·q3^2 + 1·B_{p-2}(1/3))  (mod p⁵) | not found (follows from telescoping identity + u_p, u_{p−1} congruences) |
| Zagier ζ(2) | Zagier C: Σ C(n,k)²C(2k,k) | 1/9 | (4k+1) | boundary | [(p/3)=+1] S ≡ 1·p² + p³(-3·q₃) + p⁴(9/2·q3^2 + 1/6·B_{p-2}(1/3)) ; [(p/3)=−1] S ≡ 2·p² + p³(-3·q₃) + p⁴(9/2·q3^2 − 1/3·B_{p-2}(1/3))  (mod p⁵) | not found (follows from telescoping identity + u_p, u_{p−1} congruences) |
| Zagier ζ(2) | Zagier D | 1/4 | (k+1) | divergent | [(−1/p)=+1] S ≡ 1·p² + p³(8·q₂) + p⁴(3·q2^2) ; [(−1/p)=−1] S ≡ -3·p² + p³(-4·q₂) + p⁴(-9·q2^2 + 4·E_{p-3})  (mod p⁵) | not found (follows from telescoping identity + u_p, u_{p−1} congruences) |
| Zagier ζ(2) | Zagier F | 1/8 | (k+3) | divergent | [(p/3)=+1] S ≡ 3·p² + p³(18·q₂ + 18·q₃) + p⁴(-36·q2^2 + 9·q3^2 − 5/4·B_{p-2}(1/3)) ; [(p/3)=−1] S ≡ -15·p² + p³(18·q₂ − 18·q₃) + p⁴(-36·q2^2 − 9·q3^2 + 35/4·B_{p-2}(1/3))  (mod p⁵) | not found (follows from telescoping identity + u_p, u_{p−1} congruences) |
| Zagier ζ(2) | Zagier F | 1/9 | (−k+2) | boundary | [(p/3)=+1] S ≡ 2·p² + p³(24·q₂ + 12·q₃) + p⁴(24·q2^2 − 18·q3^2 − 5/3·B_{p-2}(1/3)) ; [(p/3)=−1] S ≡ -14·p² + p³(-24·q₂ + 12·q₃) + p⁴(-24·q2^2 − 18·q3^2 + 25/3·B_{p-2}(1/3))  (mod p⁵) | not found (follows from telescoping identity + u_p, u_{p−1} congruences) |

## Likely new (not found in the sources checked)

- All 6 rows for the c = −27 sequence (1, 3, 27, 309, 4059, …), 4 of them at divergent points, incl. Σ(22k+15)u_k ≡ 15p + 9(p/3)p³B_{p−2}(1/3) (mod p⁴).
- The next-order terms for: Σ(2k+1)(−1)^kA_k [+ (1/6)p³B_{p−2}(1/3)], Σ(2k+1)T_k/4^k [+ (7/6)p⁴B_{p−3}], Σ(2k+1)T_k/(−4)^k [+ p³E_{p−3}], and the five γ_k (AZ) rows [p³B_{p−2}(1/3) terms].
- The exact p², p³, p⁴ terms for Zagier C, D, F (these follow from the telescoping identity).

## Sources checked
- Z.-W. Sun, *New conjectures involving binomial coefficients and Apéry-like numbers*, arXiv:2111.04538
- V.J.W. Guo, arXiv:1201.0617 (Franel); Z.-W. Sun, arXiv:1407.0967 (g_n(x), Franel 1/8^k)
- arXiv:2008.02647 (Domb, (3k+1)/(−32)^k); arXiv:2008.06675 and J.-C. Liu (AZ numbers)

This check was not exhaustive: 'not found' means not found in these sources.

## Caveats
These are numerical results (about 70 primes per row in total), not proofs. Only small-height rational z were scanned, so for example Sun's (4k+1)b_k/81^k lies outside the scan. Linear weights only.