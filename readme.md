# AI Agent 工程工作区

本项目集成了 [gstack](https://github.com/garrytan/gstack) 和 [Compound Engineering (CE)](https://github.com/EveryInc/compound-engineering-plugin) 两套 AI Agent 技能体系，支持 **Antigravity** 和 **OpenAI Codex** 双平台共享同一套工具链。

---

## 架构概览

```
.agents/skills/           ← Antigravity + Codex 共同发现的技能目录
├── gstack/               ← gstack 核心（含浏览器引擎）
├── qa/                   ← gstack 生成的独立技能（symlink → gstack/）
├── review/
├── ship/
├── ...                   ← gstack 共 31 个技能
├── ce-brainstorm/        ← CE 技能（symlink → .gemini/skills/）
├── ce-plan/
├── ce-work/
├── ce-review/
├── ce-compound/
└── ...                   ← CE 共 8 个核心 + 80 个辅助技能

.agents/workflows/
└── ce-sprint.md          ← 一键冲刺工作流

.gemini/skills/           ← CE 安装原始目录（88 个技能）
```

---

## 两套工具体系

### 体系定位

| 工具体系 | 定位 | 源码 |
|---------|------|------|
| **Compound Engineering** | 工程方法论循环：需求 → 规划 → 执行 → 审查 → 知识沉淀 | [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) |
| **gstack** | 虚拟工程团队：产品经理、架构师、设计师、QA、安全官、发布经理 | [garrytan/gstack](https://github.com/garrytan/gstack) |

两者互补 —— CE 管开发节奏，gstack 提供每个环节的专业审查能力。

---

## Compound Engineering (CE) 使用指南

### 核心理念

> 每次工程迭代都应当让后续工作更容易，而非更难。

80% 的时间花在规划和审查，20% 花在写代码。每个周期产出的知识文档会加速下一次迭代。

### 完整冲刺流程

```
/ce-sprint        ← 一键触发（已配置为 Antigravity workflow）
```

或手动分步执行：

```
/ce:brainstorm → /ce:plan → /ce:work → /ce:review → /ce:compound
   需求探索       技术规划     执行       代码审查     知识沉淀
```

### 各阶段详解

#### 1. `/ce:ideate` — 创意生成（可选入口）

扫描代码库，主动提出改进建议。适合「不知道该做什么」的时候。

```
/ce:ideate
```

#### 2. `/ce:brainstorm` — 需求探索（主入口）

通过一问一答的对话，将模糊的想法提炼成结构化的需求文档。

```
/ce:brainstorm 我想给数据管道加一个异常检测功能
```

**产出：** `docs/brainstorms/YYYY-MM-DD-xxx-requirements.md`

#### 3. `/ce:plan` — 技术规划

读取需求文档，扫描仓库现有代码和模式，生成详细的实现计划。

```
/ce:plan
```

**产出：** `docs/plans/YYYY-MM-DD-NNN-feat-xxx-plan.md`

每个实现计划包含：
- 实现单元（Implementation Units）
- 每个单元的目标、文件路径、测试场景、依赖关系
- 架构决策及理由
- 风险评估与缓解方案

#### 4. `/ce:work` — 执行实现

读取计划，按实现单元逐个执行：写代码、跑测试、提交。

```
/ce:work
```

#### 5. `/ce:review` — 代码审查

使用多层审查人格（安全、性能、架构、可维护性等）审查代码变更。

```
/ce:review
```

#### 6. `/ce:compound` — 知识沉淀

将本次开发中发现的关键模式和解决方案记录下来，供后续迭代检索。

```
/ce:compound
```

**产出：** `docs/solutions/` 下的知识文档

#### 7. `/ce:compound-refresh` — 刷新过时知识

对 `docs/solutions/` 中的文档进行审查和更新，删除过时内容。

```
/ce:compound-refresh
```

---

## gstack 使用指南

### 按场景速查

#### 🧠 产品思考

| 命令 | 用途 | 使用场景 |
|------|------|---------|
| `/office-hours` | YC 风格产品讨论 | 有个新想法，想深入探讨可行性 |
| `/plan-ceo-review` | CEO 视角战略审查 | 审查计划的范围和野心 |

#### 🏗️ 架构与设计

| 命令 | 用途 | 使用场景 |
|------|------|---------|
| `/plan-eng-review` | 技术架构审查 | 锁定数据流、状态机、错误处理 |
| `/plan-design-review` | UI/UX 设计审查 | 审查界面设计方案 |
| `/design-consultation` | 创建设计系统 | 建立品牌视觉规范 |
| `/design-shotgun` | 多方案设计探索 | 生成多个设计变体供比较 |
| `/design-html` | 设计转 HTML | 将设计稿转为生产级 HTML/CSS |
| `/design-review` | 视觉 QA | 检查已上线页面的视觉问题 |

#### 🔍 测试与调试

| 命令 | 用途 | 使用场景 |
|------|------|---------|
| `/qa` | 浏览器 QA + 自动修复 | 测试网站并修复发现的 Bug |
| `/qa-only` | 浏览器 QA（仅报告） | 只生成测试报告，不修改代码 |
| `/investigate` | 根因分析 | 排查 500 错误、异常行为 |
| `/review` | PR 代码审查 | 上线前检查 diff |
| `/autoplan` | 一键全部审查 | 自动执行 CEO + Eng + Design 审查 |
| `/browse` | 无头浏览器操控 | 手动操控页面、截图、取证 |
| `/benchmark` | 性能基准测试 | 检测性能回退 |

#### 🚀 发布与部署

| 命令 | 用途 | 使用场景 |
|------|------|---------|
| `/ship` | 创建 PR | 跑测试、版本号、CHANGELOG、推送 |
| `/land-and-deploy` | 合并 + 部署 | 合并 PR 后等待 CI、验证生产环境 |
| `/canary` | 部署后监控 | 上线后持续检查控制台错误和性能 |
| `/document-release` | 发布后文档同步 | 更新 README、CHANGELOG 等文档 |

#### 🛡️ 安全与防护

| 命令 | 用途 | 使用场景 |
|------|------|---------|
| `/cso` | 安全审计 | OWASP Top 10 + STRIDE 威胁建模 |
| `/careful` | 危险命令防护 | 防止 `rm -rf`、`DROP TABLE` 等误操作 |
| `/freeze` | 锁定编辑范围 | 限制只能编辑指定目录 |
| `/guard` | 最高安全模式 | careful + freeze 组合 |
| `/unfreeze` | 解除锁定 | 移除 freeze 限制 |

#### 📊 复盘与学习

| 命令 | 用途 | 使用场景 |
|------|------|---------|
| `/retro` | 周回顾 | 分析提交历史、代码质量、个人贡献 |
| `/learn` | 管理学习记录 | 查看、搜索、清理会话中的学习笔记 |
| `/codex` | 第二意见 | 用 OpenAI Codex 独立审查代码 |

### 浏览器工具常用命令

gstack 内置 headless Chromium，启动后约 100ms/命令：

```bash
# 打开页面
$B goto https://your-app.com

# 查看可交互元素
$B snapshot -i

# 填写表单并提交
$B fill @e3 "user@example.com"
$B fill @e4 "password123"
$B click @e5

# 查看页面变化（diff）
$B snapshot -D

# 截图取证
$B screenshot /tmp/result.png

# 带标注的截图（标记所有可交互元素）
$B snapshot -i -a -o /tmp/annotated.png

# 检查 JS 控制台错误
$B console

# 测试响应式布局（手机/平板/桌面三张截图）
$B responsive /tmp/layout
```

---

## 日常使用模板

### 模板 A：从零开发新功能

```
1. /ce:brainstorm 描述你的想法           # 需求探索
2. /ce:plan                            # 技术规划
3. /plan-eng-review                    # 架构审查（可选）
4. /ce:work                            # 执行实现
5. /ce:review                          # 代码审查
6. /qa https://staging.app.com         # QA 测试
7. /ship                               # 创建 PR
8. /ce:compound                        # 知识沉淀
```

### 模板 B：修复 Bug

```
1. /investigate 描述错误现象             # 根因分析
2. /ce:work                            # 修复
3. /review                             # 审查 diff
4. /ship                               # 上线
```

### 模板 C：一键完整冲刺

```
/ce-sprint                              # brainstorm → plan → work → review → compound
```

### 模板 D：接手老项目摸底

```
1. /ce:ideate                          # AI 扫描代码提建议
2. /retro                              # 查看最近开发活动
3. /cso                                # 安全审计
```

---

## 多平台共享

本项目的所有技能通过 `.agents/skills/` 目录自动被以下平台发现：

| 平台 | 技能发现路径 | 状态 |
|------|------------|------|
| **Antigravity** | `.agents/skills/` | ✅ 已就绪 |
| **OpenAI Codex** | `.agents/skills/` | ✅ 已就绪 |

在项目目录下启动任一平台即可使用全部工具：

```bash
# Antigravity
antigravity

# Codex
codex
```

---

## 环境依赖

| 依赖 | 版本 | 安装路径 |
|------|------|---------|
| Bun | v1.3+ | `~/.bun/bin/bun` |
| Codex CLI | v0.117+ | `/usr/bin/codex` |
| Playwright Chromium | 自动管理 | `~/.cache/ms-playwright/` |

### 重新安装

```bash
# 重建 gstack
export PATH="$HOME/.bun/bin:$PATH"
cd .agents/skills/gstack && ./setup

# 重装 CE
bunx @every-env/compound-plugin install compound-engineering --to gemini
```

---

## 文件存放约定

| 类型 | 路径 |
|------|------|
| 需求文档 | `docs/brainstorms/` |
| 技术计划 | `docs/plans/` |
| 知识沉淀 | `docs/solutions/` |
| 技能定义 | `.agents/skills/` |
| 工作流定义 | `.agents/workflows/` |
