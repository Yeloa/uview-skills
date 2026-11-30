---
title: Color 色彩
createTime: 2025/10/31 14:37:50
permalink: /components/color.html
---

<Simulator url="/pages/components/color"></Simulator>

uView Next 的色彩体系定义在 `styles/theme.scss`，所有变量统一使用 `$un-` 前缀并带 `!default`，业务侧可在引入组件库之前覆盖；组件内部则引用 `styles/variable.scss` 的别名（如 `$color-primary`），因此既能在编译期定制，也能在运行时通过 `--un-*` 变量换肤。

### 色阶规范

语义色共 5 组（primary / success / warning / error / info），每组 7 档：

| 档位 | 变量后缀 | 用途 |
| --- | --- | --- |
| base | 无后缀 | 主色，按钮、链接、强调 |
| light | `-light` | 浅底、hover 背景 |
| lighter | `-lighter` | 更浅底、选中背景 |
| dark | `-dark` | 按下 / 悬停加深 |
| dark-light | `-dark-light` | 比 dark 轻一级 |
| dark-lighter | `-dark-lighter` | 比 dark-light 再轻一级 |
| disabled | `-disabled` | 禁用态 |

### 主题色

**主色 Primary**

| 档位 | 颜色 | 变量 |
| --- | --- | --- |
| base | `#1677ff` | `$un-color-primary` |
| light | `#d4e7ff` | `$un-color-primary-light` |
| lighter | `#e6f0ff` | `$un-color-primary-lighter` |
| dark | `#0e5cd6` | `$un-color-primary-dark` |
| dark-light | `#3b8eff` | `$un-color-primary-dark-light` |
| dark-lighter | `#69a6ff` | `$un-color-primary-dark-lighter` |
| disabled | `#b3d9ff` | `$un-color-primary-disabled` |

**成功 Success**

| 档位 | 颜色 | 变量 |
| --- | --- | --- |
| base | `#00b96b` | `$un-color-success` |
| light | `#c6f0dc` | `$un-color-success-light` |
| lighter | `#e0f8ec` | `$un-color-success-lighter` |
| dark | `#009a5a` | `$un-color-success-dark` |
| dark-light | `#33c985` | `$un-color-success-dark-light` |
| dark-lighter | `#66d9a3` | `$un-color-success-dark-lighter` |
| disabled | `#99e6c6` | `$un-color-success-disabled` |

**警告 Warning**

| 档位 | 颜色 | 变量 |
| --- | --- | --- |
| base | `#ff9c2a` | `$un-color-warning` |
| light | `#ffe8cc` | `$un-color-warning-light` |
| lighter | `#fff2e6` | `$un-color-warning-lighter` |
| dark | `#e68517` | `$un-color-warning-dark` |
| dark-light | `#ffb04d` | `$un-color-warning-dark-light` |
| dark-lighter | `#ffc880` | `$un-color-warning-dark-lighter` |
| disabled | `#ffd699` | `$un-color-warning-disabled` |

**错误 Error**

| 档位 | 颜色 | 变量 |
| --- | --- | --- |
| base | `#ff4d4f` | `$un-color-error` |
| light | `#ffd9d9` | `$un-color-error-light` |
| lighter | `#ffebeb` | `$un-color-error-lighter` |
| dark | `#d9363e` | `$un-color-error-dark` |
| dark-light | `#ff7875` | `$un-color-error-dark-light` |
| dark-lighter | `#ffa3a1` | `$un-color-error-dark-lighter` |
| disabled | `#ffb8b8` | `$un-color-error-disabled` |

**信息 Info**

| 档位 | 颜色 | 变量 |
| --- | --- | --- |
| base | `#8c8c8c` | `$un-color-info` |
| light | `#e8e8e8` | `$un-color-info-light` |
| lighter | `#f0f0f0` | `$un-color-info-lighter` |
| dark | `#595959` | `$un-color-info-dark` |
| dark-light | `#a6a6a6` | `$un-color-info-dark-light` |
| dark-lighter | `#c0c0c0` | `$un-color-info-dark-lighter` |
| disabled | `#d9d9d9` | `$un-color-info-disabled` |

### 中性色 · 文本

