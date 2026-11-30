---
title: SafeBottom 底部安全区
createTime: 2025/10/31 14:37:50
permalink: /components/safeBottom.html
---

<Simulator url="/pages/components/safe-bottom"></Simulator>

针对 iPhone X 等底部带指示条的机型做安全区适配，避免操作区域与系统手势区重合。组件会自动读取 `safeAreaInsets.bottom` 并撑出对应高度。

### 基本用法

放在页面或吸底元素的底部即可，它会撑出与安全区等高的空白：

```html
<view class="page">
    <view class="content">页面内容</view>
    <un-safe-bottom></un-safe-bottom>
</view>
```

### 吸底按钮

常见的「底部操作栏 + 安全区」组合：

```html
<view class="footer">
    <un-button type="primary" text="立即购买" block></un-button>
</view>
<un-safe-bottom></un-safe-bottom>
```

```css
.footer {
    padding: 12px 16px;
    background-color: #ffffff;
}
```

### 说明

- 高度取自 `uni.getWindowInfo().safeAreaInsets.bottom`，不支持安全区的设备高度为 0，不占位；
- 组件本身宽度 100%，无背景色与边框，样式由页面通过 class 覆盖；
- 页面已通过 `manifest.json` 关闭安全区（`safearea.bottom = none`）时，无需再使用该组件。
