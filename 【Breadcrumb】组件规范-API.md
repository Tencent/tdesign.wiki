author: @chaishi

date: 2021-01-22

- 变更：breadcrumb 移除 `size` 等 API
- 变更：breadcrumbItem 移除 `overlay`，业务方可通过自定义面包屑内容定义下拉内容
- 变更：更新 breadcrumbItem `to` 和 `router` 的类型定义 
 ```
 type Data = { [key: string]: string | string[] };
 to: Route { path?: string; name?: string; hash?: string; query?: Data; params?: Data }

 ```
 ```
 router: Record<string, any>
 ```
- 新增：breadcrumb 新增 `maxItemWidth`，用于控制单个面包屑宽度，超出则省略号显示，默认值为空
- 新增：breadcrumbItem 新增 `maxWidth`，最大宽度，超出后会以省略号形式呈现。优先级高于 Breadcrum 中的 maxItemWidth，默认值为空
- 新增：breadcrumbItem 新增 `disabled`，是否禁用当前项点击
- 新增：breadcrumbItem 新增 `href`，跳转链接
- 新增：breadcrumbItem 新增 `target`，链接或路由跳转方式

- 新增：breadcrumb 新增 `options` API，用于快捷输出面包屑单项
