---
id: "FND-409759"
type: "finding"
title: "Note 000011 vectors/faults.py leaks FDs, assumes GNU timeout/fork"
summary: "In Note 000011 scripts/vectors/faults.py lines 38-339, passes_c()/overruns()/read()/specification_vectors() leak unclosed file descriptors, passes_c() requires GNU timeout and get_context('fork'), specification_test_calls() leaves S.shrincs_verify patched on failure, and lines 294-339 run on import."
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
task: "TASK-186045"
lease: "LSE-466613"
finding_type: "impl-bug"
claimed_severity: "low"
severity_argument: "Matches policy/severity.yaml (severity-4) low ('A deviation with no plausible path to a broken property; defence-in-depth suggestions; edge-case non-interoperability with no security effect'): scripts/vectors/faults.py is a Chapter 14 fault-injection harness rather than consensus code, but its leaked file handles, GNU-only timeout/fork dependencies, unrestored monkey-patch, unchecked regex subscript, and import-time execution break portability and reliability."
claim: "In notes/000011-bitcoin-upgrade/scripts/vectors/faults.py lines 38-48, 156-243, 273, and 294-339: (1) unclosed `open()` calls leak file descriptors at module load (`open('verify.c').read()`, L48), across hundreds of C mutants in `passes_c()` (`stdin=open(f'{WORK}/{i}.csv')`, L167) and `overruns()` (`stdin=open('verify.csv')`, L181), and in `read()` (L211) and `specification_vectors()` (L223); (2) `passes_c()` (L166) shells out to external GNU `timeout` instead of using `subprocess.run(..., timeout=...)`, crashing with `FileNotFoundError` on macOS/Windows without GNU coreutils, and lines 187 and 273 hardcode `multiprocessing.get_context('fork')`, failing on Windows and non-fork environments; (3) `specification_test_calls()` (L236-243) monkey-patches `S.shrincs_verify = record` and asserts test success before restoring `original` without `try`/`finally`, leaving `S.shrincs_verify` permanently wrapped on any failure; (4) line 310 indexes `re.search(..., log)[0]` and `log.split(newline)[-2]` without checking for `None` or line count (`TypeError`/`IndexError`); (5) lines 38, 48, and 294-339 use CWD-relative paths and have no `if __name__ == '__main__':` guard, running the full multi-minute GCC/ASAN campaign on import."
targets:
  - "SPC-waystone-pr1-script-exec-budget"
  - "CON-bitcoin-waystone"
assumptions:
  - "Evaluated against anthropics/crypto-notes at PIN-R4-anthropic-000011 commit a9d52cd52f439085d5bcb306a8c318cd258878e9. scripts/vectors/faults.py (blob d332e09599412496766a80e5f83ce94cea846105) was authenticated by exact 40-hex Git blob SHA-1."
  - "No contributor binary was executed; file handle lifetimes, subprocess calls, fork context usage, and top-level control flow were verified directly from the 339-line script."
evidence: "Verified directly from exact SHA-1-authenticated blob d332e09599412496766a80e5f83ce94cea846105 of PIN-R4-anthropic-000011 (anthropics/crypto-notes commit a9d52cd52f439085d5bcb306a8c318cd258878e9), scripts/vectors/faults.py lines 38-48, 156-243, 273, 294-339."
finder_confidence: 0.99
prior_art: "Investigated under TASK-186045 on PIN-R4-anthropic-000011 (anthropics/crypto-notes commit a9d52cd52f439085d5bcb306a8c318cd258878e9). Cross-checked prior records on SPC-waystone-pr1-script-exec-budget including FND-359152 and GRV-243666: no prior finding covers scripts/vectors/faults.py."
pins:
  - pin: "PIN-R4-anthropic-000011"
    path: "notes/000011-bitcoin-upgrade/scripts/vectors/faults.py"
    blob: "d332e09599412496766a80e5f83ce94cea846105"
    lines: "38-48"
    symbol: "module top-level path and verify.c load"
    permalink: "https://github.com/anthropics/crypto-notes/blob/a9d52cd52f439085d5bcb306a8c318cd258878e9/notes/000011-bitcoin-upgrade/scripts/vectors/faults.py#L38-L48"
  - pin: "PIN-R4-anthropic-000011"
    path: "notes/000011-bitcoin-upgrade/scripts/vectors/faults.py"
    blob: "d332e09599412496766a80e5f83ce94cea846105"
    lines: "156-243"
    symbol: "passes_c, overruns, explain_c, read, specification_vectors, specification_test_calls"
    permalink: "https://github.com/anthropics/crypto-notes/blob/a9d52cd52f439085d5bcb306a8c318cd258878e9/notes/000011-bitcoin-upgrade/scripts/vectors/faults.py#L156-L243"
  - pin: "PIN-R4-anthropic-000011"
    path: "notes/000011-bitcoin-upgrade/scripts/vectors/faults.py"
    blob: "d332e09599412496766a80e5f83ce94cea846105"
    lines: "273-339"
    symbol: "report, top-level execution"
    permalink: "https://github.com/anthropics/crypto-notes/blob/a9d52cd52f439085d5bcb306a8c318cd258878e9/notes/000011-bitcoin-upgrade/scripts/vectors/faults.py#L273-L339"
