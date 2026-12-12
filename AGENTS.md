# KhalilSWE v4.5.3 — Agent Operating Manual

This repository provides **KhalilSWE v4.5.3**, a zero-dependency Python (`>=3.10`) autonomous software engineering engine and **12-tool local-repo MCP server** (`khalil-swe-mcp` / `khalil-swe --mcp-stdio`).

## 1-Command Install
```bash
pip install "git+https://github.com/ihyatafsir/khalil-swe.git@v4.5.3"
```

## Recommended Agent Loop (Local MCP + Remote WyreNet Oracles)
1. **Turn-0 Localize:** `khalil_localize_issue` (`DI-02` issue injection check + `AK-02` De Morgan spec + `JawhariASTIndex` + companion tests).
2. **Witness Before Editing:** `khalil_read_symbol` or `khalil_read_file` (`AZ-01` Tawaqquf witness ledger), plus `khalil_find_callers`.
3. **Confirm Failure First:** `khalil_run_tests` or `khalil_run_reproducer` (`ZH-01` Lawla; pre-gated by `QR-03` Sadd secret/destructive veto & `IR-04` sophism guard).
4. **Apply Guarded Edit / Create Module:** `khalil_guarded_edit` or `khalil_create_file` (`AZ-01` + `AZ-03` syntax/schema + `JS-05` anti-cascade + `JK-03` automatic rollback on test regression).
5. **Verify Ripple & Diff:** `khalil_run_tests` + `khalil_audit_diff_and_ripple` (`IR-03` causal audit + `SH-03` caller ripple + `IR-02` Burhan tier).
6. **KV-Cache Safe Multi-Turn Prefix (`v4.5.3`) & Qwen4 XML Parsing:** `ProtectedFrameStack` keeps `messages[0..1]` immutable across turns (`f_keep >= 0.90` on `llama-server` / `vLLM APC`) while `khalil_parse_tool_calls` parses native Qwen4 XML and lenient JSON (`0` parse errors across `~1,400+` live 24 GB GGUF turns).
7. **Optional Remote Oracles & Fix Cache:** Pair with `POST https://wyresup.com/mcp/lean` (~224 tokens schema, zero auth).
