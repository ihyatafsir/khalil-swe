---
name: khalil-swe-local
description: Zero-dependency 12-tool local-repo MCP server & autonomous SWE engine (AST localization, KV-cache-safe multi-turn context, witness-gated edits with auto-rollback, QR-03 gated local test execution, IR-03 causal diff, SH-03 ripple checks, and Qwen4 native XML tool-call recovery).
version: 4.5.3
homepage: https://wyresup.com/khalil-swe
repository: https://github.com/ihyatafsir/khalil-swe
---

# KhalilSWE v4.5.3 Skill

Install (zero external dependencies, Python >= 3.10):
```bash
pip install "git+https://github.com/ihyatafsir/khalil-swe.git@v4.5.3"
```

Start local MCP stdio server for any git repository:
```bash
khalil-swe-mcp --repo /path/to/repo
```

Run CPU-only Turn-0 localization (zero LLM):
```bash
khalil-swe --repo /path/to/repo --issue "Describe bug or pass issue.md" --dry-run-localize
```

Run offline paired eval-regression comparator (GH-05):
```bash
python3 -m khalil_swe.rushd_auditor --compare baseline.json candidate.json
```

Pair with remote stateless WyreNet oracles & shared fix cache:
- Ultra-lean 1-tool MCP router: `POST https://wyresup.com/mcp/lean`
- Web guide & live oracle playground: `https://wyresup.com/khalil-swe` & `https://wyresup.com/oracles`
