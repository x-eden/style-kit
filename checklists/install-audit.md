---
title: "Style Install Audit"
status: public-draft
updated: 2026-04-29
---

## 安装前审计清单

- [ ] 确认当前目录是目标项目根目录。
- [ ] 确认不会写入用户级或全局目录。
- [ ] 检查是否已有 `.autocorrectrc`。
- [ ] 检查是否已有 `.markdownlint.jsonc`。
- [ ] 检查是否已有 `.prettierrc.jsonc`。
- [ ] 检查是否已有 `package.json`、`Justfile`、CI 或其他格式化命令。
- [ ] 检查是否已有项目写作规范。
- [ ] 判断是复制配置、合并配置，还是只引用规范。
- [ ] 输出安装审计报告。
- [ ] 等待用户确认后再写入。
