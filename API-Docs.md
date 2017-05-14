## Environment
> Product: http://api.opentown.cn

> Stage: http://api.opentown.cn

> Test: http://api.opentown.cn  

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

## Topic
#### 获取Feed `/feeds?span=10` [GET]
- **Request**
  - span: 每一页获取的span天数的话题。
  - date：指定日期之前的话题
  - sticky: 是否为置顶

- **Response**
```
{
  "total_count": 1,
  "data": [
    {
      "id": "591729ce1c00009794ce70c5",
      "title": "末世之后，真相究竟在哪里？",
      "abstract": "今年上半年连续有《地平线：黎明时分》《尼尔：机械纪元》两部科幻游戏大作都采用了后启示录风格，不过究竟什么是后启示录风格？末世后我们又会获得怎样的启示？",
      "source": "",
      "status": 0,
      "img": "http://static.opentown.cn/public/upload/834522a93266404ea8ce92e56591ea80.jpg",
      "img2": "http://static.opentown.cn/public/upload/834522a93266404ea8ce92e56591ea80.jpg",
      "created_by": "admin",
      "created_at": 1494690254895,
      "start_at": 1494763200000,
      "host_id": "56a89a011400005d2d313365",
      "guests": [
        "567b7b9d1e00006e02c88a50",
        "59180e661c000011b3ce70cd"
      ],
      "followers_count": 4,
      "tags": [
        "游员竞梦🎮"
      ],
      "color": 56476,
      "auto_join": true,
      "last_statement_time": 1494690254895,
      "feed_type": 1,
      "deleted": false,
      "statements_count": 0,
      "wow_count": 0,
      "pv": 14,
      "uv": 6,
      "ad_block": 1,
      "host": {
        "id": "56a89a011400005d2d313365",
        "nickname": "tosh.0",
        "avatar": "http://static.opentown.cn/public/upload/d6cc7df2314976e48068ce9ae2c54bb7.png",
        "intro": "",
        "vinfo": "美国最污脱口秀视频独立字幕菌",
        "level": 1
      },
      "sort_date": 1494604800000,
      "order": 1
    }
  ],
  "paging": {
    "next": "/feeds?date=2017-05-12&span=2&sticky=false"
  },
  "recruits_count": 1
}
```
  