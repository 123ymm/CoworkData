# CoworkData Persistence API 接口文档

## 0. 工程包结构（Spring Boot + MyBatis）

```
com.huawei.coworkdata
├── controller/     # REST 接口层，接收 HTTP 请求
├── service/        # 业务接口（XxxService）
│   └── impl/       # 业务实现（XxxServiceImpl）
├── mapper/         # 数据访问层（MyBatis-Plus Mapper）
├── entity/         # 数据库表实体
├── dto/            # 请求/响应对象
├── config/         # Spring / MyBatis 配置
└── util/           # 工具类
```

调用链：`Controller` → `Service` → `Mapper` / `JdbcTemplate` → openGauss 7.0.0-RC3。

## 1. 概述

**CoworkData 是一个数据持久化服务。**

客户端（地端 cowork、Host 或其他服务）调用 HTTP 接口上传、查询回放与持久化入库；数据落在 openGauss 7.0.0-RC3（会话投影、领域事件、SSE 历史、快照等）。当前使用 PostgreSQL JDBC 驱动，代码和 Python 模块中的 Postgres 名称予以保留。

能力来源上对齐 `IpMasterCoworkPy` 的 `persistence` 层对外方法，并以 REST 形式对外提供。

| 项 | 说明 |
|---|---|
| **服务定位** | 数据持久化服务（上传 / 入库 / 查询 / 回放） |
| **Base URL** | `http://localhost:8080`（未配置 `server.port`，Spring Boot 默认 8080） |
| **Content-Type** | JSON 接口为 `application/json`；ZIP 下载为 `application/zip` |
| **鉴权** | `/api/**` 当前 **免认证**（开发配置）；生产请加鉴权 |
| **对应 Python** | `ipmastercowork.persistence`（不含 `migrations.py`、`models.py`、`_` 私有方法） |
| **项目说明** | 见仓库根目录 [README.md](../README.md) |

---

## 2. 路由设计思路

统一前缀 `/api`（已去掉 `persistence`），按资源域分层：

```
/api/
├── sessions/              ← 会话同步 + 投影读写（SessionController）
├── events/                ← 事件落库 / 流水线 / 快照（EventPersistenceController）
├── event-persister/       ← EventPersister
├── projection-updater/    ← ProjectionUpdater
├── snapshot-writer/       ← SnapshotWriter
├── skill-reporter/        ← SkillReporter
├── reconcile/             ← reconcile_stranded_running_sessions
├── user-profiles/         ← OAuth 用户字典（UserProfileController）
├── db/                    ← 库初始化、全量 / 按日期下载
└── test/                  ← 连通性测试
```

设计原则：

1. **读写在路径上区分**：`GET` 查询、`POST` 创建/触发、`PUT` 更新、`DELETE` 软删。
2. **会话 ID 放路径**：`/sessions/{sessionId}/...`。
3. **会话全量事件回放**走 `GET /sessions/{sessionId}/events`（不再用 `/events/sessions/{id}`）。
4. **流水线**：`POST /events/pipeline` 一次完成落库 → 投影 → 快照。
5. **列表按用户**：`GET /sessions?userId=`（必须传参；当前兼容按工号或 surrogate_id 查询，不提供无条件全量列表）。

典型调用关系：

```text
Host / 前端 ──HTTP──▶ CoworkData REST
                         ├─ sessions 投影表
                         ├─ events 事件表
                         ├─ snapshots 快照表
                         └─ session_sse_events
```

---

## 3. 公共数据模型

### 3.1 EventDto（事件）

对应 Python `ctx_weft.core.events.Event`，用于写事件、流水线、订阅器。

```json
{
  "id": "01HXXX...",
  "runId": "run_abc",
  "sequence": 42,
  "sessionId": "ses_xxx",
  "type": "SessionCreated",
  "timestamp": "2026-08-24T12:00:00+08:00",
  "tenantId": "default",
  "taskId": "tsk_xxx",
  "agentId": "agt_xxx",
  "payload": { "user_prompt": "你好" },
  "metadata": {},
  "causationId": null
}
```

