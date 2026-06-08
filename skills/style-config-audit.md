---
title: "style-config-audit"
status: public-draft
updated: 2026-04-29
---

## style-config-audit

## 目标

审计目标项目的 Markdown 格式化与检查配置，判断是否可以安全接入 Style Kit。

## 输入

- 项目根目录。
- 已有 `.autocorrectrc`。
- 已有 `.markdownlint.jsonc`。
- 已有 `.prettierrc.jsonc`。
- 已有 `package.json`、`Justfile` 或 CI 配置。

## 输出

- 已有配置摘要。
- 缺失配置列表。
- 冲突规则列表。
- 合并建议。
- 工具可用性判断。

## 检查项

- 是否已有中文排版规则。
- 是否禁用或启用了关键 markdownlint 规则。
- Prettier 是否保留中文段落换行。
- 是否存在 `fmt`、`check`、`lint` 等命令。
- 是否有 CI 使用这些命令。

## 默认规则

- 只读审计，不直接改配置。
- 已有配置优先，新增规则以合并建议形式呈现。
- 冲突必须解释原因，不直接替换。
- 工具缺失时只给安装建议。

## 禁止事项

- 不覆盖已有配置文件。
- 不新增全局配置。
- 不自动安装依赖。
