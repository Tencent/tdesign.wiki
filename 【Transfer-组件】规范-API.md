author: @chaishi

date: 2021-1-31

变更点较多，请直接查看最新 API 文档，如有疑问请联系 @chaishi
定义：`TransferListType = 'source' | 'target'`

- 变更：`data` 数据类型更为 `{ label?: string; value?: TransferValue; disabled?: boolean }`
  `type TransferValue = string | number`
- 变更：`checkedValue` 更名为 `checked`
- 变更：`targetValue` 更名为 `value`
- 变更：`checkAll` 更名为 `showCheckAll`
- 变更：`directions` 更名为 `direction`
- 变更：`titles` 更名为 `title`
- 变更：`title` 类型由 `A | [A, A]`  更为 `[A, A] | TNode`，即仅支持数组和 TNode 传入，具体类型参考 API 文档
- 变更：`title` 默认值由 `['源列表', '目标列表']` 更为 `[]`
- 变更：`operations` 更名为 `operation`
- 变更：	`operation` 类型由 `A | [A, A]`  更为 `[A, A] | TNode`，即仅支持数组和 TNode 传入，具体类型参考 API 文档
- 变更：移除 API `content`
- 变更：`pagination` 数据类型移除 `TNode` 和 `boolean` ，更为 `PaginationProps | Array<PaginationProps>`
- 变更：`rowKey` 更为 `keys`，数据类型为 `{ value?: string; label?: string }`（和其他组件保持一致）
- 变更：`targetOrder` 更名为 `targetSort`
- 变更：`checkChange` 更名为 `checkedChange`，参数更为 `(options: { checked: Array<TransferValue>; sourceChecked: Array<TransferValue>; targetChecked: Array<TransferValue>; type: TransferListType })`
- 变更：`renderItem` 更名为 `transferItem`，数据类型由 `({transferItem:Object,index:Number,direction:source|target})` 更为 `{ data: DataOption; index: number; type: TransferListType}`（ direction 重命名为 type, 参数 transferItem 重命名为 data）
- 变更：事件 `scroll` 参数由 `(e, bottomDistance)` 更为 `(options: { e: Event; bottomDistance: number; type: TransferListType })`
- 新增：事件 `search` 输入框值变化 或 按下 Enter 键时触发，参数为 `(options: { query: string; type: TransferListType; trigger: 'input' | 'enter'; e: InputEvent })`
- 新增： 事件 `page-change` 分页发生变化时触发，参数为 `(options: { page: PageInfo; type: TransferListType })`
- 新增：`footer` 新增数据类型 `Array`，去除 `string` 类型
- 新增：`empty` 新增数据类型 `Array`