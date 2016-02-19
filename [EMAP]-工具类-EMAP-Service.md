
***
#EMAP Service

Tags: jqx emap

[TOC]

##概述
WIS_EMAP_SERV 命名空间下，一组针对EMAP数据访问的工具类

##示例demo

####js 调用方式
```javascript
//直接可被访问的URL地址
DX_CONFIG.TREE_DATA_URL = "/doc/abc/aaa.do"

//获取字典表数据
var tree_data = WIS_EMAP_SERV.getCode(DX_CONFIG.TREE_DATA_URL);

//构建字典表查询参数
var code_param = WIS_EMAP_SERV.buildCodeSearchParam("XSBH","3011222");



//只需要以页面包括模块在内的地址
DX_CONFIG.PAGE_URL = "modules*student/apply.do";

//获取表数据
var table_data = WIS_EMAP_SERV.getData(DX_CONFIG.PAGE_URL, "ActionID", QUERY_PARAMS);

//获取动作模型配置
var TYPE = "form";//grid
var model = WIS_EMAP_SERV.getModel(DX_CONFIG.PAGE_URL, "ActionID", TYPE);

//获取查询模型配置
var search_model = WIS_EMAP_SERV.getSearchModel(DX_CONFIG.PAGE_URL, "ActionID");

//获取页面模型
var page_meta = WIS_EMAP_SERV.getPageMeta(DX_CONFIG.PAGE_URL);
```

##API

####getCode


参数:
```
1. url：访问地址。如：/ssxtweb/code/2eac9654-d335-4449-9ab0-42a32a3a0fda.do
```

调用:
```javascript
var tree_data = WIS_EMAP_SERV.getCode(DX_CONFIG.TREE_DATA_URL);
```
根据模型类型，有两种返回结构:
```json
//普通字典表
[{
    "id":"DB", 
    "name":"DB"
},{
    "id":"WebService", 
    "name":"WebService"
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

####buildCodeSearchParam

构建字典表查询参数

参数：

1. name：过滤字段名
1. value：过滤字段值


调用:
```javascript
$('#jqxDropDownList').on('change', function (event)
{     
    var args = event.args;
    if (args) {
        // index represents the item's index.                      
        var index = args.index;
        var item = args.item;
        // get item's label and value.
        var label = item.label;
        var value = item.value;
        var code_param = WIS_EMAP_SERV.buildCodeSearchParam("XSBH",value);
        $("#dropdown1").data("jsonparam", code_param);
        $("#dropdown1").jqxDropDownList('source').dataBind();
    } 
});
```


####getData

获取表数据

参数: 

```
1. pagePath：访问地址。如：ssrcglapp/*default/xqglywh/V_SS_ZS_XQGLY_QUERY.do
1. actionID：动作编号。
1. QUERY_PARAMS：查询参数。如：{pageSize:15, pageNumber:1}

```
    

调用:
```javascript
var table_data = WIS_EMAP_SERV.getData(DX_CONFIG.PAGE_URL, "ActionID", QUERY_PARAMS);
```

返回:
```json
[{
    "WID": "4224426d287d4ec68a1ba60d39a9b5d5",
    "XX": "1",
    "LXDH": "11111111111",
    "ZC": null,
    "SHZT": 0,
    "XM": "1",
    "SFCY": null,
    "NL": null,
    "ZW": null,
    "DZYX": "e@e.e",
    "SHZT_DISPLAY": "审核中",
    "HDBH": "1430460f87dd4940855d99aca51b714d",
    "SFCY_DISPLAY": "",
    "BM": null
}, {
    "WID": "1d3432d91b2d48bc978e5997c37e1425",
    "XX": "2",
    "LXDH": "11111111111",
    "ZC": null,
    "SHZT": 0,
    "XM": "2",
    "SFCY": null,
    "NL": null,
    "ZW": null,
    "DZYX": "e@e.e",
    "SHZT_DISPLAY": "审核中",
    "HDBH": "1430460f87dd4940855d99aca51b714d",
    "SFCY_DISPLAY": "",
    "BM": null
}]
```


####getModel

获取动作模型

参数: 

```
1. pagePath：访问地址。如：ssrcglapp/*default/xqglywh/V_SS_ZS_XQGLY_QUERY.do
1. actionID：动作编号。
1. TYPE：用途，针对不同用途获取模型定义，可选项：form / grid
```
    

调用:
```javascript
var table_data = WIS_EMAP_SERV.getModel(DX_CONFIG.PAGE_URL, "ActionID", TYPE);
```

返回:
```json
[{
    "name": "WIDs",
    "dataType": "String",
    "caption": "WID",
    "dataSize": 40,
    "hidden": true
}, {
    "name": "HDBH",
    "dataType": "String",
    "caption": "活动编号",
    "grid.hidden": true,
    "rows" : 2,
    "dataSize": 40
}, {
    "name": "XM",
    "dataType": "String",
    "caption": "姓名",
    "quickSearch": true,
    "dataSize": 120
}, {
    "name": "XX",
    "dataType": "String",
    "caption": "学校",
    "xtype" : "select",
    "url" : "./mock/select.json",
    "quickSearch": true,
    "dataSize": 120
}]
```


####getSearchModel

获取查询模型

参数: 

```
1. pagePath：访问地址。如：ssrcglapp/*default/xqglywh/V_SS_ZS_XQGLY_QUERY.do
1. actionID：动作编号。
```
    

调用:
```javascript
var table_data = WIS_EMAP_SERV.getSearchModel(DX_CONFIG.PAGE_URL, "ActionID");
```

返回:
```
与getModel返回值相同
```


####getPageMeta

获取页面模型

参数: 

```
pagePath：访问地址。如：ssrcglapp/*default/xqglywh/V_SS_ZS_XQGLY_QUERY.do
```
    

调用:
```javascript
var page_meta = WIS_EMAP_SERV.getPageMeta(DX_CONFIG.PAGE_URL);
```

返回:
```json
{
    "datas": {},
    "models": [{
        "name": "jsfdhdsyme",
        "url": "jsfdhdgl\/jsfdhdsyme.do",
        "controls": [{
            "name": "HDBH",
            "dataType": "String",
            "caption": "活动编号"
        }, {
            "name": "ME",
            "dataType": "int",
            "caption": "剩余名额"
        }, {
            "name": "YBMRS",
            "dataType": "int",
            "caption": "已报名人数"
        }]
    }, {
        "name": "jsfdhdbm",
        "url": "jsfdhdgl\/jsfdhdbm.do",
        "controls": [{
            "name": "WIDs",
            "dataType": "String",
            "caption": "WID",
            "dataSize": 40,
            "hidden": true
        }, {
            "name": "HDBH",
            "dataType": "String",
            "caption": "活动编号",
            "grid.hidden": true,
            "rows" : 2,
            "dataSize": 40
        }]
    }]
}
```