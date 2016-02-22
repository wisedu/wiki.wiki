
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

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---    | ---   | ---   | ---     | ---   |
| model | 表单类型 | String | 'horizontal' | 可选值：<br>'horizontal' 水平表单，适用于较宽的场景<br> 'vertical' 竖直表单，适用于较窄的场景，如 侧边栏、弹框等
| root | emap上下文路径 | String | -- | -- |
| data | 表单字段数据pageMeta | Object | -- | 一般由 `getModel()` 得到 |
| readonly   | 是否为只读表单 | Boolean | false | -- |
| cols | 渲染表单的列数 | Int | 3 | 只能为（1，2，3）,只在只读表单中生效 |
| size | 表单控件的尺寸 | String | -- | 只针对可编辑的L型表单生效，可选值为'M' 'S' 'L'（目前暂未实现） |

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

- **saveUpload**

将表单上传组件内的临时文件保存为正式文件（在表单提交前调用）

参数: 

    --    

调用:
```javascript
$("#formContainer").emapForm("saveUpload");
```

返回:
```
--
```

- **showItem**

显示表单内的指定字段

参数: 

    表单name的字符串或数组   

调用:
```javascript
var name = 'XXXX';
$("#formContainer").emapForm("showItem", name);
```

返回:
```
--
```

- **hideItem**

隐藏表单内的指定字段

参数: 

    表单name的字符串或数组   

调用:
```javascript
var name = 'XXXX';
$("#formContainer").emapForm("hideItem", name);
```

返回:
```
--
```

- **destroy**

销毁表单实例

参数: 

    --  

调用:
```javascript
$("#formContainer").emapForm("destroy");
```

返回:
```
--
```





