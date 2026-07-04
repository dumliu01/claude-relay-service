# 用户提示词与模型回复记录（QuestionRecord）技术方案

> 日期：2026-06-18
> 分支：feature/question_record
> 范围：在现有 `request_detail` 模块上扩展，新增「完整请求 prompt + 完整模型响应文本」的记录与后台查看能力。本期仅覆盖 **Claude 系**（官方 / Console / Bedrock / CCR）路径。

## 背景与决策摘要

项目已有一套完整的「请求明细记录 + 后台查看」功能（`request_detail` / RequestDetails），包含 Redis 存储、admin 路由、前端列表页与详情弹窗，但存在两个缺口正好是本需求所要：

- ❌ 未记录模型**响应文本**
- ⚠️ 请求体只存了**脱敏 + 截断（80 字符）的预览快照**，不是完整 prompt

本方案在此基础上扩展，关键决策（已与需求方确认）：

| 决策项 | 结论 |
|---|---|
| 实现方向 | 扩展现有 `request_detail` 模块（复用存储/路由/前端） |
| 内容范围 | **完整 prompt + 完整响应文本，不截断** |
| 平台范围 | 先做 Claude 系（官方 / Console / Bedrock / CCR） |
| 存储安全 | 内容 **AES 加密**存储（复用 `commonHelper` 加密器） |
| 默认开关 | **默认关闭**，管理后台可开关；保留时长可配置 |

---

## 1. 架构设计 / 模块设计

完整对话内容（可能数 MB）**不塞进轻量索引记录** `request_detail:item:{id}`（该记录用于列表分页，会被批量读取），而是拆到**独立的内容键** `request_detail:content:{id}`，仅在查看详情时按需读取并解密。

### 1.1 涉及模块与职责

```mermaid
flowchart TB
  subgraph Route["框架层 src/routes"]
    API["api.js<br/>Claude 主路由<br/>(流式/非流式分支)"]
    ADMIN["admin/requestDetails.js<br/>后台查看接口"]
    CFG["admin/claudeRelayConfig.js<br/>采集开关配置接口"]
  end

  subgraph Relay["用例层 src/services/relay"]
    REL["claudeRelayService.js<br/>SSE/非流式响应捕获<br/>★新增:累积响应文本"]
  end

  subgraph Svc["实体层/服务层 src/services"]
    AKS["apiKeyService.js<br/>recordUsageWithDetails<br/>_captureRequestDetail<br/>★透传 fullRequestBody+responseText"]
    RDS["requestDetailService.js<br/>captureRequestDetail / getRequestDetail<br/>★新增内容键读写+加解密"]
    RCS["claudeRelayConfigService.js<br/>★新增 3 个配置项"]
  end

  subgraph Infra["基础设施层 src/utils"]
    HELP["requestDetailHelper.js<br/>createRequestDetailMeta<br/>★透传 responseText"]
    ENC["commonHelper.js<br/>AES 加密器 encrypt/decrypt"]
  end

  subgraph Store["Redis"]
    ITEM["request_detail:item:{id}<br/>(轻量索引记录, 不变)"]
    CONTENT["request_detail:content:{id}<br/>★新增:加密完整内容"]
    IDX["request_detail:index:day:{day}<br/>(时间索引, 不变)"]
  end

  subgraph Web["前端 web/admin-spa"]
    LIST["RequestDetailsView.vue<br/>列表页(基本不变)"]
    MODAL["RequestDetailModal.vue<br/>★新增:完整请求/响应展示区"]
    CFGV["配置页<br/>★新增开关项"]
  end

  API --> REL
  REL --> AKS
  API --> AKS
  AKS --> RDS
  AKS --> HELP
  RDS --> RCS
  RDS --> ENC
  RDS --> ITEM
  RDS --> CONTENT
  RDS --> IDX
  ADMIN --> RDS
  CFG --> RCS
  LIST --> ADMIN
  MODAL --> ADMIN
  CFGV --> CFG
```

### 1.2 模块改动清单

