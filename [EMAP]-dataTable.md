
***
#EMAP dataTable

Tags: jqx emap

[TOC]

##概述
对接EMAP的表格渲染组件。

##示例demo

####html
```html
<div id="tableContainer"></div>
```
####js
```javascript
//插件选项设置
var options = {
    url: url,//必须
    params: params,//必须
    datamodel: datamodel,//必须
    action: 'T_PXXX_XSJBXX_QUERY',//必须
    method: 'POST',//可选，默认'POST'
    pageable: true,//可选，默认true
    customColumns: [
        {colIndex: 0, type: 'checkbox'},//序号从0开始
        {colField: 'XSBH', type: 'link'}//colField 表示列字段
    ]
};
$('#tableContainer').emapdatatable(options);
```

##API

####Properties

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---    | ---   | ---   | ---     | ---   |
| url | 请求表格数据的后台接口 | String | -- | [必须] |
| params | 请求参数 | Object | {} | [必须] |
| datamodel   | 需要展示的表格列字段 | Array | -- | [必须] 一般为emap返回的数据模型|
| action | emap动作名 | String | -- | [必须] |
| 其他参数 | jqxDataTable组件其他参数 |-- | -- | [选填] 请参见jqxDataTable官方api|


####Events
    无

####Methods
#####reload

刷新表格数据

参数:
```
params
说明：刷新表格时需要传递的参数
类型：Object
默认值：{}
```

调用:
```javascript
$("#tableContainer").emapdatatable("reload", params);
```

#####checkedRecords

表格带checkbox时，可以调用该方法返回已经选中的记录

参数: 
无
    
调用:
```javascript
$("#formContainer").emapdatatable("checkedRecords");
```

返回:
```
checkedRecords 
说明：已经选中的记录
类型：Array
```




