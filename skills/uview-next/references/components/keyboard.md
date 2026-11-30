---
title: Keyboard 键盘
createTime: 2025/10/31 14:37:50
permalink: /components/keyboard.html
---

<Simulator url="/pages/components/keyboard"></Simulator>

自定义键盘面板，内置数字、身份证号、车牌号三种按键布局，并支持带右侧栏的自定义键盘与按键随机打乱。

### 基本使用

`show` 控制键盘的弹出与收起，`v-model` 绑定当前输入字符串，`mode` 指定键盘类型。

```html
<un-button type="primary" text="数字键盘" @click="show = true"></un-button>
<text>当前输入：{{ input || '（空）' }}</text>

<un-keyboard
    v-model="input"
    mode="number"
    title="数字键盘"
    :show="show"
    @change="onChange"
    @close="show = false"
    @cancel="show = false"
    @confirm="show = false"
></un-keyboard>
```

```ts
import { ref } from 'vue'

const input = ref('')
const show = ref(false)

const onChange = (value: string) => {
    console.log('按键：', value)
}
```

### 身份证与车牌号键盘

`mode` 可取 `number`（默认）/ `idcard` / `car`；车牌键盘在 `auto-change` 为 `true` 时，输入省份后自动切到字母布局，`car-lang` 可设为 `zh` 或 `en`。

```html
<un-keyboard v-model="input" mode="idcard" title="身份证键盘" :show="showIdcard"></un-keyboard>

<un-keyboard v-model="input" mode="car" :show="showCar"></un-keyboard>

<un-keyboard v-model="input" mode="car" :auto-change="true" :show="showCarAuto"></un-keyboard>
```

```ts
const showIdcard = ref(false)
const showCar = ref(false)
const showCarAuto = ref(false)
```

### 带右侧栏与额外按键

`mode` 设为 `custom` 时，按键区右侧会显示退格与确认栏；`extra-key` 配置底部额外按键，可取一个或两个。

```html
<un-keyboard
    v-model="input"
    mode="custom"
    :overlay="false"
    :show-toolbar="false"
    :extra-key="['00', '.']"
    :show="show"
    @change="onChange"
    @backspace="onBackspace"
    @close="show = false"
></un-keyboard>
```

```ts
const onBackspace = () => {
    input.value = input.value.slice(0, -1)
}
```

### 随机打乱按键

`random` 为 `true` 时，每次打开键盘都会重新打乱按键顺序，`keyboard` 与 `backspace` 键位置保持不变。

```html
<un-keyboard v-model="input" mode="number" :random="true" :show="show"></un-keyboard>

<un-keyboard v-model="input" mode="idcard" :random="true" :show="showIdcard"></un-keyboard>
```

### 顶部工具条

`show-toolbar` 控制工具条显示，`title` 为中间提示文字，`cancel-text` / `confirm-text` 设置两侧按钮；`overlay` 控制是否显示遮罩。

```html
<un-keyboard
    v-model="input"
    mode="number"
    title="请输入"
    cancel-text="取消"
    confirm-text="完成"
    :show="show"
    @cancel="show = false"
    @confirm="show = false"
></un-keyboard>
```

`toolbar` 插槽可替换整个顶部工具条：

```html
<un-keyboard v-model="input" :show="show">
    <template #toolbar>
        <view>
            <text>自定义工具条</text>
        </view>
    </template>
</un-keyboard>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| mode | 键盘类型：number / idcard / car / custom | String | number |
| modelValue | 绑定值，支持 `v-model` | String | - |
| extraKey | 自定义键盘右侧的额外按键 | Array | [] |
| round | 键盘圆角 | String \| Number | 5 |
| showToolbar | 是否显示顶部工具条 | Boolean | true |
| title | 工具条中间的提示文字 | String | - |
| random | 是否打乱按键顺序 | Boolean | false |
| maxlength | 最大输入长度 | Number | -1 |
| safeAreaInsetBottom | 是否开启底部安全区适配 | Boolean | true |
| closeOnClickOverlay | 是否允许点击遮罩关闭键盘 | Boolean | true |
| show | 控制键盘的弹出与收起 | Boolean | false |
| overlay | 是否显示遮罩 | Boolean | true |
| zIndex | 弹出层级 | String \| Number | 100 |
| cancelText | 取消按钮文字 | String | 取消 |
| confirmText | 确认按钮文字 | String | 确认 |
| carLang | 车牌号键盘语言：zh / en | String | zh |
| autoChange | 输入一个中文后是否自动切换到英文 | Boolean | false |
| bold | 按键文字是否加粗 | Boolean | false |

### Slots

| 插槽名 | 说明 |
| :--- | :--- |
| toolbar | 自定义顶部工具条，替换内置工具条 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 普通按键被点击（不含退格键） | value：被点击的按键字符 |
| backspace | 退格键被点击 | - |
| cancel | 点击工具条左侧取消按钮 | - |
| confirm | 点击工具条右侧确认按钮 | - |
| close | 键盘关闭 | - |
| update:modelValue | `v-model` 同步 | value：当前输入字符串 |
