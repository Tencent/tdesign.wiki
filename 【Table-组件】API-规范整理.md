author: @chaishi

date: 2021-01-08

TDesign Table 有三大类：BaseTable / PrimaryTable / EnhancedTable ，默认 Table 为 API 最全的。分别包含哪些功能可以在 ** API 文档 table/examples/table/api.md ** 中查看

`done`

- 移除 BaseTable 组件非必要参数 `width` @daizhan 
- 新增：BaseTableCol 中 `col.className` 类型扩展为 `ClassName | (context: { type: 'th' | 'td' , col, colIndex, row, rowIndex}) => ClassName` @caesardai 
- 变更：PrimaryTable 中，`expandedRowRender` 更名为 `expandedRow`， 参数 `record` 更为 `row`，但是 `record` 先保留不删除，用于过渡 @daizhan
- 变更：PrimaryTable 中，`checkboxProps` 更名为 `checkProps`，数据类型为 `RadioProps | CheckboxProps | (({ row, rowIndex }) => RadioProps | CheckboxProps)` @daizhan
- 新增： `maxHeight` @daizhan 
- 变更：BaseTable 中 `rowClassName` 参数由 (rowKey, row) 变为 ({ row: RowData; rowIndex: number }) @daizhan

---

**自定义单元格和表头** @zhaodanchun 已完成，待发布

-  变更：移除 BaseTableCol 中 `scopedSlots: { col, title }`，更为使用 `cell/title` 定义插槽名称
-  新增：BaseTableCol 中 新增 `title: string | TNode<{col, colIndex}>`，用于自定义表头
-  新增：BaseTableCol 中 新增 `cell: string | TNode<{row, col, rowIndex, colIndex}>`，用于自定义单元格
-  优化变更：BaseTableCol 中 `render: Function` 更为 `render: ({ row, col, rowIndex, colIndex, type: 'cell' | 'title' }) => VNode`，用于自定义表头或单元格

---

**排序** @realyuyanan 
-  新增：当前 PrimaryTable 新增`sort: SortInfo | Array<SortInfo>`，具体类型 `SortInfo { sortKey: string; sortDesc: boolean }`
-  新增：PrimaryTable 新增 `multipleSort`: 是否支持多字段排序
-  变更：PrimaryTable`sortChange` 参数变化 `sortChange(sort: SortInfo | Array<SortInfo>, context)` 具体查看 **API 文档 table/examples/table/api.md)**



