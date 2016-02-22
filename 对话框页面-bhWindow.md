***
#对话框页面 bhWindow

Tags: jqx bh

[TOC]

##概述
options可识别的字段有{title,content,callback，buttons,width,height}

**注意callback是在未传buttons时，点默认的高亮按钮时执行的回调函数，一旦传了buttons，即失效。**

##示例demo

####js 打开弹出页面
不重新定义按钮，按规范默认显示一个完成按钮(成功按钮样式)，在callback中传入，点完成按钮时执行的回调函数
```javascript

BH_UTILS.bhWindow({
                title:'这是一条提示成功的提醒',
                content:'充满追求完美和誓不罢休的激情。',
                callback:function(){
                    alert('按钮的回调函数');
                }
            });
```

####js 打开warning弹出框，并重新定义按钮
```javascript
BH_UTILS.bhWindow({
                title:'这是一条警告信息',
                content:'请确定你所填报的表单已经填写完整，并且无需修改。否则在你提交之后，系统将记录在案，您将永久性的无法修改该表单。请慎重操作      请确定你所填报的表单已经填写完整，并且无需修改。否则在你提交之后，系统将记录在案，您将永久性的无法修改该表单。请慎重操作。',
                buttons:[{text:'确认',className:'bh-btn-warning',callback:function(){alert("点击了警告框的按钮");}},{text:'取消',className:'bh-btn-default'}]
            });
```


##API

####Properties

| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---    | ---   | ---   | ---     | ---   |
| iconType | 图标类型 | String | '' | 目前支持三个值，success/warning/danger |
| title | 标题 | String | '' | 对话框显示的标题 |
| content | 正文 | String | '' | 对话框显示的正文 |
| className | 样式名 | String | '' | 可以给对话框加的自定义类 |
| width | 宽度 | Number | 464 | 对话框默认的宽度 |
| height | 高度 | Number | 330 | 对话框默认的高度 |
| buttons | 按钮集 | Array | [{text: '确定', className: 'bh-btn-primary', callback: null}] | 对话框中展示的按钮集 |


--
```