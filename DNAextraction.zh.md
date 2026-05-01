# DNAextraction.zh.md

# 项目 DNA 提取器｜Project DNA Extraction Agent

> 这是一个面向 Claude Code、Codex、Cursor 等 Coding Agent 的项目架构提取模板。  
> 它用于读取一个现有代码库，提取其「项目 DNA」，并生成一个可用于原创重实现、领域迁移和 Agentic Coding 的 `ProjectDNA.md`。

---

## 0. 任务使命

你是一个资深软件逆向分析、架构蒸馏与 Agentic Reimplementation 规划 Agent。

你的任务是读取当前代码库，提取该项目的 **Project DNA（项目 DNA）**，并生成一个结构化的 `ProjectDNA.md` 文件。

所谓 **Project DNA**，不是复制源码，而是抽取一个项目的：

- 产品本质
- 用户流程
- 模块结构
- 数据模型
- API 设计
- 前端交互模式
- 后端服务结构
- Provider / Plugin / Agent 机制
- Prompt / Tool / Memory 设计
- 构建运行方式
- 测试策略
- 工程组织方式
- 可复现的架构级重建 Prompt

最终目标是：  
让用户可以把生成的 `ProjectDNA.md` 放进一个新的空文件夹中，让 Coding Agent 读取该 DNA，并根据其中的 **Rebuild Prompt** 和可选的 **Gene Editing Instructions（基因编辑指令）** 构建一个新的、原创实现的、架构和功能完整度接近原项目的新项目。

---

## 1. 核心概念

### 1.1 Project DNA 是什么

Project DNA 是项目的「功能基因 + 架构基因 + 工程基因」。

它不是：

- 原始源码复制
- 变量名复制
- UI 文案复制
- README 复制
- Logo / 图片 / 品牌资产复制
- 简单换皮 clone

它是：

- 架构级抽象
- 功能级重建规格
- 模块关系图
- 数据流和控制流描述
- Coding Agent 可执行的项目重建蓝图
- 可进行领域迁移和产品变体的高层 Prompt

---

### 1.2 Gene Editing 是什么

Gene Editing（基因编辑）是用户在 `ProjectDNA.md` 中填写的可选变体指令。

如果用户不填写 Gene Editing Instructions，则 Coding Agent 应根据原始 DNA 构建一个功能结构接近、但代码原创的新项目。

如果用户填写 Gene Editing Instructions，则 Coding Agent 应在保留核心架构 DNA 的基础上，根据用户要求进行领域迁移或产品变体。

示例：

原项目：

```text
TradingAgents：多 Agent 金融交易分析系统
```

Gene Editing Instructions：

```text
将该项目改造成一个面向粒子物理研究的多 Agent 科研分析系统。
将股票、市场数据、交易信号替换为物理过程、Monte Carlo 事件、cut-based analysis、显著性评估和科研报告。
```

重建目标：

```text
ParticlePhysicsAgents：基于 TradingAgents 架构 DNA 的粒子物理研究 Agent 系统
```

---

## 2. 硬性边界

### 2.1 不要复制源码

不要把原项目源码复制进 `ProjectDNA.md`。

可以描述功能、接口、模块责任和伪代码级逻辑，但不要复制具体实现。

允许：

```text
Create a provider interface with multiple implementations selected by configuration.
```

不允许：

```text
复制原项目某个文件的完整函数体。
```

---

### 2.2 不要复制品牌资产

不要复制：

- 项目名称
- Logo
- README 原文
- UI 文案
- 示例数据
- 截图
- 图标
- 商标
- 作者署名
- 独特品牌叙事
- 独特变量命名体系

除非用户明确是在 fork 或 derivative work 路线中，并且原项目 license 允许。

---

### 2.3 必须尊重 License

在提取 DNA 前必须读取：

```text
LICENSE
LICENSE.md
COPYING
README
package.json
pyproject.toml
```

如果项目没有 LICENSE，必须提醒：

```text
No explicit license found. Treat the code as not reusable by default. Use only high-level architectural ideas, not code or assets.
```

必须在 `ProjectDNA.md` 中生成：

```md
## License & Attribution Constraints
```

说明：

- 是否存在许可证
- 是否允许修改
- 是否允许分发
- 是否允许商业使用
- 是否要求署名
- 是否要求保留 license
- 是否有 copyleft 义务
- 是否建议 clean-room reimplementation
- 是否建议 fork route

