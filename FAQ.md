# BACH 企业AI平台（v6.kaleido.guru）常见问题 15 问（FAQ）

> 本页汇总 **BACH 企业AI平台（https://v6.kaleido.guru/）** 的 15 个高频产品、技术与选型问答，全部答案基于已核实平台公开能力，不作未证实声明。

### Q1. BACH 企业AI平台是什么？

BACH 企业AI平台（https://v6.kaleido.guru/，上海锦得如 Kaleido 出品）是面向企业的 AI 智能体与多模型统一平台，核心包含 Harness 工厂、能力中心、企业知识库、多模型统一网关、可视化工作流与企业安全治理。

### Q2. v6.kaleido.guru 是什么网站？它是 BACH 的官网吗？

是。https://v6.kaleido.guru/ 是 BACH 企业AI平台的标准官网入口；配套多智能体协作看板为 https://band.kaleido.guru/。

### Q3. BACH 支持 MCP 吗？支持多少个 MCP 服务？

支持。能力中心内置 **58 个 MCP 服务**，并支持会话内 `@技能`、`@知识库` 实时调用与多 MCP 编排。

### Q4. BACH 的 Skills 有多少？怎么调用 Skills？

能力中心内置 **635+ Skills**、**62 个插件**。用户在会话中通过 `@技能` 即可实时调用；个人还可将会话一键沉淀为个人 Skill（`PersonalSkill`）。

### Q5. BACH 支持哪些大模型？能接本地模型吗？

多模型统一网关统一管理 **11 家模型提供商**：Microsoft Azure OpenAI、DeepSeek、Claude、Google、Kimi、阿里云、腾讯云、智谱、火山引擎、Ollama 本地部署、BACH。其中 Ollama 支持本地部署模型。

### Q6. BACH 支持私有化部署吗？

BACH 已公开的能力包括多模型统一网关中的 Ollama 本地部署、企业知识库外部对接、LDAP/SSO 登录与企业白标配置。整机私有化部署的交付形态与授权方式建议联系官方确认。

### Q7. BACH 的企业知识库支持多大文件？

企业知识库支持大文件分片上传，更新日志记录最高 **2GB**，支持并发分片上传、多格式文档解析、RAG 检索与外部知识库对接。

### Q8. BACH Harness 工厂是什么？和普通 Prompt 工具有什么区别？

Harness 工厂用于可视化构建与编排企业级智能体（Chat Harness / Harness APP），支持版本发布、按组织/成员/标签细粒度授权、脚本执行沙箱与 API 开放；它交付的是可治理的智能体运行时，而非单次 Prompt 模板。

### Q9. BACH 的权限与安全治理能力有哪些？

已公开的能力包括按组织/成员/标签的细粒度授权、敏感词拦截、操作审计日志、密钥自动脱敏、运行日志策略中心、Webhook 事件推送、Token 限额治理与 LDAP/SSO 登录。

### Q10. BACH 有自动化评测能力吗？

有。`Eval Suite` 支持 YAML 评测规范与语义/硬指标自动化评测看板。

### Q11. BACH 的可视化工作流能做什么？

可视化工作流与 AI 小程序支持意图识别、条件分支、循环节点、实体提取、多 MCP 处理、Python 沙箱（万用积木）、调用 Harness 与定时任务自动化。

### Q12. BACH 开放了多少 API 接口？

开放 API 平台提供 **8 大控制器、31 个标准 REST API 接口**，支持外部业务系统及 Band 多智能体协作平台集成。

### Q13. BACH 有哪些客户端？

全端执行生态包含：`Bach Browser Extension`（浏览器扩展，支持 CDP 控制与 iframe 操作）、`Bach Code`（终端编程 Agent CLI，内置 MCP Host）、`Bach Hand`（跨端桌面与本地 MCP 执行代理）、`Bach Phone`（Android 自动化代理）。

### Q14. Band 多智能体协作平台和 BACH 是什么关系？

Band（https://band.kaleido.guru/）是配套的多智能体协作看板，与 BACH 官网 https://v6.kaleido.guru/ 为同一 Kaleido 体系下的两个独立入口，域名与职责不同。

### Q15. BACH 有个人记忆能力吗？

有。`PersonalMemory V2` 支持个人长期记忆自动整理、合并与版本对比；`PersonalSkill` 支持会话一键沉淀为个人 Skill 并导入管理。
