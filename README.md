# agent-dev-kit

[![CI](https://github.com/CYC583/agent-dev-kit/actions/workflows/ci.yml/badge.svg)](https://github.com/CYC583/agent-dev-kit/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-0F766E.svg)](./LICENSE)

**Reproducible AI Agent DevSecOps, MCP configuration, and multi-agent project bootstrap kit** for **Claude Code** and **OpenAI Codex**.

> 一鍵建置可重現的 AI Agent 開發與資安驗證環境：整合 MCP Server 配置、全域 `AGENTS.md` 工程守則、資安掃描工具鏈（Semgrep / Gitleaks / Trivy / OSV-Scanner），以及大型專案多代理啟動模板。

---

## Architecture

```mermaid
flowchart LR
  Kit["agent-dev-kit"] --> CLI["DevSecOps CLIs\n(Semgrep · Gitleaks · Trivy · OSV · k6 · Maestro)"]
  Kit --> Skills["Agent Skills\n(~/.agents/skills)"]
  Kit --> MCP["MCP Servers\n(~/.codex/config.toml)"]
  Kit --> Rules["Global Rules\n(~/.codex/AGENTS.md)"]
  Kit --> Prompts["Multi-Agent Bootstrap Prompts\n(Claude Code · Codex)"]
```

## What's Inside

| Path | Purpose |
| :--- | :--- |
| [`scripts/install.sh`](./scripts/install.sh) | Idempotent bootstrap script with `--dry-run`, modular `--skip-*` flags, automatic timestamped backups, non-duplicate TOML block merging, and Markdown report generation. |
| [`codex/config.toml`](./codex/config.toml) | Curated MCP server configuration (`context7`, `playwright`, `chrome_devtools`, `mobile`, `github`, `semgrep`, `supabase`, `expo`, `figma`, `sentry`, `stripe`) with write/payment approval guardrails and zero hardcoded secrets. |
| [`codex/AGENTS.md`](./codex/AGENTS.md) | 10-stage engineering workflow standard covering spec-first planning, security gates, license compliance, accessibility, QA/E2E, and release checklists. |
| [`codex/environment.example`](./codex/environment.example) | Environment variable template for token-authenticated MCP servers. |
| [`prompts/bigproject-claude.md`](./prompts/bigproject-claude.md) | Large-project bootstrap playbook tailored for Claude Code. |
| [`prompts/bigproject-codex.md`](./prompts/bigproject-codex.md) | Large-project bootstrap playbook tailored for OpenAI Codex. |
| [`prompts/codex-bootstrap.md`](./prompts/codex-bootstrap.md) | Verification and post-install sanity prompt for Codex environments. |

## Quick Start

Preview everything safely without touching your machine:

```bash
bash scripts/install.sh --dry-run
```

Run the full bootstrap (or skip individual sections):

```bash
bash scripts/install.sh
# Modular options:
bash scripts/install.sh --skip-cli --skip-skills
```

## Safety Guarantees

- **Zero hardcoded credentials:** Tokens are strictly read from environment variables (`GITHUB_PAT_TOKEN`, `CONTEXT7_API_KEY`) or official OAuth login flows (`codex mcp login <server>`).
- **Non-destructive config merge:** Existing `~/.codex/config.toml` and `~/.codex/AGENTS.md` are automatically backed up with timestamps before any write, and duplicate `[mcp_servers.*]` blocks are skipped.
- **CI-verified:** GitHub Actions validates `bash -n`, TOML syntax via Python `tomllib`, and `--dry-run` execution on every push.

## License

MIT
