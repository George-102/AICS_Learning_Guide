# Course Content Completion Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 补全 AI-CS 指南的课程内容，建立从基础到 AI 工程、专业方向和职业发展的连续学习路径。

**Architecture:** 先修复已有内容和导航，再按互不重叠的目录分批创作中文页面，由唯一集成者更新导航和互链，最后翻译并验证站点。所有课程页采用统一内容契约，资源链回官方来源。

**Tech Stack:** MkDocs Material、Markdown、mkdocs-static-i18n、Python 结构检查脚本。

**Spec:** `docs/superpowers/specs/2026-12-09-course-content-design.md`

## Global Constraints

- 新课程页约 80～180 行，包含定位、来源、先修、语言、难度、预计学时、原创介绍、官方资源、学习建议、实践成果、误区、AI 时代视角和延伸阅读。
- 不复制课程正文、课件或答案，不编造个人经历，不承诺永久免费。
- 写作代理不得修改 `mkdocs.yml`、`docs/ai-cs-learning-plan.md`、`docs/index.md` 或英文页面。
- 只有集成者修改导航和共享文件。
- 每批完成后检查空文件、占位符、相对链接和资源声明，再集成下一批。

## Review Focus

- 主资源与先修要求是否匹配：由课程负责人力核对，结构检查只验证字段存在。
- AI 辅助学习、软件开发、软件工程是否明显重复：集成后人工通读边界。
- 免费、开放许可、付费认证和云资源费用是否被混淆：逐页检查声明。
- 英文翻译是否滞后或错配：按 `.en.md` 命名和导航映射检查。
- 导航、相对链接和构建是否有效：每批运行自动检查，最终运行严格构建。

---

### Task 1: 修复已有内容和导航

**Files:**
- Modify: 现有课程页和 `mkdocs.yml`
- Create: 必要的分类导览页

- [ ] 审计所有 Markdown 文件，记录空文件、占位文件和未导航文件。
- [ ] 审查 Easy RL、Harness Engineering、操作系统、网络、数据库和编译原理已有内容，保留有效内容并补足标准字段。
- [ ] 将非空页面接入导航，空分类先写简短导览，不保留零字节页面。
- [ ] 为新增导航标签补充英文映射。
- [ ] 验证所有导航目标存在且非空。

### Task 2: 计算机核心基础

**Files:**
- Rewrite: `docs/mathematics/discrete-mathematics.md`、`docs/mathematics/probability-and-statistics.md`
- Review: `docs/mathematics/calculus.md`
- Create: `docs/data-structures-and-algorithms/CS61B-Data-Structures.md`
- Create: `docs/digital-logic-and-computer-organization/Nand2Tetris.md`、`docs/digital-logic-and-computer-organization/CS61C-Computer-Organization.md`
- Rewrite: `docs/digital-logic-and-computer-organization/digital-logic.md`
- Create: `docs/operating-systems/MIT6.1810-Operating-System-Engineering.md`
- Rewrite: `docs/operating-systems/operating-systems.md`
- Create: `docs/computer-networks/Stanford-CS144.md`
- Rewrite: `docs/computer-networks/computer-networks.md`
- Create: `docs/database-systems/CMU15-445-Database-Systems.md`
- Rewrite: `docs/database-systems/database-systems.md`
- Create: `docs/compilers-and-programming-languages/PKU-Minic-Compiler-Practice.md`
- Create: `docs/software-engineering/Berkeley-CS169.md`
- Rewrite: `docs/software-engineering/modern-software-engineering.md`
- Create: `docs/computational-theory/computational-theory.md`
- Rewrite: `docs/computational-theory-and-ai-foundations/ai-foundations.md`

- [ ] 按数学与算法、数字与系统、语言与工程三个互不重叠批次创作。
- [ ] 使用已核验主资源：CS103、STAT 110、CS61B、Nand2Tetris、CS61C、MIT 6.1810、CS144、CMU 15-445、PKU MiniC、CS169、CS188。
- [ ] 集成导航，建立数学/编程到算法、系统、数据库、编译和软件工程的先修链接。
- [ ] 检查课程定位、学时估计和实践成果，运行结构与构建验证。

### Task 3: AI 时代工程能力

