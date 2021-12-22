author: @chaishi

date: 2021-2-18

#### 组件命名

`HeadMenu` 表示顶部导航
`Menu` 表示侧边栏导航
`SubMenu` 表示子导航
`MenuItem` 表示单个导航项

#### 顶部菜单 API 规范

- 变更：Menu 组件 `expand` 更名为 `expanded`
- 变更：Menu 组件 `multiple` 更名为 `expandMutex`
- 变更：Menu 组件 `mode` 更名为 `expandType`，可选值由 `accordion/popup` 更为 `normal/popup`
- 变更：移除非必要 API `collapsed-width`
- 变更：MenuItem 组件 `name` 更名为 `value`
- 变更：移除 `route`
- 新增: `router/to/href/replace/target` 等 API

