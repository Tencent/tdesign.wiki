author: @chaishi

date: 2021-4-21

#### 事件命名规范

onXxxChange / onXxxClick / onXxxHover / onXxxKeydown。Vue 事件命名为中划线，React 事件命名为驼峰。

示例：`cellClick` 在 Vue 中表示为 `cell-click`，在 React 中表示为 `onCellClick`

#### 事件参数命名规范

涉及到数据流的事件参数使用 `(value, context: { e: MouseEvent })`，其他事件参数全部使用 `(context: { e: MouseEvent })`。

#### 待规范组件 API

- InputNumber
  - `keydownEnter` 更为 `enter`

- Message
  - `clickCloseBtn` 更为 `closeBtnClick`，事件参数由 `(e: MouseEvent)` 更为 `(context: { e: KeyboardEvent })`

- Notification
  - `clickCloseBtn` 更为 `closeBtnClick`，事件参数由 `(e: MouseEvent)` 更为 `(context: { e: KeyboardEvent })`

- Input
  - `keydownEnter` 更为 `enter`

- Calendar
  - `clickCell` 更为 `cellClick`
  - `doubleClickCell` 更为 `cellDoubleClick`
  - `rightClickCell` 更为 `cellRightClick`

- Dialog
  - `clickCancel` 更为 `cancel`
  - `clickCloseBtn` 更为 `closeBtnClick`
  - `clickConfirm` 更为 `confirm`
  - `clickOverlay` 更为 `overlayClick`
  - `keydownEsc` 更为 `escKeydown`，事件参数由 `(e: MouseEvent)` 更为 `(context: { e: KeyboardEvent })`
  - `closeOnClickOverlay` 更为 `closeOnOverlayClick`
  - `closeOnKeydownEsc` 更为 `closeOnEscKeydown`
  - `close` 事件参数 `context.trigger` 可选值由 `'keydownEsc' | 'clickCloseBtn' | 'clickCancel' | 'clickOverlay'` 更为 `'esc' | 'close-btn' | 'cancel' | 'overlay'`
  - `clickCancel / clickConfirm / clickCloseBtn / clickOverlay` 等事件参数由 `(e: MouseEvent)` 更为 `(context: { e: MouseEvent })`



- Drawer （和 Dialog 变更一样）
  - `clickCancel` 更为 `cancel`
  - `clickCloseBtn` 更为 `closeBtnClick`
  - `clickConfirm` 更为 `confirm`
  - `clickOverlay` 更为 `overlayClick`
  - `keydownEsc` 更为 `escKeydown`
  - `closeOnClickOverlay` 更为 `closeOnOverlayClick`
  - `closeOnKeydownEsc` 更为 `closeOnEscKeydown`
  - `close` 事件参数 `context.trigger` 可选值由 `'keydownEsc' | 'clickCloseBtn' | 'clickCancel' | 'clickOverlay'` 更为 `'esc' | 'close-btn' | 'cancel' | 'overlay'`

- Tag
  - `close / click` 等事件参数由 `(e: MouseEvent)` 更为 `(context: { e: MouseEvent })`

- CheckTag
  - `click` 事件参数由 `(e: MouseEvent)` 更为 `(context: { e: MouseEvent })`

- Anchor
  - `click` 事件参数由 `(link: { href: string; title: string }, e: MouseEvent)` 更为 `(link: { href: string; title: string; e: MouseEvent })`
