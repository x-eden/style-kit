---
title: "Style Minimal Project Structure"
status: public-draft
updated: 2026-04-29
---

## 最小项目结构

```text
my-docs-project/
├── style-kit/
├── .autocorrectrc
├── .markdownlint.jsonc
├── .prettierrc.jsonc
├── README.md
└── docs/
    └── example.md
```

如果项目已经有自己的 AI 目录，也可以使用：

```text
my-docs-project/
├── .ai/
│   └── style-kit/
├── .autocorrectrc
├── .markdownlint.jsonc
├── .prettierrc.jsonc
└── docs/
    └── example.md
```

重点不是目录名称，而是所有内容必须停留在当前项目内。
