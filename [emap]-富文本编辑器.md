# EMAP 高级搜索

Tags： emap

##demo
```javascript
$('#container').emapEditor({
  contextPath: contextPath
})
});
```
##API

### properties
| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---   | ---   | ---   | ---     | ---   |
| contextPath | emap根路径 | -- | -- | -- |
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