---
id: "FND-407889"
type: "finding"
title: "Note 000002 verification-counts/counted.c wrong-curve dispatch & premutated globals"
summary: "In Note 000002 writeup/arguments/verification-counts/counted.c lines 23-35, counted() overwrites global its and more before checking fastp_init/fastp_extend, and count() dispatches real[its->bits == 521] using global its so calling a P-384 curve after P-521 init invokes the P-521 runner."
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
task: "TASK-176270"
lease: "LSE-463984"
finding_type: "impl-bug"
claimed_severity: "low"
severity_argument: "Matches policy/severity.yaml (severity-4) low ('A deviation with no plausible path to a broken property; defence-in-depth suggestions; edge-case non-interoperability with no security effect'): writeup/arguments/verification-counts/counted.c is an offline writeup counting shim rather than shipped curve code, but overwriting global its/more before checking init errors corrupts active state on failure, and dispatching real[its->bits == 521] via global its runs the wrong curve's machine when both P-384 and P-521 curves exist."
claim: "In notes/000002-fast-p521-p384/writeup/arguments/verification-counts/counted.c lines 6-9, 23-27, and 30-35: (1) `counted()` (line 32) assigns global `its = (curve *)c, more = (extra *)e;` BEFORE checking `if (fastp_init(c, w, bits, 0) || fastp_extend(c, e)) return 1;` (line 33), so a failed `counted()` call (for instance invalid `bits` or NULL pointers) leaves global `its` and `more` pointing at uninitialized or invalid memory while `fastp_fields[]` remains hooked to `count`; (2) `counted()` hooks both `fastp_fields[field_384]` and `fastp_fields[field_521]` to the single callback `count` (line 34), while `count()` (line 26) dispatches `return real[its->bits == 521](program, w, tables, in0, in1, out);` and lines 23-25 compare `program` against the single global `its`/`more`; consequently, if `counted()` is called for P-384 and later for P-521 (updating global `its`), any subsequent call on the P-384 curve enters `count()` and invokes `real[1]` (the P-521 machine runner) on P-384 memory and bytecode."
targets:
  - "SPC-waystone-pr3-rocq-spec-equiv"
assumptions:
  - "Evaluated against anthropics/crypto-notes at PIN-R4-anthropic-000002 commit a9d52cd52f439085d5bcb306a8c318cd258878e9. writeup/arguments/verification-counts/counted.c (blob 4dd4ad182287b1202087fc0b7a32db193cb5dd48) was authenticated by exact 40-hex Git blob SHA-1."
  - "No contributor binary was executed on the audit host. Global pointer mutation ordering and cross-curve runner dispatch were verified directly from the pinned 36-line C source."
evidence: "Verified directly from exact SHA-1-authenticated blob 4dd4ad182287b1202087fc0b7a32db193cb5dd48 of PIN-R4-anthropic-000002 (anthropics/crypto-notes commit a9d52cd52f439085d5bcb306a8c318cd258878e9), writeup/arguments/verification-counts/counted.c lines 6-9 and 23-36."
finder_confidence: 0.98
prior_art: "Investigated under TASK-176270 on PIN-R4-anthropic-000002 (anthropics/crypto-notes commit a9d52cd52f439085d5bcb306a8c318cd258878e9). Cross-checked prior records on SPC-waystone-pr3-rocq-spec-equiv including GRV-228612 and FND-357941: no prior finding covers writeup/arguments/verification-counts/counted.c."
pins:
  - pin: "PIN-R4-anthropic-000002"
    path: "notes/000002-fast-p521-p384/writeup/arguments/verification-counts/counted.c"
    blob: "4dd4ad182287b1202087fc0b7a32db193cb5dd48"
    lines: "6-36"
    symbol: "counted"
    permalink: "https://github.com/anthropics/crypto-notes/blob/a9d52cd52f439085d5bcb306a8c318cd258878e9/notes/000002-fast-p521-p384/writeup/arguments/verification-counts/counted.c#L6-L36"
links:
  - type: "about"
    target: "SPC-waystone-pr3-rocq-spec-equiv"
  - type: "cites"
    target: "GRV-228612"
    note: "Prior swarm record on SPC-waystone-pr3-rocq-spec-equiv; disjoint from note 000002 writeup/arguments/verification-counts/counted.c cross-curve dispatch bug."
  - type: "cites"
    target: "FND-357941"
    note: "Audited SPC-waystone-pr3-rocq-spec-equiv; disjoint from writeup/arguments/verification-counts/counted.c."
---

## What the text says

In `writeup/arguments/verification-counts/counted.c`, lines 6 through 9 declare single globals `its`, `more`, `counting[2]`, and `real[2]`. In `counted()` (lines 30 through 35), line 32 assigns `its = (curve *)c, more = (extra *)e;` before line 33 checks `fastp_init(c, w, bits, 0) || fastp_extend(c, e)`. Line 34 installs the single callback `count` into `fastp_fields[its->field]` for both curve widths, and `count()` dispatches `real[its->bits == 521](...)` at line 26.

## The issue

First, assigning `its` and `more` before checking `fastp_init` and `fastp_extend` clobbers active global pointers whenever a call fails (such as invalid `bits`), leaving subsequent `count()` invocations dereferencing uninitialized or invalid structs. Second, because both `counting[0]` (P-384) and `counting[1]` (P-521) share one `count` callback that switches on global `its->bits == 521`, initializing P-384 and later P-521 causes any later call on the P-384 curve to invoke `real[1]` (the P-521 runner) on P-384 memory and compare `program` against the wrong `its`/`more`.

## Does it matter

Production `fastp` code does not compile `counted.c`. Still, any test harness holding both P-384 and P-521 curves or retrying a failed `counted()` call triggers cross-curve runner mismatch and memory corruption.

## What would fix it

Update `its`/`more` only after `fastp_init` and `fastp_extend` succeed, and use separate `count384`/`count521` callbacks with per-curve `its[2]` and `more[2]` slots.

## Words I introduce

None.

## Detail

### Exact Code in `writeup/arguments/verification-counts/counted.c:23-35`

- `L32-33`: `its = (curve *)c, more = (extra *)e;` executes before `if (fastp_init(...) || fastp_extend(...)) return 1;`.
- `L23-26, L34`: Single `count` callback installed for both `i = 0` and `i = 1`, dispatching `real[its->bits == 521]` via global `its`.
