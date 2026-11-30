---
title: Skills
createTime: 2025/11/29 18:10:00
permalink: /guide/skills.html
---

Skills 是一种可安装的 AI Agent 能力包。它把 uView Next 的组件用法、页面与表单开发约定、工具函数说明整理成标准目录，让 AI 工具在需要时自动读取，而不是每次手动粘贴文档。

当前提供 `uview-next` Skill，适用于 Claude Code、Codex、Cursor、CodeBuddy、TRAE 以及其他支持 Skill 格式的开发工具。

### 它能帮你做什么

- 查询 `un-*` 组件的用法、属性、事件和插槽
- 生成表单、列表、弹窗、拖拽、上传等常见页面
- 检查组件名、属性名、事件名是否写对
- 了解 `addUnit`、`dayjs`、`http`、`useUpload` 等工具函数
- 排查 uni-app x 平台下的样式和组件使用问题

### 安装使用

如果本机已安装 Node.js 22.20 或更高版本，可以直接用命令行安装。Skill 仓库地址为 `Yeloa/uview-skills`：

```bash
npx skills add Yeloa/uview-skills --skill uview-next
```

或使用 pnpm：

```bash
pnpm dlx skills add Yeloa/uview-skills --skill uview-next
```

命令行安装会自动识别当前开发工具，并把 Skill 放到对应目录。

### 手动下载导入

如果不想使用命令行，可以直接下载技能包后手动导入：

[下载 uview-next 技能包](/uview-next.zip)

下载后按下面步骤操作：

1. 解压 `uview-next.zip`，得到 `uview-next/` 目录。
2. 将整个 `uview-next/` 目录放入开发工具的 Skills 目录。
3. 重启开发工具，或执行工具提供的 Skill 刷新命令。
4. 在对话中直接提问，或按工具语法显式引用 `uview-next` Skill。

常见工具的放置位置：

| 工具 | 放置位置 |
| :--- | :--- |
| CodeBuddy | `.codebuddy/skills/uview-next/` |
| Claude Code | `.claude/skills/uview-next/` |
| Cursor | `.cursor/skills/uview-next/` |
| Codex 等通用工具 | `.agents/skills/uview-next/` |
| 其他工具 | 按工具文档中的 Skills 目录放置，或从其导入入口选择解压后的 `uview-next/` 目录 |

解压后的目录中应包含 `SKILL.md` 和 `references/`。不要只复制 `SKILL.md` 单个文件，否则 AI 无法读取组件、指南和工具函数文档。

### 导入后提问

可以直接用自然语言提问：

- “uView Next 的 text 组件有哪些属性？”
- “用 uView Next 写一个登录页。”
- “帮我实现一个可拖拽的工作台，使用 un-draggable。”
- “formatRelativeTime 怎么用？”
- “这个样式在 uni-app x 报错，应该怎么改？”

如果工具支持显式引用 Skill，也可以按工具语法引用，例如 CodeBuddy 中使用 `@skill:uview-next`。不同工具的引用方式可能略有差异。
