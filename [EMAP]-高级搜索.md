# EMAP 高级搜索

Tags： emap

    高级搜索组件用于构建高级搜索条件，组件本身根据传入的高级搜索模型实例化，输出搜索条件数据

##demo
```javascript
var searchData = WIS_EMAP_SERV.getModel(MOCK_CONFIG.ADVANCED_SEARCH, MOCK_CONFIG.ACTION_ID_SEARCH, "search");
$('#fpQueryinput').emapAdvancedQuery({
    data: searchData
});

$('#advancedQueryPlaceholder').on('search', function(e, data, opts){
// data 为序列化的搜索条件
console.log(data);  
//调用表格reload方法
$("#retirementInfoTable").emapdatatable('reload', {querySetting: JSON.stringify(data)});
});
```
##API

### properties
| 名称  | 描述 | 类型 | 默认值 | 备注 |
| ---   | ---   | ---   | ---     | ---   |
| data | 高级搜索模型 | Array | -- | -- |
| searchModel | 默认的搜索模式 | String | 'easy' | 可选值 'easy' 简单搜索模式<br> 'advanced' 高级搜索模式 |
| schema | 是否开启保存方案功能 | Boolean | false | 需要同时配置contextPath参数 | 
| contextPath  | emap上下文路径 | --- | --- | 在开启保存方案功能时使用 |
| defaultItem | 高级搜索模式的默认值 | Obj | --- | 如： {"XM" : "11", "XH" : "123"} |
| allowAllOption | 是否显示快速搜索模式下buttonlist的“全部”选项按钮 | Boolean | true | -- |
| showTotalNum | 与表格联动时，是否在高级搜索控件下方显示查询结果的总条数 | Boolean | false | 如果是和表格联动，需要在表格组件的参数中配置searchElement，如果是与其他组件配合使用，需要在数据请求返回后手动调用高级搜索的updateTotalNum方法 |
|--    | --   | --   | --     | -- |

### event

- search
高级搜索的搜索事件，在执行搜索或者点击快速搜索的buttonlist时触发， 参数 e  data  opts,分别为事件对象，序列化的搜索条件，高级搜索组件实例的options参数

### methods

- getValue
获取当前的搜索条件

```javascript
$('#container').emapAdvancedQuery('getValue');
```
返回
序列化的搜索条件

- setValue
赋值搜索条件（只能在高级搜索模式下使用）, 传入的条件可以为对象数组或者字符串

```javascript
var data = [[{"caption":"姓名","name":"XM","value":"q","builder":"include","linkOpt":"OR"},{"caption":"身份证件号","name":"SFZJH","value":"q","builder":"include","linkOpt":"OR"}],{"value":"w","name":"XZNJ","caption":"现在年级","linkOpt":"AND","builder":"equal"}]
$('#container').emapAdvancedQuery('setValue', data);
```

- clear
清空高级搜索组件中的条件

```javascript
$('#container').emapAdvancedQuery('clear');
```

- updateTotalNum
刷新数据总条数显示（需要配置showTotalNum参数）

```javascript
$('#container').emapAdvancedQuery('num');
```