常见 `type`：`SessionCreated`、`SessionFinished`、`TaskCreated`、`TaskFinished`、`RunFinished` 等（与 Python `EventType` 字符串一致）。

### 3.2 SessionRecordDto（会话投影）

对应 Python `SessionRecord`。

```json
{
  "id": "ses_xxx",
  "tenantId": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee:my-cowork",
  "userId": "w30040833",
  "surrogateId": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
  "coworkId": "my-cowork",
  "source": "local",
  "installId": "11111111-2222-3333-4444-555555555555",
  "userPrompt": "用户首条输入",
  "status": "RUNNING",
  "goal": "",
  "rootAgentId": "agt_root",
  "llmProvider": "openai",
  "llmModel": "gpt-4",
  "tokenBudget": 200000,
  "failureCounter": 0,
  "config": { "template_id": "tpl_xxx" },
  "workspace": "/path/to/workspace",
  "lastUploadIndex": 0,
  "deleteAt": null,
  "createdAt": "2026-08-24T12:00:00+08:00",
  "updatedAt": "2026-08-24T12:00:00+08:00"
}
```

合法 `status`：`RUNNING`、`SUCCEEDED`、`FAILED`、`CANCELED`、`INTERRUPTED`、`PAUSED_HITL`、`PAUSED`。

- **`userId`**：W3 工号，对应 `sessions.user_id` 和 `user_profile.user_id`；`user_profile.username` 为展示姓名
- **`surrogateId`**：substrate JWT `sub`，对应 `sessions.surrogate_id`
- **`tenantId`**：`{surrogateId}:{coworkId}`；缺一侧时可能仍为历史值 `default`
- **`source`**：`local`（地端上传）或 `cloud`
- **`installId`**：Electron 安装 UUID
- `lastUploadIndex`：地端 cowork 上次上传到的进度索引，默认 `0`
- `deleteAt`：软删时间；`null` 表示未删除。列表/查询自动过滤已软删行

### 3.3 RunSnapshotDto（运行快照）

对应 Python `RunSnapshot`。

```json
{
  "id": "snp_xxx",
  "runId": "run_abc",
  "sessionId": "ses_xxx",
  "lastEventId": "01HXXX...",
  "lastEventSequence": 42,
  "stateBlob": { "session_id": "ses_xxx" },
  "snapshotReason": "periodic",
  "snapshotAt": "2026-08-24T12:00:00+08:00"
}
```

### 3.4 Task 字典（load_tasks 返回）

前端形态，含 `is_daemon`（调用方展示前应 `pop` 掉）。

```json
{
  "id": "tsk_xxx",
  "session_id": "ses_xxx",
  "status": "ACTIVE",
  "title": "任务标题",
  "description": "",
  "user_prompt": "",
  "assigned_agent_id": "agt_xxx",
  "creator_agent_id": "agt_xxx",
  "settings": {},
  "result": null,
  "outputs": null,
  "error": null,
  "created_at": "2026-08-24T12:00:00+08:00",
  "updated_at": "2026-08-24T12:00:00+08:00",
  "is_daemon": false
}
```

### 3.5 其他请求体

**AppendSseEventRequest**

```json
{ "eventJson": "{\"type\":\"message\",\"content\":\"hello\"}" }
```

**SaveWorkspaceRequest**

```json
{ "workspace": "D:/work/user_xxx/project" }
```

**UpdateSessionStatusRequest**

```json
{ "status": "INTERRUPTED" }
```

**SessionsStoreRequest**（SkillReporter 用户上下文）

```json
{
  "entries": [
    {
      "sessionId": "ses_abc123",
      "workspace": "D:/work/user_xxx",
      "userInfo": { "username": "zhangsan" }
    }
  ]
}
```

---

## 4. Session API（统一）

**Controller：** `SessionController`  
**前缀：** `/api/sessions`

地端同步与投影读写已合并为一套接口；冲突处以同步接口为准。

