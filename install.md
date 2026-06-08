---
title: "Style Kit Install Guide"
status: public-draft
updated: 2026-04-29
---

## 安装目标

这份文档是给人和 AI Agent 共同阅读的安装手册。它的目标是把 Style Kit 安装到**当前项目级别**，让 Codex、Gemini CLI、Claude Code、opencode 或其他 Agent 能在当前项目内使用统一的中文 Markdown 写作与排版规范。

安装完成后，Agent 应能做到：

- 先遵守 [constitution.md](constitution.md)。
- 根据项目类型选择合适的规则和配置。
- 只在当前项目中复制或合并配置。
- 先审计，再计划，最后经用户确认后写入。

## 强制安装边界

本产品只能安装在当前项目目录内。安装 Agent 必须遵守以下限制：

- 不得写入用户级或全局配置目录。
- 不得写入 `~/.codex/`、`~/.gemini/`、`~/.claude/`、`~/.config/opencode/`。
- 不得全局安装 `autocorrect`、`markdownlint-cli2`、`prettier` 或其他工具。
- 不得覆盖已有 `.autocorrectrc`、`.markdownlint.jsonc`、`.prettierrc.jsonc`、`Justfile`、`package.json`。
- 如果目标文件已存在，只能先读取、审计，再提出合并方案。
- 任何 `--fix`、`--write` 或批量改写命令，都必须先获得用户确认。

推荐安装位置：

```text
<project>/
├── style-kit/
├── .autocorrectrc
├── .markdownlint.jsonc
└── .prettierrc.jsonc
```

也可以安装到项目内隐藏目录：

```text
<project>/
├── .ai/
│   └── style-kit/
├── .autocorrectrc
├── .markdownlint.jsonc
└── .prettierrc.jsonc
```

## 安装前审计

安装 Agent 在写入前必须先完成只读审计。

审计当前项目：

- 当前工作目录是否是用户想安装的项目。
- 是否已经存在 `style-kit/` 或 `.ai/style-kit/`。
- 是否已经存在 `.autocorrectrc`、`.markdownlint.jsonc`、`.prettierrc.jsonc`。
- 是否已经存在 `package.json`、`Justfile` 或其他格式化命令。
- 是否已经存在项目自己的写作规范或发布规范。
- 是否同时安装了 Garden Kit。

审计完成后，先输出：

```text
安装审计报告
- 目标项目：
- 已有规范文件：
- 已有配置文件：
- 已有格式化命令：
- 建议安装位置：
- 需要新增的文件：
- 需要合并的文件：
- 风险：
- 等待用户确认：
```

没有用户确认前，不得执行写入。

## 统一安装流程

1. 读取 `README.md`、`install.md`、`constitution.md`。
2. 读取 `rules/`、`configs/`、`skills/` 的文件清单。
3. 审计目标项目已有 Markdown 规范和格式化工具链。
4. 判断采用复制配置、合并配置，还是只引用规则。
5. 生成项目级安装计划。
6. 经用户确认后，把需要的配置复制或合并到项目内。
7. 如果目标项目使用 Agent 工具，生成项目级入口片段。
8. 执行安装后审计。
9. 输出安装报告。

## 配置迁移

配置模板位于 [configs/](configs/)：

- [autocorrectrc](configs/autocorrectrc)：中文排版自动修复规则。
- [markdownlint.jsonc](configs/markdownlint.jsonc)：Markdown 结构与风格检查规则。
- [prettierrc.jsonc](configs/prettierrc.jsonc)：Prettier 格式化规则，保留中文段落换行。

迁移原则：

- 目标项目没有配置时，可以直接复制并改名到项目根目录。
- 目标项目已有配置时，必须合并，不得覆盖。
- 如果项目规则与本 Kit 冲突，先列出冲突和建议，不直接改写。
- 工具缺失时只给安装建议，不默认安装。

## Agent 入口片段

如果目标项目使用项目级 Agent 指令文件，可以加入以下片段。

```markdown
## Style Kit

本项目使用项目级 Style Kit。处理中文 Markdown 文档、知识库笔记、技术文档或发布稿时，先阅读：

- `style-kit/constitution.md`
- `style-kit/rules/style-guide.md`
- 与当前任务相关的 `style-kit/skills/*.md`

默认只读。任何格式化、自动修复、批量改写或配置覆盖，都必须先输出计划并等待用户确认。
```

如果 Kit 安装在 `.ai/style-kit/`，把路径改成对应位置。

## 安装后审计

安装完成后，必须执行一次只读审计。

路径审计：

- 所有新增文件都在当前项目目录内。
- 没有写入用户级或全局目录。
- 没有创建全局命令、全局 Agent 或全局 Skill。

覆盖审计：

- 已有配置文件没有被覆盖。
- 如有合并，新增规则位置清晰。
- 原有项目规范仍然保留。

工具审计：

- 明确项目是否可运行 `autocorrect`。
- 明确项目是否可运行 `markdownlint-cli2`。
- 明确项目是否可运行 `prettier`。
- 工具缺失时只输出建议。

可用性审计：

- 抽样检查 1-3 个 Markdown 文件。
- 标注哪些问题可自动修复，哪些需要人工判断。
- 输出下一步建议，不默认执行修复。

审计报告格式：

```text
安装后审计报告
- 新增文件：
- 合并文件：
- 项目级边界是否满足：
- 配置是否可用：
- 工具是否可用：
- 发现的排版风险：
- 建议的下一步：
```

## 标准安装提示词

用户可以把下面这段话复制给 Codex、Gemini CLI、Claude Code、opencode 或其他项目级 Agent：

```text
请在当前项目级别安装 Style Kit。

先阅读 product/style-kit/install.md、README.md 和 constitution.md。然后只读审计当前项目，判断是否需要复制或合并 .autocorrectrc、.markdownlint.jsonc、.prettierrc.jsonc，以及是否需要在项目级 Agent 指令文件中加入入口片段。

强制限制：
- 只能写入当前项目目录。
- 不得写入任何用户级或全局目录。
- 不得覆盖已有配置或入口文件。
- 不得默认运行 --fix、--write 或批量改写命令。
- 如果需要合并已有文件，先展示合并计划并等待我确认。
- 安装完成后，必须输出安装后审计报告。

请先输出安装审计报告和实施计划，等我确认后再写入。
```
