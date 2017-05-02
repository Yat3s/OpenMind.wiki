## Environment
> Product: http://api.opentown.com 

> Stage: http://api.opentown.com  

> Test: http://api.opentown.com  

## Error 
如果有错误，返回error字段
```
{ 
 "error": {
    "code": 500,
    "message": "Oh oh o.O"
  }
}
```


## Authorization 
#### 获取验证码 `/auth/register/smsverifycode` [POST]
- **RequestBody**
```
{
  "phone": "15170777774",
  "client_id": "559bc02fc812414e008813b0",
  "sign": "559bc02fc@#&@（！（！@",
  "timestamp": "14230043990"
}
```
- **Response**
```
{}
```

#### 手机登录 `/auth/signin/userpass` [POST]
- **RequestBody**
```
{
  "phone": "15170777774",
  "verifyCode": "123456",
}
```
- **Response**
```
{
  "name": "Yat3s",
  "info": "info",
  ...
}
```