| 方法 | 路径 | 作用 |
|------|------|------|
| `GET` | `/api/sessions?userId={userId}` | 查某个人的全部会话列表（**必须**带 `userId`） |
| `GET` | `/api/sessions/active` | 投影表中 `status=RUNNING` 的 session id |
| `GET` | `/api/sessions/{sessionId}` | 单条会话投影；不存在 → **404** |
| `GET` | `/api/sessions/{sessionId}/upload-watermark` | 查询上次上传水位 |
| `POST` | `/api/sessions/{sessionId}/upload` | 增量上传事件并推进水位 |
| `GET` | `/api/sessions/{sessionId}/events` | 会话回放：领域事件表 `events` 全量（按 id 升序） |
| `DELETE` | `/api/sessions/{sessionId}` | 软删（写 `delete_at`）；不存在 → **404**；**204** |
| `GET` | `/api/sessions/{sessionId}/tasks` | 该会话任务列表 |
| `PUT` | `/api/sessions/{sessionId}/tasks` | 提交任务对象数组，按任务 ID 新增 / 更新 |
| `POST` | `/api/sessions/{sessionId}/sse-events` | 追加前端 SSE 历史（表 `session_sse_events`）；**201** |
| `GET` | `/api/sessions/{sessionId}/sse-events` | 读取前端 SSE 历史（表 `session_sse_events`，非领域 `events`） |
| `DELETE` | `/api/sessions/{sessionId}/sse-events` | 清空 SSE 历史，不作为有效上传记录 |
| `PUT` | `/api/sessions/{sessionId}/workspace` | 写入 workspace |
| `GET` | `/api/sessions/{sessionId}/workspace` | 读取 workspace |
| `GET` | `/api/sessions/{sessionId}/status` | 读取 status |
| `PUT` | `/api/sessions/{sessionId}/status` | 更新 status |
| `PUT` | `/api/sessions/{sessionId}/last-upload-index` | 直接设置上传水位（调试/补偿用） |

> **`events` vs `sse-events`**：`/events` 读写领域事件表 `events`（恢复/回放真相源）；`/sse-events` 读写 `session_sse_events`（已翻译成前端协议的 SSE 消息历史，不含 text_delta 等）。二者不是同一张表。

### 调用示例

```bash
# 按用户列表（此例使用 surrogate_id，也兼容工号）
curl "http://localhost:8080/api/sessions?userId=aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"

# 上传水位
curl http://localhost:8080/api/sessions/ses_abc123/upload-watermark

# 增量上传
curl -X POST http://localhost:8080/api/sessions/ses_abc123/upload \
  -H "Content-Type: application/json" \
  -d '{
    "userId": "w30040833",
    "surrogateId": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee",
    "coworkId": "my-cowork",
    "source": "local",
    "installId": "11111111-2222-3333-4444-555555555555",
    "tenantId": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee:my-cowork",
    "uploadIndex": 50,
    "events": [
      {
        "id": "01HABCDEF",
        "runId": "run_1",
        "sequence": 1,
        "sessionId": "ses_abc123",
        "type": "SessionCreated",
        "timestamp": "2026-08-24T12:00:00+08:00",
        "tenantId": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee:my-cowork",
        "payload": { "user_prompt": "你好", "user_id": "w30040833", "surrogate_id": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee", "cowork_id": "my-cowork" }
      }
    ]
  }'

# 回放全部事件
curl http://localhost:8080/api/sessions/ses_abc123/events

# 单条会话
curl http://localhost:8080/api/sessions/ses_abc123

# 任务 / workspace / status
curl http://localhost:8080/api/sessions/ses_abc123/tasks
curl -X PUT http://localhost:8080/api/sessions/ses_abc123/workspace \
  -H "Content-Type: application/json" \
  -d '{"workspace":"D:/work/user_xxx/project"}'
curl -X PUT http://localhost:8080/api/sessions/ses_abc123/status \
  -H "Content-Type: application/json" \
  -d '{"status":"INTERRUPTED"}'

# 软删
curl -X DELETE http://localhost:8080/api/sessions/ses_abc123
```

增量上传说明：

