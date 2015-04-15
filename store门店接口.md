###新建门店
http://vps1.taoware.com:8080/jc/store
```
POST /jc/store HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
```json
{ "storeName":"上海教育超市2号店", "summary":"这里是副标题这里是副标题", "address":"上海市", "province":"上海市", "phone":"021-300666", "introduction":"上海教育超市2号店成立于1999年7月29日，系根据上海市委市府及市教委关于推进高校后勤社会化改革的指示精神由上海高校后勤服务股份有限公司出资控股，复旦、交大同济、财大等高校后勤实体参股共同出资组建。上海教育超市是全国第一家立足教育市场、面向医疗机构、机关团体等企事业单位的商业连锁企业，始终以办出规模、办出特色、办出效益为目标，以低成本运作为经营指导思想是上海高校后勤社会化改革的一项标志性工程。", "type":"slideshow" }
```
返回:
```json
{
    "msg": "ok",
    "results": null
}
```
###删除门店
http://vps1.taoware.com:8080/jc/store/delete?id=205
```
GET /jc/store/delete?id=205 HTTP/1.1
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
###修改门店
http://vps1.taoware.com:8080/jc/store/update
```
POST /jc/store/update HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
```json
{ "id":205, "storeName":"上海教育超市3号店", "summary":"这里是副标题这里是副标题", "address":"上海市", "province":"上海市", "phone":"021-300666", "introduction":"上海教育超市2号店成立于1999年7月29日，系根据上海市委市府及市教委关于推进高校后勤社会化改革的指示精神由上海高校后勤服务股份有限公司出资控股，复旦、交大同济、财大等高校后勤实体参股共同出资组建。上海教育超市是全国第一家立足教育市场、面向医疗机构、机关团体等企事业单位的商业连锁企业，始终以办出规模、办出特色、办出效益为目标，以低成本运作为经营指导思想是上海高校后勤社会化改革的一项标志性工程。", "type":"slideshow" }
```
返回:
```json
{
    "msg": "ok",
    "results": null
}
```
###查询所有门店信息(可输入type查询)
查询所有门店   
http://vps1.taoware.com:8080/jc/store
```
GET /jc/store HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
查询类型为listshow的门店    
http://vps1.taoware.com:8080/jc/store?type=listshow
```
GET /jc/store?type=listshow HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
查询类型为slideshow的门店   
http://vps1.taoware.com:8080/jc/store?type=slideshow
```
GET /jc/store?type=slideshow HTTP/1.1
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
            "id": 84,
            "storeName": "上海教育超市",
            "summary": "这里是副标题这里是副标题",
            "address": "上海市",
            "province": "上海市",
            "phone": "021-300666",
            "introduction": "上海教育超市成立于1999年7月29日，系根据上海市委市府及市教委关于推进高校后勤社会化改革的指示精神由上海高校后勤服务股份有限公司出资控股，复旦、交大同济、财大等高校后勤实体参股共同出资组建。上海教育超市是全国第一家立足教育市场、面向医疗机构、机关团体等企事业单位的商业连锁企业，始终以办出规模、办出特色、办出效益为目标，以低成本运作为经营指导思想是上海高校后勤社会化改革的一项标志性工程。",
            "photo": {
                "fileId": 130,
                "photoDescription": null,
                "thumbnailUrl": "store/84/1428457898496.png",
                "url": "store/84/1428457904500.png"
            },
            "createTime": "2015-04-07 13:58:53",
            "updateTime": "2015-04-07 13:58:53",
            "deleteTime": null,
            "type": "slideshow"
        },…
   ]
}
```
###根据id查询门店
http://vps1.taoware.com:8080/jc/store/id/84
```
GET /jc/store/id/84 HTTP/1.1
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
            "id": 84,
            "storeName": "上海教育超市",
            "summary": "这里是副标题这里是副标题",
            "address": "上海市",
            "province": "上海市",
            "phone": "021-300666",
            "introduction": "上海教育超市成立于1999年7月29日，系根据上海市委市府及市教委关于推进高校后勤社会化改革的指示精神由上海高校后勤服务股份有限公司出资控股，复旦、交大同济、财大等高校后勤实体参股共同出资组建。上海教育超市是全国第一家立足教育市场、面向医疗机构、机关团体等企事业单位的商业连锁企业，始终以办出规模、办出特色、办出效益为目标，以低成本运作为经营指导思想是上海高校后勤社会化改革的一项标志性工程。",
            "photo": {
                "fileId": 130,
                "photoDescription": null,
                "thumbnailUrl": "store/84/1428457898496.png",
                "url": "store/84/1428457904500.png"
            },
            "createTime": "2015-04-07 13:58:53",
            "updateTime": "2015-04-07 13:58:53",
            "deleteTime": null,
            "type": "slideshow"
        }
    ]
}
```
###上传门店图片
上传门店大图   
http://vps1.taoware.com:8080/jc/upload/large/store/207
```
POST /jc/upload/large/store/207 HTTP/1.1
Host: vps1.taoware.com:8080
Cache-Control: no-cache

----WebKitFormBoundaryE19zNvXGzXaLvS5C
Content-Disposition: form-data; name="file"; filename="e8085ad4f51d9ca98e08213fcad6054c.jpg"
Content-Type: image/jpeg

----WebKitFormBoundaryE19zNvXGzXaLvS5C
```
上传门店缩略图   
http://vps1.taoware.com:8080/jc/upload/small/store/207
```
POST /jc/upload/small/store/207 HTTP/1.1
Host: vps1.taoware.com:8080
Cache-Control: no-cache

----WebKitFormBoundaryE19zNvXGzXaLvS5C
Content-Disposition: form-data; name="file"; filename="e8085ad4f51d9ca98e08213fcad6054c.jpg"
Content-Type: image/jpeg

----WebKitFormBoundaryE19zNvXGzXaLvS5C
```
返回:
```json
{
    "fileId": 209,
    "photoDescription": null,
    "thumbnailUrl": null,
    "url": "store/207/1429081201546.jpg"
}
```













