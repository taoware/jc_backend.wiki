 * [修改角色名以及权限](role角色权限接口/#修改角色名以及权限)
 * [查询所有角色以及对应的权限](role角色权限接口/#查询所有角色以及对应的权限)
 * [修改角色名以及权限](role角色权限接口/#修改角色名以及权限)
 * [删除权限](role角色权限接口/#删除权限)

###新建角色并赋予权限
http://vps1.taoware.com:8080/jc/role?pIds=1,2,3,4
pIds对应的数字为权限对应的id
```
POST /jc/role?pIds=1,2,3,4 HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
```json
{ "role":"king" }
```
返回:
```json
{
    "msg": "ok",
    "results": null
}
```
###查询所有角色以及对应的权限
http://vps1.taoware.com:8080/jc/role
```
GET /jc/role HTTP/1.1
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
            "id": 1,
            "role": "clerk",
            "permissions": [
                {
                    "id": 6,
                    "perName": " newsAvail"
                },
                {
                    "id": 22,
                    "perName": " staffTrainAvail"
                },
                {
                    "id": 8,
                    "perName": " storeAvail"
                },
                {
                    "id": 12,
                    "perName": " infoAvail"
                },
                {
                    "id": 1,
                    "perName": "im"
                },
                {
                    "id": 4,
                    "perName": "groupAvail"
                },
                {
                    "id": 3,
                    "perName": "contaces"
                },
                {
                    "id": 16,
                    "perName": " staffSquareAvail"
                },
                {
                    "id": 2,
                    "perName": "cloudOffice"
                }
            ]
        },…
]
}
```
###修改角色名以及权限
http://vps1.taoware.com:8080/jc/role/update?pIds=1,2,3,4,5,6,7
```
POST /jc/role/update?pIds=1,2,3,4,5,6,7 HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
```json
{ "id":224, "role":"king" }
```
返回:
```json
{
    "msg": "ok",
    "results": null
}
```
###删除权限
http://vps1.taoware.com:8080/jc/role/delete/224
```
GET /jc/role/delete/224 HTTP/1.1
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