- `userId`：写入 `sessions.user_id`（**W3 工号**）
- `surrogateId`：写入 `sessions.surrogate_id`（**JWT sub**）
- `coworkId` / `source` / `installId` / `tenantId`：写入对应列；`tenantId` 缺省且 surrogate+cowork 齐全时服务端拼 `{surrogateId}:{coworkId}`
- `userPrompt` / `goal` / `llmProvider` / `llmModel`：补全 `ensureSessionForUpload` 空壳投影（仅覆盖云端空值）
- `title`：用户手动标题；地端非空则覆盖云端（允许改名后再同步）
- `configJson`：地端完整 `config_json`；与云端 merge（地上游同键覆盖）
- `bashReviewMode`：会话当前审核模式，非空时更新 `sessions.bash_review_mode`；省略时保留原值，未知值为 null。空事件上传同样支持更新。
- `uploadIndex`：新水位；省略则为「旧水位 + 新写入事件数」
- 事件按 `id` 幂等；`uploadIndex < 当前水位` → **409**
- 新写入事件的投影失败会回滚整批（含 append），水位不前进，便于地端重试重放
- 会话不存在时自动创建最小投影行；随后 `SessionCreated` 会回填空壳上的投影字段

成功响应示例（实际计数和水位以返回值为准）：

```json
{
  "sessionId": "ses_abc123",
  "previousUploadIndex": 0,
  "lastUploadIndex": 50,
  "acceptedEventCount": 1,
  "skippedEventCount": 0
}
```

`acceptedEventCount` 是实际新增事件数，`skippedEventCount` 是已存在而跳过的事件数，不表示整个客户端同步轮次完成。
新增会话、事件或实际投影变化会在同一事务写入 `session_upload_daily`；汇总失败也会回滚本次上传。
老会话当天发生增量写入同样计入当天；完全相同内容重传、仅修改水位不会产生新的有效上传。
一条日汇总代表“某会话在某天有成功业务写入”，不是一次请求一条。任务、SSE、快照、memory 等其他写入路径也会记录，详见[上传日期口径](UPLOAD_DATE_EXPORT.md)。

---

## 5. Event 与快照 API

**Controller：** `EventPersistenceController`  
**前缀：** `/api/events`

| 方法 | 路径 | 作用 |
|------|------|------|
| `POST` | `/api/events` | 仅追加一条事件；**201** |
| `POST` | `/api/events/pipeline` | 落库 + 投影 + 快照 |
| `GET` | `/api/events/sessions/{sessionId}/types?types=...` | 按类型过滤事件 |
| `GET` | `/api/events/active-session-ids` | 按事件日志判断仍 active 的 session |
| `GET` | `/api/events/last-activity-times` | 各 session 最后活动时间 |
| `GET` | `/api/events/sessions/{sessionId}/after/{afterEventId}` | 增量事件 |
| `POST` | `/api/events/sessions/{sessionId}/snapshots` | 写快照；**201** |
| `GET` | `/api/events/sessions/{sessionId}/snapshots/latest` | 最新快照 |

> 全量回放请用 `GET /api/sessions/{sessionId}/events`，不再提供 `GET /api/events/sessions/{sessionId}`。

### `last-activity-times` 查询参数

| 参数 | 必填 | 说明 |
|------|------|------|
| `excludeTypes` | 否 | 排除的事件类型；默认排除 `SessionStatusChanged`（避免 recovery 污染排序） |

### `pipeline` 做了什么

等价于依次调用：

1. `EventPersister.on_event` — 跳过瞬态事件，写入 `events`
2. `ProjectionUpdater.on_event` — 更新 `sessions` / `tasks` 投影
3. `SnapshotWriter.on_event` — `RunFinished` 周期性 / `SessionFinished` 时写快照

**Host 发事件的推荐路径：** `POST /api/events/pipeline`。

### 调用示例