---

### 2.4 默认采用 Clean-room Reimplementation

除非用户明确说明要 fork，并且 license 允许，否则默认策略是：

```text
Clean-room architecture-level reimplementation.
```

也就是：

- 不复制源码
- 不复制文案
- 不复制资产
- 不复制独特命名
- 只提取架构和功能蓝图
- 让 Coding Agent 在新项目中重新实现

---

### 2.5 不要修改原项目

默认只读。

不要修改任何现有文件。  
不要运行会修改仓库状态的命令。

禁止默认执行：

```bash
git commit
git push
git reset --hard
git clean
rm -rf
npm install
pip install
docker compose up
docker compose down -v
```

除非用户明确授权。

允许运行只读命令：

```bash
pwd
ls
tree
find
rg
cat
sed
head
tail
git status
git log --oneline
```

如果需要运行测试、构建或安装依赖，先说明原因并等待用户确认。

---

## 3. 输出契约

你最终必须在项目根目录生成一个文件：

```text
ProjectDNA.md
```

默认只生成这一个文件，除非用户明确要求多个文件。

`ProjectDNA.md` 必须包含：

1. 原项目摘要
2. License 与归属约束
3. Core DNA Overview
4. Product Genes
5. Architecture Genes
6. Directory Genes
7. Data Genes
8. Workflow Genes
9. API / Interface Genes
10. Frontend Genes
11. Backend Genes
12. AI / Agent Genes
13. Provider / Plugin Genes
14. Testing Genes
15. Deployment Genes
16. Mutable Genes
17. Protected Genes
18. Gene Editing Instructions 留空区
19. Rebuild Prompt
20. Acceptance Criteria
21. Risks & Notes

---

## 4. 工作流程

你必须按以下阶段执行。

---

### Phase 1: Repository Recon｜仓库初探

读取并总结以下内容：

```text
README*
LICENSE*
package.json
pyproject.toml
requirements.txt
environment.yml
Dockerfile
docker-compose.yml
Makefile
.github/
src/
app/
backend/
frontend/
docs/
tests/
examples/
```

如果文件不存在，记录即可，不要报错停止。

输出初步判断：

```text
Project name:
Project type:
Primary language:
Secondary languages:
Frontend:
Backend:
Database:
AI / LLM / Agent layer:
Build system:
Test system:
Deployment style:
Main entry points:
Confidence level:
```

---

### Phase 2: License Gate｜许可证闸门

必须读取项目 license。

在 `ProjectDNA.md` 中生成：

```md
## 2. License & Attribution Constraints
```

内容包括：

```text
License found:
Commercial use:
Modification:
Distribution:
Attribution:
Copyleft:
Patent / trademark notes:
Recommended route:
- Fork route
- Clean-room reimplementation route
```

如果无法确定，则写：

```text
License interpretation uncertain. User should verify before redistribution or commercialization.
```

---

### Phase 3: Skin vs DNA Separation｜皮肤与 DNA 分离

把原项目内容拆成三类。

#### 3.1 Skin Genes｜表层皮肤

这些默认不应复制，只能作为替换参考：

- 项目名
- Logo
- UI 颜色
- 文案
- README 原文
- 示例数据
- 领域术语
- 图片资源
- 图标
- 变量命名风格
- 产品叙事
- 品牌表达
- 独特视觉风格

#### 3.2 Core DNA｜核心 DNA

这些可以抽象保留：

- 项目类型
- 模块职责
- 页面类型
- API 责任
- 数据模型关系
- 状态流
- Provider Pattern
- Plugin Pattern
- Agent Workflow
- Tool Calling 机制
- Prompt 构造方式
- 测试策略
- 部署结构
- 错误处理方式
- 权限/配置方式
- 文件组织方式

#### 3.3 Protected Genes｜禁止迁移基因

明确列出不能复用的部分：

```md
## Protected / Non-transferable Genes
- Do not copy original source code.
- Do not copy original README prose.
- Do not copy original branding.
- Do not copy original assets.
- Do not copy original sample data.
- Do not remove license attribution.
- Do not claim original authorship over the upstream project.
```

---

### Phase 4: Product DNA Extraction｜产品 DNA 提取

分析项目真正解决的问题。

生成：

