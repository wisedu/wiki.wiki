## demo

```javascript
WIS_EMAP_SERV.batchDownloadFiles({
  contextPath: "/test",
  tokens: ['aaa', 'bbb', 'ccc'],
  imageSize: "0",
  nameType: "0"
})
```

## options

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| --- | ---   | --- | --- | --- |
| contextPath | emap根路径 | String | -- | 必填 |
| tokens | 批量下载的token | Array/String | -- | 必填 |
| imageSize | 下载图片的尺寸 | String | "0" | "0"  原始尺寸<br> "1" 中等尺寸<br> "2" 小尺寸 |
| nameType | 下载文件的命名方式 | String | "0" | "0" 以文件id命名<br> "1" 以上传时配置的文件名命名 |
| zipName | 下载zip文件命名 | String | -- | 默认 token&token&··· |
| --- | ---   | --- | --- | --- |