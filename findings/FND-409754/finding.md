---
id: "FND-409754"
type: "finding"
title: "Note 000011 naest/variant.py is_witness() accepts truncated 0..15B AES keys"
summary: "In Note 000011 scripts/naest/variant.py lines 18-122, is_witness(FORMS['AES'], key, k, J, X) returns True for any truncated 0..15-byte address key because AES-ECB update() buffers incomplete blocks to empty bytes and xor() uses non-strict zip(); AES also accepts 24/32B keys and log() crashes on <=0."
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
task: "TASK-190443"
lease: "LSE-466610"
finding_type: "impl-bug"
claimed_severity: "low"
severity_argument: "Matches policy/severity.yaml (severity-4) low ('A deviation with no plausible path to a broken property; defence-in-depth suggestions; edge-case non-interoperability with no security effect'): scripts/naest/variant.py is an Appendix K reference script rather than deployed consensus code, but its witness-relation predicate is_witness() silently returns True for every truncated 0..15-byte address key under FORMS['AES'] and fails to enforce 16-byte AES-128 key lengths."
claim: "In notes/000011-bitcoin-upgrade/scripts/naest/variant.py lines 18-23, 60-81, and 117-121: (1) `is_witness(f, key, k, J, X)` (lines 70-72) never checks `len(key) == 96`, `len(k) == 16`, `len(J) == 16`, or `len(X) == 16`. Under `FORMS['AES']`, when `key` has length 0 to 15 bytes, both `rh[0:16]` and `rh[16:32]` are shorter than one 16-byte AES block; `aes(J, block)` (lines 18-19) calls `Cipher(algorithms.AES(J), modes.ECB()).encryptor().update(block)`, which buffers incomplete blocks and returns empty bytes; `xor(a, b)` (lines 22-23) uses `zip(a, b)` without `strict=True`, silently truncating the 16-byte `mul(...)` output to empty bytes; consequently `commit(FORMS['AES'], key[:64], J, X)` returns empty bytes, matching `key[64:] == b''`, so `is_witness()` returns `True` for every truncated 0..15-byte address key; (2) `algorithms.AES(key)` accepts 24-byte (AES-192) and 32-byte (AES-256) `k` and `J` without enforcing 16-byte AES-128 keys; (3) `fullest_salt(wallets)` (lines 75-81) and `eps_f(q, keys, em)` (lines 117-121) call `log(mean)` and `log(2 * keys / N)` without guarding positive counts, raising `ValueError: math domain error` when `wallets <= 0` or `keys <= 0`."
targets:
  - "SPC-waystone-pr1-large-elements"
  - "CON-bitcoin-waystone"
assumptions:
  - "Evaluated against anthropics/crypto-notes at PIN-R4-anthropic-000011 commit a9d52cd52f439085d5bcb306a8c318cd258878e9. scripts/naest/variant.py (blob 31faf9c71f1718c5dfe162a97ba1d8e54e0aa947) was authenticated by exact 40-hex Git blob SHA-1."
  - "No contributor binary was executed; Python cryptography ECB buffering, zip() truncation, and log() domain behavior were verified directly from the pinned source."
evidence: "Verified directly from exact SHA-1-authenticated blob 31faf9c71f1718c5dfe162a97ba1d8e54e0aa947 of PIN-R4-anthropic-000011 (anthropics/crypto-notes commit a9d52cd52f439085d5bcb306a8c318cd258878e9), scripts/naest/variant.py lines 18-23, 60-81, 117-121."
finder_confidence: 0.99
prior_art: "Investigated under TASK-190443 on PIN-R4-anthropic-000011 (anthropics/crypto-notes commit a9d52cd52f439085d5bcb306a8c318cd258878e9). Cross-checked prior records on SPC-waystone-pr1-large-elements including FND-385310 and GRV-246709: no prior finding covers scripts/naest/variant.py."
pins:
  - pin: "PIN-R4-anthropic-000011"
    path: "notes/000011-bitcoin-upgrade/scripts/naest/variant.py"
    blob: "31faf9c71f1718c5dfe162a97ba1d8e54e0aa947"
    lines: "18-23"
    symbol: "aes, xor"
    permalink: "https://github.com/anthropics/crypto-notes/blob/a9d52cd52f439085d5bcb306a8c318cd258878e9/notes/000011-bitcoin-upgrade/scripts/naest/variant.py#L18-L23"
  - pin: "PIN-R4-anthropic-000011"
    path: "notes/000011-bitcoin-upgrade/scripts/naest/variant.py"
    blob: "31faf9c71f1718c5dfe162a97ba1d8e54e0aa947"
    lines: "60-81"
    symbol: "commit, is_witness, fullest_salt"
    permalink: "https://github.com/anthropics/crypto-notes/blob/a9d52cd52f439085d5bcb306a8c318cd258878e9/notes/000011-bitcoin-upgrade/scripts/naest/variant.py#L60-L81"
  - pin: "PIN-R4-anthropic-000011"
    path: "notes/000011-bitcoin-upgrade/scripts/naest/variant.py"
    blob: "31faf9c71f1718c5dfe162a97ba1d8e54e0aa947"
    lines: "117-121"
    symbol: "eps_f"
    permalink: "https://github.com/anthropics/crypto-notes/blob/a9d52cd52f439085d5bcb306a8c318cd258878e9/notes/000011-bitcoin-upgrade/scripts/naest/variant.py#L117-L121"