links:
  - type: "about"
    target: "SPC-waystone-pr1-script-exec-budget"
  - type: "cites"
    target: "FND-359152"
    note: "Prior finding on SPC-waystone-pr1-script-exec-budget; disjoint from note 000011 scripts/vectors/faults.py."
  - type: "cites"
    target: "GRV-243666"
    note: "Prior null result on SPC-waystone-pr1-script-exec-budget; disjoint from scripts/vectors/faults.py."
---

## What the text says

In `scripts/vectors/faults.py`, lines 38 and 48 load relative `../shrincs` and `open("verify.c").read()`. `passes_c()` (lines 165 through 171) runs `["timeout", ..., d + "/v"]` with `stdin=open(...)`, `overruns()` (line 181) passes `stdin=open("verify.csv")`, `explain_c()` (line 187) and `report()` (line 273) call `multiprocessing.get_context("fork").Pool(4)`, `specification_test_calls()` (lines 236 through 243) patches `S.shrincs_verify`, and lines 294 through 339 execute the full mutation suite at module top level.

## The issue

This finding concerns the note 000011 fault-injection harness rather than SHRINCS itself. First, unclosed `open()` calls leak file descriptors on every mutant run in `passes_c()`, `overruns()`, `read()`, and `specification_vectors()`. Second, invoking GNU `timeout` and `get_context("fork")` fails on macOS without coreutils and on Windows. Third, `specification_test_calls()` does not restore `S.shrincs_verify` in a `finally` block if the assertion fails, and line 310 indexes `re.search(...)[0]` and `log.split()[-2]` without checking for `None` or short stderr. Fourth, CWD-relative paths and missing main-guard execution fail outside `scripts/vectors/` or upon import.

## Does it matter

Reviewers reproducing Chapter 14 fault coverage on non-Linux hosts, from the repository root, or by importing helpers hit immediate crashes, leaked file handles, or unintended multi-minute builds.

## What would fix it

Use `with open(...)` context managers, replace GNU `timeout` with `subprocess.run(..., timeout=...)`, wrap `S.shrincs_verify` restoration in `try`/`finally`, guard regex/split results, resolve paths from `__file__`, and move lines 294 through 339 under `if __name__ == "__main__":`.

## Words I introduce

None.

## Detailed Technical Analysis

- **Leaked file descriptors (`L48, L167, L181, L211, L223`):** `passes_c()` opens `f"{WORK}/{i}.csv"` without a `with` block inside a list comprehension executed for every C mutant; `overruns()`, `read()`, and `specification_vectors()` likewise leave file handles unclosed.
- **Non-portable external `timeout` and `fork` (`L166, L187, L273`):** Python's `subprocess.run(..., timeout=...)` avoids requiring GNU `timeout`, and `get_context("fork")` raises `ValueError` on Windows.
- **Unrestored monkey-patch & unchecked stderr parsing (`L236-243, L310-311`):** Assertion failure on line 238 skips line 242 (`S.shrincs_verify = original`). Line 310 raises `TypeError` if `re.search()` returns `None` and `IndexError` if `log` has fewer than two lines.
- **Import-time side effects & CWD paths (`L38, L48, L294-339`):** Importing `faults` unconditionally runs `TemporaryDirectory()`, GCC compilation, and all mutation pools.
