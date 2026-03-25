# API总览

## 更新基线

- 本 wiki 依据当前仓库 `master` 分支的 controller 实现整理。
- 文档更新时间：2026-03-25。

## 基础约定

### Base URL

- Web 前端默认使用 `VITE_APP_BASE_API=/api`。
- 因此前端调用 `request.get('/grade')` 时，实际请求路径是 `/api/grade`。
### 鉴权

- 当前项目是无状态 JWT 鉴权。
- 除白名单外，`/api/**` 默认都需要登录。
- 标准请求头：

```http
Authorization: Bearer <jwt>
```

- 兼容请求头：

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

- `application/json`：Web 前端标准请求格式。
- `multipart/form-data`：头像、图片、语音上传等。
- `application/x-www-form-urlencoded` 或 query/form 参数：兼容旧客户端的接口仍大量存在。

## 兼容接口

- 以下路径为兼容接口，新接入不建议使用：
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

## 已废弃接口

- 以下路径已彻底移除，不再可用：
  - `/api/kaoyan/query` → 已重命名为 `/api/graduate-exam/query`（2026-03）

## 页面索引

- [[新闻通知]]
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
- [[交互消息]]
- [[数据导出]]
- [[国际化]]
- [[系统工具接口]]
- [[社区功能接口]]
- [[微信API]]
