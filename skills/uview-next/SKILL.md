---
name: uview-next
description: uView Next（uview-next）组件库文档专家。当用户询问 uview-next 或 uView Next 组件的用法、props/events/slots、主题与全局配置、页面与表单开发约定，或 addUnit、dayjs、http、useUpload 等工具函数的用法，以及在 uni-app x 项目中排查该组件库问题时使用。
allowed-tools: Read, Grep, Glob
---

# uview-next 组件库文档

提供 uview-next（uView Next）组件、指南和工具函数的权威文档检索与解读。文档内容较多，禁止凭印象回答具体 API。

## 检索顺序

1. 先读取 `references/INDEX.md`，确定相关分类与目标文件。
2. 组件问题：在 `references/components/` 中按组件文件名定位，例如 `button.md`、`popover.md`、`timeFormat.md`；使用 Grep 搜索属性名、事件名或报错关键词。
3. 指南问题：在 `references/guide/` 中查找安装、快速开始、主题、暗黑模式、i18n、LLMs 等内容。
4. 工具函数问题：在 `references/tools/` 中按函数名定位，例如 `addUnit.md`、`dayjs.md`、`http.md`、`useUpload.md`。
5. 读取命中文档的完整相关内容后再回答。引用文档中的属性名、默认值、事件名与代码示例，不要杜撰。

## 使用原则

- 组件标签统一使用 `un-` 前缀。若文档中出现旧名，以当前文档与源码中的 `un-` 写法为准。
- 涉及 uni-app x 平台限制时，优先遵循文档中的平台说明，不要引入不受支持的 CSS/DOM 写法。
- 回答中给出简短代码示例，并标注来源文件，例如 `references/components/button.md`。
- 文档中的链接可能指向原文档站点；按相对文件名在 `references/` 内继续查找即可。

## 资源

- `references/INDEX.md`：全部文档索引。
- `references/components/`：组件文档。
- `references/guide/`：安装、快速开始、主题、i18n 等指南。
- `references/tools/`：工具函数与 composables 文档。
