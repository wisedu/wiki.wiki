#EMAP  上传

Tags: emap

[TOC]
    
上传组件分为5部分：

+ 上传文件 emapFileUpload
+ 上传头像 emapFilePhoto
+ 上传单张图片 emapSingleImageUpload
+ 上传多张图片 emapImageUpload
+ 下载文件/图片 emapFileDownload

##上传文件

###demo
####html
```html
<div id="container"></div>
```
####js
```javascript
$('#container').emapFileUpload({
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

    --
    
####Methods

- **getFileToken**

获取文件上传的token
参数：

    --
调用 :
```javascript
$('#container').emapFileUpload('getFileToken');
```
返回：
String token

- **saveTempFile**

保存临时文件为正式文件，应当在其他保存操作前调用
参数：

    --
调用 :
```javascript
$('#container').emapFileUpload('saveTempFile');
```
返回：
请求的response

- **destroy**

销毁当前实例
参数：

    --
调用 :
```javascript
$('#container').emapFileUpload('destroy');
```
返回：

    --
    
- **getFileUrl**


返回token下已有的正式文件的url数组
参数：

    --
调用 :
```javascript
$('#container').emapFileUpload('getFileUrl');
```
返回：

包含token下所有文件信息的json
    

##上传头像

###demo
####html
```html
<div id="container"></div>
```
####js
```javascript
$('#container').emapFilePhoto({
    contextPath : contextPath,
    storeId : 'image',
    type: ['jpg', 'png', 'bmp'],
    size: 2048
});
```

###API
####Properties

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---   | ---   | ---   | ---     | ---   |
| contextPath  | emap上下文路径 | --- | ---     | ---   |
| storeId | emap storeId | ---  | image  | ---   |
| type | 上传文件类型要求 | Array  | ['jpg', 'png', 'bmp']  | ---   |
| size | 上传文件大小要求 | Int  | 2048  | 单位KB |
| token | 上传文件的token | String | ---    | （可选）编辑时传入，则显示token下的头像，不传则新建token |
| submit | 提交文件的回调 | callback | --     | 默认参数 event ,data |
| done | 文件上传成功的回调 | callback | --     | 默认参数 event ,data |
| fail | 上传失败的回调 | callback | --     | 默认参数 event ,data |
|--    | --   | --   | --     | -- |

####Event

    --
    
####Methods

- **getFileToken**

获取上传的头像的token
参数：

    --
调用 :
```javascript
$('#container').emapFilePhoto('getFileToken');
```
返回：
url



- **saveTempFile**

保存临时文件为正式文件，应当在其他保存操作前调用
参数：

    --
调用 :
```javascript
$('#container').emapFilePhoto('saveTempFile');
```
返回：
请求的response

- destroy

销毁当前实例
参数：

    --
调用 :
```javascript
$('#container').emapFilePhoto('destroy');
```
返回：

    --
    
##上传单张图片/ 上传多张图片

###demo
####html
```html
<div id="container"></div>
```
####js
```javascript
// 单张图片
$('#container').emapSingleImageUpload({
    contextPath : contextPath,
    type: ['jpg', 'png', 'bmp'],
    size: 2048,
    height : 150,
    width : 150
});

// 多张图片
$('#container').emapImageUpload({
    contextPath : contextPath,
    type: ['jpg', 'png', 'bmp'],
    size: 2048,
    limit: 2,
    height : 150,
    width : 150
});
```

###API
####Properties
emapSingleImageUpload

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---   | ---   | ---   | ---     | ---   |
| contextPath  | emap上下文路径 | --- | ---     | ---   |
| storeId | emap storeId | ---  | image  | ---   |
| type | 上传文件类型要求 | Array  | ['jpg', 'png', 'bmp']  | ---   |
| size | 上传文件大小要求 | Int  | 2048  | 单位KB |
| width | 展示图片的宽度 | Int  | 200 | --- |
| height | 展示图片的高度 | Int  | 150 | --- |
| token | 上传文件的token | String | ---    | （可选）编辑时传入，则显示token下的图片，不传则新建token |
| submit | 提交文件的回调 | callback | --     | 默认参数 event ,data |
| done | 文件上传成功的回调 | callback | --     | 默认参数 event ,data |
| fail | 上传失败的回调 | callback | --     | 默认参数 event ,data |
|--    | --   | --   | --     | -- |


emapImageUpload

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---   | ---   | ---   | ---     | ---   |
| contextPath  | emap上下文路径 | --- | ---     | ---   |
| storeId | emap storeId | ---  | image  | ---   |
| limit | 上传数量限制 | Int  | ---  | ---   |
| multiple | 是否允许上传控件的多选 | Boolean  | false | ---   |
| type | 上传文件类型要求 | Array  | ['jpg', 'png', 'bmp']  | ---   |
| size | 上传文件大小要求 | Int  | 2048  | 单位KB |
| width | 展示图片的宽度 | Int  | 200 | --- |
| height | 展示图片的高度 | Int  | 150 | --- |
| token | 上传文件的token | String | ---    | （可选）编辑时传入，则显示token下的图片，不传则新建token |
| submit | 提交文件的回调 | callback | --     | 默认参数 event ,data |
| done | 文件上传成功的回调 | callback | --     | 默认参数 event ,data |
| fail | 上传失败的回调 | callback | --     | 默认参数 event ,data |
|--    | --   | --   | --     | -- |

####Event

    --
    
####Methods

- **getFileToken**

获取上传的图片的token
参数：

    --
调用 :
```javascript
$('#container').emapSingleImageUpload('getFileToken');
```
返回：
url

- **getFileUrl**

获取token下已有的正式文件数组

- **saveTempFile**

将token下的临时文件保存为正式文件，需要在其他保存操作前调用

- **destroy**

 销毁当前实例
 
 
##下载文件/图片 

###demo
####html
```html
<div id="container"></div>
```
####js
```javascript
// 多张图片
$('#container').emapFileDownload({
    contextPath : contextPath,
    mode : 'file',
    token : '1234567890'
});
```

###API
####Properties

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---   | ---   | ---   | ---     | ---   |
| contextPath  | emap上下文路径 | --- | ---     | ---   |
| mode | 文件模式 | String | file | 可选值 file image |
| width | 展示图片的宽度 | Int  | 200 | 只在mode为image时生效 |
| height | 展示图片的高度 | Int  | 150 | 只在mode为image时生效 |
| token | 上传文件的token | String | ---    | 必填 |
|--    | --   | --   | --     | -- |
