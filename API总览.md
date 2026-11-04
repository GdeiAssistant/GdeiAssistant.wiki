# API总览

本页只维护跨端通用约定，不再逐接口维护路径清单。逐接口定义以 [`docs/openapi.yaml`](https://github.com/gdeiassistant/gdeiassistant/blob/master/docs/openapi.yaml) 为唯一事实源；该文件由 Controller 请求/响应类型生成，CI 通过 `checkOpenApi` 校验。

## 基础地址

- Web 前端默认使用 `VITE_APP_BASE_API=/api`，因此调用 `request.get('/grade')` 实际请求 `/api/grade`。
- 生产环境通过反向代理或同源部署访问 `/api/**`。

## 鉴权

- 默认所有 `/api/**` 需要 `Authorization: Bearer <jwt>`。
- 兼容请求头 `token: <jwt>`，新客户端不要使用。
- `/api/**` 放行前缀（完整列表以 `SettingConstantUtils.LOGIN_INTERCEPTOR_EXCEPTION_LIST` 为准）：
  - `/api/auth/login`
  - `/api/auth/logout`
  - `/api/module`
  - `/api/social/realtime`（WebSocket 握手）
- `/cron/*` 使用 `X-Cron-Secret`，属于内部任务接口，不作为客户端契约。
- Web 客户端附带 `X-Client-Type: WEB` 和 `Accept-Language`；服务端回写 `X-Request-ID`。
- 充值等幂等写接口使用 `Idempotency-Key`（兼容 `X-Idempotency-Key`）。

## 返回信封

纯状态返回使用 `JsonResult`：

```json
{
  "success": true,
  "message": "success"
}
```

带数据返回使用 `DataJsonResult<T>`：

```json
{
  "success": true,
  "message": "success",
  "data": {}
}
```

- 成功判据是 `success=true`。`code` 是历史字段，部分接口构造 `JsonResult(true)` 时为空，不要要求 `code=200`。
- 失败时 `success=false`，`message` 是可展示文本，`errorCode` 是稳定机器码。
- 头像、图片等二进制响应直接返回字节流，不使用信封。

## 错误语义

接口目前存在两套错误语义，客户端必须同时检查 HTTP 状态和 `success`：

- 新接口（包括 `/api/social/**`）：HTTP 状态码与业务错误一致，常见为 400、401、403、404、409、429、5xx，并返回 `errorCode`。
- 历史业务接口：可能返回 HTTP 200 + `success=false`。
- 不要仅凭 HTTP 200 判断成功。
- 稳定错误码示例：`AUTH_REQUIRED`、`PRIVACY_RESTRICTED`、`CLIENT_MESSAGE_CONFLICT`。

## 分页

- `start` 是从 0 开始的偏移量，`size` 是每页数量。
- 现有路径形式 `/start/{start}/size/{size}` 保留；部分列表接口固定页大小（例如 marketplace 10、delivery 25），以 OpenAPI 为准。
- 新接口使用查询参数 `start`、`size`，同一接口只使用一种分页风格。
- 支持继续翻页的列表返回 `nextStart`（或游标）和 `hasMore`。

## 命名

- 路径段使用小写 kebab-case，例如 `/api/campus-credential`、`/api/graduate-exam`。
- 资源使用复数名词；单个资源使用 `/{id}`，不要新增 `/资源/id/{id}` 形式。
- 旧路径 `/资源/id/{id}` 仍作为别名保留一个发布周期，OpenAPI 标记为 `deprecated`；新客户端只使用 `/资源/{id}`。
- 读操作使用 GET，创建使用 POST，全量替换使用 PUT，局部更新使用 PATCH，删除使用 DELETE。
- 非 CRUD 动作可以使用子资源或动作段，例如 `/conversations/{id}/read`、`/card/lost`。
- JSON 字段使用 lowerCamelCase。

## 资料更新

- 主路径是 `PATCH /api/profile`，请求体只提交发生变化的字段；缺省字段保持不变，显式 `null` 用于清空。
- `POST /api/profile` 使用同一处理器，保留给旧客户端。
- 单字段接口（如 `/api/profile/nickname`）继续可用。

## 版本与兼容

- 当前不使用 `/v1` 路径版本；OpenAPI 的 `info.version` 表示契约修订日期，不是应用版本。
- 只做向后兼容的增量修改。删除或重命名路径、字段属于破坏性变更。
- 服务端、Android、iOS、微信小程序和 Web 共享同一契约。破坏性变更必须四端确认，并保留至少一个发布周期的旧路径或字段。

## 国际化

- 客户端通过 `Accept-Language` 传递语言：`zh-CN`、`zh-HK`、`zh-TW`、`en`、`ja`、`ko`。
- 服务端错误 `message` 会本地化；`errorCode` 不本地化，客户端应基于它分支。
- 动态内容翻译由服务端白名单控制；法律文本始终显示中文原版。

## WebSocket

- `/api/social/realtime` 是 WebSocket 握手路径，不在 OpenAPI 中。
- 握手后首帧发送认证信息，5 秒内未认证会被关闭。
- 详细行为见 [`social-messaging-implementation.zh-CN.md`](https://github.com/gdeiassistant/gdeiassistant/blob/master/docs/social-messaging-implementation.zh-CN.md)。

## 历史页面

旧版按功能拆分的接口页面已移除。删除的页面仍可在 Wiki 页面历史中查看；当前接口以 OpenAPI 契约和接口约定为准。
