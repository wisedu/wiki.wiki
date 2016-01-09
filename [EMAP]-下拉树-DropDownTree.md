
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
| checkboxes | 单选框 | Boolean | -- | -- |
| url | 异步数据源地址 | String | -- | 一般从EMAP字典表模型配置中得到 |
| params | 异步调用参数 | Object | -- | -- |
| datas | 同步树，数据 | Array | [] | 树型结构[{id:"",name:"",pId:""}] |


####Events
    --

####Methods
#####getValue


参数:
```
--
```

调用:
```javascript
$("#dropdownTree").emapDropdownTree().data("values");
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


