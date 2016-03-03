***
#对话框页面 bhWindow

Tags: jqx bh

[TOC]

##概述
options可识别的字段有{title,content,callback，buttons,width,height}

**注意callback是在未传buttons时，点默认的高亮按钮时执行的回调函数，一旦传了buttons，即失效。**

##示例demo

####js 打开弹出页面
不重新定义按钮，按规范默认显示 确认 和 取消 两个按钮，在callback中传入，点完成按钮时执行的回调函数
```javascript

BH_UTILS.bhWindow('内容','标题', null, null,
  function(){
    alert('按钮的回调函数');
  }
});
```

####js 打开warning弹出框，并重新定义按钮
```javascript
BH_UTILS.bhWindow($("#AddDailog"), 
    "标题", 
    buttons:[
        {text:'确认',className:'bh-btn-warning',callback:function(){
            alert("点击了确认按钮");
            return false; //可以阻止弹窗关闭
        }},
        {text:'取消',className:'bh-btn-default'}
    ]
});
```


##API

####Properties

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---    | ---   | ---   | ---     | ---   |
| content | 正文 | String | '' | 对话框显示的正文 |
| title | 标题 | String | '' | 对话框显示的标题 |
| buttons | 按钮集 | Array | [{text: '确定', className: 'bh-btn-primary', callback: null}] | 对话框中展示的按钮集 |
| params | 弹窗参数 | Object | '' | 参见jqwidgets jqxwindow的帮助说明 |
| callback | 默认确定按钮的回调事件| Function | '' |  |
--
```