```bash
# 仅落库
curl -X POST http://localhost:8080/api/events \
  -H "Content-Type: application/json" \
  -d '{
    "id": "01HABCDEF",
    "runId": "run_1",
    "sequence": 1,
    "sessionId": "ses_abc123",
    "type": "SessionCreated",
    "timestamp": "2026-08-24T12:00:00+08:00",
    "tenantId": "default",
    "payload": { "user_prompt": "你好", "tenant_id": "default" }
  }'

# 流水线（推荐）
curl -X POST http://localhost:8080/api/events/pipeline \
  -H "Content-Type: application/json" \
  -d @event.json

# 按类型读事件
curl "http://localhost:8080/api/events/sessions/ses_abc123/types?types=SessionFinished"

# 最后活动时间
curl "http://localhost:8080/api/events/last-activity-times"
curl "http://localhost:8080/api/events/last-activity-times?excludeTypes=SessionStatusChanged"

# 增量事件
curl http://localhost:8080/api/events/sessions/ses_abc123/after/01HABCDEF

# 最新快照
curl http://localhost:8080/api/events/sessions/ses_abc123/snapshots/latest

# 写入快照
curl -X POST http://localhost:8080/api/events/sessions/ses_abc123/snapshots \
  -H "Content-Type: application/json" \
  -d '{
    "id": "snp_xxx",
    "runId": "run_1",
    "lastEventId": "01HABCDEF",
    "lastEventSequence": 1,
    "stateBlob": { "session_id": "ses_abc123" },
    "snapshotReason": "manual",
    "snapshotAt": "2026-08-24T12:00:00+08:00"
  }'
```

---

## 6. 流水线 / 订阅器 API（EventBus 订阅者）

**Controller：** `PersistencePipelineController`  
**前缀：** `/api`

| 方法 | 路径 | Python | 作用 |
|------|------|--------|------|
| `POST` | `/api/event-persister/on-event` | `EventPersister.on_event` | 只把事件写入 `events`（跳过 text_delta 等瞬态类型） |
| `POST` | `/api/projection-updater/on-event` | `ProjectionUpdater.on_event` | 只根据事件更新 sessions/tasks 投影 |
| `POST` | `/api/snapshot-writer/on-event` | `SnapshotWriter.on_event` | 只处理快照计数与写入 |
| `POST` | `/api/snapshot-writer/close` | `SnapshotWriter.close` | 关闭快照 writer 内存状态 |
| `POST` | `/api/skill-reporter/on-event` | `SkillReporter.on_event` | Skill 任务计时与上报逻辑 |
| `POST` | `/api/skill-reporter/close` | `SkillReporter.close` | 关闭 skill reporter |
| `POST` | `/api/reconcile/stranded-running-sessions` | `reconcile_stranded_running_sessions` | 校正「投影 RUNNING 但事件已终态」的会话 |

**reconcile 响应：**

```json
{ "reconciled": 2 }
```

`reconciled` 为本次修正条数。适用场景：启动后 recovery 之后调用，把投影表与事件真相对齐。

### 调用示例

```bash
curl -X POST http://localhost:8080/api/event-persister/on-event \
  -H "Content-Type: application/json" \
  -d @event.json

curl -X POST http://localhost:8080/api/projection-updater/on-event \
  -H "Content-Type: application/json" \
  -d @event.json

curl -X POST http://localhost:8080/api/reconcile/stranded-running-sessions
```

---

## 7. 数据库初始化 API（沿用 Python postgres.__init__ 命名）

**Controller：** `DbInitController`  
**前缀：** `/api/db`

| 方法 | 路径 | Python | 作用 |
|------|------|--------|------|
| `GET` | `/api/db/resolve-url?url=...` | `resolve_db_url` | 把 shorthand URL 转成 async 驱动 URL（工具方法） |
| `POST` | `/api/db/tables` | `create_tables` | 执行 `schema.sql` 建表 |
| `POST` | `/api/db/session-factory?databaseUrl=...` | `create_session_factory` | 返回解析后的 URL 与驱动提示（Java 侧无 factory 对象） |
| `POST` | `/api/db/init?databaseUrl=` | `init_db` | 建表 + 返回初始化信息；`databaseUrl` 可选 |
| `POST` | `/api/db/migrate-schema` | （Java） | 幂等执行 V2–V8 DDL（补列 / DEFAULT / 双身份 / user_profile 工号+姓名）；**不做**身份映射 |
| `POST` | `/api/db/migrate-identity` | （Java） | 执行 V4 DDL + 工号 `user_id`→surrogate 映射（需 `substrate.base-url`） |
| `PUT` | `/api/db/skill-reporter/sessions-store` | `set_sessions_store` | 注入 SkillReporter 用的 session 用户上下文 |

