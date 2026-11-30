---
title: Upload 上传
createTime: 2025/10/31 14:37:50
permalink: /components/upload.html
---

<Simulator url="/pages/components/upload"></Simulator>

用于选择并上传图片、视频或文件，支持自动上传、自定义上传逻辑与上传状态展示。

### 单文件上传

配置 `action` 后，选择文件会自动上传；`v-model` 绑定单个文件地址，`accept` 默认为 `image`。

```html
<un-upload
    v-model="fileList"
    upload-text="上传图片"
    action="https://uview.d3u.cn/upload.php"
    name="file"
></un-upload>

<text v-if="fileList">URL：{{ fileList }}</text>
```

```ts
import { ref } from 'vue'

const fileList = ref('')
```

### 上传视频与文件

`accept` 设为 `video` 或 `file` 可切换选择类型；`show-progress` 会在上传过程中展示进度。

```html
<un-upload
    v-model="fileListVideo"
    upload-text="上传视频"
    accept="video"
    :show-progress="true"
    action="https://uview.d3u.cn/upload.php"
    name="file"
></un-upload>

<un-upload
    v-model="fileListFile"
    upload-text="上传文件"
    accept="file"
    :show-progress="true"
    action="https://uview.d3u.cn/upload.php"
    name="file"
></un-upload>
```

```ts
const fileListVideo = ref('')
const fileListFile = ref('')
```

### 多文件上传

`multiple` 开启多选，`max-count` 限制数量，此时 `v-model` 为地址数组。

```html
<un-upload
    v-model="fileListArr"
    :max-count="3"
    :multiple="true"
    upload-text="上传图片"
    action="https://uview.d3u.cn/upload.php"
    name="file"
></un-upload>
```

```ts
const fileListArr = ref<string[]>(['/static/logo.png'])
```

### 自定义上传逻辑

不传 `action` 时组件只负责选择文件，可在 `after-read` 中拿到文件自行上传，并在 `delete` 中维护列表。

```html
<un-upload
    :file-list="fileListFun"
    :multiple="true"
    @after-read="afterRead"
    @delete="deletePic"
></un-upload>
```

```ts
import type { UnUploadFile, UnUploadAfterReadEvent, UnUploadDeleteEvent } from '@/uni_modules/uview-unix/types/upload'

const fileListFun = ref<UnUploadFile[]>([])

const deletePic = (event: UnUploadDeleteEvent) => {
    fileListFun.value.splice(event.index, 1)
}

const afterRead = async (event: UnUploadAfterReadEvent) => {
    event.file.forEach((item) => {
        fileListFun.value.push({
            type: item.type,
            url: item.url,
            name: item.name,
            status: 'uploading',
            message: '上传中'
        } as UnUploadFile)
        // 此处执行自定义上传，完成后把 status 改为 'success'
    })
}
```

### 上传状态

通过 `file-list` 传入带 `status` 的文件项，可展示上传中、失败、重新上传等状态。

```html
<un-upload :file-list="fileListStatus" :multiple="true" :max-count="10"></un-upload>
```

```ts
const fileListStatus = ref<UnUploadFile[]>([
    { type: 'image', url: '/static/logo.png', status: 'uploading', message: '上传中' },
    { type: 'image', url: '/static/logo.png', status: 'uploading', progress: 46 },
    { type: 'image', url: '/static/logo.png', status: 'reload', message: '重新上传' },
    { type: 'image', url: '/static/logo.png', status: 'error', message: '上传失败' },
    { type: 'image', url: '/static/logo.png', status: 'success', message: '上传成功' }
])
```

### 自定义按钮与文件样式

默认插槽替换上传按钮，`file` 插槽替换已上传文件的展示。

```html
<un-upload
    v-model="fileListButton"
    action="https://uview.d3u.cn/upload.php"
    name="file"
    :multiple="true"
    :max-count="10"
>
    <template #file="{ file }">
        <view style="width: 100%;">
            <text>{{ file.url }}</text>
        </view>
    </template>
    <un-button icon="cloud-upload" type="primary" text="上传文件"></un-button>
</un-upload>
```

```ts
const fileListButton = ref('')
```

### 自定义上传区域

把默认插槽换成图片，即可作为一个可点击的上传区域。

```html
<un-upload
    v-model="fileListCustom"
    action="https://uview.d3u.cn/upload.php"
    name="file"
    :multiple="false"
>
    <template #file="{ file }">
        <image :src="file.url" mode="widthFix" style="width: 100%;"></image>
    </template>
    <image src="/static/logo.png" mode="widthFix" style="width: 100%;"></image>
</un-upload>
```

```ts
const fileListCustom = ref('')
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| modelValue | 绑定值，多选时为数组，支持 `v-model` | String \| Array | - |
| action | 上传地址，为空时只选择文件不自动上传 | String | - |
| data | 上传时附带的额外参数 | Object | `{}` |
| headers | 上传请求头 | Object | `{}` |
| accept | 接受的文件类型：image / video / file / all / media / audio | String | image |
| extension | 按扩展名过滤文件 | Array | [] |
| capture | 图片或视频的拾取模式 | Array | ['album', 'camera'] |
| compressed | 是否压缩图片或视频 | Boolean | true |
| compressOptions | 图片压缩参数 | Object | `{ quality: 0.8, width: 1024, height: 1024 }` |
| camera | 拍摄方向：back / front | String | back |
| maxDuration | 视频最长拍摄时间，单位秒 | Number | 60 |
| uploadIcon | 上传区域的图标 | String | camera-fill |
| uploadIconColor | 上传区域图标颜色 | String | #c0c4cc |
| useBeforeRead | 是否开启读取前事件 | Boolean | false |
| previewFullImage | 是否启用内置的全屏预览 | Boolean | true |
| maxCount | 最大上传数量 | Number | 52 |
| disabled | 是否禁用上传 | Boolean | false |
| imageMode | 预览图片的裁剪模式 | String | aspectFill |
| name | 上传字段名 | String | file |
| sizeType | 图片尺寸：original / compressed | Array | ['original', 'compressed'] |
| multiple | 是否开启多选 | Boolean | false |
| deletable | 是否显示删除按钮 | Boolean | true |
| maxSize | 单个文件最大体积，单位 B | Number | Number.MAX_VALUE |
| fileList | 已上传文件列表，可携带上传状态 | Array | [] |
| uploadText | 上传区域的提示文字 | String | - |
| width | 预览区域与选择按钮的宽度 | String \| Number | - |
| height | 预览区域与选择按钮的高度 | String \| Number | - |
| previewImage | 是否展示已上传文件的预览 | Boolean | true |
| round | 圆角 | String \| Number | - |
| showProgress | 是否展示上传进度 | Boolean | false |
| gutter | 预览图之间的间距，单位 px | String \| Number | 8 |
| bgColor | 上传按钮的背景色 | String | - |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| default | 自定义上传按钮或上传区域 | - |
| file | 自定义已上传文件的展示 | file：当前文件项；index：当前索引 |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| update:modelValue | 文件列表变化时同步 `v-model` | 地址字符串或地址数组 |
| beforeRead | 读取文件前触发，需 `useBeforeRead` 为 `true` | event：`{ file, index, name, callback }` |
| afterRead | 未配置 `action` 时，读取文件后触发 | event：`{ file, index, name }` |
| oversize | 文件超过 `maxSize` 时触发 | event：`{ file, index, name, size, maxSize }` |
| delete | 删除文件时触发 | event：`{ file, index, name }` |
| clickPreview | 点击预览时触发 | event：`{ file, index, name }` |
| error | 选择文件出错时触发 | error：错误信息 |
