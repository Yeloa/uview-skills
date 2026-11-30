---
title: Calendar 日历
createTime: 2025/10/31 14:37:50
permalink: /components/calendar.html
---

<Simulator url="/pages/components/calendar"></Simulator>

日历组件在底部弹层中展示月份视图，支持单个日期、多个日期与日期范围选择，也可以直接内嵌日历视图。

### 基本使用

- `show` 绑定布尔变量控制日历弹层弹出与收起；
- 选择完成后点击底部确定按钮，`confirm` 返回日期数组。

```html
<un-calendar :show="show" @confirm="confirm" @close="show = false"></un-calendar>

<un-button @click="show = true">打开</un-button>
```

```ts
import { ref } from 'vue'

const show = ref(false)

const confirm = (dates: string[]) => {
    console.log(dates)
    show.value = false
}
```

### 单个日期

`mode` 默认为 `single`，一次只能选择一个日期，`shape` 可设置选中日期的形状：

```html
<un-calendar
    :show="show"
    mode="single"
    shape="circle"
    view-mode="single"
    @confirm="confirm"
    @close="show = false"
></un-calendar>
```

### 多个日期

`mode="multiple"` 可选择多个日期，`max-count` 限制最多可选数量：

```html
<un-calendar
    :show="show"
    mode="multiple"
    :max-count="5"
    @confirm="confirm"
    @close="show = false"
></un-calendar>
```

### 日期范围

`mode="range"` 选择开始与结束日期，`max-range` 限制区间最多可选天数：

```html
<un-calendar
    :show="show"
    mode="range"
    :max-range="7"
    view-mode="swiper"
    @confirm="confirm"
    @close="show = false"
></un-calendar>
```

### 日历视图

`un-calendar-view` 可直接内嵌到页面中，无需弹窗；选择日期时触发 `select`，`change` 返回当前已选日期数组：

```html
<un-calendar-view
    switch-mode="year-month"
    view-mode="swiper"
    @select="onSelectDay"
></un-calendar-view>
```

```ts
const onSelectDay = (date: string) => {
    console.log(date)
}
```

### 视图模式

`view-mode` 支持三种展示方式：

- `single`（默认）：单页，通过顶部箭头切换月份；
- `swiper`：滑动切换月份，`swiper-direction` 控制水平或垂直滑动；
- `scroll`：纵向滚动连续展示多个月份，`month-num` 控制展示数量。

```html
<un-calendar :show="show" view-mode="single" @confirm="confirm"></un-calendar>

<un-calendar :show="show" view-mode="swiper" swiper-direction="vertical" @confirm="confirm"></un-calendar>

<un-calendar :show="show" view-mode="scroll" :month-num="6" @confirm="confirm"></un-calendar>
```

### 主题色与文案

`color` 修改选中日期与确认按钮的主题色；范围模式下 `start-text`、`end-text`、`confirm-disabled-text` 可自定义提示文字：

```html
<un-calendar
    :show="show"
    mode="range"
    color="#f56c6c"
    @confirm="confirm"
    @close="show = false"
></un-calendar>

<un-calendar
    :show="show"
    mode="range"
    view-mode="scroll"
    start-text="住店"
    end-text="离店"
    confirm-disabled-text="请选择离店日期"
    @confirm="confirm"
    @close="show = false"
></un-calendar>
```

### 日期范围限制

`min-date` 与 `max-date` 限定可选日期区间，超出范围的日期不可点击：

```html
<un-calendar
    :show="show"
    mode="range"
    view-mode="scroll"
    min-date="2024-01-01"
    max-date="2026-12-31"
    @confirm="confirm"
    @close="show = false"
></un-calendar>
```

### 农历与默认日期

`show-lunar` 在日期下方显示农历；`default-date` 预设选中日期，多个日期或范围模式需传数组：

```html
<un-calendar :show="show" :show-lunar="true" @confirm="confirm"></un-calendar>

<un-calendar
    :show="show"
    mode="multiple"
    :default-date="defaultDate"
    @confirm="confirm"
></un-calendar>
```

```ts
const defaultDate = ref(['2025-07-27', '2025-07-29', '2025-07-30'])
```

### 禁用日期

`disabled-date` 传入不可选择的日期数组：

```html
<un-calendar :show="show" :disabled-date="disabledDate" @confirm="confirm"></un-calendar>
```

```ts
const disabledDate = ref(['2025-07-01', '2025-07-02'])
```

### 扩展日期

`extend` 为指定日期添加徽标、底部文字、背景色等信息：

```html
<un-calendar :show="show" :extend="extend" @confirm="confirm"></un-calendar>
```

```ts
const extend = ref([
    {
        date: '2025-07-04',
        badge: true,
        badgeText: '休',
        badgeTextColor: 'white',
        badgeSize: 16,
        badgeTextSize: 10,
        badgeRound: 4
    },
    {
        date: '2025-07-12',
        bottomInfo: '休息',
        bottomInfoColor: 'red'
    },
    {
        date: '2025-07-18',
        bottomInfo: '跳舞',
        bottomInfoColor: 'white',
        bgColor: 'red',
        textColor: 'white',
        round: 5
    }
])
```

### API

### Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| show | 是否显示日历弹层 | Boolean | false |
| title | 标题内容 | String | 日期选择 |
| showTitle | 是否显示标题 | Boolean | true |
| showSubtitle | 是否显示副标题与月份切换 | Boolean | true |
| closeOnClickOverlay | 是否允许点击遮罩关闭 | Boolean | true |
| mode | 日期类型：single / multiple / range | String | single |
| viewMode | 视图模式：single / swiper / scroll | String | single |
| swiperDirection | swiper 模式滑动方向：horizontal / vertical | String | horizontal |
| monthNum | scroll 模式最多展示月份数量 | String \| Number | 12 |
| shape | 选中日期形状：circle / square | String | square |
| startText | 范围模式开始日期底部文字 | String | 开始 |
| endText | 范围模式结束日期底部文字 | String | 结束 |
| color | 主题色，作用于选中日期与确认按钮 | String | - |
| minDate | 最小可选日期 | String \| Number | - |
| maxDate | 最大可选日期 | String \| Number | - |
| defaultDate | 默认选中日期，多选与范围模式为数组 | Array | [] |
| maxCount | 多选模式最多可选日期数量 | String \| Number | Number.MAX_SAFE_INTEGER |
| maxRange | 范围模式最多可选天数，0 表示不限制 | String \| Number | 0 |
| rangePrompt | 超出可选天数时的提示文案 | String | 选择天数不能超过X天数 |
| showRangePrompt | 是否展示超出范围提示 | Boolean | true |
| allowSameDay | 范围模式是否允许起止为同一天 | Boolean | false |
| rowHeight | 日期行高，数值单位 px | String \| Number | 50 |
| firstDayOfWeek | 第一周从周几开始，0-6 | Number | 0 |
| showOtherMonthDays | 是否显示其他月份日期 | Boolean | true |
| showLunar | 是否显示农历 | Boolean | false |
| showMark | 是否显示月份背景大字 | Boolean | true |
| readonly | 是否只读，禁止选择日期 | Boolean | false |
| disabledDate | 禁止选择的日期 | Array | [] |
| weekdays | 星期文案 | String | 日一二三四五六 |
| selectedHighlight | 是否高亮选中日期 | Boolean | true |
| showConfirm | 是否显示底部确认按钮 | Boolean | true |
| confirmText | 确认按钮文字 | String | 确定 |
| confirmDisabledText | 确认按钮禁用时的文字 | String | 确定 |
| round | 弹层圆角 | String \| Number | 16 |
| extend | 扩展日期信息 | Array | [] |

### Slots

| 插槽名 | 说明 | 参数 |
| :--- | :--- | :--- |
| footer | 自定义底部按钮区域 | - |

### Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| confirm | 点击确认按钮时触发 | dates：选中日期数组 |
| close | 日历关闭时触发 | - |

### CalendarView Props

| 参数 | 说明 | 类型 | 默认值 |
| :--- | :--- | :--- | :--- |
| title | 标题内容 | String | 日期选择 |
| showTitle | 是否显示标题 | Boolean | true |
| showSubtitle | 是否显示副标题与月份切换 | Boolean | true |
| viewMode | 视图模式：single / swiper / scroll | String | single |
| swiperDirection | swiper 模式滑动方向：horizontal / vertical | String | horizontal |
| mode | 日期类型：single / multiple / range | String | single |
| shape | 选中日期形状：circle / square | String | square |
| startText | 范围模式开始日期底部文字 | String | 开始 |
| endText | 范围模式结束日期底部文字 | String | 结束 |
| color | 主题色 | String | - |
| switchMode | 月份切换方式：none / year / month / year-month | String | year-month |
| monthNum | scroll 模式最多展示月份数量 | String \| Number | 12 |
| defaultDate | 默认选中日期数组 | Array | [] |
| allRangeDates | 范围模式是否返回区间内所有日期 | Boolean | false |
| maxCount | 多选模式最多可选日期数量 | String \| Number | Number.MAX_SAFE_INTEGER |
| maxRange | 范围模式最多可选天数，0 表示不限制 | String \| Number | 0 |
| rangePrompt | 超出可选天数时的提示文案 | String | 选择天数不能超过X天数 |
| showRangePrompt | 是否展示超出范围提示 | Boolean | true |
| allowSameDay | 范围模式是否允许起止为同一天 | Boolean | false |
| rowHeight | 日期行高，数值单位 px | String \| Number | 50 |
| firstDayOfWeek | 第一周从周几开始，0-6 | Number | 0 |
| showOtherMonthDays | 是否显示其他月份日期 | Boolean | true |
| showLunar | 是否显示农历 | Boolean | false |
| showMark | 是否显示月份背景大字 | Boolean | true |
| readonly | 是否只读，禁止选择日期 | Boolean | false |
| disabledDate | 禁止选择的日期 | Array | [] |
| weekdays | 星期文案 | String | 日一二三四五六 |
| selectedHighlight | 是否高亮选中日期 | Boolean | true |
| minDate | 最小可选日期 | String \| Number | - |
| maxDate | 最大可选日期 | String \| Number | - |
| extend | 扩展日期信息 | Array | [] |

### CalendarView Events

| 事件名 | 说明 | 回调参数 |
| :--- | :--- | :--- |
| change | 已选日期变化时触发 | dates：选中日期数组，`allRangeDates` 为 true 时返回区间内所有日期 |
| select | 选择日期时触发 | date：选中的日期，`allRangeDates` 为 true 时返回区间内所有日期 |
| monthSwitch | 月份切换时触发 | month：当前月份（YYYY-MM） |
