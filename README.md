# Project DNA Extraction Templates｜项目 DNA 提取模板

A bilingual template system for extracting the architecture-level “DNA” of a software project and turning it into a clean-room rebuild blueprint for coding agents.

一个中英双语模板系统，用于从软件项目中提取架构级「项目 DNA」，并生成可供 Coding Agent 使用的原创重实现蓝图。

---

## 1. What is this?｜这是什么？

**Project DNA Extraction** is a prompt-template workflow for Claude Code, Codex, Cursor, and other coding agents.

It helps an agent read an existing GitHub repository and generate a structured `ProjectDNA.md` file that captures:

- product purpose
- core workflows
- architecture
- module responsibilities
- data models
- frontend/backend structure
- AI / agent / provider mechanisms
- testing and deployment patterns
- mutable genes
- protected genes
- a rebuild prompt for coding agents
- an optional Gene Editing section for domain transfer

**项目 DNA 提取** 是一个面向 Claude Code、Codex、Cursor 等 Coding Agent 的 Prompt 模板工作流。

它可以让 Agent 读取一个现有 GitHub 项目，并生成一个结构化的 `ProjectDNA.md` 文件，用于总结：

- 产品目标
- 核心流程
- 技术架构
- 模块职责
- 数据模型
- 前后端结构
- AI / Agent / Provider 机制
- 测试与部署方式
- 可变基因
- 受保护基因
- 给 Coding Agent 使用的重建 Prompt
- 可选的基因编辑区，用于领域迁移

---

## 2. What it is NOT｜它不是什么？

This template is **not** for copying code or disguising another project as your own.

It is designed for:

- architecture learning
- reverse engineering for study
- clean-room reimplementation
- domain mutation
- coding-agent project reconstruction
- AI-assisted software engineering workflows

It is **not** designed for:

- copying source code
- removing attribution
- bypassing licenses
- stealing assets
- cloning a project and pretending it is original

这个模板**不是**用来复制别人的源码，也不是用来把别人的项目换壳伪装成原创。

它适合：

- 架构学习
- 项目逆向理解
- Clean-room 原创重实现
- 领域迁移
- Coding Agent 项目重建
- AI 辅助软件工程工作流

它不适合：

- 复制源码
- 删除署名
- 规避许可证
- 偷用素材
- 直接换皮冒充原创

---

## 3. Files｜文件说明

This repository contains:

```text
DNAextraction.en.md   # English template
DNAextraction.zh.md   # Chinese template
README.md             # This guide
```

本仓库包含：

```text
DNAextraction.en.md   # 英文模板
DNAextraction.zh.md   # 中文模板
README.md             # 使用说明
```

---

## 4. Core workflow｜核心工作流

### Step 1: Download or clone a project｜下载一个项目

```bash
git clone https://github.com/example/example-project.git
cd example-project
```

### Step 2: Copy the template into the repository｜把模板复制到项目根目录

Use either the English or Chinese version:

```text
DNAextraction.en.md
```

or:

```text
DNAextraction.zh.md
```

你可以选择英文版或中文版模板。

---

### Step 3: Ask your coding agent to execute the template｜让 Coding Agent 执行模板

For English:

```text
Read DNAextraction.en.md and execute the Project DNA extraction workflow for this repository.
```

For Chinese:

```text
读取 DNAextraction.zh.md，并为当前项目执行项目 DNA 提取流程。
```

The coding agent should generate:

```text
ProjectDNA.md
```

Agent 应该生成：

```text
ProjectDNA.md
```

---

### Step 4: Use the generated DNA in a new project｜在新项目中使用 DNA

Create an empty folder:

```bash
mkdir NewProject
cd NewProject
```

Copy `ProjectDNA.md` into this folder.

Then ask your coding agent:

```text
Read ProjectDNA.md and execute the Rebuild Prompt.
```

If the Gene Editing section is empty, the agent should rebuild a clean-room original implementation based on the extracted DNA.

If the Gene Editing section is filled, the agent should mutate the project according to your instructions.

---

## 5. Gene Editing｜基因编辑

The generated `ProjectDNA.md` includes a section called:

```md
# Gene Editing Instructions
```

You can leave it empty for architecture-level reconstruction.

你可以留空，表示按原项目 DNA 做架构级重建。

Or you can fill it in to change the domain.

也可以填写该区域，让项目发生领域迁移。

Example:

