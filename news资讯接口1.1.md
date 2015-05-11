###快捷导航:   
* [查询该用户可见资讯](news资讯接口1.1/#查询该用户可见资讯)   
* [根据展示类型查询咨询](news资讯接口1.1/#根据展示类型查询咨询)  
* [查询该时间之后添加的资讯](news资讯接口1.1/#查询该时间之后添加的资讯)  
* [根据资讯id查找资讯](news资讯接口1.1/#根据资讯id查找资讯)  
* [删除咨询](news资讯接口1.1/#删除咨询)  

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
|summary|true|String|副标题|
|title|true|String|标题|
|address|true|Stirng|地址|
|content|true|Stirng|正文|
|type|true|Stirng|展示类型(listshow,slideshow)|
|userId|true|Long|发布用户id|
|photoDescription|true|String|图片描述|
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
   