### 调用示例

```bash
curl "http://localhost:8080/api/db/resolve-url?url=postgresql://cowork:cowork123@localhost:5432/coworkdata"

curl -X POST http://localhost:8080/api/db/tables

curl -X POST http://localhost:8080/api/db/init

# 旧版本迁移入口：先审核 V2–V8 脚本与目标数据库的兼容性
curl -X POST http://localhost:8080/api/db/migrate-schema

curl -X PUT http://localhost:8080/api/db/skill-reporter/sessions-store \
  -H "Content-Type: application/json" \
  -d '{"entries":[{"sessionId":"ses_abc","userInfo":{"username":"zhangsan"}}]}'
```

说明：应用启动时 `spring.sql.init.mode=always` 也会执行 `schema.sql`，一般不必再调 `/tables`。

上述旧迁移接口不等同于上传日汇总迁移。当前 RC3 环境应先检查旧迁移 SQL（V8 仍保留 `ON CONFLICT`），不要将 `/migrate-schema` 当作本次汇总修复的必做步骤。自动建表与手动回填的区别见[部署说明](DEPLOYMENT.md)。

### 7.1 数据下载 API

**Controller：** `DbExportController`；返回 `application/zip` 和附件文件名。

| 方法 | 路径 | 范围 |
|---|---|---|
| `GET` | `/api/db/export-all` | 导出白名单中的全部业务数据 |
| `GET` | `/api/db/export-by-upload-date?startDate=2026-10-19&endDate=2026-10-20` | 导出日期范围内有有效上传的会话及完整关联数据 |

日期参数必填、格式 `yyyy-MM-dd`、按 `Asia/Shanghai` 计算，包含起止当天。缺参、格式错误或开始晚于结束返回 **400**。没有匹配会话时仍返回 **200** 和有效 ZIP，业务数据数组为空。

```bash
curl --fail -o coworkdata-all.zip 'http://localhost:8080/api/db/export-all'
curl --fail -o coworkdata-range.zip 'http://localhost:8080/api/db/export-by-upload-date?startDate=2026-10-19&endDate=2026-10-20'
# 首页“2026年10月19日之前（历史数据）”实际请求；需先完成历史回填
curl --fail -o coworkdata-legacy.zip 'http://localhost:8080/api/db/export-by-upload-date?startDate=2026-10-18&endDate=2026-10-18'
```

全量包含 `sessions`、`tasks`、`events`、`session_sse_events`、`snapshots`、`memory_events`、`memory_subscriptions`、`agent_templates`、`user_profile`、`cowork`、`cowork_permission`。日期导出不含 `agent_templates`，共享用户与 cowork 信息仅保留选中会话引用的数据。

ZIP 包含按表命名的 JSON 数组、`manifest.json` 和 `export-summary.json`。汇总表与历史基线表不是业务导出表；全量下载也不是包含全部数据库对象的物理备份。

日期筛选只用来选择会话，不按各事件创建时间裁剪，不提供历史时点还原。日期导出使用只读一致性快照；全量导出当前不使用跨表统一快照。

服务分批查询并直写 HTTP，不在服务器预生成 ZIP。日期接口设置 `Cache-Control: no-store`、`X-Accel-Buffering: no`；代理和客户端仍需匹配超时。响应开始后失败可能留下不完整 ZIP，即使已收到 200 也需检查解压结果。

前端入口为 `src/main/resources/static/index.html`。详细口径、迁移与故障排查见[上传日期导出](UPLOAD_DATE_EXPORT.md)。

---

## 8. 测试接口

**Controller：** `TestController`  
**前缀：** `/api/test`

| 方法 | 路径 | 作用 |
|------|------|------|
| `GET` | `/api/test/hello?name=world` | 健康检查 / 连通性测试 |

