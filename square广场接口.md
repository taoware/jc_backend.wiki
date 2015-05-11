###通过userId和unitId查找广场
http://vps1.taoware.com:8080/jc/square?userId={userId}&unitId={unitId}   
说明:   
url中第一个1为userId,第二个1为unitId   
```
GET /jc/square/1/1 HTTP/1.1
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
            "id": 168,
            "type": "供应商",
            "information": "上海教超业务部:统一方便面商品号278659圣诞节大促销,对折销售,请各门店做好堆箱陈列工作",
            "createTime": "2015-04-14 10:01:39",
            "updateTime": "2015-04-14 10:01:39",
            "deleteTime": null,
            "photos": null,
            "unit": {
                "id": 1,
                "name": "七宝中学教育集团",
                "uriName": "上海教育集团-七宝中学教育集团",
                "enable": true,
                "category": "Group"
            },
            "user": {
                "id": 1,
                "avatar": null,
                "notes": "篮球",
                "code": "zhang",
                "name": "斯蒂芬",
                "mobile": "18616949668",
                "gender": "女",
                "location": "上海市-上海市-浦东新区",
                "category": "外部",
                "position": "员工",
                "address": "燕郊",
                "units": [
                    {
                        "id": 1,
                        "name": "七宝中学教育集团",
                        "uriName": "上海教育集团-七宝中学教育集团",
                        "enable": true,
                        "category": "Group"
                    },
                    {
                        "id": 2,
                        "name": "上海市七宝中学",
                        "uriName": "上海教育集团-七宝中学教育集团-上海市七宝中学",
                        "enable": true,
                        "category": "School"
                    }
                ],
                "permissions": [],
                "manager": null,
                "im": {
                    "id": 1,
                    "username": "18616949668a",
                    "password": "123456a"
                }
            }
        }
    ]
}
```
###新建广场
url:   
http://vps1.taoware.com:8080/jc//user/{userId}/unit/{unitId}    
请求方式:POST,并且采用multipart/form-data编码方式   
URL params:无   
请求参数:   

| 参数名      | 是否必填  | 类型  |说明   |
|:-------------:|:-------------:|:-----:|:-----:|
| information   | true | String  |广场消息文本|
| type          | true      |   String |广场类型(只有:供应商,员工,联采.)|
| file1          | false      |    file    |   图片1|
| file2          | false      |    file    |   图片2|
|...        |      |       |   |
返回:   
```json
{
    "msg": "ok",
    "results": [
        {
            "id": 333,
            "type": "供应商",
            "information": "防守对方的手aaaa",
            "createTime": "2015-04-29 14:19:45",
            "updateTime": "2015-04-29 14:19:45",
            "deleteTime": null,
            "photos": [
                {
                    "fileId": 335,
                    "photoDescription": null,
                    "thumbnailUrl": "square/333/1430288385847.jpg",
                    "url": "square/333/1430288385847.jpg"
                },
                {
                    "fileId": 334,
                    "photoDescription": null,
                    "thumbnailUrl": "square/333/1430288385837.jpeg",
                    "url": "square/333/1430288385837.jpeg"
                },
                {
                    "fileId": 336,
                    "photoDescription": null,
                    "thumbnailUrl": "square/333/1430288385850.jpeg",
                    "url": "square/333/1430288385850.jpeg"
                }
            ],
            "unit": null,
            "user": null
        }
    ]
}
```
###修改广场信息
http://vps1.taoware.com:8080/jc/square/update
```
POST /jc/square/update HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
```json
{ "id":194, "information":"就是这么任性的打折."	}
```
返回:
```json
{
    "msg": "ok",
    "results": null
}
```
###删除广场信息
http://vps1.taoware.com:8080/jc/square/delete?id=200
```
GET /jc/square/delete?id=200 HTTP/1.1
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
###输入id查找广场信息(169为id)
http://vps1.taoware.com:8080/jc/square/169
```
GET /jc/square/169 HTTP/1.1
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
            "id": 169,
            "unitId": 2,
            "userId": 1,
            "type": "员工",
            "information": "工资已发放,请查收.",
            "createTime": "2015-04-14 10:02:59",
            "updateTime": "2015-04-14 10:02:59",
            "deleteTime": null,
            "photos": [
                {
                    "fileId": 180,
                    "photoDescription": null,
                    "thumbnailUrl": null,
                    "url": "square/169/1428977563591.jpg"
                }
            ],
            "name": "上海市七宝中学员工"
        }
    ]
}
```
###输入userId查找广场信息(3为userId)
http://vps1.taoware.com:8080/jc/square/userId/3
```
GET /jc/square/userId/3 HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
返回:
```Json
{
    "msg": "ok",
    "results": [
        {
            "id": 172,
            "unitId": 4,
            "userId": 3,
            "type": "员工",
            "information": "门店已装修好门店已装修好.",
            "createTime": "2015-04-14 10:05:24",
            "updateTime": "2015-04-14 10:05:24",
            "deleteTime": null,
            "photos": [
                {
                    "fileId": 182,
                    "photoDescription": null,
                    "thumbnailUrl": null,
                    "url": "square/172/1428977668767.jpg"
                }
            ],
            "name": "上海市七宝xx小学员工"
        }
    ]
}
```
###上传广场图片
上传该广场的大图   
http://vps1.taoware.com:8080/jc/upload/large/square/184
```
POST /jc/upload/large/square/184 HTTP/1.1
Host: vps1.taoware.com:8080
Cache-Control: no-cache

----WebKitFormBoundaryE19zNvXGzXaLvS5C
Content-Disposition: form-data; name="file"; filename="cb0802ada8b848e3fb2183d1b99d8ab8.jpg"
Content-Type: image/jpeg

----WebKitFormBoundaryE19zNvXGzXaLvS5C
```
上传该广场的缩略图    
http://vps1.taoware.com:8080/jc/upload/small/square/184
```
POST /jc/upload/small/square/184 HTTP/1.1
Host: vps1.taoware.com:8080
Cache-Control: no-cache

----WebKitFormBoundaryE19zNvXGzXaLvS5C
Content-Disposition: form-data; name="file"; filename="cb0802ada8b848e3fb2183d1b99d8ab8.jpg"
Content-Type: image/jpeg

----WebKitFormBoundaryE19zNvXGzXaLvS5C
```
返回:
```json
{
    "fileId": 204,
    "photoDescription": null,
    "thumbnailUrl": null,
    "url": "square/184/1429079513575.jpg"
}
```