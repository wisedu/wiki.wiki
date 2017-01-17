
***
#EMAP card

Tags: jqx emap

[TOC]

##概述
卡片渲染组件。

##示例demo

####html
```html
<div id="cardContainer"></div>
```
####js
```javascript
var cardTplView = '<div class="sc-panel-user-1 bh-m-8">' +
    '<div class="sc-panel-user-1-image">' +
    '    <img src="http://res.wisedu.com/scenes/public/images/demo/userPanel.jpg">' +
    '</div>' +
    '<div class="sc-panel-user-1-container bh-animate-all bh-animate-fast">' +
    '    <div class="sc-panel-user-1-description">' +
    '        <div class="sc-panel-user-1-header">' +
    '            <div class="sc-panel-user-1-title">{{XM}}</div>' +
    '            <div class="sc-panel-user-1-info">00021323 女 21岁</div>' +
    '        </div>' +
    '        <div class="sc-panel-user-1-category bh-mb-8">教育与心理学院 研究生</div>' +
    '        <div class="sc-panel-user-1-content">朱小如毕业于南京市第五中学，2012年考入南京艺术学院，传媒学院，数字媒体</div>' +
    '    </div>' +
    '</div>' +
'</div>';

//插件选项设置
var cardTplView = utils.loadCompiledPage('cardTpl');
var options = {
    pagePath: bs.api.pageModel,
    action: 'TABLE',
    template: cardTplView,

    pageMode: 'advanced', //选填
    pageSizeOptions: [12, 24, 48, 96],//选填
    pageSize: 12,//选填
    cardBeforeRender: function(row){},//选填
    cardAfterRender: function(){},//选填
    params: {}//选填
};
$('#cardContainer').emapCard(options);
```

##API

####Properties

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---    | ---   | ---   | ---     | ---   |
| pagePath | 请求表格数据页面地址 | String | -- | [必填] |
| action | emap动作名 | String | -- | [必须] |
| template| 卡片渲染模板 | String或模板对象 | -- | [必须] 可以是字符串，也可以是loadCompiledPage加载的模板 |
| pageMode | 分页模式 | String | -- | advanced和simple 默认为advanced |
| pageSizeOptions| 分页大小选项 | Array | -- | [选填] 默认值[12, 24, 48, 96] |
| cardBeforeRender | 每个卡片渲染前执行的回调 | Function | -- | [选填] 回调参数为每行的数据对象 |
| cardAfterRender | 卡片渲染结束执行的回调 | Function | -- | [选填] |
| params | 请求参数 | Object | {} | [必须] |

####Events
    无

####Methods
#####reload

刷新卡片数据

参数:
```
params
说明：刷新卡片时需要传递的参数
类型：Object
默认值：{}
```

调用:
```javascript
$("#cardContainer").emapCard("reload", params);
```

