---
title: ReadMore 展开阅读更多
createTime: 2025/10/31 14:37:50
permalink: /components/readMore.html
---

<Simulator url="/pages/components/read-more"></Simulator>

该组件用于内容较长时预先收起一部分，点击按钮展开全部内容，支持受控展开、自定义文案图标与动态加载后重新计算高度。

### 基础使用

内容高度超过 `height`（默认 100px）时才显示展开按钮，未设置高度限制时直接展示全文：

```html
<un-read-more>
    <text>浔阳江头夜送客，枫叶荻花秋瑟瑟。主人下马客在船，举酒欲饮无管弦。醉不成欢惨将别，别时茫茫江浸月。</text>
</un-read-more>
```

### 受控模式

`v-model` 绑定展开状态，`disabled` 为 `true` 时点击不会切换，可通过 `expand-text`、`expand-icon` 更换提示文案与图标：

```html
<un-read-more
    v-model="visible"
    :disabled="disabled"
    :expand-text="disabled ? '付费解锁' : '展开'"
    :expand-icon="disabled ? 'lock' : 'arrow-down'"
    @click="handleClick"
>
    <text>浔阳江头夜送客，枫叶荻花秋瑟瑟。主人下马客在船，举酒欲饮无管弦。</text>
</un-read-more>
```

```ts
import { ref } from 'vue'

const disabled = ref(true)
const visible = ref(false)

const handleClick = () => {
    if (disabled.value) {
        uni.showModal({
            title: '提示',
            content: '是否解锁付费内容？',
            success: (res) => {
                if (res.confirm) {
                    disabled.value = false
                    visible.value = true
                }
            }
        })
    }
}
```

### 自定义按钮内容

`toggle` 插槽的参数 `value` 为当前是否展开，可完全自定义按钮：

```html
<un-read-more>
    <text>浔阳江头夜送客，枫叶荻花秋瑟瑟。主人下马客在船，举酒欲饮无管弦。</text>
    <template #toggle="{ value }">
        <text>{{ value ? '收起' : '展开' }}</text>
    </template>
</un-read-more>
```

### 动态加载内容

内容异步加载完成后，通过 ref 调用 `init` 重新计算内容高度：

```html
<un-read-more ref="readMoreRef">
    <un-loading v-if="content === ''"></un-loading>
    <text>{{ content }}</text>
</un-read-more>
```

```ts
import { ref, onMounted } from 'vue'

const content = ref('')
const readMoreRef = ref<any>(null)

onMounted(() => {
    setTimeout(() => {
        content.value = '豫章故郡，洪都新府。星分翼轸，地接衡庐。襟三江而带五湖，控蛮荆而引瓯越。'
        readMoreRef.value?.init()
    }, 1500)
})
```

### 自定义高度

`height` 控制收起时展示的高度，数值单位为 px：

```html
<un-read-more :height="200">
    <text>浔阳江头夜送客，枫叶荻花秋瑟瑟。主人下马客在船，举酒欲饮无管弦。</text>
    <text>千呼万唤始出来，犹抱琵琶半遮面。转轴拨弦三两声，未成曲调先有情。</text>
</un-read-more>
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 是否展开内容，支持 `v-model` | Boolean | null |
| height | 内容超出此高度才显示展开按钮，单位 px | String \| Number | 100 |
| expandText | 展开时的提示文字 | String | 展开 |
| expandIcon | 展开时的图标 | String | arrow-down |
| collapseText | 收起时的提示文字 | String | 收起 |
| collapseIcon | 收起时的图标 | String | arrow-up |
| maskStyle | 遮罩样式 | String \| Object | - |
| textSize | 提示文字大小，单位 px | String \| Number | 14 |
| disabled | 是否禁用 | Boolean | false |
| textColor | 提示文字颜色 | String | - |
| index | 组件索引标识，通过事件回调返回 | String \| Number | - |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 内容区域 | - |
| toggle | 展开/收起按钮内容 | value：是否展开；index：组件索引 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 展开/收起状态变化时触发 | value：是否展开；index：组件索引 |
| click | 点击展开/收起按钮时触发 | index：组件索引 |
| update:modelValue | `v-model` 同步 | 是否展开 |

### Methods

| 方法名 | 说明 | 参数 |
| :--- | :--- | :--- |
| toggle | 切换展开/收起状态 | - |
| init | 重新计算高度，用于动态加载内容后 | - |
