---
id: "FND-407896"
type: "finding"
title: "Note 000002 rare-carries/rates.py negative shift crash, log2(0), & import-time run"
summary: "In Note 000002 writeup/arguments/rare-carries/rates.py lines 10-35, s = min(w - c.bit_length()) - 1 becomes negative when c >= 2^(w-1) crashing c << s with ValueError, math.log2(0) crashes on empty/zero events, len(events) < n silently skips all places, and import runs 60,000 steps."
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
task: "TASK-182196"
lease: "LSE-463988"
finding_type: "impl-bug"
claimed_severity: "low"
severity_argument: "Matches policy/severity.yaml (severity-4) low ('A deviation with no plausible path to a broken property; defence-in-depth suggestions; edge-case non-interoperability with no security effect'): writeup/arguments/rare-carries/rates.py is an offline Monte Carlo carry-rate script rather than shipped curve code, but s = min(w - c.bit_length()) - 1 can go negative (ValueError in c << s), math.log2(0) crashes on zero/empty events, and all 60,000 steps execute unconditionally at import time."
claim: "In notes/000002-fast-p521-p384/writeup/arguments/rare-carries/rates.py lines 10-35: (1) line 23 computes `s = min(w - c.bit_length() for x, c, w in e) - 1` without clamping `s >= 0`; whenever any recorded carry addend satisfies `c.bit_length() >= w` (i.e. `c >= 2**(w - 1)`), `s <= -1` and line 24 (`c << s`) crashes with `ValueError: negative shift count`; (2) line 19 evaluates `round(-math.log2(sum(c / 2**w for x, c, w in events) / n), 2)` without guarding empty `events` or zero sum, raising `ValueError: math domain error` at `math.log2(0.0)`; (3) line 21 iterates `range(len(events) // n)`, silently skipping every carry-place check if `len(events) < n` and assuming `len(events)` is an exact multiple of `n` (slicing misaligned places if per-step event counts vary); (4) lines 10-35 run all 60,000 simulation steps, assertions, and stdout printing at module top level with no `if __name__ == '__main__':` guard, and line 35 silently falls back to text output on misspelled CLI arguments."
targets:
  - "SPC-waystone-pr3-lean4-spec"
assumptions:
  - "Evaluated against anthropics/crypto-notes at PIN-R4-anthropic-000002 commit a9d52cd52f439085d5bcb306a8c318cd258878e9. writeup/arguments/rare-carries/rates.py (blob 4121157fd256fb4fe14ef1bc98bec812ed58723b) was authenticated by exact 40-hex Git blob SHA-1."
  - "No contributor binary was executed on the audit host. Bit-shift sign bounds, log2 domain checks, stride slicing, and top-level execution were verified directly from the pinned 35-line Python script."
evidence: "Verified directly from exact SHA-1-authenticated blob 4121157fd256fb4fe14ef1bc98bec812ed58723b of PIN-R4-anthropic-000002 (anthropics/crypto-notes commit a9d52cd52f439085d5bcb306a8c318cd258878e9), writeup/arguments/rare-carries/rates.py lines 10-35."
finder_confidence: 0.98
prior_art: "Investigated under TASK-182196 on PIN-R4-anthropic-000002 (anthropics/crypto-notes commit a9d52cd52f439085d5bcb306a8c318cd258878e9). Cross-checked existing findings including FND-374318, FND-358307, and FND-403489 (rare-carries/steps.c): no prior finding covers writeup/arguments/rare-carries/rates.py."
pins:
  - pin: "PIN-R4-anthropic-000002"
    path: "notes/000002-fast-p521-p384/writeup/arguments/rare-carries/rates.py"
    blob: "4121157fd256fb4fe14ef1bc98bec812ed58723b"
    lines: "10-35"
    symbol: "crosses"
    permalink: "https://github.com/anthropics/crypto-notes/blob/a9d52cd52f439085d5bcb306a8c318cd258878e9/notes/000002-fast-p521-p384/writeup/arguments/rare-carries/rates.py#L10-L35"
links:
  - type: "about"
    target: "SPC-waystone-pr3-lean4-spec"
  - type: "cites"
    target: "FND-374318"
    note: "Audited SPC-waystone-pr3-lean4-spec; disjoint from note 000002 writeup/arguments/rare-carries/rates.py."
  - type: "cites"
    target: "FND-403489"
    note: "Audited writeup/arguments/rare-carries/steps.c; disjoint file (writeup/arguments/rare-carries/rates.py)."
---

## What the text says

In `writeup/arguments/rare-carries/rates.py`, lines 10 through 35 run 20,000 chain steps and 20,000 edge-limb steps for each of three squaring forms at module top level. Line 19 computes `round(-math.log2(sum(c / 2**w for x, c, w in events) / n), 2)`. Line 21 loops `for i in range(len(events) // n):`, line 23 computes `s = min(w - c.bit_length() for x, c, w in e) - 1`, and line 24 shifts `c << s`.

## The issue

First, line 23 never clamps `s >= 0`; if any carry addend has `c.bit_length() >= w`, `s` is negative and `c << s` on line 24 raises `ValueError: negative shift count`. Second, if `events` is empty or all `c` are zero, `math.log2(0)` on line 19 raises `ValueError: math domain error`. Third, if `len(events) < n` then `len(events) // n` is `0`, silently skipping all place checks, and stride slicing assumes constant events per step. Fourth, all simulation work runs unconditionally on module import with no `__main__` guard.

## Does it matter

Production `fastp` code does not run `rates.py`. Still, testing larger addends or importing `rates.py` helpers triggers unhandled `ValueError` crashes or unexpected 60,000-step execution.

## What would fix it

Clamp `s = max(0, ...)`, guard nonzero carry sum before `math.log2()`, verify constant per-step event counts, wrap execution in `if __name__ == "__main__":`, and validate CLI arguments explicitly.

## Words I introduce

None.

## Detail

### Exact Code in `writeup/arguments/rare-carries/rates.py:10-35`

- `L23-24`: `s = min(w - c.bit_length() for x, c, w in e) - 1` can be negative -> `ValueError` in `c << s`.
- `L19, L21-22`: Unguarded `math.log2(...)` domain error and `len(events) // n == 0` silent skip.
- `L10-35`: Top-level 60,000-step simulation and stdout output with no `__main__` guard.
