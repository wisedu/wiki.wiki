#EMAP  上传 核心模块

Tags: emap

[TOC]
    


##emapUploadCore

###demo
####html
```html
<div id="container"></div>
```
####js
```javascript
$('#container').emapUploadCore({
    contextPath : contextPath,
    storeId : 'file',
    type : ['doc', 'docx'],
    size : 2048
});
```

###API
####Properties

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---   | ---   | ---   | ---     | ---   |
| contextPath  | emap上下文路径 | --- | ---     | ---   |
| storeId | emap storeId | ---  | file  | ---   |
| type | 上传文件类型要求 | Array  | ---     | ---   |
| size | 上传文件大小要求 | Int  | ---     | 单位KB |
| multiple | 上传空间是否可多选 | Boolean  | false | ---   |
| token | 上传文件的token | String | ---    | （可选）编辑时传入，不传则新建token |
| limit | 文件上传个数限制 | Int | --     | -- |
| add | 添加文件的回调 | callback | --     | -- |
| submit | 提交文件的回调 | callback | --     | -- |
| done | 文件上传成功的回调 | callback | --     | -- |
| fail | 上传失败的回调 | callback | --     | -- |
|--    | --   | --   | --     | -- |

####Event

- **bh.file.upload.done**
 
文件上传成功事件，参数data为文件信息
    
####Methods

- **getFileToken**

获取文件上传的token
参数：

    --
调用 :
```javascript
$('#container').emapUploadCore('getFileToken');
```
返回：
String token

- **getFileUrl**
返回token下已有的正式文件的url数组

```javascript
$('#container').emapUploadCore('getFileUrl');
```

- **deleteArrAdd**
将正式文件id添加到待删除数组中

```javascript
$('#container').emapUploadCore('deleteArrAdd', id);
```

- **deleteArrRemove**
将正式文件id从待删除数组中删除

```javascript
$('#container').emapUploadCore('deleteArrRemove', id);
```

- **deleteFormalFile**
根据id 删除正式文件，若id为空，则删除 插件待删除数组中所有的正式文件

```javascript
$('#container').emapUploadCore('deleteFormalFile', id);
```

- **deleteTempFile**
删除临时文件
params为对象包含url, fileId, 和done,  分别为文件删除的请求地址，文件id 和 删除后的回调

```javascript
$('#container').emapUploadCore('deleteTempFile', {
    url: "xxx",
    fileId: "123",
    done: function(data){}
});
```

- **deleteFileByToken**
删除token下所有正式文件

```javascript
$('#container').emapUploadCore('deleteFileByToken');
```

- **reload**
刷新token

```javascript
$('#container').emapUploadCore('reload');
```



- **saveTempFile**

保存临时文件为正式文件，应当在其他保存操作前调用
参数：

    --
调用 :
```javascript
$('#container').emapUploadCore('saveTempFile');
```
返回：
请求的response

- **destroy**

销毁当前实例
参数：

    --
调用 :
```javascript
$('#container').emapUploadCore('destroy');
```
返回：

    --
    

    

