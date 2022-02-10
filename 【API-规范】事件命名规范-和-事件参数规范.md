> @chaishi ｜ 2021-4-21

#### 事件命名规范

onXxxChange / onXxxClick / onXxxHover / onXxxKeydown。Vue 事件命名为中划线，React 事件命名为驼峰。

示例：`cellClick` 在 Vue 中表示为 `cell-click`，在 React 中表示为 `onCellClick`

#### 事件参数命名规范

涉及到数据流的事件参数使用 `(value, context: { e: MouseEvent })`，其他事件参数全部使用 `(context: { e: MouseEvent })`。
