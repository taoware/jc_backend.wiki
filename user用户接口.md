###快捷导航:   
* [通过环信用户名查找对应的user信息](user用户接口/#通过环信用户名查找对应的user信息)   
* [通过手机查找用户](user用户接口/#通过手机查找用户) 

###通过环信用户名查找对应的user信息 
url:   
http://vps1.taoware.com:8080/jc/users   
请求方式:get   
URL params:imUsernames   
示例:   
http://vps1.taoware.com:8080/jc/users?imUsernames=18616949668a,12584125412a   
返回:   
```json
{
    "msg": "ok",
    "results": [
        {
            "id": 1,
            "audit": true,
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
                    "id": 2,
                    "name": "上海市七宝中学",
                    "uriName": "上海教育集团-七宝中学教育集团-上海市七宝中学",
                    "enable": true,
                    "category": "School"
                },
                {
                    "id": 1,
                    "name": "七宝中学教育集团",
                    "uriName": "上海教育集团-七宝中学教育集团",
                    "enable": true,
                    "category": "Group"
                }
            ],
            "permissions": [],
            "manager": null,
            "im": {
                "id": 1,
                "username": "18616949668a",
                "password": "123456a"
            }
        },
        {
            "id": 2,
            "audit": true,
            "avatar": null,
            "notes": "羽毛球",
            "code": "dj",
            "name": "乐福",
            "mobile": "12584125412",
            "gender": "男",
            "location": "上海市-上海市-徐汇区",
            "category": "内部",
            "position": "员工",
            "address": "燕郊",
            "units": [
                {
                    "id": 3,
                    "name": "上海七宝德怀特高级中学",
                    "uriName": "上海教育集团-七宝中学教育集团-上海七宝德怀特高级中学",
                    "enable": true,
                    "category": "School"
                }
            ],
            "permissions": [],
            "manager": null,
            "im": {
                "id": 2,
                "username": "12584125412a",
                "password": "123456a"
            }
        }
    ]
}
```
###通过手机查找用户
url:   
http://vps1.taoware.com:8080/jc/users/mobile   
请求方式:GET   
URL params:mobile(手机号)   
返回:
```json
{
    "msg": "ok",
    "results": [
        {
            "id": 274,
            "audit": false,
            "avatar": {
                "fileId": 320,
                "photoDescription": null,
                "thumbnailUrl": "user/274/1430119115770.jpg",
                "url": "user/274/1430119115770.jpg"
            },
            "notes": "这里是备注这里是备注这里是备注",
            "code": "18688888888",
            "name": "huang",
            "mobile": "18688888888",
            "gender": "男",
            "location": "上海市-上海市-徐汇区",
            "category": "供应商",
            "position": "店长",
            "address": "乐山路33号",
            "units": [
                {
                    "id": 8,
                    "name": "上海徐家汇xx高级中学",
                    "uriName": "上海教育集团-上海徐汇教育集团-上海徐家汇xx高级中学",
                    "enable": true,
                    "category": "School"
                }
            ],
            "permissions": [
                {
                    "id": 23,
                    "perName": "applyForSupplier"
                },
                {
                    "id": 8,
                    "perName": "storeAvail"
                },
                {
                    "id": 18,
                    "perName": "supplierSquareAvail"
                },
                {
                    "id": 14,
                    "perName": "purchasingAvail"
                },
                {
                    "id": 19,
                    "perName": "saleInfoCreate"
                },
                {
                    "id": 3,
                    "perName": "contacts"
                },
                {
                    "id": 21,
                    "perName": "staffTrainCreate"
                },
                {
                    "id": 16,
                    "perName": "staffSquareAvail"
                },
                {
                    "id": 7,
                    "perName": "storeCreate"
                },
                {
                    "id": 1,
                    "perName": "im"
                },
                {
                    "id": 15,
                    "perName": "staffSquareCreate"
                },
                {
                    "id": 20,
                    "perName": "saleInfoAvail"
                },
                {
                    "id": 2,
                    "perName": "cloudOffice"
                },
                {
                    "id": 9,
                    "perName": "crowdCreate"
                },
                {
                    "id": 17,
                    "perName": "supplierSquareCreate"
                },
                {
                    "id": 11,
                    "perName": "infoCreate"
                },
                {
                    "id": 24,
                    "perName": "audit"
                },
                {
                    "id": 13,
                    "perName": "purchasingCreate"
                },
                {
                    "id": 5,
                    "perName": "newsCreate"
                },
                {
                    "id": 12,
                    "perName": "infoAvail"
                },
                {
                    "id": 6,
                    "perName": "newsAvail"
                },
                {
                    "id": 10,
                    "perName": "crowdAvail"
                },
                {
                    "id": 25,
                    "perName": "configurationAudit"
                },
                {
                    "id": 22,
                    "perName": "staffTrainAvail"
                },
                {
                    "id": 4,
                    "perName": "groupAvail"
                }
            ],
            "manager": null,
            "im": {
                "id": 273,
                "username": "88888818688",
                "password": "123456a"
            }
        }
    ]
}
```
<h2 id="test">通过环信ids(单个,多个)查找用户信息</h2>
url:   
http://vps1.taoware.com:8080/jc/users/imIds?imIds={imid},{imid},{imid}   
请求方式:GET   
URl params:imids   
Headers:无   
返回:
```json
{
    "msg": "ok",
    "results": [
        {
            "id": 1,
            "audit": true,
            "avatar": {
                "fileId": 213,
                "photoDescription": null,
                "thumbnailUrl": "user/1/1429087768062.JPG",
                "url": "user/1/1429087768062.JPG"
            },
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
            "permissions": [
                {
                    "id": 8,
                    "perName": "storeAvail"
                },
                {
                    "id": 4,
                    "perName": "groupAvail"
                },
                {
                    "id": 2,
                    "perName": "cloudOffice"
                },
                {
                    "id": 6,
                    "perName": "newsAvail"
                },
                {
                    "id": 3,
                    "perName": "contacts"
                },
                {
                    "id": 16,
                    "perName": "staffSquareAvail"
                },
                {
                    "id": 22,
                    "perName": "staffTrainAvail"
                },
                {
                    "id": 12,
                    "perName": "infoAvail"
                },
                {
                    "id": 1,
                    "perName": "im"
                }
            ],
            "manager": null,
            "im": {
                "id": 1,
                "username": "18616949668a",
                "password": "123456a"
            }
        },...
    ]
}
```
###用户审核通过
```
http://vps1.taoware.com:8080/jc/users/audit/2
GET /jc/users/audit/2 HTTP/1.1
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
###忘记密码(1为userId)
http://vps1.taoware.com:8080/jc/users/forgetPass/1
```
POST /jc/users/forgetPass/1 HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
```json
{ "password":"123456a" }
```
返回:
```json
{
    "msg": "ok",
    "results": null
}
```
###通过多个id查找user
http://vps1.taoware.com:8080/jc/users/ids?ids=1,2,3
```
GET /jc/users/ids?ids=1,2,3 HTTP/1.1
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
            "avatar": {
                "fileId": 154,
                "photoDescription": null,
                "thumbnailUrl": "user/1/1428565311275.jpg",
                "url": "user/1/1428565311275.jpg"
            },
            "notes": "篮球",
            "name": "斯蒂芬",
            "mobile": "18616949668",
            "gender": "女",
            "location": "上海市-上海市-浦东新区",
            "category": "外部",
            "position": "员工",
            "address": "燕郊",
            "units": [
                {
                    "id": 2,
                    "children": [],
                    "name": "上海市七宝中学",
                    "uriName": "上海教育集团-七宝中学教育集团-上海市七宝中学",
                    "enable": true,
                    "category": "School"
                },
                {
                    "id": 1,
                    "children": [
                        {
                            "id": 4,
                            "children": [],
                            "name": "上海市七宝xx小学",
                            "uriName": "上海教育集团-七宝中学教育集团-上海市七宝xx小学",
                            "enable": true,
                            "category": "School"
                        },
                        {
                            "id": 2,
                            "children": [],
                            "name": "上海市七宝中学",
                            "uriName": "上海教育集团-七宝中学教育集团-上海市七宝中学",
                            "enable": true,
                            "category": "School"
                        },
                        {
                            "id": 3,
                            "children": [],
                            "name": "上海七宝德怀特高级中学",
                            "uriName": "上海教育集团-七宝中学教育集团-上海七宝德怀特高级中学",
                            "enable": true,
                            "category": "School"
                        },
                        {
                            "id": 5,
                            "children": [],
                            "name": "上海市七宝xx中学",
                            "uriName": "上海教育集团-七宝中学教育集团-上海市七宝xx中学",
                            "enable": true,
                            "category": "School"
                        }
                    ],
                    "name": "七宝中学教育集团",
                    "uriName": "上海教育集团-七宝中学教育集团",
                    "enable": true,
                    "category": "Group"
                }
            ],
            "manager": null,
            "role": {
                "id": 186,
                "role": "buyer",
                "im": true,
                "cloudOffice": true,
                "contaces": true,
                "groupAvail": true,
                "newsCreate": false,
                "newsAvail": true,
                "storeCreate": false,
                "storeAvail": true,
                "crowdCreate": false,
                "crowdAvail": true,
                "infoCreate": false,
                "infoAvail": true,
                "purchasingCreate": false,
                "purchasingAvail": false,
                "staffSquareCreate": false,
                "staffSquareAvail": true,
                "supplierSquareCreate": false,
                "supplierSquareAvail": true,
                "saleInfoCreate": false,
                "saleInfoAvail": false,
                "staffTrainCreate": false,
                "staffTrainAvail": true,
                "applyForSupplier": false,
                "audit": false,
                "configurationAudit": false
            }
        },...
    ]
}
```
###通过id查找user
http://vps1.taoware.com:8080/jc/users/id?id=2
```
GET /jc/users/id?id=2 HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
返回
```json
{
    "msg": "ok",
    "results": [
        {
            "id": 2,
            "avatar": {
                "fileId": 146,
                "photoDescription": null,
                "thumbnailUrl": "user/2/1428559861167.jpg",
                "url": "user/2/1428559861167.jpg"
            },
            "notes": "羽毛球",
            "name": "乐福",
            "mobile": "12584125412",
            "gender": "男",
            "location": "上海市-上海市-徐汇区",
            "category": "内部",
            "position": "员工",
            "address": "燕郊",
            "units": [
                {
                    "id": 3,
                    "children": [],
                    "name": "上海七宝德怀特高级中学",
                    "uriName": "上海教育集团-七宝中学教育集团-上海七宝德怀特高级中学",
                    "enable": true,
                    "category": "School"
                }
            ],
            "manager": null,
            "role": {
                "id": 187,
                "role": "supplier",
                "im": true,
                "cloudOffice": true,
                "contaces": true,
                "groupAvail": true,
                "newsCreate": false,
                "newsAvail": true,
                "storeCreate": false,
                "storeAvail": true,
                "crowdCreate": false,
                "crowdAvail": false,
                "infoCreate": false,
                "infoAvail": true,
                "purchasingCreate": false,
                "purchasingAvail": false,
                "staffSquareCreate": false,
                "staffSquareAvail": false,
                "supplierSquareCreate": false,
                "supplierSquareAvail": true,
                "saleInfoCreate": false,
                "saleInfoAvail": true,
                "staffTrainCreate": false,
                "staffTrainAvail": false,
                "applyForSupplier": true,
                "audit": false,
                "configurationAudit": false
            }
        }
    ]
}
```

###上传用户头像(189为用户id)
http://vps1.taoware.com:8080/jc/upload/large/user/189
```
POST /jc/upload/large/user/189 HTTP/1.1
Host: vps1.taoware.com:8080
Cache-Control: no-cache

----WebKitFormBoundaryE19zNvXGzXaLvS5C
Content-Disposition: form-data; name="file"; filename="c2b6e3662e604bd12fe4d9f69dd54373.jpg"
Content-Type: image/jpeg


----WebKitFormBoundaryE19zNvXGzXaLvS5C
```
返回
```json
{
    "fileId": 190,
    "photoDescription": null,
    "thumbnailUrl": null,
    "url": "user/189/1429066658780.jpg"
}
```
###修改用户头像(也可用作上传头像)
http://vps1.taoware.com:8080/jc/users/avatar/189

```
POST /jc/users/avatar/189 HTTP/1.1
Host: vps1.taoware.com:8080
Cache-Control: no-cache

----WebKitFormBoundaryE19zNvXGzXaLvS5C
Content-Disposition: form-data; name="file"; filename="c2b6e3662e604bd12fe4d9f69dd54373.jpg"
Content-Type: image/jpeg


----WebKitFormBoundaryE19zNvXGzXaLvS5C
```
返回
```json
{
    "fileId": 191,
    "photoDescription": null,
    "thumbnailUrl": null,
    "url": "user/189/1429067171080.jpg"
}
```
###查询所有user
http://vps1.taoware.com:8080/jc/users
```
GET /jc/users HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
返回
```json
{
    "msg": "ok",
    "results": [
        {
            "id": 1,
            "avatar": {
                "fileId": 154,
                "photoDescription": null,
                "thumbnailUrl": "user/1/1428565311275.jpg",
                "url": "user/1/1428565311275.jpg"
            },
            "notes": "篮球",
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
                    "children": [
                        {
                            "id": 5,
                            "children": [],
                            "name": "上海市七宝xx中学",
                            "uriName": "上海教育集团-七宝中学教育集团-上海市七宝xx中学",
                            "enable": true,
                            "category": "School"
                        },
                        {
                            "id": 3,
                            "children": [],
                            "name": "上海七宝德怀特高级中学",
                            "uriName": "上海教育集团-七宝中学教育集团-上海七宝德怀特高级中学",
                            "enable": true,
                            "category": "School"
                        },
                        {
                            "id": 4,
                            "children": [],
                            "name": "上海市七宝xx小学",
                            "uriName": "上海教育集团-七宝中学教育集团-上海市七宝xx小学",
                            "enable": true,
                            "category": "School"
                        },
                        {
                            "id": 2,
                            "children": [],
                            "name": "上海市七宝中学",
                            "uriName": "上海教育集团-七宝中学教育集团-上海市七宝中学",
                            "enable": true,
                            "category": "School"
                        }
                    ],
                    "name": "七宝中学教育集团",
                    "uriName": "上海教育集团-七宝中学教育集团",
                    "enable": true,
                    "category": "Group"
                },
                {
                    "id": 2,
                    "children": [],
                    "name": "上海市七宝中学",
                    "uriName": "上海教育集团-七宝中学教育集团-上海市七宝中学",
                    "enable": true,
                    "category": "School"
                }
            ],
            "manager": null,
            "role": {
                "id": 186,
                "role": "buyer",
                "im": true,
                "cloudOffice": true,
                "contaces": true,
                "groupAvail": true,
                "newsCreate": false,
                "newsAvail": true,
                "storeCreate": false,
                "storeAvail": true,
                "crowdCreate": false,
                "crowdAvail": true,
                "infoCreate": false,
                "infoAvail": true,
                "purchasingCreate": false,
                "purchasingAvail": false,
                "staffSquareCreate": false,
                "staffSquareAvail": true,
                "supplierSquareCreate": false,
                "supplierSquareAvail": true,
                "saleInfoCreate": false,
                "saleInfoAvail": false,
                "staffTrainCreate": false,
                "staffTrainAvail": true,
                "applyForSupplier": false,
                "audit": false,
                "configurationAudit": false
            }
        },…
]
}
```

###注册(同时注册环信帐号) 
	http://vps1.taoware.com:8080/jc/users   
	示例:   
```
POST /jc/users HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
```json
{ "name":"朗多11", "gender":"男", "category":"供应商", "position":"店长", "location":"上海市-上海市-徐汇区", "address":"乐山路33号", "mobile":"18616949999", "plainPassword":"123456a", "notes":"这里是备注这里是备注这里是备注" } 
```
返回
```json
{
    "msg": "注册成功",
    "results": null
}
```

###登录 
	http://vps1.taoware.com:8080/jc/users/login?mobile=18616949668&plainPassword=123456a   
```
GET /jc/users/login?mobile=18616949668&plainPassword=123456abc HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
登录成功返回
```json
{
    "msg": "登录成功.",
    "results": [
        {
            "id": 1,
            "avatar": {
                "fileId": 154,
                "photoDescription": null,
                "thumbnailUrl": "user/1/1428565311275.jpg",
                "url": "user/1/1428565311275.jpg"
            },
            "notes": "篮球",
            "name": "斯蒂芬",
            "mobile": "18616949668",
            "gender": "女",
            "location": "上海市-上海市-浦东新区",
            "category": "外部",
            "position": "员工",
            "address": "燕郊",
            "units": [
                {
                    "id": 2,
                    "children": [],
                    "name": "上海市七宝中学",
                    "uriName": "上海教育集团-七宝中学教育集团-上海市七宝中学",
                    "enable": true,
                    "category": "School"
                },
                {
                    "id": 1,
                    "children": [
                        {
                            "id": 2,
                            "children": [],
                            "name": "上海市七宝中学",
                            "uriName": "上海教育集团-七宝中学教育集团-上海市七宝中学",
                            "enable": true,
                            "category": "School"
                        },
                        {
                            "id": 3,
                            "children": [],
                            "name": "上海七宝德怀特高级中学",
                            "uriName": "上海教育集团-七宝中学教育集团-上海七宝德怀特高级中学",
                            "enable": true,
                            "category": "School"
                        },
                        {
                            "id": 4,
                            "children": [],
                            "name": "上海市七宝xx小学",
                            "uriName": "上海教育集团-七宝中学教育集团-上海市七宝xx小学",
                            "enable": true,
                            "category": "School"
                        },
                        {
                            "id": 5,
                            "children": [],
                            "name": "上海市七宝xx中学",
                            "uriName": "上海教育集团-七宝中学教育集团-上海市七宝xx中学",
                            "enable": true,
                            "category": "School"
                        }
                    ],
                    "name": "七宝中学教育集团",
                    "uriName": "上海教育集团-七宝中学教育集团",
                    "enable": true,
                    "category": "Group"
                }
            ],
            "manager": null,
            "role": {
                "id": 186,
                "role": "buyer",
                "im": true,
                "cloudOffice": true,
                "contaces": true,
                "groupAvail": true,
                "newsCreate": false,
                "newsAvail": true,
                "storeCreate": false,
                "storeAvail": true,
                "crowdCreate": false,
                "crowdAvail": true,
                "infoCreate": false,
                "infoAvail": true,
                "purchasingCreate": false,
                "purchasingAvail": false,
                "staffSquareCreate": false,
                "staffSquareAvail": true,
                "supplierSquareCreate": false,
                "supplierSquareAvail": true,
                "saleInfoCreate": false,
                "saleInfoAvail": false,
                "staffTrainCreate": false,
                "staffTrainAvail": true,
                "applyForSupplier": false,
                "audit": false,
                "configurationAudit": false
            }
        }
    ]
}
```
密码错误返回
```json
{
    "msg": "密码错误",
    "results": null
}
```
用户不存在返回
```json
{
    "msg": "用户名不存在.",
    "results": null
}
```
###删除用户
http://vps1.taoware.com:8080/jc/users/delete?id=189
```
GET /jc/users/delete?id=189 HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache
```
```json
{
    "msg": "ok",
"results":null
}
```
修改用户密码:(post请求)   
	http://vps1.taoware.com:8080/jc/users/password/1   
```
POST /jc/users/password/1 HTTP/1.1
Host: vps1.taoware.com:8080
Content-Type: application/json
Cache-Control: no-cache

{ "oldPassword":"123456abc", "password":"123456abc" } 
```
成功返回
```json
{
    "msg": "ok",
    "results": null
}
```
失败返回
```json
{
    "msg": "原密码错误",
    "results": null
}
```