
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
    pk: "WID",
    url: url,//url和pagePath二选一
    //pagePath: pagePath,
    params: params,//必须
    datamodel: datamodel,//必须 需要展示的数据列
    action: 'TABLE',//必须
    method: 'GET',//可选，默认'POST'//对接后台接口时请改为POST
    pageable: true,//可选，默认true,
    schema: false, // 是否开启 记忆 自定义列， 如果开启，则contextPath必填
    contextPath: '', //url
    customColumns: [//数组项如果有colIndex字段，则必须按照该字段从小到大顺序排列
        { colIndex: 0, type: 'checkbox' },//序号从0开始
        { colField: 'XSBH', type: 'link' },
        {
            colIndex: 'last', 
            type: 'tpl', 
            column: {
                text: '操作',
                cellsRenderer: function(row, column, value, rowData){
                    return '<button>编辑</button>';
                }
            }
        }
    ],
    sortable: true
};
$('#tableContainer').emapdatatable(options);
```

##API

####Properties

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---    | ---   | ---   | ---     | ---   |
| pk | 数据主键字段 | String | WID | [选填] |
| url | 请求表格数据的后台接口 | String | -- | url和pagePath二选一必填 |
| pagePath | 请求表格数据页面地址 | String | -- | url和pagePath二选一必填 |
| params | 请求参数 | Object | {} | [必须] |
| datamodel   | 需要展示的表格列字段 | Array | -- | [必须] 一般为emap返回的数据模型|
| action | emap动作名 | String | -- | [必须] |
| customColumns | 自定义表格列 | Array | -- | [选填] colIndex:该自定义位于表格第几列，从0开始，最后一列可以设置‘last’；  colField: 自定义列作用的列模型字段； type: 自定义列类型，支持checkbox，link，tpl。chekcbox不可定义colField参数，如果定义了colIndex，则customColumns数组必须按照colIndex值由小到大排序|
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

##### selectColumnsExport (params)  
选择列，并导出数据

params

>
{  
        root：'/emap'   
        app：调用导出的应用名称，必填  
	module：调用导出的模块名，必填   
	page：调用导出的页面，必填  
	action：调用导出的动作，必填  
	analyse：自定义的导出过程分析服务，实现IImportAnalyse，选填  
	write：自定义的导出写文件服务，实现IExportWrite，选填  
        filename：自定义的导出文件名，选填   
}

### export(params) 
导出数据 
>  
{  
        root：'/emap'   ，// /[root]/sys/emapcomponent/imexport/export.do   
        app：调用导出的应用名称，必填  
	module：调用导出的模块名，必填   
	page：调用导出的页面，必填  
	action：调用导出的动作，必填
        colnames: 导出列 ,逗号分隔，大写
	analyse：自定义的导出过程分析服务，实现IImportAnalyse，选填  
	write：自定义的导出写文件服务，实现IExportWrite，选填  
        filename：自定义的导出文件名，选填   
}



