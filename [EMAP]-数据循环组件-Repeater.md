
***
#EMAP Repeater

Tags: jqx emap

[TOC]

##概述
接收EMAP数据格式，进行数据循环。

##示例demo

####html
```html
<div id="repeater"></div>
```
####使用方式
```javascript
$("#repeater").emapRepeater({
    align:'horizontal', 
    url : DX_CONFIG.LIST_DATA, 
    render : function(itemDOM, data) {
        $(itemDOM).append("<label>" + data.name + "</label>");
    });
}});

```


##API

####Properties

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---    | ---   | ---   | ---     | ---   |
| align | 对齐方式 | horizontal/vertical | -- | -- |
| url | 异步数据源地址 | String | -- | 从EMAP动作中获取 |
| params | 异步调用参数 | Object | -- | -- |
| render | 渲染函数 | Function | -- | 返回参数：itemDOM, data |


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
$("#formContainer").emapRepeater("getValue");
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
$("#formContainer").emapRepeater("setValue", value);
```

返回:
```
--
```