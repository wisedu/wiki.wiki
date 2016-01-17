***
#弹出框 bhDialog

Tags: jqx bh

[TOC]

##概述
按规范实现的对话框组件，其中封装了success,warning,danger三类常用的弹出框，引入必要的js和css后（http://res.wisedu.com/fe_components/bh_utils.js，http://res.wisedu.com/fe_components/jqwidget/bh.min.css），
调用BH_UTILS.bhDialogSuccess，BH_UTILS.bhDialogWarning，BH_UTILS.bhDialogDanger方法并传入options参数即可，options可识别的字段有{title,content,callback，buttons,width,height}

**注意callback是在未传buttons时，点默认的高亮按钮时执行的回调函数，一旦传了buttons，即失效。**

##示例demo

####js 打开success弹出框
不重新定义按钮，按规范默认显示一个完成按钮(成功按钮样式)，在callback中传入，点完成按钮时执行的回调函数
```javascript

BH_UTILS.bhDialogSuccess({
                title:'这是一条提示成功的提醒',
                content:'史蒂夫·乔布斯是一位极具创造力的企业家，史蒂夫·乔布斯有如过山车般精彩的人生和犀利激越的性格，充满追求完美和誓不罢休的激情，史蒂夫·乔布斯创造出个人电脑、动画电影、音乐、手机、平板电脑以及数字出版等6大产业的颠覆性变革。',
                callback:function(){
                    alert('按钮的回调函数');
                }
            });
```

####js 打开warning弹出框，并重新定义按钮
```javascript
BH_UTILS.bhDialogWarning({
                title:'这是一条警告信息',
                content:'请确定你所填报的表单已经填写完整，并且无需修改。否则在你提交之后，系统将记录在案，您将永久性的无法修改该表单。请慎重操作      请确定你所填报的表单已经填写完整，并且无需修改。否则在你提交之后，系统将记录在案，您将永久性的无法修改该表单。请慎重操作。',
                buttons:[{text:'确认',className:'bh-btn-warning',callback:function(){alert("点击了警告框的按钮");}},{text:'取消',className:'bh-btn-default'}]
            });
```

####js 打开danger弹出框，只传title和content
```javascript
BH_UTILS.bhDialogDanger({
                title:'这是一条危险信息',
                content:'你确认要删除该内容吗？系统将不会保存任何信息，这意味着你不能再找回该内容。你确定吗？你确认要删除该内容吗？系统将不会保存任何信息，这意味着你不能再找回该内容。你确定吗？你确认要删除该内容吗？系统将不会保存任何信息，这意味着你不能再找回该内容。你确定吗？'
            });
```

####js 打开没有图标的自定义弹出框
```javascript
$.bhDialog({
            title:'这是一条提醒信息',
            content:'史蒂夫·乔布斯是一位极具创造力的企业家，史蒂夫·乔布斯有如过山车般精彩的人生和犀利激越的性格，充满追求完美和誓不罢休的激情，史蒂夫·乔布斯创造出个人电脑、动画电影、音乐、手机、平板电脑以及数字出版等6大产业的颠覆性变革。史蒂夫·乔布斯的个性经常让周围的人愤怒和绝望，但其所创造出的产品也与这种个性息息相关，全然不可分割的，正如苹果的硬件和软件一样。两年多的时间，与史蒂夫·乔布斯40多次的面对面倾谈，以及与史蒂夫·乔布斯一百多个家庭成员、朋友、竞争对手、同事的不受限的采访，造就了这本独家传记。 史蒂夫·乔布斯的故事既具有启发意义，又有警示意义，充满了关于创新、个性、领导力以及价值观的教益。',
            width:464,
            height:400,
            className:'bh-dialog-text',
            buttons:[{text:'好的',className:'bh-btn-primary'}]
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