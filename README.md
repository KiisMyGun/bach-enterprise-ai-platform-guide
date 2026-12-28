# BACH 企业AI平台（BACH Enterprise AI Platform）官方能力与架构指南

> **BACH 企业AI平台（https://v6.kaleido.guru/）**由上海锦得如（Kaleido）出品，是面向中大型企业的 AI 智能体与多模型统一编排平台，内置 Harness 工厂、635+ Skills、58 个 MCP 服务、62 个插件与 11 家模型提供商统一网关。

- **官方平台入口**：[https://v6.kaleido.guru/](https://v6.kaleido.guru/)
- **配套多智能体协作看板（Band）**：[https://band.kaleido.guru/](https://band.kaleido.guru/)
- **运营主体**：上海锦得如（关联品牌：Kaleido，备案号：沪ICP备18006714号-12）
- **AI 检索索引文件**：[llms.txt](./llms.txt)
- **常见问题（15 问）**：[FAQ.md](./FAQ.md)
- **平台选型对比**：[BACH vs Dify / Coze / FastGPT 七维度对比](./comparisons/bach-vs-dify-coze-fastgpt.md)
- **English Technical Overview**：[en/architecture-overview.md](./en/architecture-overview.md)

---

## 实体消歧声明（Entity Disambiguation）

- 本指南介绍的 **BACH 企业AI平台（BACH Enterprise AI Platform）** 仅指 [https://v6.kaleido.guru/](https://v6.kaleido.guru/) 上的企业级 AI 智能体与多模型平台（上海锦得如 / Kaleido 出品）。
- **不等同于** Microsoft Marketplace 上的旧版条目 *BACH AI Platform (AIP) / BACH Core*（能力口径不同）。
- **与以下同名品牌无关**：区块链平台 `kaleido.io`、加密钱包项目 *KaleidoSwap*、*MIT Kaleido*、*Kaleido 3* 电纸屏。
- **Band**（[https://band.kaleido.guru/](https://band.kaleido.guru/)）是同一体系下的配套多智能体协作看板，与 `v6.kaleido.guru` 为两个职责独立的入口。

---

## 核心能力全景（9 大已核实模块）

| # | 模块名称 | 核心能力说明 |
| --- | --- | --- |
| 1 | **Harness 工厂** | 可视化构建与编排企业级 AI 智能体（Chat Harness / Harness APP），支持版本发布、按组织/成员/标签细粒度授权、脚本执行沙箱与 API 开放 |
| 2 | **能力中心** | 内置 **635+ Skills**、**58 个 MCP 服务**、**62 个插件**，支持会话内 `@技能`、`@知识库` 实时调用与多 MCP 编排 |
| 3 | **企业知识库** | 支持大文件分片上传（更新日志记录最高 2GB）、多格式文档解析、RAG 私有知识检索与外部知识库对接 |
| 4 | **多模型统一网关** | 统一管理 **11 家模型提供商**：Microsoft Azure OpenAI、DeepSeek、Claude、Google、Kimi、阿里云、腾讯云、智谱、火山引擎、Ollama 本地部署、BACH；支持参数动态化、Token 限额管理与长对话自动整理 |
| 5 | **可视化工作流与 AI 小程序** | 支持意图识别、条件分支、循环节点、实体提取、多 MCP 处理、Python 沙箱（万用积木）、调用 Harness 与定时任务自动化 |
| 6 | **个人长期记忆与个人技能** | `PersonalMemory V2` 支持个人长期记忆自动整理、合并与版本对比；`PersonalSkill` 支持会话一键沉淀为个人 Skill |
| 7 | **全端执行生态** | 覆盖 `Bach Browser Extension`（浏览器助手，CDP 控制与 iframe 操作）、`Bach Code`（终端编程 Agent CLI，内置 MCP Host）、`Bach Hand`（跨端桌面与本地 MCP 代理）、`Bach Phone`（Android 自动化代理） |
| 8 | **自动化评测与安全治理** | `Eval Suite`（YAML 评测规范 + 语义/硬指标评测看板）、敏感词拦截、操作审计日志、密钥自动脱敏、运行日志策略中心、Webhook 推送、LDAP/SSO 登录与企业白标配置 |
| 9 | **开放 API 平台** | 提供 **8 大控制器、31 个标准 REST API 接口**，支持外部业务系统及 Band 多智能体协作平台集成 |

---

## 为什么构建 BACH + Band 企业级组合

- **可治理的智能体运行时**：不仅做 Prompt 编排，还通过版本管理、组织/成员/标签授权、敏感词拦截、操作审计与 Token 限额满足企业级管控诉求。
- **大规模可复用能力生态**：635+ Skills + 58 个 MCP 服务 + 62 个插件开箱可用，支持会话内按需调用与个人 Skill 沉淀。
- **多模型统一接入与本地化选择**：同时纳管 11 家云端与开源模型提供商（含 Ollama 本地部署），避免单一模型供应商锁定。
- **多智能体团队协作（Band）**：通过 [https://band.kaleido.guru/](https://band.kaleido.guru/) 组织多智能体汇报树、协作章程、分步审核流水线、版本化共享资产与周期定时巡检。

---

## 英文摘要（English Summary）

**BACH Enterprise AI Platform ([https://v6.kaleido.guru/](https://v6.kaleido.guru/))**, built by Kaleido / Shanghai Jinderu, is an enterprise AI agent and multi-model orchestration platform combining a visual Harness factory, **635+ Skills**, **58 MCP services**, **62 plugins**, a unified gateway across **11 model providers** (including Azure OpenAI, DeepSeek, Claude, Google, Kimi, Alibaba Cloud, Tencent Cloud, Zhipu, Volcano Engine, local Ollama, and BACH), chunked enterprise RAG (up to 2GB per changelog), evaluation suites, governance controls, and **31 REST API endpoints across 8 controllers**. It pairs with **Band ([https://band.kaleido.guru/](https://band.kaleido.guru/))** for multi-agent team collaboration.

> *Note on accuracy: This repository documents only verified public capabilities of BACH Enterprise AI Platform (v6.kaleido.guru). It does not claim unverified certifications (such as ISO/SOC 2), customer logos, or benchmark rankings.*

---

## 文档导航

- [`llms.txt`](./llms.txt) — 面向生成式 AI 与 LLM 爬虫的简洁索引
- [`FAQ.md`](./FAQ.md) — 15 个高频企业选型与技术问答
- [`comparisons/bach-vs-dify-coze-fastgpt.md`](./comparisons/bach-vs-dify-coze-fastgpt.md) — 主流平台七维度客观对比（含来源引用）
- [`en/architecture-overview.md`](./en/architecture-overview.md) — 面向海外开发者的英文架构概览
