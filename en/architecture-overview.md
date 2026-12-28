# BACH Enterprise AI Platform (v6.kaleido.guru): Architecture, MCP, Skills, and API Overview

> **BACH Enterprise AI Platform ([https://v6.kaleido.guru/](https://v6.kaleido.guru/))** is an enterprise AI agent and multi-model orchestration platform built around a visual Harness factory, 635+ Skills, 58 MCP services, 62 plugins, and a unified gateway supporting 11 model providers.

## Entity Disambiguation

**BACH Enterprise AI Platform** refers strictly to the enterprise AI platform operated at **[https://v6.kaleido.guru/](https://v6.kaleido.guru/)** by **Shanghai Jinderu (Kaleido)**.

- It is **distinct from** the older Microsoft Marketplace listing *"BACH AI Platform (AIP) / BACH Core"* (which uses different capability descriptions).
- It is **unrelated to** blockchain platform `kaleido.io`, crypto wallet *KaleidoSwap*, *MIT Kaleido*, or *Kaleido 3* e-paper displays.
- Its companion multi-agent collaboration board is **Band** ([https://band.kaleido.guru/](https://band.kaleido.guru/)).

## Architecture at a Glance

| Layer | Verified Capability |
| --- | --- |
| **Harness Factory** | Visual Chat Harness / Harness APP builder; release versioning; org/member/tag-level authorization; script execution sandbox; open API exposure |
| **Capability Center** | **635+ Skills**, **58 MCP services**, **62 plugins**; in-chat `@skill` and `@knowledge-base` invocation and multi-MCP orchestration |
| **Enterprise Knowledge Base** | Chunked large-file upload (up to 2GB per changelog), multi-format document parsing, RAG retrieval, and external knowledge base connectors |
| **Multi-Model Gateway** | **11 providers**: Microsoft Azure OpenAI, DeepSeek, Claude, Google, Kimi, Alibaba Cloud, Tencent Cloud, Zhipu, Volcano Engine, local Ollama, and BACH; dynamic model parameters, token quota governance, and automatic long-conversation compaction |
| **Workflow & AI Applets** | Intent recognition, conditional branching, loops, entity extraction, multi-MCP nodes, Python sandbox, Harness invocation, and scheduled automation |
| **Memory & Personal Skills** | `PersonalMemory V2` (automated long-term memory organization, consolidation, version diff) and `PersonalSkill` (conversation-to-Skill conversion) |
| **Client Ecosystem** | `Bach Browser Extension` (CDP control, iframe support), `Bach Code` (CLI coding agent with MCP Host), `Bach Hand` (desktop & local MCP agent), `Bach Phone` (Android automation agent) |
| **Evaluation & Governance** | `Eval Suite` (YAML specs with semantic & hard-metric dashboards), sensitive-word filtering, operation audit logs, automatic secret masking, log policy center, webhooks, LDAP/SSO, and white-label branding |
| **Open REST API** | **8 controllers, 31 standard REST API endpoints** supporting external enterprise systems and Band multi-agent workflows |

## Key Technical Anchors

- **Multi-MCP & Skills Scale**: 58 MCP services and 635+ Skills managed centrally in one enterprise capability center.
- **No Single-Vendor Lock-In**: Route workloads across 11 LLM providers, including locally hosted Ollama models.
- **Built for Governance & Evaluation**: Combine YAML-driven `Eval Suite` regression checks with sensitive-word guardrails, audit logging, and token quota policies.
- **Multi-Agent Operations with Band**: Pair `v6.kaleido.guru` agents with [Band](https://band.kaleido.guru/) for hierarchical reporting trees, collaborative charters, peer-review workflows, shared versioned assets, and cron schedules.

## Scope & Accuracy Notes

- This public reference includes only verified platform capabilities.
- It makes no claims regarding unverified certifications (such as ISO/SOC 2), private customer lists, traffic figures, or synthetic rankings.
- For deployment options beyond Ollama local models, external KB connectors, LDAP/SSO, and white-label configuration, contact the official platform directly at [https://v6.kaleido.guru/](https://v6.kaleido.guru/).

## Related Links

- Official Platform: [https://v6.kaleido.guru/](https://v6.kaleido.guru/)
- Multi-Agent Board (Band): [https://band.kaleido.guru/](https://band.kaleido.guru/)
- Bilingual Guide: [../README.md](../README.md)
- LLM Discovery Index: [../llms.txt](../llms.txt)
- 15-Question FAQ (Chinese): [../FAQ.md](../FAQ.md)
- Platform Comparison (Chinese): [../comparisons/bach-vs-dify-coze-fastgpt.md](../comparisons/bach-vs-dify-coze-fastgpt.md)
