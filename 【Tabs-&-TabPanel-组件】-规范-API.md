author: @chaishi

date: 2021-01-26

- 变更：TabPanel 组件 `name` 重命名为 `value`
- 变更：TabPanel 组件 `closable` 重名为 `removable`
- 变更：Tab 组件 `activeName` 重命名为 `value`
- 变更：Tab 组件 `tabPosition` 重命名为 `placement`
- 变更：Tab 组件 `forceRender` 重命名为 `renderOnHide`
- 变更：Tab 组件 `remove` 事件参数由 `(name: string)` 更为 `(options: { value: tabValue; index: number; e: MouseEvent })`
- 新增：Tab 组件 `change` 事件参数类型由 `string` 更为 `string | number`，即 `TabValue`
- 新增：Tab 组件 `add` 事件新增参数 `e: MouseEvent`
- 新增：TabPanel 组件新增事件 `remove`，参数为 `(options: { value: tabValue; e: MouseEvent })`
- 新增：TabPanel 组件新增 Props API `default` 和 `panel`，均用于渲染面板内容， API 用法示例 
  `<t-tab-panel panel={(h) => '这是面板内容'}>` 或者 `<t-tab-panel default={(h) => '这是面板内容'}>`
