
***
#EMAP DropDownTree

Tags: jqx emap

[TOC]

##概述
对接EMAP的下拉树组件，包含同步 和 异步 两种调用方式。

##示例demo

####html
```html
<div id="dropdownTree"></div>
```
####js 同步树调用方式
```javascript
var tree_data = DX_EMAP_SERV.getCode(DX_CONFIG.TREE_DATA);

$("#dropdownTree").emapDropdownTree({
    checkboxes:true,
    datas: tree_data
});
```

####js 异步树调用方式
```javascript
$("#dropdownTree").emapDropdownTree({
    checkboxes:true,
    url: DX_CONFIG.ASYNC_TREE_DATA,
    params:{}
});
```

##API

####Properties

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---    | ---   | ---   | ---     | ---   |
| root | emap上下文路径 | String | -- | -- |
| data | 表单字段数据pageMeta | Object | -- | 一般由 `getModel()` 得到 |
| readonly   | 是否为只读表单 | Boolean | false | -- |
| rows | 渲染表单的列数 | Int | 2 | 只能为（1，2，3） |


####Events
    --

####Methods
#####getValue

获取表单数据,返回序列化的表单每个字段的数据

参数:
```
--
```

调用:
```javascript
$("#formContainer").emapForm("getValue");
```
返回:
```javascript
{
    "name01" : "value01",
    "name02" : "value02",
    "name03" : "value03",
    "name04" : "value04",
    ...
}
```

#####setValue

给表单的指定字段赋值

参数: 

json的 `key` 为表单字段的 `name`,  `value`为表单字段的值。
```javascript
var value = {
    "name01" : "value01",
    "name02" : "value02",
    "name03" : "value03",
    "name04" : "value04",
...
};
```
    

调用:
```javascript
$("#formContainer").emapForm("setValue", value);
```

返回:
```
--
```