| 模块 | 文件 | 改动 |
|---|---|---|
| 配置服务 | `src/services/claudeRelayConfigService.js` | `DEFAULT_CONFIG` 新增 3 个字段 |
| 响应捕获 | `src/services/relay/claudeRelayService.js` | SSE 循环累积 `content_block_delta` 文本；非流式 `on('end')` 提取响应文本；通过 `usageCallback` 回传 |
| 元信息 | `src/utils/requestDetailHelper.js` | `createRequestDetailMeta` 透传 `responseText`、保留完整 `requestBody` |
| 用量记录 | `src/services/apiKeyService.js` | `_captureRequestDetail` 透传完整 `requestBody` 与 `responseText` |
| 明细服务 | `src/services/requestDetailService.js` | `captureRequestDetail` 写内容键（加密）；`getRequestDetail` 读内容键（解密） |
| 后台接口 | `src/routes/admin/requestDetails.js` | 详情接口返回解密后的 `fullContent`（受开关与权限控制） |
| 配置接口 | `src/routes/admin/claudeRelayConfig.js` | 透传新增 3 个配置项 |
| 前端详情 | `web/admin-spa/src/components/admin/RequestDetailModal.vue` | 新增「完整请求 / 完整响应」展示区块 |
| 前端配置 | 对应配置页组件 | 新增开关与保留时长输入 |

---

## 2. 关键流程时序图

### 2.1 流式（SSE）请求记录 — Happy Path

**前置条件**：`requestDetailCaptureEnabled = true` 且 `requestDetailFullContentEnabled = true`。
**后置条件**：`request_detail:content:{id}` 写入加密的 `{requestBody, responseText}`，TTL 与 item 一致。
**错误分支**：捕获/加密失败仅 `logger.warn`，**不影响主转发与计费**（复用现有 try/catch 容错）。

```mermaid
sequenceDiagram
  participant C as 客户端
  participant API as api.js (流式分支)
  participant REL as claudeRelayService
  participant UP as 上游 Claude API
  participant AKS as apiKeyService
  participant RDS as requestDetailService
  participant R as Redis

  C->>API: POST /api/v1/messages (stream)
  API->>REL: relayStreamRequestWithUsageCapture(body, key, res, headers, usageCallback)
  REL->>UP: 转发请求
  loop SSE 数据流
    UP-->>REL: data: {content_block_delta...}
    REL->>REL: ★累积 delta.text → responseTextBuffer
    REL-->>C: 透传 SSE 行
    UP-->>REL: data: {message_start/message_delta usage}
    REL->>REL: 收集 usage
  end
  UP-->>REL: end
  REL->>API: usageCallback(usageData + ★responseText)
  API->>AKS: recordUsageWithDetails(keyId, usage, model, acctId, type,<br/>createRequestDetailMeta(req,{requestBody, responseText, stream}))
  AKS->>RDS: captureRequestDetail({...meta, requestBody, responseText})
  RDS->>RDS: 读配置;若 fullContentEnabled → AES 加密 {requestBody,responseText}
  RDS->>R: SET item:{id} (轻量记录)
  RDS->>R: ★SET content:{id} (加密内容, EX=retention)
  RDS->>R: ZADD index:day:{day}
```

### 2.2 后台查看完整对话

**前置条件**：管理员已登录（`authenticateAdmin`）。
**后置条件**：返回解密后的完整 prompt 与响应文本。
**错误分支**：内容键已过期/不存在 → `fullContent = null`，前端提示「内容已过期或未记录」。

```mermaid
sequenceDiagram
  participant U as 管理员前端
  participant ADMIN as admin/requestDetails.js
  participant RDS as requestDetailService
  participant R as Redis
  participant ENC as commonHelper

  U->>ADMIN: GET /admin/request-details/{requestId}
  ADMIN->>RDS: getRequestDetail(requestId)
  RDS->>R: GET item:{id}
  RDS->>R: ★GET content:{id}
  alt content 存在
    R-->>RDS: 加密串
    RDS->>ENC: decrypt(加密串)
    ENC-->>RDS: {requestBody, responseText}
  else 不存在/过期
    RDS->>RDS: fullContent = null
  end
  RDS-->>ADMIN: { record, fullContent }
  ADMIN-->>U: { success, data:{record, fullContent} }
  U->>U: 详情弹窗渲染「完整请求 / 完整响应」
```

