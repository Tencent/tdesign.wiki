author: @chaishi

date: 2021-01-15

- `value` 数据类型更为 `string`（先保证实现最基础的功能）
- 没有设计 `inputWidth` 这个 API，需要移除，一般情况下，由业务方直接使用 style 或者 class 设置组件宽度
- `hourStep / minuteStep / secondStep` 等 API 统一成一个 API `steps: Array<string | number>`，使用方式为：`[1, 1, 1] // [小时步数，分钟步数，秒钟步数]`
- `hideDisabledHours / hideDisabledMinutes / hideDisabledSeconds` 等 API 统一成一个 `hideDisabledTime` （为保证一个组件的交互统一）
- `hourRange / minuteRange / secondRange` 等 API 统一成 `disableTime: (h?: string, m?: string, s?: string) => boolean`
- 重要：去除 `timeType` API，使用 TimeRange 组件实现 （和日期组件一样，DatePicker + DateRangePicker）