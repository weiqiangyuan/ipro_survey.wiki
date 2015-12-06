1、创建project界面，读取事件列表页的接口
url: http://123.56.227.132:8080/admin/action/list
参数: 无
返回：
```json
{
  "ret":true,
  "errmsg":"",
  "data":[
    {
      "actionNo": "123",
      "type": 1,
      "name": "hehe",
      "showStyle": 2
    },
    {
      "actionNo": "123",
      "type": 1,
      "name": "hehe",
      "showStyle": 2
    }
  ]
``` 

2、保存project接口  
url: http://123.56.227.132:8080/admin/project/create

输入参数：
类型：application/json，放在请求body里
```json
{
  "projectTitle": "标题",
  "desc": "描述",
  "timeLevel" : 1，// [1-6]
  "ActionList": [
    {
      "timePoint" : 1, //int
      "actionNo": "ation_no", //对应该页面中接口1中的actionNo
    },
    {
      "timePoint" : 2, //int
      "actionNo": "ation_no", //对应该页面中接口1中的actionNo
    }
  ]
}
```  
返回:
```json
{
  "ret":true,
  "errmsg":"",
  "data":""
}
```
