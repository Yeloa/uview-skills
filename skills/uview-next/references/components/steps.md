---
title: Steps 步骤条
createTime: 2025/10/31 14:37:50
permalink: /components/steps.html
---

<Simulator url="/pages/components/steps"></Simulator>

步骤条用于展示任务所处的环节与进度，由 `un-steps` 与 `un-steps-item` 组合使用。

### 基本用法

`value` 指定当前所处的步骤，从 0 开始；每个步骤通过 `title` 与 `desc` 展示标题和描述。

```html
<un-steps :value="0">
    <un-steps-item title="已下单" desc="10:30"></un-steps-item>
    <un-steps-item title="已出库" desc="10:35"></un-steps-item>
    <un-steps-item title="运输中" desc="11:40"></un-steps-item>
</un-steps>
```

### 点型步骤条

`dot` 为 `true` 时以圆点代替序号与完成图标：

```html
<un-steps :value="1" :dot="true">
    <un-steps-item title="已下单" desc="10:30"></un-steps-item>
    <un-steps-item title="已出库" desc="10:35"></un-steps-item>
    <un-steps-item title="运输中" desc="11:40"></un-steps-item>
</un-steps>
```

### 错误状态

给未完成的步骤项设置 `error` 为 `true`，该步骤会以失败状态展示：

```html
<un-steps :value="1">
    <un-steps-item title="已下单" desc="10:30"></un-steps-item>
    <un-steps-item :error="true" title="仓库着火" desc="10:35"></un-steps-item>
    <un-steps-item title="破产清算" desc="11:40"></un-steps-item>
</un-steps>
```

### 自定义图标

`active-icon` 设置已完成及当前步骤的图标，`inactive-icon` 设置未到达步骤的图标：

```html
<un-steps :value="1" active-icon="checkmark" inactive-icon="arrow-right">
    <un-steps-item title="已下单" desc="10:30"></un-steps-item>
    <un-steps-item title="已出库" desc="10:35"></un-steps-item>
    <un-steps-item title="运输中" desc="11:40"></un-steps-item>
</un-steps>
```

### 自定义颜色

`active-color`、`inactive-color`、`error-color` 分别控制激活、未激活与错误状态的颜色：

```html
<un-steps :value="1" active-color="#f9ae3d" inactive-color="#c0c4cc">
    <un-steps-item title="已下单" desc="10:30"></un-steps-item>
    <un-steps-item title="已出库" desc="10:35"></un-steps-item>
    <un-steps-item title="运输中" desc="11:40"></un-steps-item>
</un-steps>
```

### 竖向展示

`direction` 设为 `column` 时步骤自上而下排列：

```html
<un-steps :value="0" direction="column">
    <un-steps-item title="订单已提交并支付成功" desc="2026-02-03 10:30"></un-steps-item>
    <un-steps-item title="商家已发货，等待快递员揽收" desc="2026-02-03 10:35"></un-steps-item>
    <un-steps-item title="快件已从分拨中心发出" desc="2026-02-03 11:40"></un-steps-item>
</un-steps>
```

### 自定义插槽

- `icon` 插槽自定义步骤指示器；
- `default` 插槽自定义标题，参数 `active` 表示该步骤是否已完成（含当前步骤）；
- `desc` 插槽自定义描述，参数同样是 `active`。

```html
<un-steps :value="1">
    <un-steps-item title="已下单" desc="10:30"></un-steps-item>
    <un-steps-item title="已出库" desc="10:35"></un-steps-item>
    <un-steps-item desc="11:40">
        <template #icon>
            <view class="slot-icon">
                <text class="slot-icon__text">运</text>
            </view>
        </template>
        <template #default="{ active }">
            <text :class="['slot-title', active ? 'slot-title--active' : '']">运输中</text>
        </template>
    </un-steps-item>
</un-steps>
```

### 高亮已完成步骤

`highlight` 为 `true` 时，已完成（含当前）步骤的标题与描述使用激活色，也可结合 `active` 参数自行控制样式：

```html
<un-steps :value="1" :highlight="true">
    <un-steps-item desc="10:30">
        <template #default="{ active }">
            <text :class="['slot-title', active ? 'slot-title--active' : '']">已下单</text>
        </template>
    </un-steps-item>
    <un-steps-item desc="10:35">
        <template #default="{ active }">
            <text :class="['slot-title', active ? 'slot-title--active' : '']">已出库</text>
        </template>
    </un-steps-item>
</un-steps>
```

### 点击步骤

`click` 事件回调被点击步骤的索引，可用于切换步骤或联动表单：

```html
<un-steps :value="current" @click="onStepClick">
    <un-steps-item title="基本信息" desc="填写姓名"></un-steps-item>
    <un-steps-item title="联系方式" desc="填写手机号"></un-steps-item>
    <un-steps-item title="确认提交" desc="核对信息"></un-steps-item>
</un-steps>
```

```ts
import { ref } from 'vue'

const current = ref(0)

const onStepClick = (index: number) => {
    current.value = index
}
```

### API

### Steps Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| direction | 排列方向：row / column | String | row |
| value | 当前步骤索引，从 0 开始 | Number | 0 |
| activeColor | 激活状态颜色 | String | - |
| inactiveColor | 未激活状态颜色 | String | - |
| activeIcon | 激活状态图标 | String | - |
| inactiveIcon | 未激活状态图标 | String | - |
| errorColor | 错误状态颜色 | String | - |
| dot | 是否使用点型指示器 | Boolean | false |
| highlight | 已完成步骤的标题与描述是否高亮 | Boolean | false |

### StepsItem Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| title | 步骤标题 | String \| Number | - |
| desc | 步骤描述 | String \| Number | - |
| iconSize | 图标大小 | String \| Number | 17 |
| error | 是否处于失败状态 | Boolean | false |

### Steps Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 步骤项内容 | - |

### StepsItem Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| icon | 自定义步骤指示器 | - |
| default | 自定义标题 | active：是否为已完成（含当前）步骤 |
| desc | 自定义描述 | active：是否为已完成（含当前）步骤 |

### Steps Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击步骤项时触发 | index：被点击步骤的索引 |

### StepsItem Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| click | 点击当前步骤项时触发 | index：当前步骤索引 |
