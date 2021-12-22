author: @chaishi

date: 2021-2-18

- 变更：`fileList` 更名为 `files`
- 变更：`showFileList` 和 `listType` 移除，使用 `theme` 控制组件风格
- 变更：`transformFile` 更名为 `format`
- 变更：事件 `preview` 参数调整为 `(options: { file: UploadFile; e: MouseEvent })`
- 变更：UploadFile 对象属性更新，具体属性查看官网 API 文档
- 变更：暂时移除非必要 API `customRequest`
- `beforeUpload` 返回值新增 `Promise<boolean>` 类型，用于进行异步处理
  代码里的处理 `if (returnValue instanceof Promise> {处理 Promise} else {处理非promise}`
- 变更：progress 和 fail 事件参数更新，具体参看官网 API 文档