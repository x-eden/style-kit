## Style Kit

Style Kit 是《知识花园：构建你的第二大脑》的配套产品之一。它把中文 Markdown 写作、排版和检查工具链整理成一套可复制、可审计、可由 AI Agent 安装到项目级别的规范包。

它不试图替代写作者的判断，而是把那些会影响长期阅读、检索、转换和协作的格式细节稳定下来。

## 包含什么

```text
style-kit/
├── README.md
├── install.md
├── constitution.md
├── rules/
├── configs/
├── skills/
├── checklists/
├── examples/
└── integrations/
```

- `constitution.md`：中文 Markdown 排版治理的 9 条核心法则。
- `install.md`：项目级安装手册，供人和 AI Agent 一起阅读。
- `rules/`：完整规范、入门指南和场景补充。
- `configs/`：可复制到目标项目的 `autocorrect`、`markdownlint`、`Prettier` 配置模板。
- `skills/`：面向 Agent 的排版审计、配置审计和修复计划 Skill。
- `checklists/`：安装前、安装后和提交前检查清单。
- `examples/`：错误/正确对照和最小安装结构。
- `integrations/`：与 Garden Kit 的集成说明。

## 快速开始

1. 阅读 [constitution.md](constitution.md)。
2. 根据目标场景阅读 [style-guide.md](rules/style-guide.md)。
3. 让 AI Agent 按 [install.md](install.md) 做项目级安装审计。
4. 将 [configs/](configs/) 中的配置复制或合并到当前项目。
5. 使用 [pre-publish-check.md](checklists/pre-publish-check.md) 做提交或发布前检查。

## 默认安全边界

公开版默认只读：

- 可以读取 Markdown 文件并生成排版审计报告。
- 可以检查项目是否已有格式化工具配置。
- 可以生成修复计划和配置合并建议。
- 不默认运行 `--fix`、`--write` 或批量改写命令。
- 不写入用户级或全局配置目录。

## 适用场景

适合：

- 中文博客、知识库、技术文档和电子书草稿。
- 希望统一中英文混排、标点、标题、列表、代码块风格的团队。
- 想让 AI 帮忙审计 Markdown 质量，但不想让 AI 直接批量改写的人。

不适合：

- 强依赖某个平台私有 Markdown 扩展的文档系统。
- 需要完整学术出版排版规范的项目。
- 希望一键自动修复全部写作风格问题而不做人工确认的人。

## 与知识花园的关系

Garden Kit 负责知识治理：元数据、标签、目录、链接、生命周期和输出。

Style Kit 负责文本呈现：中文排版、Markdown 结构、代码块、图片、链接和工具链配置。

两者可以独立使用，也可以组合使用。组合使用时，Garden Kit 仍以知识治理为主；遇到排版和格式问题时，引用本 Kit 的规则与 Skill。
