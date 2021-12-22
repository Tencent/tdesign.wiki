author: @chaishi

date: 2021-01-18


1. 变更：`mode` 可选值由 `modal/not-modal` 更为 `modal/modeless/normal`
2. 变更：`body` 类型去除数据类型 `boolean`
3. 变更：`attach` 数据类型由 `Function / String / Boolean` 更为 `Function / String`；默认值由 `false` 更为 `''`，表示组件本身所在的位置。（$Dialog 插件默认值保持 `body` 不变）
4. 变更：`confirmBtn` 和 `cancelBtn` 数据类型 由 `boolean | function` 更为 `String | Object | Function`，值为 `''` 或 `null` 时不显示按钮
新增：还需要实现 `onKeydownEsc / onClickCloseBtn / onClickCancel / onClickConfirm, onClickOverlay / onOpened / onClosed / onClose` 等 Props API，触发时机同 emit event
5. 变更：移除 `offset` API
6. 变更：`footer` 去除 `string` 类型
8. 新增：`closeBtn` 新增 `string` 类型，用于传入文字类按钮，如：“关闭”。最终数据类型为 `String/Boolean/TNode`
9. 新增：还需要实现 `onKeydownEsc / onClickCloseBtn / onClickCancel / onClickConfirm, onClickOverlay / onOpened / onClosed / onClose / onVisibleChange` 等 Props API，触发时机同 emit event
10. 新增 API `closeOnKeydownEsc` 和 `closeOnClickOverlay`
11. 变更：移除事件 `visable-change`
12. 变更：`close` events 和 `onClose` 参数保持一致，使用`{ trigger: EventSource; e: MouseEvent | KeyboardEvent }`
13. 变更：所有事件移除参数 close 方法
14. 变更：`visible`默认值更为 true
15. 新增 `theme` API
16. 新增 `top` API 用于描述弹窗距离顶部的位置