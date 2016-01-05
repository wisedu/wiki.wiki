
***
#EMAP form

Tags: jqx emap

[TOC]

##概述
对接EMAP的表单渲染组件。

##示例demo

####html
```html
<div id="formContainer"></div>
```
####js
```javascript
var datamodel = DX_EMAP_SERV.getModel(DX_CONFIG.REMINDER, "reminder", "form");

$("#formContainer").emapForm({
    root : contextPath,
    data : datamodel,
    readonly : false,
    rows : 2
});
```

##API

####Properties

<table>
<tr>
    <th>名称</th> <th>描述</th> <th>类型</th> <th>默认值</th> <th>备注</th>
</tr>
<tr>
    <td>root</td> <td>emap上下文路径</td> <td>String</td> <td>--</td> <td>--</td>
</tr>
<tr>
    <td>data</td> <td>表单字段数据pageMeta</td> <td>Object</td> <td>--</td> <td>一般由 `getModel()` 得到</td>
</tr>
<tr>
    <td>readonly</td> <td>表单是否可读</td> <td>Boolean</td> <td>false</td> <td>--</td>
</tr>
<tr>
    <td>root</td> <td>是否为只读表单</td> <td>Boolean</td> <td>false</td> <td>--</td>
</tr>
<tr>
    <td>rows</td> <td>渲染表单的列数</td> <td>Int</td> <td>2</td> <td>只能为（1，2，3）</td>
</tr>
</table>

####Events
    --

####Methods
- **getValue**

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

- **setValue**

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