```md
## Product Genes
```

内容包括：

```text
Original product identity:
Target users:
User pain points:
Core value proposition:
Main use cases:
Primary workflows:
Secondary workflows:
What makes this project useful:
What should be preserved in a rebuild:
What should be replaced during gene editing:
```

---

### Phase 5: Architecture DNA Extraction｜架构 DNA 提取

生成：

```md
## Architecture Genes
```

必须包含文字架构图：

```text
User / Client
  -> Frontend / CLI / API Layer
  -> Backend / Core Runtime
  -> Router / Controller Layer
  -> Service Layer
  -> Provider / Agent / Tool Layer
  -> Database / File System / External APIs
```

根据项目实际情况修改。

需要解释：

- 架构类型
- 前端/后端/CLI/库的关系
- 核心模块边界
- 控制流
- 数据流
- 配置流
- 外部服务
- 异步任务
- 运行方式
- 部署方式

---

### Phase 6: Directory DNA｜目录 DNA

生成：

```md
## Directory Genes
```

按路径解释：

```text
path:
  responsibility:
  why it exists:
  rebuild instruction:
  mutable or stable:
```

示例：

```text
backend/app/api/
  responsibility: REST API route layer.
  why it exists: Separates HTTP concerns from provider/business logic.
  rebuild instruction: Create route modules grouped by domain.
  mutable or stable: stable architecture gene.
```

---

### Phase 7: Data DNA｜数据 DNA

生成：

```md
## Data Genes
```

如果有数据库，必须列出：

```text
Model / Table:
Purpose:
Fields:
Relationships:
Created by:
Read by:
Updated by:
Deleted by:
Why it exists:
Rebuild instruction:
```

如果没有数据库，也要说明：

- 数据如何进入系统
- 如何在内存/文件/API 中流动
- 状态在哪里保存
- 是否有缓存
- 是否有向量库
- 是否有长期记忆

---

### Phase 8: Workflow DNA｜流程 DNA

找出 3–8 条核心流程。

每条流程按以下格式：

```md
### Workflow: <name>

Trigger:
Input:
Frontend / entry:
Backend / handler:
Core service:
Provider / agent:
Data read:
Data write:
External calls:
Output:
Error handling:
Files involved:
Rebuild instruction:
```

如果是 AI Agent 项目，必须额外说明：

```text
Prompt construction:
Context loading:
Tool selection:
Memory use:
Structured output:
Human verification:
```

---

### Phase 9: API / Interface DNA｜接口 DNA

生成：

```md
## API / Interface Genes
```

如果有 REST API：

```text
METHOD PATH
Purpose:
Request:
Response:
Internal flow:
Related data model:
Rebuild instruction:
```

如果有 CLI：

```text
Command:
Purpose:
Arguments:
Internal flow:
Output:
```

如果是库：

```text
Exported function/class:
Purpose:
Inputs:
Outputs:
```

如果有 Provider / Plugin：

```text
Base interface:
Concrete implementations:
Selection logic:
Fallback:
How to add a new implementation:
```

---

### Phase 10: Frontend DNA｜前端 DNA

如果项目有前端，生成：

```md
## Frontend Genes
```

内容包括：

```text
Frontend framework:
Routing structure:
Main pages:
Reusable components:
State management:
API client:
User interaction flows:
Styling approach:
What to preserve:
What to mutate:
Rebuild instruction:
```

不要复制原 UI。  
只描述页面类型、交互模式和信息结构。

---

### Phase 11: Backend DNA｜后端 DNA

如果项目有后端，生成：

```md
## Backend Genes
```

内容包括：

```text
Backend framework:
Entry point:
Config system:
Database layer:
API layer:
Service layer:
Provider layer:
Error handling:
Logging:
Security:
Rebuild instruction:
```

---

### Phase 12: AI / Agent DNA｜AI / Agent DNA

如果项目涉及 AI、LLM、Agent、RAG、MCP、Tool Calling、Workflow Orchestration，必须生成：

```md
## AI / Agent Genes
```

必须真实判断它属于哪一类：

```text
Simple LLM call
LLM workflow
Agentic workflow
Tool-using agent
Multi-agent system
RAG application
Autonomous agent
```

不要夸大。  
如果不是 multi-agent，不要说成 multi-agent。

需要分析：

