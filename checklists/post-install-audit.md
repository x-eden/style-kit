---
title: "Style Post Install Audit"
status: public-draft
updated: 2026-04-29
---

## 安装后审计清单

- [ ] 所有新增文件都位于当前项目目录内。
- [ ] 没有写入 `~/.codex/`、`~/.gemini/`、`~/.claude/`、`~/.config/opencode/`。
- [ ] 没有覆盖已有配置文件。
- [ ] 如有配置合并，已标明新增规则和冲突规则。
- [ ] `proseWrap` 保持 `preserve`，不破坏中文段落节奏。
- [ ] markdownlint 规则与项目写作规范不冲突。
- [ ] `autocorrect` 规则不误伤项目专有名词。
- [ ] 已抽样检查 1-3 个 Markdown 文件。
- [ ] 已区分自动修复项和人工判断项。
- [ ] 已输出安装后审计报告。
