# 微信API

微信相关接口见下。按当前拦截器实现，这组接口仍受 `/api/**` 统一鉴权约束。

## GET /api/wechat/account/list

- 用途：获取校园公众号列表。
- 返回：`WechatAccount[]`
- 常见字段：
  - `index`
  - `id`
  - `biz`
  - `name`
  - `description`
  - `avatar`
  - `article`

## POST /api/wechat/app/userid

- 用途：根据微信小程序登录 `code` 换取用户标识。
- 参数：form 参数 `code`
- 返回：`WechatUserVO`

## POST /api/wechat/userattach

- 用途：绑定校园账号与微信用户。
- 参数：form 参数 `username`、`password`
- 前置条件：
  - 请求作用域中存在 `wechatUserID` attribute。
  - 常规 Web 直接调用通常不满足此前置条件。

## 工程备注

- 控制器注释中存在“公开只读”描述；按当前 `ApiAuthInterceptor` 实现，`/api/wechat/**` 运行态仍属于 JWT 保护范围。
- 如需开放未登录调用，应将 `/api/wechat` 纳入鉴权白名单。

## 相关页面

- [[新闻通知]]
- [[账号绑定]]
