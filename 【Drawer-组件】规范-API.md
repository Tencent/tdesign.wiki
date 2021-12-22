author: @chaishi

date: 2021-01-27

- 变更：`footer` 数据类型由 `boolean/string/function` 缩减为 `boolean/function`
- 变更：`attach` 数据类型由 `boolean/string/function` 缩减为 `string/function`
- 新增：`showInAttachedElement` 用于表示抽屉是否在父元素打开，而非全局打开
- 新增：`click-close-btn` `click-cancel` `keydown-esc ` `click-confirm` 等事件
- 新增：`closeBtn` 数据类型由 `boolean` 扩展到 `string/boolean/function`
- 新增：`closeOnKeydownEsc` ，是否在 ESC 键按下时触发关闭
- 新增：`close` 事件新增参数 `interface CloseContext { trigger: EventSource; e: MouseEvent | KeyboardEvent }` `type EventSource = 'keydownEsc' | 'clickCloseBtn' | 'clickCancel' | 'clickOverlay'`