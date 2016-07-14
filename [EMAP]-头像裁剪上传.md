# 头像裁剪组件

**emap头像裁剪依赖第三方裁剪插件，在使用时需要先引入**
```javascript
<script src="http://res.wisedu.com/bower_components/cropper/cropper.min.js"></script>
```

##demo

```javascript
$('#container'),emapAvatarUpload({
    width: 100,
    ratio: 295/413,
    onSubmit: function(token){
        console.log(token)
    }
});
```

##options

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---    | ---   | ---   | ---     | ---   |
| width | 头像容器宽度 | Int | 100 | --- |
| actualWidth | 头像的实际尺寸 | Int | -- | 可选 |
| ratio | 头像宽高比 | Num | 1 | --- |
| token | token | String | --- | 已有头像传入 |
| storeId | storeId | String | image | --- |
| contextPath | 根路径 | String | /emap | --- |
| defaultAvatar | 默认头像路径 | url | --- | 上传新头像时必填 |
| type | 上传文件类型要求 | Array  | ---     | ---   |
| size | 上传文件大小要求 | Int  | ---     | 单位KB |
| onSubmit | 提交的回调 | func | --- | 默认参数token, ** 未上传时token为undefined ** |

