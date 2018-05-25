```
API 網址： https://www.thef2e.com/api/{router功能路由}
```

## API 列表
1. [報名驗證](#報名驗證)
2. [報名人數](#報名人數)


## 報名驗證
```
[API]: /isSignUp
[方法]: post
[參數]:
  {
    "email": "hexscholl@test.com"
  }
[成功回應]
  {
    "success": true,
    "message": "報名成功！",
    "nickName": "gonsakon",
    "timeStamp": 1527035405000
  }
[失敗回應]: 未報名成功
  {
    "success": false,
    "message": "此 Mail 尚未報名"
  }
[失敗回應]: 參數錯誤
  {
    "success": false,
    message: 'email 參數未提供'
  }

```
## 報名人數
```
[API]: /signUpTotal
[方法]: get
[成功回應]
  {
    "success": true,
    "total": 899
  }
```