# EMAP 富文本编辑器

## 依赖项

```html
<link rel="stylesheet" href="http://res.wisedu.com/bower_components/summernote-0.8.1/dist/summernote-bs3.min.css">
<link rel="stylesheet" href="http://res.wisedu.com/bower_components/summernote-0.8.1/dist/summernote.css">

<script src="http://res.wisedu.com/bower_components/bootstrap/dist/js/bootstrap.min.js"></script>
<script src="http://res.wisedu.com/bower_components/summernote-0.8.1/dist/summernote.js"></script>
```


Tags： emap

##demo
```javascript
$('#container').emapEditor({
  contextPath: contextPath
});
```
##API

### properties
| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---   | ---   | ---   | ---     | ---   |
| contextPath | emap根路径 | -- | -- | -- |
| fullFilePath | 是否将上传的图片和文件以绝对路径保存 | Boolean | false | 默认为相对路径 |
|--    | --   | --   | --     | -- |

其他配置参数和事件同 [summernote](http://summernote.org/deep-dive/#disable-shortcuts)


### methods

- getValue
获取当前的内容

```javascript
$('#container').emapEditor('getValue');
```

- setValue
赋值

```javascript
$('#container').emapEditor('getValue','xxxxxx');
```

- clear
清空

```javascript
$('#container').emapEditor('clear');
```
- disable
- enabled
- isEmpty
- destroy