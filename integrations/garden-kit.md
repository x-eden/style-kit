---
title: "Garden Kit Integration"
status: public-draft
updated: 2026-04-29
---

## 与 Garden Kit 集成

Style Kit 可以作为 Garden Kit 的排版治理模块使用。

分工如下：

- Garden Kit 负责知识治理：元数据、标签、目录、链接、生命周期和输出。
- Style Kit 负责文本呈现：中文排版、Markdown 结构、代码块、图片、链接和配置工具链。

## 推荐接入方式

在同一项目中同时安装两个产品：

```text
<project>/
├── garden-kit/
└── style-kit/
```

或：

```text
<project>/
└── .ai/
    ├── garden-kit/
    └── style-kit/
```

## Agent 行为

当 Garden Kit 处理以下任务时，应引用 Style Kit：

- 创建新笔记。
- 审计笔记健康。
- 组装输出文章。
- 检查发布前风险。
- 审计 Markdown 工具链配置。

默认流程：

1. 先遵守 Garden Constitution。
2. 遇到排版和格式问题时，读取 Style Constitution。
3. 使用 `style-audit` 做只读检查。
4. 如需修复，先生成 `style-fix-plan`。
5. 经用户确认后再执行任何写入或格式化。

## 禁止事项

- 不把 Style Kit 的完整规范复制进 Garden Kit。
- 不让排版规范覆盖知识治理规则。
- 不为了格式整齐而破坏笔记的语义结构。
- 不默认批量格式化整个 vault。
