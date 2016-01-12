
***
#EMAP Service

Tags: jqx emap

[TOC]

##概述
DX_EMAP_SERV 命名空间下，一组针对EMAP数据访问的工具类

##示例demo

####js 同步树调用方式
```javascript
//获取字典表数据
var tree_data = DX_EMAP_SERV.getCode(DX_CONFIG.TREE_DATA_URL);

//获取页面模型配置
var TYPE = "form";//grid
var page_meta = DX_EMAP_SERV.getModel(DX_CONFIG.PAGE_URL, "ActionID", TYPE);

//获取表数据
var table_data = DX_EMAP_SERV.getData(DX_CONFIG.PAGE_URL, "ActionID", QUERY_PARAMS);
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
#####getModel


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
[{
    "label" : "label01",
    "value" : "value01"
}]
```

#####setValue

给下拉树赋值

参数: 

json的 `key` 为表单字段的 `name`,  `value`为表单字段的值。
```javascript
var value = {
    "value" : "value01",
    "display" : "中文值01"
};
```
    

调用:
```javascript
$("#formContainer").emapDropdownTree("setValue", value);
```

返回:
```
--
```

