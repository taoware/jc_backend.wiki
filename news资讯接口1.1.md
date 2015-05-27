###快捷导航:   
* [查询该用户可见资讯](news资讯接口1.1/#查询该用户可见资讯)   
* [根据展示类型查询咨询](news资讯接口1.1/#根据展示类型查询咨询)  
* [查询该时间之后添加的资讯](news资讯接口1.1/#查询该时间之后添加的资讯)  
* [新建咨询](news资讯接口1.1/#新建咨询)  
* [根据资讯id查找资讯](news资讯接口1.1/#根据资讯id查找资讯)  
* [删除咨询](news资讯接口1.1/#删除咨询)  
* [修改咨询](news资讯接口1.1/#修改咨询)  
* [查找该用户所发的咨询](news资讯接口1.1/#查找该用户所发的咨询)   

###查询该用户可见资讯  
**url:**   
http://vps1.taoware.com:8080/jc/square?userId={userId}  
**请求方式:**   
GET   
**url params:**   
userId:用户id.   
**示例url:**   
http://vps1.taoware.com:8080/jc/square?userId=532   
   
###根据展示类型查询咨询
**url:**   
http://vps1.taoware.com:8080/jc/news?userId={userId}&type={type}   
**请求方式:**   
GET   
**url params:**   
userId:用户id.   
type:咨询展示类型.可选类型:listshow(列表),slideshow(轮播).   
**示例url:**   
http://vps1.taoware.com:8080/jc/news?userId=532&type=listshow   
   
###查询该时间之后添加的资讯
**url:**   
http://vps1.taoware.com:8080/jc/news?userId={userId}&queryTime={queryTime}
**请求方式:**   
GET
**url params:**   
userId:用户id.   
queryTime:指定的时间点.(格式为:2015-1-1)   
**示例url:**   
http://vps1.taoware.com:8080/jc/news?userId=532&queryTime=2015-5-1   
   
###根据资讯id查找资讯
**url:**   
http://vps1.taoware.com:8080/jc/news?userId={userId}&id={id}   
**请求方式:**   
GET   
**url params:**   
userId:用户id.   
id:资讯id.   
**示例url:**   
http://vps1.taoware.com:8080/jc/news?userId=532&id=689   
   
###新建咨询
**url:**   
http://vps1.taoware.com:8080/jc/news   
**请求方式:**   
POST   
**url params:**   
无.   
**数据提交方式:**   
form-data   
**参数:**   

| 参数名      | 是否必填  | 类型  |说明   |
|:-------------:|:-------------:|:-----:|:-----:|
|summary|false|String|副标题|
|title|true|String|标题|
|address|true|Stirng|地址|
|content|true|Stirng|正文|
|type|true|Stirng|展示类型(listshow,slideshow)|
|userId|true|Long|发布用户id|
|photoDescription|false|String|图片描述|
|file|false|file|图片|
   
###删除咨询
**url:**   
http://vps1.taoware.com:8080/jc/news/{id}
**请求方式:**   
DELETE   
**url params:**   
无.   
**示例url:**   
http://vps1.taoware.com:8080/jc/news/521
   
###修改咨询   
**url:**   
http://vps1.taoware.com:8080/jc/news/{id}   
**请求方式:**   
PUT   
**url params:**   
无.   
**示例url:**    
http://vps1.taoware.com:8080/jc/news/521   
**Request Body:**   
```json
{ "title":"教育超市app上线111", "summary":"教育超市app上线了这里是副标题", "address":"上海市", "content":"这里是正文这里是正文教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了教育超市app上线了", "userId":5, "type":"slideshow" }
```
   
###查找该用户所发的咨询   
**url:**   
http://vps1.taoware.com:8080/jc/news/user/{userId}   
**请求方式:**   
GET   
**url params:**   
无.   
**示例url:**    
http://vps1.taoware.com:8080/jc/news/user/532   
**返回:**   
```json
{
    "msg": "ok",
    "results": [
        {
            "id": 691,
            "summary": "教育超市111店政法学院亲情月",
            "title": "“上海政法学院111店亲情月”活动",
            "address": "上海",
            "createTime": "2015-05-08 14:31:03",
            "updateTime": "2015-05-08 14:31:03",
            "deleteTime": null,
            "content": "上海政法学院教育超市111店为完成和超额完成公司制定的销售目标，在公司管理部、业务部的大力配合下，于2013年11月6日起在上海政法学院教育超市门店广场处举办了主题为“教育超市111店政法学院亲情月”活动。活动当天邀请了上海政法学院大学生校乐队在现场表演助阵，图为火爆的活动现场。",
            "userId": 532,
            "type": "listshow",
            "photo": {
                "id": 692,
                "tName": "1431066663269t.jpg",
                "photoDescription": "这里是照片说明",
                "url": "news/691/1431066663269.jpg",
                "thumbnailUrl": "news/691/1431066663269t.jpg"
            },
            "url": "http://vps1.taoware.com:8080/jc/news/691/send"
        },...
```