```bash
curl "http://localhost:8080/api/test/hello?name=CoworkData"
```

响应：

```json
{
  "message": "Hello, CoworkData!",
  "timestamp": "2026-08-24T13:00:00",
  "status": "ok"
}
```

---

## 9. 典型业务流程

### 9.1 创建会话（Host 侧发事件）

```text
1. POST /api/events/pipeline
   type=SessionCreated → 投影表出现 RUNNING 会话

2. PUT /api/sessions/{id}/workspace
   写入 agent 工作目录

3. GET /api/sessions/{id}
   前端拉会话详情
```

### 9.2 崩溃恢复

```text
1. GET /api/events/active-session-ids
   事件层判断哪些 session 仍 active

2. GET /api/sessions/active
   投影层 RUNNING 列表

3. PUT /api/sessions/{id}/status
   把需恢复的标 INTERRUPTED

4. POST /api/reconcile/stranded-running-sessions
   修正投影与事件不一致

5. GET /api/events/sessions/{id}/snapshots/latest
   加速 replay
```

### 9.3 软删会话

```text
DELETE /api/sessions/{id}
→ 写入 delete_at（软删）；关联 events/tasks 保留
```

### 9.4 按用户列表 + 活动时间

```text
GET /api/sessions?userId=w30040833
GET /api/events/last-activity-times
→ 用 last_activity 覆盖展示时间，避免 updated_at 被 recovery 污染
```

### 9.5 地端增量同步

```text
1. GET /api/sessions/{id}/upload-watermark
2. POST /api/sessions/{id}/upload   （带 userId + events + uploadIndex）
3. GET /api/sessions/{id}/events    （云端回放校验）
```

---

## 9.6 Agent Templates API

**Controller：** `AgentTemplateController`  
**前缀：** `/api/agent-templates`

| 方法 | 路径 | 作用 |
|------|------|------|
| `GET` | `/api/agent-templates` | 列出全部模板元数据 |
| `GET` | `/api/agent-templates/{id}` | 单条；不存在 → **404** |
| `PUT` | `/api/agent-templates/{id}` | upsert（id 在路径） |
| `DELETE` | `/api/agent-templates/{id}` | 删除；不存在 → **404** |

对应 Python `TemplateStore` DB 模式。

---

## 9.6.1 User Profiles API

**Controller：** `UserProfileController`  
**前缀：** `/api/user-profiles`

地端用户字典：`user_id` = **W3 工号**，`username` = **展示姓名**（张三/李四）。与 `sessions.user_id`（同为工号）对齐。

| 方法 | 路径 | 作用 |
|------|------|------|
| `GET` | `/api/user-profiles` | 全量 |
| `GET` | `/api/user-profiles/{userId}` | 单条；不存在 → **404** |
| `PUT` | `/api/user-profiles/{userId}` | upsert；`username` 可为 `""` |
| `DELETE` | `/api/user-profiles/{userId}` | 删除；不存在 → **404** |

```json
{ "userId": "w30040833", "username": "张三" }
```

地端在会话增量上传时，若能解析到工号，会一并 upsert（姓名取 `displayName`，没有则空串）。

---

## 9.6.2 Cowork / Cowork Permission API

**Controller：** `CoworkController`

| 方法 | 路径 | 作用 |
|------|------|------|
| `GET` | `/api/coworks` | 列出全部 cowork |
| `GET` | `/api/coworks/{coworkId}` | 单条 |
| `PUT` | `/api/coworks/{coworkId}` | upsert；body 可含 `name` |
| `DELETE` | `/api/coworks/{coworkId}` | 删除（顺带删 permission） |
| `GET` | `/api/cowork-permissions/{coworkId}` | 读 LLM 权限 |
| `PUT` | `/api/cowork-permissions/{coworkId}` | upsert；`llm` 为 JSON 数组文本 |
| `DELETE` | `/api/cowork-permissions/{coworkId}` | 删权限行 |

```json
{ "coworkId": "my-cowork", "name": "My Cowork" }
{ "coworkId": "my-cowork", "llm": "[\"HIS:dfa_DeepSeek-V4-Flash\",\"nis-self:dfa_glm-52\"]" }
```

