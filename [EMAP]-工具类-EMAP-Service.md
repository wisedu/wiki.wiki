
***
#EMAP Service

Tags: jqx emap

[TOC]

##概述
DX_EMAP_SERV 命名空间下，一组针对EMAP数据访问的工具类

##示例demo

####js 调用方式
```javascript
//获取字典表数据
var tree_data = DX_EMAP_SERV.getCode(DX_CONFIG.TREE_DATA_URL);

//获取表数据
var table_data = DX_EMAP_SERV.getData(DX_CONFIG.PAGE_URL, "ActionID", QUERY_PARAMS);

//获取动作模型配置
var TYPE = "form";//grid
var model = DX_EMAP_SERV.getModel(DX_CONFIG.PAGE_URL, "ActionID", TYPE);

//获取页面模型
var page_meta = DX_EMAP_SERV.getPageMeta(DX_CONFIG.PAGE_URL);
```

##API

####Methods
#####getCode


参数:
```
url：访问地址
```

调用:
```javascript
var tree_data = DX_EMAP_SERV.getCode(DX_CONFIG.TREE_DATA_URL);
```
根据模型类型，有两种返回结构:
```javascript
//普通字典表
[{
    "id":"DB", 
    "name":"DB"
},{
    "id":"WebService", 
    "name":"WebService"
},{
    "id":"XML", 
    "name":"XML"
},{
    "id":"TDTMTX", 
    "name":"特定提醒条目"
},{
    "id":"JSON", 
    "name":"JSON"
},{
    "id":"NONE", 
    "name":"无"
}]

//树形字典表
[{
    "id": "1",
    "name": "党群组织",
    "pId": "",
    "isParent": 1
}, {
    "id": "000010",
    "name": "党群组织\/工会",
    "pId": "1",
    "isParent": 0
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