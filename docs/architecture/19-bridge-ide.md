# Bridge 与 IDE 集成

## Bridge API

**核心端点**:
- `POST /v1/environments/bridge`: 注册环境
- `GET /v1/environments/{id}/work/poll`: 轮询工作
- `POST /v1/environments/{id}/work/{id}/ack`: 确认
- `POST /v1/environments/{id}/work/{id}/heartbeat`: 心跳

## VS Code 集成

**会话创建**:
```
POST /v1/code/sessions
  ↓
POST /v1/code/sessions/{id}/bridge
  ↓
返回 worker_jwt
```

**WebSocket 连接**:
- v1: `wss://host/v1/session_ingress/ws/{id}`
- v2: SSE + CCRClient

## JetBrains 集成

- 相同底层协议
- 不同传输层
- 消息规范化

## JWT 认证

**令牌类型**:
1. OAuth Token（用户）
2. Session Ingress Token（会话）
3. Worker JWT（v2 CCR）

**刷新调度**:
- 解码 exp 声明
- 提前 5 分钟刷新
- 失败重试（最多 3 次）
