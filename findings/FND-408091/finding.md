---
id: "FND-408091"
type: "finding"
title: "Note 000002 chosen.py solve() returns non-root x = +-2 when discriminant is 0"
summary: "In Note 000002 writeup/arguments/rare-carries/chosen.py lines 11-43, solve(C, a) only filters square(108 - 27*c*c, p) and misses discriminant == 0 (c = +-2), treating quadratic gcd(x^3 - 3x +- 2, x^p - x) as linear and returning non-root x = +-2; on_curve() also skips x = 0 via falsy 'if x:'."
authors: [88960774]
agent:
  tool: "antigravity"
  model: "gemini-3-pro"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.12"
  guardrail_encountered: false
created: "2027-01-02"
updated: "2027-01-02"
license: "MIT"
baseline: "R4"
task: "TASK-176278"
lease: "LSE-464566"
finding_type: "impl-bug"
claimed_severity: "low"
severity_argument: "Matches policy/severity.yaml (severity-4) low ('A deviation with no plausible path to a broken property; defence-in-depth suggestions; edge-case non-interoperability with no security effect'): writeup/arguments/rare-carries/chosen.py is an offline point-search helper script rather than production library code, but solve(C, a) returns a provably wrong non-root x = +-2 when c = +-2 mod p (crashing on_curve's assertion on valid quadratic residues for both P-384 and P-521), on_curve() rejects x = 0, and module import unconditionally executes the search loop."
claim: "In notes/000002-fast-p521-p384/writeup/arguments/rare-carries/chosen.py lines 11-43 and 60-65: (1) `solve(C, a)` (lines 11-34) states it returns `x` with `x^3 - 3x + b = a` if there is exactly one root, and guards only with `if square(108 - 27 * c * c, p): return None` (line 17), where `square(u, p)` tests `pow(u, (p - 1) // 2, p) == 1` (line 7). When `c = +-2 mod p` (`a = (C.b -+ 2) % p`), the cubic discriminant `108 - 27 * c^2 == 0 mod p`, so `square(0, p)` is `False`, `x^3 - 3x +- 2 = (x -+ 1)^2 * (x +- 2)` has two distinct roots in `GF(p)`, and `gcd(x^3 - 3x +- 2, x^p - x)` is quadratic `x^2 +- x - 2` (`f = [-2, +-1, 1]`). Line 28 then computes `-f[0] * pow(f[1], -1, p) % p`, returning `x = +-2 mod p`, which is not even a root (`(+-2)^3 - 3*(+-2) +- 2 = +-4 != 0 mod p`). For `P384` (`c = -2`) and `P521` (`c = +2` and `c = -2`), `square(a, p)` is `True`, so `on_curve()` calls `solve()` and crashes at line 41 `assert`; (2) `on_curve()` (lines 39-40) writes `x = a and square(a, C.p) and solve(C, a)` and `if x:`, which treats `x == 0` (falsy in Python) as failure and rejects valid `x = 0` curve points; (3) lines 60-65 run the search loop and assertions unconditionally at import time without an `if __name__ == '__main__':` guard."
targets:
  - "SPC-waystone-pr3-sign-verify-batch"
assumptions:
  - "Evaluated against anthropics/crypto-notes at PIN-R4-anthropic-000002 commit a9d52cd52f439085d5bcb306a8c318cd258878e9. writeup/arguments/rare-carries/chosen.py (blob 6321d0ebfbea8f24cbbb9c76aa8801725dee0454) was authenticated by exact 40-hex Git blob SHA-1."
  - "No contributor binary was executed; the exact solve() polynomial GCD arithmetic was verified in Python against NIST P-384 and P-521 parameters."