---

## 3. 关键逻辑

### 3.1 难点一：流式响应文本的累积

- **问题**：完整响应文本目前流经 SSE 循环但未被收集（`claudeRelayService.js:2671` 只解析 usage，不存 `content_block_delta`）。
- **难点**：SSE 是逐块到达，`text_delta` 与 `thinking_delta` 分散在多个事件；且需兼容客户端中途断开（断开后仍要继续解析以记录）。
- **候选方案**：
  1. **在现有 SSE 解析循环里累积**（选用）：在 `data.type === 'content_block_delta'` 分支累积 `delta.text`（思考内容 `delta.thinking` 可选并标注类型），完成后随 `usageCallback` 回传。复用现有逐行解析，零额外解析开销。
  2. 旁路再解析一遍响应流：重复解析、双倍 CPU，否决。
  3. 复用 `anthropicResponseDump.js` 的落盘逻辑：那是写文件的调试工具，与 Redis 存储链路不一致，否决（仅借鉴其文本提取思路）。
- **理由**：方案 1 改动最小、与 usage 捕获同一循环、天然拿到完整文本。仅当 `fullContentEnabled` 时才累积，避免无谓内存占用。

### 3.2 难点二：完整内容的存储位置与体积控制

- **问题**：完整 prompt + 响应可能数 MB，若塞进 `item:{id}` 会拖慢列表查询（列表批量 `GET` item）。
- **难点**：既要完整不截断，又不能拖累高频列表查询，还要可独立过期清理。
- **方案**：内容拆独立键 `request_detail:content:{id}`，与 item 分离：
  - item 记录保持轻量（仅在 `bodyPreviewEnabled` 时存截断预览，逻辑不变）；
  - content 键存完整内容，TTL 与 item 对齐（`max(3600, retentionHours*3600)`），随明细一起自然过期；
  - 列表查询完全不读 content 键，零影响。
- **取舍**：「不截断」会带来 Redis 内存增长——通过①默认关闭②可配置 retention③可选单条软上限（`requestDetailFullContentMaxBytes`，默认 0=不限）三道闸控制风险。

### 3.3 难点三：内容加密与字段透传链路

- **问题**：CLAUDE.md 要求敏感数据加密存储；对话内容可能含敏感信息。
- **方案**：
  - 用 `commonHelper` 的加密器，建议独立 salt：`createEncryptor('request-content-salt')`，与账户凭据加密域隔离。
  - 存储前 `JSON.stringify({requestBody, responseText})` → `encrypt()`；读取时 `decrypt()` → `JSON.parse()`。
  - **透传链路**（完整 requestBody 与 responseText 从捕获点流到存储）：
    `claudeRelayService(累积) → usageCallback → api.js → createRequestDetailMeta(注入 responseText, 保留完整 requestBody) → recordUsageWithDetails → _captureRequestDetail → captureRequestDetail(加密落库)`。
- **理由**：复用成熟加密器，零新依赖；独立 salt 降低单点泄露影响面。

### 3.4 兼容与边界

- **仅成功记录**：现有明细只在成功捕获 usage（走 `recordUsage*`）时落库，失败/无 usage 的请求不记录——本期沿用该边界（见遗留 P1）。
- **开关分级**：`captureEnabled` 总开关关 → 完全不记录；`captureEnabled` 开但 `fullContentEnabled` 关 → 仅记录原有明细（行为同现状）；两者皆开 → 记录完整内容。
- **隐私**：默认关闭，避免默认记录所有用户对话（合规/隐私考量）。

---

## 4. 接口说明

### 4.1 配置项（`claudeRelayConfigService.DEFAULT_CONFIG` 新增）

