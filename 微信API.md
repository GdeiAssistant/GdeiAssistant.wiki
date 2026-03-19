# 微信API

当前 `master` 分支中，旧的微信核心接口已经移除，本页仅保留历史说明，避免旧客户端或旧文档继续引用不存在的路径。

## 当前状态

- `core/wechat` 相关 controller 已不在当前代码树中。
- 下面这些历史路径在当前 `master` 均不存在：
  - `GET /api/wechat/account/list`
  - `POST /api/wechat/app/userid`
  - `POST /api/wechat/userattach`
- 如客户端仍调用这些路径，应同步下线或迁移。

## 历史背景

- 旧 wiki 中这页曾记录公众号与微信绑定接口。
- 这些能力已不再属于当前后端公开 API 能力的一部分。
- 若后续重新引入微信能力，建议新开独立页面，按新 controller 与鉴权策略重写，而不是继续沿用本页内容。

## 相关页面

- [[新闻通知]]
- [[账号绑定]]
