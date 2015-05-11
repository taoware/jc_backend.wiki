###快捷导航:   
* [查询该用户可见资讯](news资讯接口1.1/#查询该用户可见资讯)   
* [根据type(类型)查询咨询](news资讯接口1.1/#根据type(类型)查询咨询)  
* [查询queryTime(指定一个时间点)之后添加的资讯](news资讯接口1.1/#查询queryTime(指定一个时间点)之后添加的资讯)  

###查询该用户可见资讯  
**url:**   
http://vps1.taoware.com:8080/jc/square?userId={userId}  
**请求方式:**   
GET   
**url params:**   
userId:用户id.   
**示例url:**   
http://vps1.taoware.com:8080/jc/square?userId=532   
###根据type(类型)查询咨询   
**url:**   
http://vps1.taoware.com:8080/jc/news?userId={userId}&type={type}   
**请求方式:**   
GET   
**url params:**   
userId:用户id.   
type:咨询展示类型.可选类型:listshow(列表),slideshow(轮播).   
**示例url:**   
http://vps1.taoware.com:8080/jc/news?userId=532&type=listshow   
###查询queryTime(指定一个时间点)之后添加的资讯
**url:**   
http://vps1.taoware.com:8080/jc/news?userId={userId}&queryTime={queryTime}
**说明:**   
queryTime:指定的时间点,格式为2015-1-1.   
**请求方式:**   
GET
**url params:**   
userId:用户id.   
queryTime:指定的时间点.   
**示例url:**   
http://vps1.taoware.com:8080/jc/news?userId=532&queryTime=2015-5-1   
