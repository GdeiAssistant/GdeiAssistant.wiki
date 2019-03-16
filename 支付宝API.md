## 支付宝API

### Restful API

- 获取支付宝用户唯一标识信息

```restfulapi
接口地址：/alipay/app/userid
请求方法：POST
```
请求参数说明：

| 参数 | 可选 | 说明               |
| ---- | ---- | -------------------- |
| code | 否  | 支付宝小程序的凭证码 |

返回示例，正确的JSON返回结果如下：
```json
{
"success":true,
"code":null,
"message":null,
"data":"2012288321821"
}
```