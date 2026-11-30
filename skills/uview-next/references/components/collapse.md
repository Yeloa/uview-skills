---
title: Collapse 折叠面板
createTime: 2025/10/31 14:37:50
permalink: /components/collapse.html
---

<Simulator url="/pages/components/collapse"></Simulator>

通过折叠面板收纳内容区域，需配合 `un-collapse-item` 使用，支持默认展开、禁用、手风琴与自定义标题。

### 基本用法

每个面板通过 `name` 标识自己，展开、收起与切换时回调参数均为该 `name`。

```html
<un-collapse @change="onChange" @open="onOpen" @close="onClose">
    <un-collapse-item title="如何修改登录密码？" name="password">
        <text>进入「我的 - 设置 - 账号安全」即可修改登录密码。</text>
    </un-collapse-item>
    <un-collapse-item title="订单多久可以发货？" name="delivery">
        <text>现货商品一般在付款后 24 小时内发出。</text>
    </un-collapse-item>
    <un-collapse-item title="支持哪些付款方式？" name="payment">
        <text>支持微信支付、支付宝以及银行卡付款。</text>
    </un-collapse-item>
</un-collapse>
```

```ts
const onOpen = (name: string | number) => {
    console.log('open', name)
}

const onClose = (name: string | number) => {
    console.log('close', name)
}

const onChange = (name: string | number) => {
    console.log('change', name)
}
```

### 默认展开与禁用

- 在 `value` 中传入 `name` 数组，可让对应面板初始为展开状态；
- 子项设置 `disabled` 后面板保持禁用，无法点击。

```html
<un-collapse :value="expandValue">
    <un-collapse-item name="item1" title="如何申请退款？">
        <text>在订单详情中点击「申请退款」，选择退款原因并提交。</text>
    </un-collapse-item>
    <un-collapse-item disabled title="发票如何开具？（禁用）">
        <text>下单时可在结算页面填写发票信息。</text>
    </un-collapse-item>
    <un-collapse-item name="item2" title="运费如何计算？">
        <text>单笔订单满 99 元包邮。</text>
    </un-collapse-item>
</un-collapse>
```

```ts
import { ref } from 'vue'

const expandValue = ref<string[]>(['item1'])
```

### 手风琴模式

`accordion` 为 `true` 时，同一时间只展开一个面板，展开新面板会自动收起其他面板。

```html
<un-collapse accordion>
    <un-collapse-item title="会员权益有哪些？">
        <text>会员可享受专属折扣、双倍积分与优先发货等权益。</text>
    </un-collapse-item>
    <un-collapse-item title="优惠券如何使用？">
        <text>在结算页面选择可用优惠券即可抵扣。</text>
    </un-collapse-item>
    <un-collapse-item title="积分如何获取？">
        <text>完成订单、参与活动与每日签到均可获得积分。</text>
    </un-collapse-item>
</un-collapse>
```

### 移除外边框

`border` 为 `false` 时隐藏组件顶部的分割线。

```html
<un-collapse accordion :border="false">
    <un-collapse-item title="配送范围有哪些？">
        <text>目前支持全国大部分地区配送。</text>
    </un-collapse-item>
    <un-collapse-item title="售后时效是多久？">
        <text>商品签收后 7 天内支持无理由退换。</text>
    </un-collapse-item>
</un-collapse>
```

### 自定义标题与内容

- `title` 插槽替换默认标题；
- `icon` 插槽替换标题左侧图标；
- `value` 插槽替换标题右侧内容；
- 默认插槽为面板展开后显示的主体内容。

```html
<un-collapse accordion>
    <un-collapse-item>
        <template #title>
            <text class="slot-head__text">订单相关</text>
        </template>
        <text>订单提交后可在「我的订单」中查看状态。</text>
    </un-collapse-item>
    <un-collapse-item title="支付相关">
        <template #icon>
            <un-icon name="rmb-circle-fill" size="14px" color="#1677ff"></un-icon>
        </template>
        <text>支付失败时请检查银行卡余额与支付限额。</text>
    </un-collapse-item>
    <un-collapse-item title="配送相关">
        <template #value>
            <text class="slot-value">查看详情</text>
        </template>
        <text>支持指定时间段配送，下单时可在备注中说明。</text>
    </un-collapse-item>
</un-collapse>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| value | 当前展开面板的 `name` 列表 | Array | [] |
| modelValue | 同 `value`，其变化同样会被监听 | Array | [] |
| accordion | 是否手风琴模式 | Boolean | false |
| border | 是否显示顶部外边框线 | Boolean | true |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 面板列表，放置 `un-collapse-item` | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 面板展开或收起时触发 | name：面板标识 |
| open | 面板展开时触发 | name：面板标识 |
| close | 面板收起时触发 | name：面板标识 |

### CollapseItem Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| title | 标题 | String \| Number | - |
| value | 标题右侧的内容 | String \| Number | - |
| label | 标题下方的描述信息 | String \| Number | - |
| name | 唯一标识符，与 `value` 数组中的值对应 | String \| Number | - |
| icon | 标题左侧的图标名称 | String | - |
| disabled | 是否禁用 | Boolean | false |
| isLink | 是否展示右侧箭头并开启点击反馈 | Boolean | true |
| clickable | 是否开启点击反馈 | Boolean | true |
| border | 是否显示内边框 | Boolean | true |
| align | 标题的对齐方式：left / center / right | String | left |
| duration | 展开与收起的过渡时间，单位 ms | Number | 300 |

### CollapseItem Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 面板展开后的主体内容 | - |
| title | 自定义标题 | - |
| icon | 自定义标题左侧图标 | - |
| value | 自定义标题右侧内容 | - |
