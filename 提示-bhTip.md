***
#提示tip bhTip

Tags: bh

[TOC]

##概述
options可识别的字段有{content,state,iconClass,onClosed}

##示例demo

####js 默认情况下显示tip为success类型
```javascript
$.bhTip({
    content: '评价成功!',
    onClosed: function(){
        alert("hello~");
    }
});
```

####js 设置state值，显示评价失败提示
```javascript
$.bhTip({
    content: '评价失败!',
    state: 'danger',
    iconClass: 'icon-close'//如：图标class：icon-check
});
```

##API

####Properties

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---    | ---   | ---   | ---     | ---   |
| content | 正文 | String | '' | 提示的文字 |
| state | 状态 | String | 'success' | 提示类型规定为success/warning/danger其中一种 |
| iconClass | 字体图标的样式类 | String | '' | 具体图标样式根据设计而定，参见IconFont |
--
```