###查询咨询信息(可按类型查询,listshow, slideshow)
查询所有咨询:   
http://vps1.taoware.com:8080/jc/news?userId=1   
```
GET /jc/news HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
查询type为listshow的咨询:   
http://vps1.taoware.com:8080/jc/news?type=listshow&userId=1
```
GET /jc/news?type=listshow HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
查询type为slideshow的咨询   
http://vps1.taoware.com:8080/jc/news?type=slideshow&userId=1

```
GET /jc/news?type=slideshow HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
返回:
```json
{
    "msg": "ok",
    "results": [
        {
            "id": 160,
            "summary": "中国教育后勤协会商贸管理专业委员会成立筹备会议中国教育后勤协会商贸管理专业委员会成立筹备会议",
            "title": "中国教育后勤协会商贸管理专业委员会成立筹备会议",
            "address": "福建",
            "createTime": "2015-04-10 14:08:27",
            "updateTime": "2015-04-10 14:08:27",
            "deleteTime": null,
            "content": "为推进商专全年工作计划的落实,中国教育后勤协会商贸管理专业委员会于10月12日至13日在附件商业高等专科学校举行培训工作专题研讨会.为推进商专全年工作计划的落实,中国教育后勤协会商贸管理专业委员会于10月12日至13日在附件商业高等专科学校举行培训工作专题研讨会.为推进商专全年工作计划的落实,中国教育后勤协会商贸管理专业委员会于10月12日至13日在附件商业高等专科学校举行培训工作专题研讨会.",
            "userId": 1,
            "type": "slideshow",
            "photo": {
                "fileId": 119,
                "photoDescription": null,
                "thumbnailUrl": "news/160/1428457722575.jpg",
                "url": "news/160/1428457709810.jpg"
            }
        },
        {
            "id": 161,
            "summary": "中国教育后勤协会商贸管理专业委员会成立筹备会议",
            "title": "教育超市",
            "address": "上海",
            "createTime": "2015-04-10 14:08:44",
            "updateTime": "2015-04-10 14:08:44",
            "deleteTime": null,
            "content": "为推进商专全年工作计划的落实,中国教育后勤协会商贸管理专业委员会于10月12日至13日在附件商业高等专科学校举行培训工作专题研讨会.为推进商专全年工作计划的落实,中国教育后勤协会商贸管理专业委员会于10月12日至13日在附件商业高等专科学校举行培训工作专题研讨会.为推进商专全年工作计划的落实,中国教育后勤协会商贸管理专业委员会于10月12日至13日在附件商业高等专科学校举行培训工作专题研讨会.",
            "userId": 1,
            "type": "slideshow",
            "photo": {
                "fileId": 122,
                "photoDescription": null,
                "thumbnailUrl": "news/161/1428457737154.jpg",
                "url": "news/161/1428457743359.jpg"
            }
        }
    ]
}
```
###新建一条资讯
http://vps1.taoware.com:8080/jc/news?userId=1
```
POST /jc/news HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
```json
{ "title":"教育超市app上线", "summary":"教育超市app上线了这里是副标题", "address":"上海市", "content":"这里是正文这里是正文教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了", "userId":5, "type":"slideshow" }
```
返回:
```json
{
    "msg": "ok",
    "results": null
}
```
###输入时间,列出该时间之后的资讯
http://vps1.taoware.com:8080/jc/news/lastUpdated?queryTime=2015-1-1&userId=1
```
GET /jc/news/lastUpdated?queryTime=2015-1-1 HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
返回:
```json
{
    "msg": "ok",
    "results": [
        {
            "id": 160,
            "summary": "中国教育后勤协会商贸管理专业委员会成立筹备会议中国教育后勤协会商贸管理专业委员会成立筹备会议",
            "title": "中国教育后勤协会商贸管理专业委员会成立筹备会议",
            "address": "福建",
            "createTime": "2015-04-10 14:08:27",
            "updateTime": "2015-04-10 14:08:27",
            "deleteTime": null,
            "content": "为推进商专全年工作计划的落实,中国教育后勤协会商贸管理专业委员会于10月12日至13日在附件商业高等专科学校举行培训工作专题研讨会.为推进商专全年工作计划的落实,中国教育后勤协会商贸管理专业委员会于10月12日至13日在附件商业高等专科学校举行培训工作专题研讨会.为推进商专全年工作计划的落实,中国教育后勤协会商贸管理专业委员会于10月12日至13日在附件商业高等专科学校举行培训工作专题研讨会.",
            "userId": 1,
            "type": "slideshow",
            "photo": {
                "fileId": 119,
                "photoDescription": null,
                "thumbnailUrl": "news/160/1428457722575.jpg",
                "url": "news/160/1428457709810.jpg"
            }
        },…
]
}
```
###根据id删除咨询
http://vps1.taoware.com:8080/jc/news//delete?id=194
```
GET /jc/news//delete?id=194 HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
返回:
```json
{
    "msg": "ok",
    "results": null
}
```
###修改咨询
http://vps1.taoware.com:8080/jc/news/update
```
POST /jc/news/update HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
```json
{ "id":195, "title":"教育超市app上线111", "summary":"教育超市app上线了这里是副标题", "address":"上海市", "content":"这里是正文这里是正文教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了", "userId":5, "type":"slideshow" }
```
返回:
```json
{
    "msg": "ok",
    "results": null
}
```
###根据userId查找咨询
http://vps1.taoware.com:8080/jc/news/userId?userId=5
```
GET /jc/news/userId?userId=5 HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
返回:
```json
{
    "msg": "ok",
    "results": [
        {
            "id": 195,
            "summary": "教育超市app上线了这里是副标题",
            "title": "教育超市app上线111",
            "address": "上海市",
            "createTime": null,
            "updateTime": "2015-04-15 13:41:13",
            "deleteTime": null,
            "content": "这里是正文这里是正文教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了",
            "userId": 5,
            "type": "slideshow",
            "photo": null
        }
    ]
}
```
###根据咨询id查找咨询
http://vps1.taoware.com:8080/jc/news/id?id=160
```
GET /jc/news/id?id=160 HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
返回:
```json
{
    "msg": "ok",
    "results": [
        {
            "id": 160,
            "summary": "中国教育后勤协会商贸管理专业委员会成立筹备会议中国教育后勤协会商贸管理专业委员会成立筹备会议",
            "title": "中国教育后勤协会商贸管理专业委员会成立筹备会议",
            "address": "福建",
            "createTime": "2015-04-10 14:08:27",
            "updateTime": "2015-04-10 14:08:27",
            "deleteTime": null,
            "content": "为推进商专全年工作计划的落实,中国教育后勤协会商贸管理专业委员会于10月12日至13日在附件商业高等专科学校举行培训工作专题研讨会.为推进商专全年工作计划的落实,中国教育后勤协会商贸管理专业委员会于10月12日至13日在附件商业高等专科学校举行培训工作专题研讨会.为推进商专全年工作计划的落实,中国教育后勤协会商贸管理专业委员会于10月12日至13日在附件商业高等专科学校举行培训工作专题研讨会.",
            "userId": 1,
            "type": "slideshow",
            "photo": {
                "fileId": 119,
                "photoDescription": null,
                "thumbnailUrl": "news/160/1428457722575.jpg",
                "url": "news/160/1428457709810.jpg"
            }
        }
    ]
}
```
###上传咨询图片
上传该咨询的大图(195为该条咨询的id)   
http://vps1.taoware.com:8080/jc/upload/large/news/195   
```
POST /jc/upload/large/news/195 HTTP/1.1
Host: vps1.taoware.com:8080
Cache-Control: no-cache

----WebKitFormBoundaryE19zNvXGzXaLvS5C
Content-Disposition: form-data; name="file"; filename="d10a59c30ffb76cc283da8bca2b9acd7.jpg"
Content-Type: image/jpeg
----WebKitFormBoundaryE19zNvXGzXaLvS5C
```
上传该咨询的缩略图(195为该条咨询的id)   
http://vps1.taoware.com:8080/jc/upload/small/news/195   
```
POST /jc/upload/small/news/195 HTTP/1.1
Host: vps1.taoware.com:8080
Cache-Control: no-cache

----WebKitFormBoundaryE19zNvXGzXaLvS5C
Content-Disposition: form-data; name="file"; filename="d10a59c30ffb76cc283da8bca2b9acd7.jpg"
Content-Type: image/jpeg

----WebKitFormBoundaryE19zNvXGzXaLvS5C
```
返回:
```json
{
    "fileId": 202,
    "photoDescription": null,
    "thumbnailUrl": null,
    "url": "news/195/1429079076480.jpg"
}
```
