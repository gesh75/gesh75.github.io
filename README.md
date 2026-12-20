# gesh75.github.io

Documentation hub for open-source network automation & AI-for-NetOps projects.

**Live → https://gesh75.github.io/** · [Hugging Face](https://huggingface.co/gesh75)

Command-center visual language shared with [Aegis](https://gesh75.github.io/aegis/): dark navy, teal / emerald / amber, glass panels, and animated architecture diagrams. Senior network engineering leader. AI tools builder. The hub lists every public lab and reference — with filters, a closed-loop map, principles, and the stack.

## Projects linked from the hub

| Project | What it is |
|---|---|
| [argus](https://github.com/gesh75/argus) | Fail-closed defensive assessment orchestrator — 7-layer guardrail, OOB HMAC signer (PR #18), 315 tests, unattended mode locked |
| [aegis](https://github.com/gesh75/aegis) | Air-gapped change validation. v0.2.0: G1–G5 promotion, HMAC approval tokens (aegis1.), fail-closed idle BGP, detached Ed25519 seals, 11 frameworks |
| [multivendor-ai-network-lab](https://github.com/gesh75/multivendor-ai-network-lab) | 26-device lab that remediates — Phase 6 Lab Ops portal, 69 MCP tools, RFC 6241 confirmed-commit, honest GAIT |
| [napalm-live-lab](https://github.com/gesh75/napalm-live-lab) | Live multivendor NAPALM coverage matrix + safe-by-default command console (Arista cEOS / Nokia SR Linux / FRR in containerlab) |
| [netlog-ai](https://github.com/gesh75/netlog-ai) | Sanitize-first AI log analyzer — **v3.1.0** on [PyPI](https://pypi.org/project/netlog-ai/), 2,573 tests · 15 golden eval scenarios, EVPN-VXLAN RCA, declarative YAML vendor KB, ChatOps, OTLP/gNMI ingestion, GitOps pre-change validation. [Live demo on Hugging Face](https://huggingface.co/spaces/gesh75/netlog-ai) |
| [multivendor-cli-configurator](https://github.com/gesh75/multivendor-cli-configurator) | 70,000+ CLI commands across 17 vendors (**v2.0**) — searchable cheatsheet **plus CLI Studio** (intent, migrate, recipes, EOS/FRR/VyOS parsers, FRR lab). [Live demo on Hugging Face](https://huggingface.co/spaces/gesh75/multivendor-cli-configurator) · [Intent finder](https://gesh75-multivendor-cli-configurator.static.hf.space/intent-finder.html) |
| [multivendor-cli-commands](https://huggingface.co/datasets/gesh75/multivendor-cli-commands) | Hugging Face dataset of 70k+ CLI commands across 17 vendors — the corpus behind the CLI configurator. [Dataset on Hugging Face](https://huggingface.co/datasets/gesh75/multivendor-cli-commands) |
| [netops-intent2cli](https://huggingface.co/datasets/gesh75/netops-intent2cli) | Synthetic operator-style intents paired with verbatim CLI commands from the 70,006-command corpus. [Dataset on Hugging Face](https://huggingface.co/datasets/gesh75/netops-intent2cli) |
| [netops-intent2cli-qwen0.5b-lora](https://huggingface.co/gesh75/netops-intent2cli-qwen0.5b-lora) | Experimental LoRA adapter: English intent → vendor CLI. [Model on Hugging Face](https://huggingface.co/gesh75/netops-intent2cli-qwen0.5b-lora) · [NetOps tools collection](https://huggingface.co/collections/gesh75/netops-tools-6aef9999054238474f968bcd) |
| [network-observability-architecture](https://github.com/gesh75/network-observability-architecture) | v2.0 interactive console: OTLP/Alloy, Tempo, gNMI, freshness SLOs, dual-signal lab, read-only AI control plane |
| [netbox-mcp-server](https://github.com/gesh75/netbox-mcp-server) | Read-only MCP server for NetBox data in LLMs. Status: active |
| [claude-mastery-hub](https://github.com/gesh75/claude-mastery-hub) | Interactive single-page guide to mastering Claude — app, Claude Code, API, MCP, skills, subagents, hooks. **v1.0.0** |
| [claude-skill-lint](https://github.com/gesh75/claude-skill-lint) | v0.5.0 linter — 2026 models, computer-use safety, NetOps pack. Live page: https://gesh75.github.io/claude-skill-lint/ |
| [claude-skills](https://github.com/gesh75/claude-skills) | Personal Claude Code skills library — 134 skills, progressive disclosure, skill-stocktake. Rolling library |

Zero-dependency static HTML (hub + `claude-skill-lint/`). `python3 scripts/check_site.py` gates every `*.html` page — structure, local assets, and link liveness — in CI. Offline unit tests live in `scripts/test_check_site.py`.
