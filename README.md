# A lift of the Jarvis–Verrill symmetry and conjectures of Z.-W. Sun and Z.-H. Sun on Apéry-like numbers

Anonymous

The Jarvis–Verrill symmetry c^n u_{p−1−n} ≡ u_{p−1} u_n (mod p) for Apéry-like sequences lifts to modulus p²:

    c^n u_{p−1−n} ≡ u_{p−1} (u_n − p u′_n)   (mod p²),

where u′_n are the coefficients of the logarithmic Frobenius solution. The lift holds for Zagier's ζ(2)-type recurrences and for ζ(3)-type ones. The main results of the current version are:

- **Z.-W. Sun's conjecture** Σ_{k<p} g_k/9^k ≡ (p/3) (mod p²), with g_n = Σ_k C(n,k)² C(2k,k), and its mod p³ form.
- **Z.-H. Sun's mod-p³ conjectures** for g_{p−1}, d_{p−1}, g_p, d_p, F_p and F_{p−1}, which completes his list; also Z.-W. Sun's Σ_{k=1}^{p−1} g_{k−1}/k ≡ −(p/3) q_p(9) (mod p²).
- **Eight supercongruences mod p⁴** at the singular points of Zagier's sequences A, C, D and F, from an exact telescoping identity. Five of them are at points where the real series diverges.
- **A mod-p² duality** between truncated sums at z and at 1/(cz). It pairs each divergent-point ζ(3)-type supercongruence with a convergent, Ramanujan-type one. Evaluating the correction term for the Almkvist–Zudilin numbers proves Σ(4k+3)γ_k/3^k ≡ Σ(4k+3)(−1)^kγ_k ≡ 3p(p/3) (mod p²).
- **Franel numbers:** Z.-W. Sun's Σ_{k<p} f_k/8^k ≡ (p/3) (mod p²), sharpened to ≡ (p/3) − (1/12)p²B_{p−2}(1/3) (mod p³).

## Layout

| Folder | Contents |
|---|---|
| [`paper/`](paper) | **Current version** (21 pp., 5 Dec 2026): `sun_conjecture_paper.tex` and `.pdf` |
| [`drafts/v3_4dec/`](drafts/v3_4dec) | Previous 21-page version (4 Dec 2026, PDF only), titled “…and a conjecture of Z.-W. Sun…” |
| [`drafts/v2_16pp/`](drafts/v2_16pp) | Earlier version (16 pp.): adds the Almkvist–Zudilin section and the mod-p³ results except F_{p−1}, which is still open there. |
| [`drafts/v1_7pp/`](drafts/v1_7pp) | First draft (7 pp.): Sun's conjecture, F_{p−1} mod p², the singular-point theorems and the duality. |
| [`notes/`](notes) | Working notes *Supercongruences for Zagier's sporadic sequences at singular points…* (9 pp.), where the telescoping identity and the lift first appear. |
| [`survey/`](survey) | Numerical survey of supercongruences for Apéry-like sequences at divergent points: `REPORT.md` and `supercongruence_table.csv` (29 rows). |

## Survey

Every row of `survey/supercongruence_table.csv` was fitted on primes 17 ≤ p < 180, then checked on 180 ≤ p ≤ 260 and on 28 further primes up to 397; no row failed. These are numerical findings, not proofs. Rows proved in the paper are marked in the paper itself; the column `literature` records only the sources checked when the survey was made.

## Building

```sh
cd paper && pdflatex sun_conjecture_paper.tex && pdflatex sun_conjecture_paper.tex
```

The paper, the drafts and the notes compile with a standard TeX Live (amsart, booktabs, hyperref).