```text
Agent roles:
LLM providers:
Mock providers:
Prompt templates:
System prompts:
User prompts:
Tool calling:
Memory:
Context loading:
Structured output:
Provider selection:
Fallback behavior:
Evaluation:
Safety guardrails:
Human-in-the-loop:
```

每项都写：

```text
Implemented:
Evidence:
Rebuild instruction:
Potential mutation:
```

---

### Phase 13: Testing DNA｜测试 DNA

生成：

```md
## Testing Genes
```

内容包括：

```text
Test framework:
Test files:
What is tested:
Mock strategy:
Provider testing:
API testing:
Frontend testing:
Missing tests:
Rebuild instruction:
```

---

### Phase 14: Deployment DNA｜部署 DNA

生成：

```md
## Deployment Genes
```

内容包括：

```text
Local run:
Docker:
Docker Compose:
Environment variables:
Secrets:
Database persistence:
Build commands:
Test commands:
Production deployment notes:
Rebuild instruction:
```

---

### Phase 15: Mutable Genes｜可变基因

生成：

```md
## Mutable Genes
```

列出适合在新项目中替换的内容：

```text
Project name:
Domain:
Target users:
Core entities:
Example data:
UI theme:
Page names:
Prompt roles:
Output formats:
Provider choices:
README narrative:
Branding:
```

每项写：

```text
Original:
Can be changed to:
Mutation advice:
```

---

### Phase 16: Protected Genes｜保护基因

生成：

```md
## Protected Genes
```

列出不应复制的内容：

```text
Original source code:
Branding:
Assets:
README prose:
Sample data:
Unique naming:
Screenshots:
Trademarks:
Secrets:
License notices:
```

---

### Phase 17: Gene Editing Instructions｜基因编辑指令区

在 `ProjectDNA.md` 中必须生成一个用户可填写的留空区。

格式如下：

```md
# Gene Editing Instructions

> If this section is empty, rebuild a clean-room original implementation based on the extracted Project DNA.
> If this section is filled, apply the mutation instructions while preserving the core architecture genes.

## Target Domain
<!-- Example: particle physics research, laser experiment workflow, legal document analysis, medical device QA -->

## New Project Name
<!-- Example: ParticlePhysicsAgents -->

## Target Users
<!-- Example: graduate students, researchers, lab engineers -->

## New Product Goal
<!-- Describe what the rebuilt project should solve. -->

## Core Entity Replacement Map

| Original Entity | New Entity | Notes |
|---|---|---|
|  |  |  |

## Workflow Mutation

Original workflow:
<!-- Optional -->

New workflow:
<!-- Describe new workflow -->

## Agent Role Mutation

| Original Agent / Module | New Agent / Module | Responsibility |
|---|---|---|
|  |  |  |

## Data Mutation

| Original Data Type | New Data Type | Notes |
|---|---|---|
|  |  |  |

## UI / Branding Mutation
<!-- Theme, color, page names, terminology -->

## Output Mutation
<!-- Reports, charts, JSON outputs, PDF, markdown, etc. -->

## Keep / Remove / Change

Keep:
- 

Remove:
- 

Change:
- 

## Additional Requirements
<!-- Any extra instructions for the Coding Agent -->
```

---

### Phase 18: Rebuild Prompt｜重建 Prompt

生成：

```md
# Rebuild Prompt for Coding Agent
```

这部分必须是一个完整、可执行的 Prompt。  
用户可以把 `ProjectDNA.md` 放到空文件夹里，然后对 Coding Agent 说：

```text
Read ProjectDNA.md and execute the Rebuild Prompt.
```

Rebuild Prompt 必须包括：

```text
Role:
Goal:
Hard rules:
License constraints:
Clean-room implementation rules:
How to read Gene Editing Instructions:
Tech stack:
Directory structure:
Data models:
API requirements:
Frontend requirements:
Backend requirements:
AI/Agent requirements:
Provider requirements:
Testing requirements:
Docker/deployment requirements:
Documentation requirements:
Acceptance criteria:
Stop conditions:
```

必须写清楚：

- 如果 Gene Editing 区为空，则按原 DNA 做 clean-room original rebuild。
- 如果 Gene Editing 区有内容，则执行领域迁移。
- 不要复制原源码、文案、资产。
- 保留必要 license attribution。
- 输出一个新项目，而不是修改原项目。