| 用途 | 颜色 | 变量 |
| --- | --- | --- |
| 正文 | `#1f1f1f` | `$un-text-color` |
| 次要文本 | `#5c5c5c` | `$un-text-color-secondary` |
| 辅助文本 | `#7a7a7a` | `$un-text-color-light` |
| 更弱辅助文本 | `#999999` | `$un-text-color-muted` |
| 极弱文本 | `#c6c7cb` | `$un-text-color-lighter` |
| 占位符 | `#aaaaaa` | `$un-text-color-placeholder` |
| 禁用 | `#bdbdbd` | `$un-text-color-disabled` |
| 反色（深底上） | `#ffffff` | `$un-text-color-inverted` |
| 激活态 | `#1677ff` | `$un-text-color-active` |

### 中性色 · 边框

| 用途 | 颜色 | 变量 |
| --- | --- | --- |
| 分割线 / 卡片内边框 | `#eeeeee` | `$un-border-color-extra-light` |
| 列表项边框 | `#e6e6e6` | `$un-border-color-lighter` |
| 常规浅边框 | `#dddddd` | `$un-border-color-light` |
| 基础边框 | `#d4d4d4` | `$un-border-color` |
| 偏深边框 | `#cccccc` | `$un-border-color-dark` |
| 深边框 | `#c4c4c4` | `$un-border-color-darker` |
| 悬停 | `#1677ff` | `$un-border-color-hover` |
| 禁用 | `#d0d0d0` | `$un-border-color-disabled` |

### 中性色 · 背景

| 用途 | 颜色 | 变量 |
| --- | --- | --- |
| 基础背景 / 容器 | `#ffffff` | `$un-bg-color` |
| 极浅灰 | `#f9f9f9` | `$un-bg-color-1` |
| 通用分区背景 | `#f5f5f5` | `$un-bg-color-2` |
| 次要模块 | `#f0f0f0` | `$un-bg-color-3` |
| 分割区域 | `#ececec` | `$un-bg-color-4` |
| 禁用组件 | `#e5e5e5` | `$un-bg-color-5` |
| 底部导航 | `#dcdcdc` | `$un-bg-color-6` |
| 低优先级模块 | `#d0d0d0` | `$un-bg-color-7` |
| 深色区块主背景 | `#262626` | `$un-bg-color-dark` |
| 头部导航（深色） | `#333333` | `$un-bg-color-dark-1` |
| 深色次要模块 | `#444444` | `$un-bg-color-dark-2` |
| 深色辅助组件 | `#555555` | `$un-bg-color-dark-3` |
| 悬停 | `#ebebeb` | `$un-bg-color-hover` |
| 按下 | `#e0e0e0` | `$un-bg-color-active` |
| 禁用 | `#f0f0f0` | `$un-bg-color-disabled` |
| 遮罩 | `rgba(0, 0, 0, 0.5)` | `$un-bg-color-overlay` |
| 容器 | `#ffffff` | `$un-bg-color-container` |
| 页面 | `#e8e8e8` | `$un-bg-color-page` |

### 如何使用

**SCSS：使用别名**

组件库在 `styles/variable.scss` 中把 Token 映射为去掉 `un-` 前缀的别名，编写业务样式时直接引用别名：

```scss
@import "@/uni_modules/uview-unix/styles/variable.scss";

.title {
    color: $text-color;
}

.tips {
    color: $text-color-muted;
    background-color: $bg-color-2;
    border: 1px solid $border-color-light;
}
```

**运行时：覆盖 CSS 变量**

别名实际是 `var(--un-xxx, $un-xxx)`，因此在根节点覆盖变量即可在运行时换色，无需重新编译：

```css
.theme-custom {
    --un-color-primary: #19be6b;
    --un-color-primary-lighter: #e7f9ef;
    --un-text-color: #1f1f1f;
    --un-bg-color-2: #f5f5f5;
}
```

**编译期：覆盖 Token**

在 `uni.scss` 或引入组件库之前重定义 `$un-*` 变量（Token 均带 `!default`）：

```scss
$un-color-primary: #19be6b;
$un-color-primary-light: #d4f5e4;
$un-color-primary-lighter: #e7f9ef;
```

深色主题使用 `styles/theme-dark.scss`，其中保持同名 Token、只重定义色值，因此组件的样式规则无需任何改动。

::: tip 提示
编写 SCSS 样式需要 HBuilderX 安装 scss 插件（工具 → 插件安装 → scss/sass 编译）。如果只想修改颜色，直接覆盖 `--un-*` CSS 变量即可，不需要 SCSS。
:::