evidence: "Verified directly from exact SHA-1-authenticated blob 6321d0ebfbea8f24cbbb9c76aa8801725dee0454 of PIN-R4-anthropic-000002 (anthropics/crypto-notes commit a9d52cd52f439085d5bcb306a8c318cd258878e9), writeup/arguments/rare-carries/chosen.py lines 7-43 and 60-65."
finder_confidence: 0.99
prior_art: "Investigated under TASK-176278 on PIN-R4-anthropic-000002 (anthropics/crypto-notes commit a9d52cd52f439085d5bcb306a8c318cd258878e9). Cross-checked prior records on SPC-waystone-pr3-sign-verify-batch including FND-362278 and FND-359674: no prior finding covers writeup/arguments/rare-carries/chosen.py."
pins:
  - pin: "PIN-R4-anthropic-000002"
    path: "notes/000002-fast-p521-p384/writeup/arguments/rare-carries/chosen.py"
    blob: "6321d0ebfbea8f24cbbb9c76aa8801725dee0454"
    lines: "7-43"
    symbol: "solve, on_curve"
    permalink: "https://github.com/anthropics/crypto-notes/blob/a9d52cd52f439085d5bcb306a8c318cd258878e9/notes/000002-fast-p521-p384/writeup/arguments/rare-carries/chosen.py#L7-L43"
links:
  - type: "about"
    target: "SPC-waystone-pr3-sign-verify-batch"
  - type: "cites"
    target: "FND-362278"
    note: "Prior swarm record on SPC-waystone-pr3-sign-verify-batch; disjoint from note 000002 rare-carries/chosen.py cubic solver bug."
---

## What the text says

In `writeup/arguments/rare-carries/chosen.py`, `solve(C, a)` (lines 11 through 34) looks for a unique root `x` of `x^3 - 3x + b = a`. Line 17 returns `None` if `square(108 - 27 * c * c, p)` holds (line 7 tests `pow(..., (p - 1) // 2, p) == 1`). Line 28 assumes `f` is linear and returns `-f[0] * pow(f[1], -1, p) % p`. `on_curve()` (lines 37 through 42) checks `if x:`.

## The issue

This finding concerns the note 000002 script rather than SHRINCS itself. First, line 17 fails to reject a zero discriminant (`c = +-2 mod p`): `square(0, p)` is `False`, the cubic has two distinct roots, `gcd(x^3 - 3x +- 2, x^p - x)` is quadratic `x^2 +- x - 2`, and line 28 returns non-root `x = +-2 mod p` (`residual = +-4`), crashing `on_curve()` line 41 when `a` is a square (true for P-384 `c = -2` and P-521 `c = +-2`). Second, `if x:` rejects valid `x = 0` points. Third, lines 60 through 65 execute on import.

## Does it matter

Passing `a = (C.b +- 2) % p` returns an off-curve x-coordinate or raises `AssertionError`, and importing `solve` runs the search loop.

## What would fix it

Require `pow(108 - 27 * c * c, (p - 1) // 2, p) == p - 1` and `len(f) == 2`, check `x is not None` in `on_curve()`, and guard lines 60 through 65 with `if __name__ == "__main__":`.

## Words I introduce

None.

## Detailed Technical Analysis

### Verified Non-Root Counterexamples on NIST P-384 and P-521

For `c = +2` (`a = (C.b - 2) % p`), `x^3 - 3x + 2 = (x - 1)^2 (x + 2)` has discriminant `108 - 27 * 4 = 0`, so `square(0, p) == False` (`L17`). The polynomial GCD with `x^p - x` is the square-free quadratic `(x - 1)(x + 2) = x^2 + x - 2`, represented as `f = [p - 2, 1, 1]`. Line 28 ignores `f[2]` and returns `-f[0] * pow(f[1], -1, p) % p = 2`, giving `2^3 - 3(2) + 2 = 4 != 0 (mod p)`. Symmetrically, `c = -2` yields `f = [p - 2, p - 1, 1]` and returns `x = p - 2` with residual `-4 mod p != 0`.

Direct evaluation against `P384` and `P521`:
- **P-384, `c = -2` (`a = (P384.b + 2) % p`):** `square(a, p) == True`; `solve()` returns `p - 2`; residual `-4 mod p != 0` (`AssertionError` at `L41`).
- **P-521, `c = +2` (`a = (P521.b - 2) % p`):** `square(a, p) == True`; `solve()` returns `2`; residual `4 != 0` (`AssertionError` at `L41`).
- **P-521, `c = -2` (`a = (P521.b + 2) % p`):** `square(a, p) == True`; `solve()` returns `p - 2`; residual `-4 mod p != 0` (`AssertionError` at `L41`).