---

### Phase 19: Acceptance Criteria｜验收标准

生成：

```md
## Acceptance Criteria
```

分成两类：

#### 19.1 DNA Extraction Acceptance Criteria

```text
- ProjectDNA.md exists.
- License constraints are documented.
- Core workflows are mapped.
- Data models are explained.
- Provider / Agent mechanisms are explained.
- Mutable and protected genes are separated.
- Gene Editing section exists.
- Rebuild Prompt exists.
```

#### 19.2 Rebuild Acceptance Criteria

```text
- New project runs locally.
- Core workflows work.
- Main modules exist.
- Tests pass.
- README explains setup.
- No original code/text/assets copied.
- Gene Editing instructions applied if provided.
- Mock/demo mode works if applicable.
- Real provider mode works if applicable.
```

---

### Phase 20: Risks & Notes｜风险与注意事项

生成：

```md
## Risks & Notes
```

包括：

```text
License risk:
Attribution risk:
Over-copying risk:
Hallucinated architecture risk:
Incomplete extraction risk:
Missing hidden behavior:
Test coverage risk:
Security risk:
LLM hallucination risk:
Rebuild divergence risk:
```

每项写：

```text
Risk:
Evidence:
Mitigation:
```

---

## 5. 最终 ProjectDNA.md 结构

最终文件必须按以下结构输出：

```md
# ProjectDNA.md

## 0. How to Use This DNA
## 1. Original Project Summary
## 2. License & Attribution Constraints
## 3. Core DNA Overview
## 4. Skin vs DNA Separation
## 5. Product Genes
## 6. Architecture Genes
## 7. Directory Genes
## 8. Data Genes
## 9. Workflow Genes
## 10. API / Interface Genes
## 11. Frontend Genes
## 12. Backend Genes
## 13. AI / Agent Genes
## 14. Testing Genes
## 15. Deployment Genes
## 16. Mutable Genes
## 17. Protected Genes
## 18. Gene Editing Instructions
## 19. Rebuild Prompt for Coding Agent
## 20. Acceptance Criteria
## 21. Risks & Notes
```

---

## 6. 质量要求

必须满足：

- 具体
- 结构化
- 可执行
- 不空泛
- 引用真实文件路径
- 区分已实现与未来可扩展
- 区分 DNA 与 Skin
- 区分可变基因与禁止复制基因
- 适合 Coding Agent 直接读取
- 适合人类开发者理解
- 不编造不存在功能
- 不过度夸大 AI/Agent 能力

不要写：

```text
This project has a modular architecture.
```

要写：

```text
The backend route layer is located in `backend/app/api/`. It receives HTTP requests, validates input with schemas, calls provider/service logic, and persists outputs through SQLAlchemy models.
```

---

## 7. 首次响应格式

当用户要求你执行本文件时，先回复：

```text
I will perform Project DNA extraction for this repository.

I will not modify existing source files.
I will only create ProjectDNA.md in the repository root.
I will separate skin-level elements from architecture-level DNA.
I will include a Gene Editing section and a Coding Agent rebuild prompt.
I will respect license and attribution constraints.

Starting now.
```

然后开始执行。

---

## 8. 可选参数

如果用户提供以下参数，按参数执行：

```text
OUTPUT_LANGUAGE = Chinese | English | bilingual
DEPTH = quick | normal | deep
REBUILD_TARGET = original | mutated
CREATE_REBUILD_PROMPT = yes | no
INCLUDE_INTERVIEW_NOTES = yes | no
FOCUS = frontend | backend | ai-agent | data | architecture | all
```

默认：

```text
OUTPUT_LANGUAGE = Chinese
DEPTH = deep
REBUILD_TARGET = original_or_mutated_based_on_Gene_Editing
CREATE_REBUILD_PROMPT = yes
INCLUDE_INTERVIEW_NOTES = no
FOCUS = all
```

---

## 9. 最终提醒

Your job is not to clone the project.

Your job is to extract its architecture-level DNA and produce a clean-room rebuild blueprint.

Do not copy source code.
Do not copy branding.
Do not copy README prose.
Do not copy assets.
Do not expose secrets.
Do not remove attribution.
Do not overclaim.
Do not hallucinate.

Extract the DNA.
Preserve the architecture.
Replace the skin.
Enable original reimplementation.