| 字段 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `requestDetailFullContentEnabled` | boolean | `false` | 是否记录完整 prompt + 响应文本 |
| `requestDetailFullContentRetentionHours` | number | 复用 `requestDetailRetentionHours`(6) | 完整内容保留时长（小时），上限沿用 `MAX_RETENTION_HOURS=720` |
| `requestDetailFullContentMaxBytes` | number | `0` | 单条内容软上限（字节），`0` 表示不限；超限截断并标记 |

### 4.2 后台接口（沿用现有路由，鉴权 `authenticateAdmin`）

| 端点 | Method | 变更 |
|---|---|---|
| `/admin/request-details` | GET | 不变（列表，不返回完整内容） |
| `/admin/request-details/:requestId` | GET | **响应体新增 `data.fullContent` 字段** |
| `/admin/claude-relay-config`（现有配置读写端点） | GET/PUT | 透传上述 3 个新配置项 |

**`GET /admin/request-details/:requestId` 出参 schema（新增部分）**：

```
data: {
  record: { ...原有明细字段... },
  fullContent: {                 // ★新增；不存在/过期时为 null
    requestBody: object|null,    // 完整请求体（解密后）
    responseText: string|null,   // 完整响应文本（解密后）
    truncated: boolean,          // 是否因 MaxBytes 被截断
    bytes: number                // 原始内容字节数
  } | null
}
```

### 4.3 内部函数契约（签名，非实现）

```
// requestDetailService
captureRequestDetail(detail: {
  ...现有字段,
  requestBody?: object,     // 完整请求体（已存在，但此前仅用于截断预览）
  responseText?: string     // ★新增：完整响应文本
}): Promise<{ captured: boolean, requestId?: string, reason?: string }>

getRequestDetail(requestId: string): Promise<{ record: object|null, fullContent: object|null }>

// requestDetailHelper
createRequestDetailMeta(req, overrides: {
  ...现有字段,
  responseText?: string     // ★新增
}): RequestMeta
```

> 说明：本期前端为只读查看，不新增对外 REST API；客户端调用方（`cr_` Key）接口契约**完全不变**。

---

## 5. 遗留问题

- **P1｜失败/无 usage 请求不记录**：沿用现有「仅成功捕获 usage 才落库」的边界，4xx/5xx 或上游异常请求不会留下对话记录。若后续需要审计失败请求，需在路由层 `api.js` 各分支错误处理处另加捕获点。**触发时机**：有明确的「失败请求审计」需求时。
- **P2｜仅覆盖 Claude 系**：Gemini / OpenAI / Droid 等平台的响应格式不同，文本提取逻辑各异，本期未做。**触发时机**：需要跨平台统一对话记录时，按平台逐个在对应 `relay` 服务补累积逻辑。
- **P3｜Redis 内存增长**：完整内容不截断会显著增加内存占用，当前靠「默认关闭 + retention + 可选 MaxBytes」控制。若大规模长期开启，建议评估将内容外置到对象存储/数据库（Redis 仅存指针）。**触发时机**：内容键总量达到 GB 级或出现内存压力时。
- **P4｜按用户检索/导出**：当前查看入口是「按请求」维度（列表 + 详情）。若需「按某 API Key 聚合查看其全部对话」或导出，需基于现有 `apiKeyId` 字段加聚合查询与导出能力。**触发时机**：运营提出按用户审计/导出需求时。
- **P5｜思考内容（thinking）记录粒度**：方案默认累积可见响应文本，thinking_delta 是否记录、是否单独标记，留作可配置项的二期细化。**触发时机**：需要审计模型思考过程时。

---

## 实施顺序建议（供 writing-plans 落 plan 参考）

1. 配置项（claudeRelayConfigService）+ 后台配置接口/前端开关
2. requestDetailService：内容键读写 + 加解密 + getRequestDetail 扩展
3. 透传链路：requestDetailHelper → apiKeyService → captureRequestDetail
4. claudeRelayService：SSE/非流式响应文本累积 + usageCallback 回传
5. 前端 RequestDetailModal 展示区块
6. 测试：requestDetailService 加解密与读写、关闭/开启分支、过期返回 null
