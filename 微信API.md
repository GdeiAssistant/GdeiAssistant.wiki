# 微信API

当前仓库里和微信相关的 controller 主要有三组，但要注意：它们现在都落在 `/api/**` 下，因此会受到统一 JWT 拦截器影响。

## GET /api/wechat/account/list

- 说明：获取校园公众号列表。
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

- 说明：根据微信小程序登录 `code` 换取用户标识。
- 参数：form 参数 `code`
- 返回：`WechatUserVO`

## POST /api/wechat/userattach

- 说明：把当前校园账号和微信用户绑定。
- 参数：form 参数 `username`、`password`
- 注意：
  - 这个接口依赖请求里的 `wechatUserID` attribute。
  - 也就是说，它不是一个普通 Web 调用就能直接成功的接口，必须先走完整的微信授权上下文。

## 当前实现的实际限制

- 虽然 controller 注释里把部分接口描述为“公开”，但按当前 `ApiAuthInterceptor` 的实现，`/api/wechat/**` 仍然属于 JWT 保护范围。
- 如果后续希望把小程序换取用户标识接口开放给未登录用户，需要把 `/api/wechat` 加入鉴权白名单。

## 相关页面

- [[新闻通知]]
- [[账号绑定]]