**Files:**
- Create: `docs/ai-and-llm-foundations/ai-and-llm-foundations.md`、`docs/ai-and-llm-foundations/Hugging-Face-LLM-Course.md`
- Create: `docs/ai-assisted-learning/ai-assisted-learning.md`
- Create: `docs/ai-assisted-software-development/GitHub-Copilot-App.md`
- Keep: `docs/ai-assisted-software-development/harness-engineering.md`
- Create: `docs/ai-assisted-software-engineering/ai-assisted-software-engineering.md`、`docs/ai-assisted-software-engineering/GitHub-Copilot-CLI.md`
- Create: `docs/llm-application-development/llm-application-development.md`、`docs/llm-application-development/Generative-AI-for-Beginners.md`
- Create: `docs/rag-and-knowledge-engineering/rag-and-knowledge-engineering.md`
- Create: `docs/agent-engineering/agent-engineering.md`
- Create: `docs/ai-evaluation-and-observability/ai-evaluation-and-observability.md`
- Create: `docs/ai-application-deployment-engineering/ai-application-deployment-engineering.md`
- Keep: 现有提示工程页面

- [ ] 分三个批次创作基础与学习、开发与应用、RAG/Agent/评估/部署。
- [ ] AI 辅助学习以原创方法为主，覆盖核验、检索练习、苏格拉底式提问和学术诚信。
- [ ] 明确区分功能实现与测试、审查、CI/CD、迁移等工程活动。
- [ ] 用一个贯穿示例串起应用开发、RAG、Agent、评估和部署。
- [ ] 集成导航并运行结构与构建验证。

### Task 4: 专业方向导览

**Files:**
- Create: `docs/ai-and-machine-learning/ai-and-machine-learning.md`
- Create: `docs/software-engineering-and-application-development/software-engineering-and-application-development.md`
- Create: `docs/computer-systems/computer-systems.md`
- Create: `docs/distributed-systems-and-cloud-computing/distributed-systems-and-cloud-computing.md`
- Create: `docs/computer-networks-and-information-security/computer-networks-and-information-security.md`
- Create: `docs/computer-vision/computer-vision.md`
- Create: `docs/natural-language-processing/natural-language-processing.md`
- Create: `docs/robotics-and-autonomous-systems/robotics-and-autonomous-systems.md`
- Create: `docs/computer-graphics-and-game-development/computer-graphics-and-game-development.md`
- Create: `docs/data-science-and-big-data/data-science-and-big-data.md`

- [ ] 每页写核心问题、先修、一门主课、一个项目、AI 关联和选修定位。
- [ ] 使用已核验资源：CS336、Full Stack Open、OSTEP、MIT 6.5840、CS155、HF CV、CS224N、Modern Robotics、GAMES101、Data Engineering Zoomcamp。
- [ ] 保留 Easy RL 为 AI/ML 入门入口，明确 CS336 是高阶课程。
- [ ] 集成导航，检查没有空专业方向。

### Task 5: 职业与学习指南

**Files:**
- Create: `docs/career-path-awareness/career-path-awareness.md`
- Create: `docs/project-experience-and-portfolio/project-experience-and-portfolio.md`
- Create: `docs/internships-and-job-search-preparation/internships-and-job-search-preparation.md`
- Create: `docs/research-and-academic-development/research-and-academic-development.md`
- Create: `docs/technical-communication-and-teamwork/technical-communication-and-teamwork.md`
- Create: `docs/lifelong-learning-and-career-growth/lifelong-learning-and-career-growth.md`

- [ ] 写为可执行指南，包含清单、模板或项目标准。
- [ ] 使用机构中立建议，不把 Stanford 特定科研项目写成通用机会。
- [ ] 集成导航并检查行动项可执行。

### Task 6: 翻译和最终验证

**Files:**
- Create: 对应 `.en.md` 文件
- Modify: `mkdocs.yml`

- [ ] Rewrite the three remaining placeholder compiler/computer-book pages as concise resource guides using Brown CS173, Nand2Tetris, and PKU MiniC, then add English pairs and navigation entries.
- [ ] 按核心课程、AI 工程、方向导览、职业指南顺序翻译。
- [ ] 补充所有新增导航标签的英文映射。
- [ ] 运行检查：导航存在、页面非空、无占位符、必需字段齐全、相对链接有效、中英文配对。
- [ ] 运行 `mkdocs build --clean --strict`。
- [ ] 人工抽查课程事实、免费声明、AI 章节边界和英文翻译。
- [ ] 汇总变更和未解决风险，不自动提交。
