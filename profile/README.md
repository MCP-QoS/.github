<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MCP-QoS/MCP-QoS-Gateway/main/assets/logo-white.png">
  <img src="https://raw.githubusercontent.com/MCP-QoS/MCP-QoS-Gateway/main/assets/logo-black.png" alt="MCP-QoS" width="96"/>
</picture>

### Quality of service for multi-agent MCP systems

Keep interactive agents fast when many agents share one tool backend.

[![PyPI](https://img.shields.io/pypi/v/mcp-qos?include_prereleases&label=PyPI)](https://pypi.org/project/mcp-qos/)
[![CI](https://github.com/MCP-QoS/MCP-QoS-Gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/MCP-QoS/MCP-QoS-Gateway/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](https://github.com/MCP-QoS/MCP-QoS-Gateway/blob/main/LICENSE)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-io.github.MCP--QoS%2Fmcp--qos--gateway-6E56CF)](https://registry.modelcontextprotocol.io/)

</div>

---

AI agents increasingly share the same [Model Context Protocol](https://modelcontextprotocol.io) servers, and those servers sit in front of the same bounded backends: a database pool, a rate-limited API, a filesystem. Once agents push past a backend's limit, calls queue inside it where nothing can reorder them, and a person waiting in their IDE sits behind a batch job's backlog.

**MCP-QoS** moves that queue into a gateway, where urgent calls go first.

| | |
|---|---|
| **Priority tiers** | Every `tools/call` is classed `interactive`, `batch` or `background` and served by weighted fair queueing per backend. |
| **Admission control** | One concurrency cap per backend, so the queue forms at the gateway, not inside the database. |
| **Online capacity discovery** | A controller finds each backend's safe limit while running, with no tuning up front. |
| **Tool trust scanning** | A–F scorecards for prompt injection in tool descriptions, and pinning to catch rug-pull changes. |
| **Web console** | Live latency by tier, traces, servers, agents, alerts and settings at `/ui/`. |

### Get started

```bash
pip install --pre mcp-qos
mcp-qos serve --demo
```

Then point any MCP client at `http://127.0.0.1:8010/mcp` and open the console at `http://127.0.0.1:8010/ui/`.

### Repositories

| Repository | What's in it |
|---|---|
| [**MCP-QoS-Gateway**](https://github.com/MCP-QoS/MCP-QoS-Gateway) | The gateway, CLI and console, plus the experiments, simulator and results behind them |

### Learn more

[Documentation](https://github.com/MCP-QoS/MCP-QoS-Gateway/tree/main/docs) · [CLI reference](https://github.com/MCP-QoS/MCP-QoS-Gateway/blob/main/docs/cli-reference.md) · [Security](https://github.com/MCP-QoS/MCP-QoS-Gateway/blob/main/SECURITY.md) · [Changelog](https://github.com/MCP-QoS/MCP-QoS-Gateway/blob/main/CHANGELOG.md) · [Contributing](https://github.com/MCP-QoS/MCP-QoS-Gateway/blob/main/CONTRIBUTING.md)

<sub>MCP-QoS is in public beta. Issues and pull requests are welcome.</sub>
