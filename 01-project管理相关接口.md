1、创建project界面，读取事件列表页的接口

url: http://123.56.227.132:8080/admin/action/list

参数（至少要有account参数，其余参数为创建用户使用）:

用户账号（openid）：account

用户昵称：          nickName

返回：
```json
{
  "ret":true,
  "errmsg":"",
  "data":[
    {
      "actionNo": "123",
      "actionType": 1,
      "actionName": "hehe"
    },
    {
      "actionNo": "123",
      "actionType": 1,
      "actionName": "hehe"
    }
  ]
``` 

2、保存project接口  
url: http://123.56.227.132:8080/admin/project/create

输入参数：
类型：application/json，放在请求body里
```json
{
  "projectName": "标题",
  "projectDesc": "描述",
  "scheduleTimeLevel" : 1，// [1-6]
  "actionList": [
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
```json
返回:
```json
{
  "ret":true,
  "errmsg":"",
  "data":""
}
```
3、获取project列表
url: http://123.56.227.132:8080/admin/project/list
参数：
projectName（预留）
projectNo（预留）
返回：
```json
{
  "ret": true,
  "errmsg": "",
  "data": [
    {
      "projectNo": "abc123456",
      "projectName": "项目名称",
      "createTime": 12121,
      "updateTime": 12121
    },
     {
      "projectNo": "abc123456",
      "projectName": "项目名称",
      "createTime": 12121,
      "updateTime": 12121
    },
  ]
}
```
4、获取project详情
url: http://123.56.227.132:8080/admin/project/projectDetail
参数：projectNo：
返回：
```json
{
  "ret": true,
  "errmsg": "",
  "data": {
    "projectName": "标题",
    "projectDesc": "描述",
    "scheduleTimeLevel" : 1，// [1-6]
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
}
```
5、保存编辑project接口
参数：
```json
{
  "projectNo": "abc123"
  "projectName": "标题",
  "projectDesc": "描述",
  "scheduleTimeLevel" : 1，// [1-6]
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
```json
返回：
```json
{
  "ret":true,
  "errmsg":"",
  "data":""
}
```json



************用户端使用的接口*****************：
6、获取用户将要参加的project列表接口
url: http://123.56.227.132:8080/admin/project/create

参数：
userAccount

返回：
```json
{
  "ret": true,
  "errmsg": "",
  "data": [
    {
      "projectNo": "abc123456",
      "projectName": "项目名称",
      "createTime": 12121,
      "updateTime": 12121
    },
     {
      "projectNo": "abc123456",
      "projectName": "项目名称",
      "createTime": 12121,
      "updateTime": 12121
    },
  ]
}
```
7、根据用户账号查询属于哪个project

参数：
userAccount

返回：
```json
{
  "ret":true,
  "errmsg":"",
  "data": {
      "projectNo":"123456"
   }
}
```

todo：
1、project完成度接口
2、删除project
3、
