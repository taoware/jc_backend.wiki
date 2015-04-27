###创建环信群组
url示例:  
``` 
http://vps1.taoware.com:8080/jc/im/chatgroups
POST /jc/im/chatgroups HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
```json
{ "groupname":"测试群组03", "desc":"测试群组03", "pub":true, "maxusers":300, "approval":true, "userId":2, "memberIds":"3,4" }
```
说明:  
```
groupname;// 群组名称
desc;// 群组描述
pub;// 是否是公开群
maxusers;// 群组成员最大数(包括群主)
approval;// 加入公开群是否需要批准
userId;// 群组的管理员的userId
memberIds;// 群组成员
```
返回:   
```json
{
    "msg": "ok",
    "results": null
}
```