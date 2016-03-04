
***
#EMAP RuleSetting 条件筛选

Tags: jqx emap

[TOC]

##概述
对接EMAP的条件筛选组件。

##示例demo

####html
```html
<div id="Container"></div>
```
####js
```javascript
var searchData = WIS_EMAP_SERV.getModel(MOCK_CONFIG.ADVANCED_SEARCH, MOCK_CONFIG.ACTION_ID_SEARCH, "search");
$('#Container').emapRuleSetting({
    data: searchData
});
```

##API

####Properties

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---    | ---   | ---   | ---     | ---   |


####Events
    --

####Methods
- **getValue**

获取筛选条件数据,返回序列化的表单每个字段的数据

参数:
```
--
```

调用:
```javascript
$("#Container").emapRuleSetting("getValue");
```
返回:
```javascript
[{"name":"XBDM","value":"0","builder":"include","linkOpt":"AND"}]
```




