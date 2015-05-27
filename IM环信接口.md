###快捷导航:   
* [创建环信群组](IM环信接口/#创建环信群组)   
* [组减人(单个)](IM环信接口/#组减人(单个))  
* [查询所有组极其详细信息](IM环信接口/#查询所有组极其详细信息)  
* [组加人(多个)](IM环信接口/#组加人(多个))  

###创建环信群组
**url:**   
http://vps1.taoware.com:8080/jc/im/chatgroups   
**请求方式:**     
POST   
**Header:**   
Content-Type:application/json   
**RAW示例:**   
```json
{ "groupname":"测试群组03", "desc":"测试群组03", "pub":true, "maxusers":300, "approval":true, "userId":2, "memberIds":"3,4" }
```
**说明:**  
```
groupname;// 群组名称
desc;// 群组描述
pub;// 是否是公开群
maxusers;// 群组成员最大数(包括群主)
approval;// 加入公开群是否需要批准
userId;// 群组的管理员的userId
memberIds;// 群组成员
```
**返回:**   
```json
{
    "msg": "ok",
    "results": null
}
```
###组减人(单个)  
**url:**   
http://vps1.taoware.com:8080/jc/im/chatgroups/{groupId}/users/{userId}   
**说明:**  
groupId:环信组id   
userId:要删除的用户id   
**请求方式:**     
DELETE   
**Header:**   
Content-Type:application/json   
**RAW:**   
无   
**返回:**   
```json
{
    "msg": "ok",
    "results": null
}
```
###查询所有组极其详细信息   
**url:**   
http://vps1.taoware.com:8080/jc/im/chatgroups   
**请求方式:**     
GET   
**Header:**   
无   
###组加人(多个)   
**url:**   
http://vps1.taoware.com:8080/jc/im/chatgroups/{groupId}/imUsers
**说明:**  
groupId:环信组id   
**请求方式:**     
POST   
**Header:**   
Content-Type:application/json   
**RAW示例:**   
{"userIds":"2,3"}   
**返回:**   
```json
{
    "msg": "ok",
    "results": null
}
```