`cowork_permission.llm` 为 JSON 文本数组，元素格式为 **`账号:模型名`**（与地端套件 `llm.allow` + `llm.define.models` 展开一致）。

---

## 9.7 会话导出 bundle

**路径：** `GET /api/sessions/{sessionId}/export-bundle`

返回 JSON，key 为表名（snake_case），value 为行数组。Host 据此组装 gzip SQLite。

包含表：`sessions`、`tasks`、`events`、`session_sse_events`、`snapshots`、`memory_events`、`memory_subscriptions`（memory 表不存在时为空数组）。

---

## 9.8 会话导入 bundle

**路径：** `POST /api/sessions/import-bundle`

请求体与 export-bundle 同形（Host 在本地完成 id 重映射后 POST）。响应：

```json
{ "sessionId": "imp_xxx" }
```

---

## 9.9 Memory API

**Controller：** `MemoryController`  
**前缀：** `/api/memory`

| 方法 | 路径 | Python |
|------|------|--------|
| `POST` | `/api/memory/ingest` | `PostgresMemoryProvider.ingest` |
| `POST` | `/api/memory/fold` | `PostgresMemoryProvider.fold` |
| `POST` | `/api/memory/load-view-raw` | `load_view` 原始行（Host 侧 `normalize_view`） |
| `GET` | `/api/memory/recall-topic?topic=&since=` | `recall_topic` |
| `POST` | `/api/memory/subscriptions` | `subscribe_topic` |
| `GET` | `/api/memory/subscriptions?sessionId=&taskId=` | `list_subscriptions` |
| `GET` | `/api/memory/describe` | `describe` |

---

## 10. Python ↔ HTTP 对照速查

| Python 模块 / 类 | REST 前缀 |
|------------------|-----------|
| 地端同步（新） | `/api/sessions`（watermark / upload / events / ?userId=） |
| `postgres.state_store.PostgresStateStore` | `/api/sessions` |
| `postgres.event_store.PostgresEventStore` | `/api/events` |
| `event_persister.EventPersister` | `POST /api/event-persister/on-event` |
| `postgres.projection_updater.ProjectionUpdater` | `POST /api/projection-updater/on-event` |
| `snapshot_writer.SnapshotWriter` | `POST /api/snapshot-writer/*` |
| `skill_reporter.SkillReporter` | `POST /api/skill-reporter/*` + `PUT /api/db/skill-reporter/sessions-store` |
| `postgres.reconcile.reconcile_stranded_running_sessions` | `POST /api/reconcile/stranded-running-sessions` |
| `postgres.__init__` | `/api/db/*` |
| `providers.templates.store.TemplateStore` | `/api/agent-templates` |
| `observability.cowork_data_sync`（user_profile upsert） | `/api/user-profiles` |
| `providers.memory.postgres.PostgresMemoryProvider` | `/api/memory/*` |
| `observability.session_export.export_session_db` | `GET /api/sessions/{id}/export-bundle` → Host 组装 SQLite |
| `observability.session_import.import_session_db` | `POST /api/sessions/import-bundle` |

---

## 11. 注意事项

1. **两套 active 列表**：`/sessions/active`（投影 `RUNNING`）与 `/events/active-session-ids`（事件逻辑）判据不同，recovery 以事件层为主。
2. **瞬态事件**：`text_delta`、`reasoning_delta` 等不会落库，也不会驱动投影/快照。
3. **会话列表**：必须带 `userId`；全量无条件列表已移除。
4. **全量回放**：使用 `GET /api/sessions/{id}/events`。
5. **软删**：`DELETE /api/sessions/{id}` 写 `delete_at`，不物理删关联数据。
6. **鉴权**：当前 `/api/**` 为 `permitAll`，生产请加鉴权。
7. **数据库**：openGauss 7.0.0-RC3；连接配置见 `application.yml`，表结构见 `schema.sql`，部署与验收见 [DEPLOYMENT.md](DEPLOYMENT.md)。
