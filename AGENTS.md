# KhalilSWE v4.4.1 — Agent Operating Manual

This repository provides **KhalilSWE v4.4.1**, a zero-dependency Python (`>=3.10`) autonomous software engineering engine and **10-tool local-repo MCP server** (`khalil-swe-mcp` / `khalil-swe --mcp-stdio`).

## 1-Command Install
```bash
pip install "git+https://github.com/ihyatafsir/khalil-swe.git@v4.4.1"
```

## Recommended Agent Loop (Local MCP + Remote WyreNet Oracles)
1. **Turn-0 Localize:** `khalil_localize_issue` (DI-02 issue injection check + AK-02 De Morgan spec + JawhariASTIndex + companion tests).
2. **Witness Before Editing:** `khalil_read_symbol` or `khalil_read_file` (`AZ-01` Tawaqquf witness ledger).
3. **Confirm Failure First:** `khalil_run_tests` or `khalil_run_reproducer` (`ZH-01` Lawla; pre-gated by `QR-03` Sadd secret/destructive veto & `IR-04` sophism guard).
4. **Apply Guarded Edit:** `khalil_guarded_edit` (`AZ-01` + `AZ-03` syntax/schema + `JS-05` anti-cascade + `JK-03` automatic rollback on test regression).
5. **Verify Ripple & Diff:** `khalil_run_tests` + `khalil_audit_diff_and_ripple` (`IR-03` causal audit + `SH-03` caller ripple + `IR-02` Burhan tier).
6. **Optional Remote Oracles & Fix Cache:** Pair with `POST https://wyresup.com/mcp/lean` (~224 tokens schema, zero auth) for shared community fix receipts, slopsquatting audits, and 120 KhalilAlgoWorks blueprints.