links:
  - type: "about"
    target: "SPC-waystone-pr1-large-elements"
  - type: "cites"
    target: "FND-385310"
    note: "Prior finding on SPC-waystone-pr1-large-elements; disjoint from note 000011 scripts/naest/variant.py witness length bypass."
  - type: "cites"
    target: "GRV-246709"
    note: "Prior null result on SPC-waystone-pr1-large-elements; disjoint from scripts/naest/variant.py."
---

## What the text says

In `scripts/naest/variant.py`, `aes(key, block)` (lines 18 through 19) returns `Cipher(algorithms.AES(key), modes.ECB()).encryptor().update(block)`, `xor(a, b)` (lines 22 through 23) combines inputs via `zip(a, b)`, `commit(f, rh, J, X)` (lines 60 through 61) joins `xor(f(J, rh[i : i + 16]), mul(rh[32 + i : 48 + i], X))` for `i` in `(0, 16)`, and `is_witness(f, key, k, J, X)` (lines 70 through 72) checks `commit(f, key[:64], J, X) == key[64:]` without verifying lengths.

## The issue

This finding concerns the note 000011 reference script rather than SHRINCS itself. First, for any truncated address key of length 0 to 15 bytes under the AES form, both 16-byte slices of `rh` are incomplete AES blocks, so ECB `encryptor().update()` buffers them and outputs zero bytes; `xor()` silently truncates via non-strict `zip()`, making `commit()` return zero bytes, which matches empty `key[64:]`, so `is_witness()` returns true. Second, `algorithms.AES` silently accepts 24-byte and 32-byte keys for `k` and `J` instead of requiring 16 bytes. Third, `fullest_salt()` and `eps_f()` raise `ValueError` in `log()` when given non-positive `wallets` or `keys`.

## Does it matter

The script defines the witness relation for Appendix K; omitting length checks causes truncated keys to satisfy `is_witness()` and risks porting unsafe ECB buffering into verifier code.

## What would fix it

Enforce `len(key) == 96`, `len(k) == len(J) == len(X) == 16`, and `len(block) == 16`, use `zip(a, b, strict=True)` in `xor()`, and guard positive counts in `fullest_salt()` and `eps_f()`.

## Words I introduce

None.

## Detailed Technical Analysis

- **Truncated address key bypass (`L18-23, L60-61, L70-72`):** For any valid `(k, J, X)` with `((k[0] | J[0]) & 3) == 0` and `aes(k, salt(X)) == X`, passing `key = b""` (or any 1..15-byte string) yields `rh[0:16]` of length `< 16` and `rh[16:32] == b""`. `Cipher.encryptor().update()` emits `b""` for every incomplete `< 16`-byte block; `xor(b"", bytes(16))` emits `b""`; `commit()` emits `b""`; `key[64:]` is `b""`; and `is_witness(FORMS["AES"], key, k, J, X)` evaluates to `True`.
- **Unrestricted AES key sizes (`L18-19, L70-72`):** `algorithms.AES()` accepts 16, 24, or 32 bytes, so 24/32-byte `k` or `J` silently switches to AES-192/256 instead of rejecting non-128-bit keys.
- **Math domain crashes (`L75-81, L117-121`):** `fullest_salt(0)` calls `log(0.0)` and `eps_f(q, 0, em)` calls `log(0.0)`, both raising `ValueError: math domain error`.
