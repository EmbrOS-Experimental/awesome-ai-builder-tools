# 🧰 Awesome AI Builder Tools

> Curated open-source tools for AI coding agents — context engineering, memory, evaluation, security, and production workflows.

**The operating system for AI-driven software development.**

This is the [EmbrOS](https://github.com/EmbrOS-Experimental) ecosystem: a curated set of tools that give AI coding agents the capabilities they need to build production software autonomously.

---

## Why This Exists

AI coding agents are powerful but incomplete. They lack:
- **Context discipline** — they read 400 files when they need 12
- **Memory** — they forget everything between sessions
- **Evaluation** — benchmarks are synthetic, not real
- **Safety** — MCP tools run unrestricted

This toolkit solves all four problems.

---

## The Toolkit

### 🧠 Context Engineering

| Tool | Description |
|------|-------------|
| [**context-forge**](https://github.com/EmbrOS-Experimental/context-forge) | Compile any repository into task-aware context packs for coding agents |
| [**code-memory-graph**](https://github.com/EmbrOS-Experimental/code-memory-graph) | Git-backed long-term memory for codebases |

### 🔍 Evaluation & Benchmarking

| Tool | Description |
|------|-------------|
| [**agent-scope**](https://github.com/EmbrOS-Experimental/agent-scope) | DevTools for coding agents — replay, debug, compare agent runs |
| [**repoeval**](https://github.com/EmbrOS-Experimental/repoeval) | Turn your repository history into a repeatable benchmark for coding agents |
| [**repo-eval**](https://github.com/EmbrOS-Experimental/repo-eval) | SWE-bench compliant benchmarking for coding agents |

### 🛠️ Agent Skills & Workflow

| Tool | Description |
|------|-------------|
| [**skill-tape**](https://github.com/EmbrOS-Experimental/skill-tape) | Record human workflows and export them as AI agent skills |

### 🏗️ Production Operations

| Tool | Description |
|------|-------------|
| [**patch-runner**](https://github.com/EmbrOS-Experimental/patch-runner) | Maintainer-grade orchestration for autonomous issue solving |
| [**maintainer-pilot**](https://github.com/EmbrOS-Experimental/maintainer-pilot) | Self-hosted issue triage and automated reproduction |
| [**flake-doctor**](https://github.com/EmbrOS-Experimental/flake-doctor) | Automated diagnosis and repair for flaky tests |
| [**blast-radius**](https://github.com/EmbrOS-Experimental/blast-radius) | PR risk simulator — Predict the impact of code changes |
| [**Open Agent Relay**](https://github.com/ShakespeareLabs/open-agent-relay) | Local-first CLI for sharing bounded coding-agent capabilities over a trusted LAN while execution context stays on the publisher's machine |

### 🔒 Security

| Tool | Description |
|------|-------------|
| [**mcp-shield**](https://github.com/EmbrOS-Experimental/mcp-shield) | Security and policy gateway for MCP tools |

### 💾 Memory

| Tool | Description |
|------|-------------|
| [**IgnisMemory**](https://github.com/EmbrOS-Experimental/IgnisMemory) | Memory system for AI agents |
| [**cyra-os**](https://github.com/EmbrOS-Experimental/cyra-os) | OS-level agent framework |

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│                 AI Coding Agent                  │
├─────────────────────────────────────────────────┤
│  Context Forge  │  Memory  │  Skills  │  Scope  │
│  (what to read) │(remember)│ (how)    │(debug)  │
├─────────────────────────────────────────────────┤
│  Evaluation  │  Security  │  Operations          │
│  (benchmark) │  (gateway) │  (CI/CD)             │
└─────────────────────────────────────────────────┘
```

## Contributing

PRs welcome! If you have a tool that fits the AI builder toolkit, open an issue or PR.

---

Built by [@probert_mihai](https://x.com/probert_mihai) — *Ideas → Agents → Products*

Star this repo if it helped you ⭐
