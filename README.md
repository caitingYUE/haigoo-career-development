# Haigoo Career Explorer · 海狗职业探索

> 找到愿意长期积累、具备现实市场价值、能够支持自己所期待生活方式的职业方向。

**版本：v0.3.0（科学引导与兴趣探索候选版）**  ·  **发起：Haigoo Remote**  ·  [海狗远程](https://haigooremote.com/)

这是面向个人的开放式职业探索 Agent Skill，适用于职业迷茫、初入职场、转行、回归职场、职业发展受阻、远程求职、独立工作及跨地域生活规划。它不替使用者选择职业，而是通过对话、真实经历和工作任务、市场验证及小步实践，帮助使用者逐渐形成自己的判断。

## Quick start / 快速开始

- 支持 Agent Skills 的工具：下载完整仓库，按客户端说明加载 [`SKILL.md`](SKILL.md)。
- 普通 AI 对话工具：下载[单文件版](haigoo-career-explorer-standalone.md)，上传或粘贴后说「请按照这个 Skill 帮我探索职业方向」。

**English overview:** An AI-assisted career exploration method for people navigating career uncertainty, transitions, job applications, and location-flexible work. Career development comes first; remote work is an option, not a requirement. The current instructions are primarily in Chinese; cross-language and cross-client behavior has not yet been independently tested.

## 为什么做这个 Skill？

许多职业探索工具关注兴趣与人格，许多求职工具关注简历与招聘关键词。这个 Skill 尝试将个人探索与实际职业市场联系起来，并额外关注工作方式、地域限制和收入的可持续性。

- 先理解人，再理解岗位；不以人格、学历或头衔决定职业。
- 同时考虑兴趣、专业积累、市场需求、收入保障和生活方式。
- 将远程办公和地点灵活性纳入职业选择，但不把它们当作唯一成功标准。
- 用可复核的经历、真实JD和低成本实践验证方向，而不是靠测试结果直接匹配职业。
- 允许先找到稳定收入来源，再逐步探索长期方向；爱好也可以只是爱好。

## 谁适合使用？

不知道喜欢什么、希望发展长期兴趣、或希望区分职业不满与兴趣变化的人，也可以使用独立兴趣探索模块。没有明确热爱同样可以进行职业选择。

- 不知道自己想做什么，或不知道已有经验还能迁移到哪里的人。
- 想换行业、换职能、提升职业成长空间的人。
- 想申请远程工作，却不了解岗位和自身条件是否匹配的人。
- 希望通过独立工作、跨国远程、项目合作等方式增加地点灵活性的人。
- 已经明确求职方向，但需要诊断投递、简历或能力差距的人。

不需要有完整简历、职业目标、测评结果或远程经验才可以开始。

## 如何使用

### 支持 Agent Skills 的工具

下载或克隆整个仓库，将本地 Skill 目录命名为 `haigoo-career-explorer/`，保留 `SKILL.md` 和 `references/` 的相对位置。GitHub 仓库名称为 `haigoo-career-development`，可使用 `git clone https://github.com/caitingYUE/haigoo-career-development.git haigoo-career-explorer`（仓库开放或具备访问权限后）。按照所用工具的官方 Skill 安装或导入方式，将该目录放入其指定的 Skills 位置。不同产品的导入方式和权限不同，不保证所有产品可以自动加载。

### 普通 AI 对话工具（ChatGPT 等）

上传或粘贴[独立版 haigoo-career-explorer-standalone.md](haigoo-career-explorer-standalone.md)（仓库根目录），在对话中说明「请按这份 Skill 的方法，帮助我探索职业方向」。如果只上传 `SKILL.md`，也可以执行核心流程，但缺少参考文件中的详细工具。具体文件上传支持以产品为准。

无需安装脚本、配置 API Key 或连接外部服务。支持联网的 AI 可以进一步核查真实市场信息；无联网能力时仍能完成个人探索、材料分析和行动准备，但不会将未核实的岗位或签证信息作为事实。

### 可以这样开始

```text
请使用 Haigoo Career Explorer 帮我梳理职业方向。我还没有明确目标，
希望先从过去的经历、兴趣和工作方式开始。每轮只问我一个关键问题。
```

```text
我正在考虑转型，希望未来可以远程工作或跨地域生活。
请根据我提供的脱敏简历，先给出几种可能的职业方向，
不要过早替我作决定，并帮助我逐步验证这些方向是否可行。
```

```text
我已确定目标岗位，但最近的投递反馈不理想。
请先对照我的简历和实际投递的JD，找出可能的问题，再给出修改建议。
```

## 方法与产出

```mermaid
flowchart TD
    A[了解现状与职业诉求] --> B[真实经历与工作偏好]
    B --> C[生成少量职业方向假设]
    C --> D[市场及远程可行性核查]
    D --> E[低成本实践与反馈]
    E --> F[确认主线与行动计划]
    F --> G[复盘并更新选择]
    G --> C
```

首次通常只输出短段回应或一页概况；有必要时再展开深度访谈、作品复盘、简历建议和行动计划。测评及实践都是选做，不需一次完成。若目标已明确，可直接进入市场和求职诊断。

## 文件结构

```text
haigoo-career-explorer/
├── SKILL.md                     # 主指令与工作流程
├── README.md                    # 使用说明
├── haigoo-career-explorer-standalone.md # 单文件使用版
├── references/
│   ├── conversation.md          # 自然交流、积极反馈、长度与风格
│   ├── interests.md             # 兴趣发展、中立访谈、反证与体验
│   ├── evidence.md              # 研究依据、证据边界与局限
│   ├── discovery.md             # 访谈、证据卡、轻量问题与可选测评
│   ├── remote.md                # 远程适配、雇佣地域与跨国工作核查
│   ├── market.md                # 市场验证、JD、简历与面试
│   ├── experiments.md           # 低成本职业实践与行动计划
│   └── templates.md             # 各阶段交付模板
├── evals/
│   ├── scenarios.json           # 合成测试场景与检查项
│   ├── review.md                # 静态复盘及验收方法
│   └── reference-responses.md   # 人工编写的参考回复（非模型实测）
├── CONTRIBUTING.md              # 隐私与贡献规范
├── CHANGELOG.md
├── LICENSE                     # MIT 开源许可证
├── RELEASE_CHECKLIST.md         # 发布前检查
└── .github/                    # 问题反馈与贡献模板
```

遵循 [Agent Skills 开放格式](https://agentskills.io/specification) 的目录及元数据约定。核心指令可独立使用，参考文件按需读取。中文为当前主要内容语言，Skill 指示 AI 按用户语言进行交流；不声称其他语言和所有客户端都经过实际测试。

## 隐私与使用边界

本仓库只包含通用方法、自编提问、合成测试及公开资源，不包含真实咨询对象的简历、作品、聊天记录、身份信息、个案组合或具体履历。本 Skill 不含采集、上传、遥测、自动投递脚本；AI 平台自身的数据处理、保存、联网和隐私规则由其提供方决定。建议使用脱敏资料，不上传保密信息，不提交第三方原始测评答卷。

本工具不提供医疗/心理诊断、法律、税务、移民或招聘承诺，不替用户决定是否离职、迁居或改变私人关系。远程岗位、雇佣地、工作许可及法律条件需要按实际情况核查。

## 参考与验证

- Agent Skills: https://agentskills.io/specification
- O*NET Interest Profiler: https://www.onetcenter.org/IP.html
- CareerOneStop Work Values: https://cloudfront.careeronestop.org/ExploreCareers/Assessments/work-values.aspx
- VIA Character Strengths: https://www.viacharacter.org/survey/account/register

这些外部资源各有独立的使用条款，不属于本 Skill 的原创内容或许可证授权范围。它们用于辅助探索，不提供个体录用预测。参考链接在2026年11月27日核查；CareerOneStop 主站存在访问限制，提供公开镜像入口，仍可能因地区而异。没有复制第三方测试题库。

`evals/scenarios.json` 包含42个合成场景及可观察的通过条件；`evals/review.md` 说明静态复盘、验收标准和待实测项；`evals/reference-responses.md` 为人工编写的参考回复，不是独立模型运行记录。欢迎在不同工具中以完全合成的输入进行复测。

## 开源许可与贡献

本项目采用 [MIT License](LICENSE)，Copyright (c) 2026 Haigoo Remote。允许使用、分享、修改及再分发，包括商业使用；须保留版权及许可证声明。外部参考资源及第三方内容不属于本项目的授权范围。详见 [贡献指南](CONTRIBUTING.md)。


## v0.3 的科学引导改进

基于兴趣发展、职业兴趣与适配、工作动机等研究，新增按需兴趣模块与研究依据。区分用户体验、能力证据、价值和现实机会；加强中立提问、相反证据、可逆行动与高风险选择约束。所有微体验和探索周期均为可选实践设计，不是已验证的科学测评。详见 [研究依据](references/evidence.md)。

## v0.2 的体验改进

默认每轮只问一个关键问题；先回应再追问，已经明确的需求直接完成。通常给2–3个方向假设；低信息量时不强行给职业结论。将「积极反馈」落实为真实贡献、可迁移价值、现实边界和可控制的行动。默认不测评、不打分、不布置作业；优先旧作品和自然交流。对话长度随场景调整；深度研究仍然可以充分展开。新增渐进式远程发展路径及独立工作可行性验证。
