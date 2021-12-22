author: @gnauhca

date: 2020-12-25

## 场景
例：select 中用到了 popup 组件，需满足用户定义 select 内部 popup 的需求

## 规范
API 命名规范：被使用组件名 + Props，如 popupProps

## 组件改动

select 组件已经实现 popupProps，其他类似组件需要关注：

- popconfirm 组件需要实现 popupProps
- tooltip 组件需要实现 popupProps
- table 组件需要实现 paginationProps
- ...
