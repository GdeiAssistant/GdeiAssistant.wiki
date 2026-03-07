# API总览

## 更新基线

- 本 wiki 依据当前仓库 `master` 分支的 controller 实现整理。
- 旧版 wiki 中大量 `/rest/*` 路径已经移除，不再对外提供。
- 文档更新时间基于本次重写：2026-03-07。

## 基础约定

### Base URL

- Web 前端默认使用 `VITE_APP_BASE_API=/api`。
- 因此前端调用 `request.get('/grade')` 时，实际请求路径是 `/api/grade`。
- 少数历史路径不以 `/api` 开头，例如 `/alipay/app/userid`、`/qq/app/userid`，但当前代码里这两组控制器都没有启用，不能视为现网可用接口。

### 鉴权

- 当前项目是无状态 JWT 鉴权。
- 除白名单外，`/api/**` 默认都需要登录。
- 推荐请求头：

```http
Authorization: Bearer <jwt>
```

- 兼容旧客户端时，也支持：

```http
token: <jwt>
```

- 当前代码中的主要白名单：
  - `/api/auth/*`
  - `/api/userlogin`
  - `/api/userlogin/device`
  - `/api/module/*`
- `/cron/*` 是内部定时任务接口，不作为公开客户端接口文档。

### 通用返回结构

- 纯状态返回使用 `JsonResult`：

```json
{
  "code": 200,
  "success": true,
  "message": "success"
}
```

- 带数据返回使用 `DataJsonResult<T>`：

```json
{
  "code": 200,
  "success": true,
  "message": "success",
  "data": {}
}
```

- 不是每个接口都会显式写入 `code` 和 `message`，很多旧接口只保证 `success` 和 `data`。
- 未登录或令牌无效时通常返回 HTTP `401`。

### 常见请求格式

- `application/json`：当前 Web 前端主用格式。
- `multipart/form-data`：头像、图片、语音上传等。
- `application/x-www-form-urlencoded` 或 query/form 参数：兼容旧客户端的接口仍大量存在。

## 兼容与废弃说明

- 以下路径仍保留，主要用于兼容旧客户端，不建议新接入继续使用：
  - `/api/gradeQuery`
  - `/api/grade/query`
  - `/api/refreshgrade`
  - `/api/schedulequery`
  - `/api/schedule/query`
  - `/api/refreshschedule`
  - `/api/bookquery`
  - `/api/book/query`
  - `/api/bookrenew`
  - `/api/bookrenew/legacy`
  - `/api/collection/query`
  - `/api/collection/detail/query`
  - `/api/profile` `POST`
  - `/api/profile/avatar`
  - `/api/profile/nickname`

- 以下旧文档路径已经失效：
  - `/rest/*`
  - `/api/cardquery`
  - `/api/cardinfoquery`
  - `/api/sparequery`
  - `/api/evaluate`

- 支付宝和 QQ 的 app user id 接口源代码仍在仓库里，但控制器没有启用；当前后端不会注册这些路由。

## 页面索引

- [[用户登录]]
- [[用户资料]]
- [[账号绑定]]
- [[隐私配置]]
- [[实名认证]]
- [[课程成绩查询]]
- [[学期课表查询]]
- [[校园卡查询]]
- [[图书查询]]
- [[馆藏查询]]
- [[四六级查询]]
- [[系统工具接口]]
- [[社区功能接口]]
