---
title: LLMs
createTime: 2025/11/29 18:00:00
permalink: /guide/llms.html
---

LLMs 是一套专门给 AI 阅读的 uView Next 使用说明书，分为目录和完整内容两种文件。

把 LLMs 文件交给 AI 后，AI 就能了解 uView Next 有哪些组件、每个组件怎么用、有哪些属性和事件，回答问题时更准确，写出来的代码也更贴近真实用法。

### 它能帮你做什么

- 向 AI 询问某个组件怎么使用
- 让 AI 帮你生成表单、列表、弹窗、上传等页面
- 检查属性名、事件名、插槽名写得对不对
- 了解某个功能有哪些可配置项
- 在没有网络或不想反复翻文档时，直接让 AI 回答

### 文件说明

| 文件 | 用途 | 地址 |
| :--- | :--- | :--- |
| llms.txt | 文档目录，列出所有组件和工具库的文档名称与地址 | [/llms.txt](/llms.txt) |
| llms-full.txt | 完整内容，包含全部组件和工具库的说明、示例与参数 | [/llms-full.txt](/llms-full.txt) |

`llms.txt` 体积小，适合先查看有哪些文档，或交给可以联网读取网址的 AI；`llms-full.txt` 包含完整正文，适合上传给 AI 直接阅读和回答。

### 在 AI 工具中使用

推荐优先使用 `llms-full.txt`。如果工具支持添加在线文档，可以填写它的地址；也可以把文件下载到项目根目录，方便 AI 直接读取。不同版本的工具菜单名称可能略有差异。

#### Cursor

1. 下载 [llms-full.txt](/llms-full.txt)，放到项目根目录；
2. 打开 Cursor 设置 → Docs（部分版本为 Indexing & Docs）；
3. 点击 Add Doc，名称填写 `uView Next`，地址填写 `https://uview-unix.d3u.cn/llms-full.txt`；
4. 在对话中输入 `@Docs` 选择 `uView Next`，或直接 `@llms-full.txt`；
5. 描述你要做的页面或功能，Cursor 会参考文档回答。

也可以在 `.cursor/rules` 中增加一条规则，让 Cursor 在开发 uView Next 页面时先阅读项目根目录的 `llms-full.txt`。

#### TRAE

1. 下载 [llms-full.txt](/llms-full.txt)，放到项目根目录；
2. 打开侧边栏的「文档」或「文档集」，添加文档；
3. 选择本地文件 `llms-full.txt`，或填写在线地址；
4. 在对话中通过 `@` 引用该文档；
5. 直接提问或描述需求，TRAE 会结合文档内容生成代码。

如果 TRAE 的项目规则支持自定义内容，也可以写入「开发 uView Next 页面时优先参考 llms-full.txt」的约定。

#### CodeBuddy

1. 下载 [llms-full.txt](/llms-full.txt)，放到项目根目录；
2. 打开 CodeBuddy 的「知识库」或「文档集」；
3. 添加在线文档并填写地址，或直接上传本地文件；
4. 在对话中通过 `@` 引用知识库或文档；
5. 描述需求，让 CodeBuddy 基于文档生成或修改代码。

如果上传附件大小受限，可以把文件留在项目里，让 CodeBuddy 直接读取。

#### Codex

1. 下载 [llms-full.txt](/llms-full.txt)，放到仓库根目录；
2. 打开或新建 `AGENTS.md`，写入下面的约定：

```md
开发 uView Next 页面时，请先阅读仓库根目录的 llms-full.txt，
并严格按照其中的组件名、属性、事件和插槽用法生成代码。
```

3. 启动 Codex 后说明：「请先阅读 llms-full.txt，再帮我实现某个页面」；
4. Codex 读取文件后，会根据文档内容完成任务。

如果使用的 Codex 版本不支持直接读取大文件，可以只把相关组件的章节粘贴到对话中。

#### 其他 AI 工具

支持上传附件的工具，可以直接上传 `llms-full.txt`；支持添加在线文档的工具，填写 `https://uview-unix.d3u.cn/llms-full.txt` 即可。

### 可以这样问

- “uView Next 的按钮组件有哪些属性？”
- “帮我用 uView Next 做一个登录页面，包含手机号和密码输入框。”
- “这个表单怎么加校验？”
- “上传图片最多 9 张，应该怎么配置？”
- “这个组件支持哪些事件？”

提问时尽量说清楚你要做的页面或功能，AI 的回答会更准确。

### 适合哪些人

- 正在使用 uView Next 开发页面的人
- 刚开始接触组件库、需要快速了解用法的人
- 想让 AI 协助写页面、但又担心 AI 不熟悉组件用法的人
- 需要离线查阅组件说明的人

### 注意事项

- `llms-full.txt` 内容比较多，上传前请确认 AI 工具支持较大的附件
- `llms.txt` 只是目录，不包含具体说明，需要正文时请使用 `llms-full.txt`
- 文档会随版本更新，建议使用最新下载的文件
- AI 的回答仅供参考，实际使用时仍建议对照组件文档确认

### 常见问题

**LLMs 和普通文档有什么区别？**

普通文档是给人逐页阅读的，LLMs 则是把全部说明整理到一起，方便 AI 一次了解整体内容。

**需要懂技术才能用吗？**

不需要。你只需要把文件交给 AI，然后用日常语言描述想做的页面或功能即可。

**llms.txt 和 llms-full.txt 有什么区别？**

`llms.txt` 是目录，只列出文档名称和地址；`llms-full.txt` 是完整内容，包含所有说明和示例。想快速浏览用前者，想让 AI 直接阅读用后者。

**文件会更新吗？**

会。文档更新后，`llms.txt` 和 `llms-full.txt` 也会同步更新，使用前重新下载即可。
