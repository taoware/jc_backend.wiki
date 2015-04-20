###赋予用户对应角色(193为userId,1为roleId)
http://vps1.taoware.com:8080/jc/users/role/193/1
```
GET /jc/users/role/193/1 HTTP/1.1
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
###新建权限:
http://vps1.taoware.com:8080/jc/role  
```
POST /jc/role HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
```json
{ "role":"admin", "im":true, "cloudOffice":true, "contaces":true, "groupAvail":true, "newsCreate":true, "newsAvail":true, "storeCreate":true, "storeAvail":true, "crowdCreate":true, "crowdAvail":true, "infoCreate":true, "infoAvail":true, "staffSquareCreate":true, "staffSquareAvail":true, "supplierSquareCreate":true, "supplierSquareAvail":true, "saleInfoCreate":true, "saleInfoAvail":true, "staffTrainCreate":true, "staffTrainAvail":true, "ConfigurationAudit":true }
```
返回:
```
{
    "msg": "ok",
    "results": null
}
```
###查询角色与对应的权限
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
            "id": 185,
            "role": "admin",
            "im": true,
            "cloudOffice": true,
            "contaces": true,
            "groupAvail": true,
            "newsCreate": true,
            "newsAvail": true,
            "storeCreate": true,
            "storeAvail": true,
            "crowdCreate": true,
            "crowdAvail": true,
            "infoCreate": true,
            "infoAvail": true,
            "purchasingCreate": false,
            "purchasingAvail": false,
            "staffSquareCreate": true,
            "staffSquareAvail": true,
            "supplierSquareCreate": true,
            "supplierSquareAvail": true,
            "saleInfoCreate": true,
            "saleInfoAvail": true,
            "staffTrainCreate": true,
            "staffTrainAvail": true,
            "applyForSupplier": false,
            "audit": false,
            "configurationAudit": false
        }
    ]
}
```

###修改角色权限:
http://vps1.taoware.com:8080/jc/role/update
```
POST /jc/role/update HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
```json
{ "id": 185, "role": "admin11", "im": true, "cloudOffice": true, "contaces": true, "groupAvail": true, "newsCreate": true, "newsAvail": true, "storeCreate": true, "storeAvail": true, "crowdCreate": true, "crowdAvail": true, "infoCreate": true, "infoAvail": true, "purchasingCreate": false, "purchasingAvail": false, "staffSquareCreate": true, "staffSquareAvail": true, "supplierSquareCreate": true, "supplierSquareAvail": true, "saleInfoCreate": true, "saleInfoAvail": true, "staffTrainCreate": true, "staffTrainAvail": true, "applyForSupplier": false, "audit": false, "configurationAudit": false }
```
返回:
```
{
    "msg": "ok",
    "results": null
}
```

###删除角色权限(185为角色权限id)
http://vps1.taoware.com:8080/jc/role/delete/185
```
GET /jc/role/delete/185 HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
返回:
```
{
    "msg": "ok",
    "results": null
}
```