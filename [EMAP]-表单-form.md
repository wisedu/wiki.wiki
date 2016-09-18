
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
    data : datamodel
});
```

##API

####Properties

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---    | ---   | ---   | ---     | ---   |
| model | 表单类型 | String | 'h' | 可选值：<br>'h' 水平表单，适用于较宽的场景<br> 'v' 竖直表单，适用于较窄的场景，如 侧边栏、弹框等<br> 't' 表格形式的混排表单，类似于只读表单的样式
| root | emap上下文路径 | String | -- | **此参数在上传控件中使用** |
| data | 表单字段数据模型 | Object | -- | 一般由 `getModel()` 得到 |
| readonly   | 是否为只读表单 | Boolean | false | -- |
| cols | 渲染表单的列数 | Int | 3 | 只能为（1，2，3）,只在只读表单中生效 |
| size | 表单控件的尺寸 | String | -- | 只针对可编辑的L型表单生效，可选值为'M' 'S' 'L'（目前暂未实现） |
| validate |  是否开启表单校验 | Boolean | true | -- |
| renderByGroup | 是否按照分组进行表单的渲染 | Boolean | true | 只在模型中好有groupName字段时才生效 |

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

将表单上传组件内的临时文件保存为正式文件（**在表单提交前调用**）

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

- **saveUploadSync**
将表单上传组件内的临时文件保存为正式文件（**在表单提交前调用**）,此方法为异步过程，返回一个defer对象;


参数： 
  
    --
调用：
```javascript
  $("#formContainer").emapForm("saveUploadSync").done(function(res){
    // do some thing
    
    /**
    res 为数组， 数组元素为每个上传保存的回调数据，done方法只在所有上传都保存成功后触发
    **/
  })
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

- **disableItem**

将表单内的指定字段设置为只读

参数: 

    表单name的字符串或数组   

调用:
```javascript
var name = 'XXXX';
$("#formContainer").emapForm("disableItem", name);
```

返回:
```
--
```

- **enableItem**

将表单内的指定只读字段设置为可编辑

参数: 

    表单name的字符串或数组   

调用:
```javascript
var name = 'XXXX';
$("#formContainer").emapForm("enableItem", name);
```

返回:
```
--
```

- **clear**

清空表单内的所有字段的值

参数: 

    --

调用:
```javascript
var name = 'XXXX';
$("#formContainer").emapForm("clear");
```

返回:
```
--
```


- **reloadValidate**

 表单的校验重载，重新生成校验规则，其中 隐藏的字段和disable 的字段不做校验
 
 调用:
```javascript
$("#formContainer").emapForm("reloadValidate");
```

- **requireItem**

 为字段添加必填校验，同时添加字段label前面的必填项小红星
 
  调用:
```javascript
var name = 'XXXX'; // name 可以为数组
$("#formContainer").emapForm("requireItem"， name);
```

- **unRequireItem**

 取消表单字段的必填校验，同时字段label前面的必填项小红星也去掉
 
  调用:
```javascript
var name = 'XXXX'; // name 可以为数组
$("#formContainer").emapForm("requireItem"， name);
```

- **getModel**

获取表单模型

参数： 

- sort  可选 表示是否将模型数据按分组序列化 默认为 fasle

  调用:
```javascript
var name = 'XXXX'; // name 可以为数组
$("#formContainer").emapForm("getModel", false);  
```



