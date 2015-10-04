## 问卷管理接口
1、保存问卷接口  
输入：
```json
{
  "paperTitle": "问卷标题",
  "desc": "问卷描述",
  "questionList": [
    {
      "title": "这个是第一题",
      "type": 1,
      "option": [
        {
          "text": "选项A",
          "value": "4"
        },
        {
          "text": "选项B",
          "value": "3"
        },
        {
          "text": "选项C",
          "value": "2"
        },
        {
          "text": "选项D",
          "value": "1"
        }
      ]
    },
    {
      "title": "这个是第二题",
      "type": 1,
      "option": [
        {
          "text": "选项A",
          "value": "4"
        },
        {
          "text": "选项B",
          "value": "3"
        },
        {
          "text": "选项C",
          "value": "2"
        },
        {
          "text": "选项D",
          "value": "1"
        }
      ]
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
2、编辑文件页详情接口：  
输入：paperId  
返回：
```json
{
  "ret": true,
  "errmsg": "",
  "data": {
    "paperId": 1,
    "paperTitle": "问卷标题",
    "desc": "问卷描述",
    "createTime": 1231231231221,
    "questionList": [
      {
        "title": "这个是第一题",
        "type": 1,
        "questionId": 1,
        "option": [
          {
            "text": "选项A",
            "value": "4"
          },
          {
            "text": "选项B",
            "value": "3"
          },
          {
            "text": "选项C",
            "value": "2"
          },
          {
            "text": "选项D",
            "value": "1"
          }
        ]
      },
      {
        "title": "这个是第二题",
        "type": 1,
        "questionId": 2,
        "option": [
          {
            "text": "选项A",
            "value": "4"
          },
          {
            "text": "选项B",
            "value": "3"
          },
          {
            "text": "选项C",
            "value": "2"
          },
          {
            "text": "选项D",
            "value": "1"
          }
        ]
      }
    ]
  }
}
```
3、问卷列表页接口：  
输入：paperName  
返回：
```json
{
  "ret": true,
  "errmsg": "",
  "data": [
    {
      "paperId": 1,
      "paperTitle": "问卷标题",
      "createTime": 12121,
      "updateTime": 12121
    },
    {
      "paperId": 1,
      "paperTitle": "问卷标题",
      "createTime": 12121,
      "updateTime": 12121
    }
  ]
}
```
4、编辑问卷接口  
输入：
```json
{
  "paperId": 1,
  "desc": "这是描述",
  "updateContent": [
    {
      "id": 1,
      "text": "选项D",
      "value": "1"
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