```md
## Target Domain
Particle physics research

## New Project Name
ParticlePhysicsAgents

## New Product Goal
Transform the original trading-analysis agent architecture into a multi-agent research workflow system for high-energy physics simulation, Monte Carlo event analysis, cut-based analysis, statistical significance estimation, and report generation.

## Core Entity Replacement Map

| Original Entity | New Entity | Notes |
|---|---|---|
| Stock / Ticker | Physics Process | Replace financial asset with simulated process |
| Market Data | Monte Carlo Events | Replace price/news data with simulation data |
| Trading Signal | Significance / Sensitivity Metric | Replace buy/sell logic with physics metric |
| Investment Report | Physics Analysis Report | Replace investment output with academic report |
```

---

## 6. Example use cases｜使用场景示例

### 6.1 Study a complex open-source project｜学习复杂开源项目

Use the template to generate `ProjectDNA.md`, then read it as an architecture guide.

用模板生成 `ProjectDNA.md`，把它当成项目架构学习手册。

---

### 6.2 Rebuild a similar but original project｜重建相似但原创的项目

Use the DNA as a high-level architecture blueprint, not as copied source code.

把 DNA 当作高层架构蓝图，而不是源码复制材料。

---

### 6.3 Domain transfer｜领域迁移

Example:

```text
TradingAgents -> ParticlePhysicsAgents
Financial analysis -> Particle physics simulation workflow
Market report -> Scientific analysis report
```

示例：

```text
TradingAgents -> ParticlePhysicsAgents
金融分析 -> 粒子物理仿真流程
市场报告 -> 科研分析报告
```

---

### 6.4 Coding agent workflow design｜Coding Agent 工作流设计

This template can be part of a larger Agentic Engineering workflow:

```text
Repo Reader
  -> DNA Extractor
  -> Gene Editor
  -> Rebuilder Agent
  -> Tester Agent
  -> Documentation Agent
```

它可以成为更大 Agentic Engineering 流程中的一环：

```text
仓库读取 Agent
  -> DNA 提取 Agent
  -> 基因编辑 Agent
  -> 重建 Agent
  -> 测试 Agent
  -> 文档 Agent
```

---

## 7. Recommended commands｜推荐指令

### Chinese version｜中文版

```text
读取 DNAextraction.zh.md，并对当前仓库执行项目 DNA 提取流程。
只生成 ProjectDNA.md，不要修改任何现有源码。
```

### English version｜英文版

```text
Read DNAextraction.en.md and execute the Project DNA extraction workflow for this repository.
Only generate ProjectDNA.md. Do not modify any existing source files.
```

### Rebuild from DNA｜根据 DNA 重建

```text
Read ProjectDNA.md and execute the Rebuild Prompt.
If Gene Editing Instructions are empty, rebuild a clean-room original implementation based on the DNA.
If Gene Editing Instructions are filled, apply the mutation instructions.
```

---

## 8. Safety and license notes｜安全与许可证说明

Always inspect the original project’s license before using the generated DNA.

在使用生成的 DNA 前，一定要检查原项目许可证。

The template requires the agent to identify:

- license type
- attribution requirements
- commercial use constraints
- modification and distribution rules
- protected assets
- clean-room reimplementation recommendation

模板要求 Agent 识别：

- 许可证类型
- 署名要求
- 商业使用限制
- 修改与分发规则
- 受保护素材
- 是否建议 clean-room 重实现

Do not expose secrets.  
Do not commit API keys.  
Do not copy private credentials into reports.

不要暴露密钥。  
不要提交 API key。  
不要把私密凭证写进报告。

---

## 9. Suggested repository structure｜建议仓库结构

```text
project-dna-extraction/
├── README.md
├── DNAextraction.en.md
├── DNAextraction.zh.md
└── examples/
    └── example_gene_editing.md
```

The `examples/` folder is optional.

`examples/` 文件夹是可选的。

---

## 10. Best practices｜最佳实践

- Use the template on projects with clear licenses.
- Prefer clean-room reimplementation over direct derivative copying.
- Keep `ProjectDNA.md` focused on architecture, workflows, and modules.
- Use Gene Editing for domain transfer, not superficial reskinning.
- Let the coding agent build a new implementation from the blueprint.
- Keep attribution when required.
- Do not claim upstream authorship as your own.

建议：

- 优先分析有清晰许可证的项目。
- 优先使用 clean-room 重实现，而不是直接复制衍生。
- 让 `ProjectDNA.md` 聚焦架构、流程和模块。
- 用基因编辑做领域迁移，而不是低级换皮。
- 让 Coding Agent 根据蓝图重新实现。
- 按许可证要求保留署名。
- 不要把上游作者的成果伪装成自己的原创。

---

## 11. License｜许可证

Choose a license for this template repository before publishing it.

If you want others to freely use and adapt the templates, consider adding an open-source license such as MIT or Apache-2.0.

发布这个模板仓库前，建议添加许可证。

如果你希望别人可以自由使用和修改这些模板，可以考虑 MIT 或 Apache-2.0 等开源许可证。
