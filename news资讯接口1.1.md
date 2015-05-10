###快捷导航:   
* [查询该用户可见资讯 ](news资讯接口1.1/#查询所有资讯)   
* [根据type(类型)查询咨询  ](news资讯接口1.1/#根据type(类型)查询咨询 )  

###查询所有资讯   
**url:**   
http://vps1.taoware.com:8080/jc/square?userId={userId}  
**请求方式:**   
GET   
**url params:**   
userId:用户id   
**示例url:**   
http://vps1.taoware.com:8080/jc/square?userId=532   
###根据type(类型)查询咨询   
**url:**   
http://vps1.taoware.com:8080/jc/news?userId={userId}&type={type}   
**说明:**   
type可选类型:listshow(列表),slideshow(轮播).   
**请求方式:**   
GET   
**url params:**   
userId:用户id,type:咨询展示类型.   
**示例url:**   
http://vps1.taoware.com:8080/jc/news?userId=532&type=listshow   
