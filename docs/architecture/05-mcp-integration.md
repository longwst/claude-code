# MCP 集成机制

## 协议实现

**传输类型**:
- `stdio`: 本地进程
- `sse`: Server-Sent Events
- `http`: HTTP Streamable
- `ws`: WebSocket
- `sdk`: SDK 内部
- `claudeai-proxy`: Claude.ai 代理

## 连接管理

### 状态机
```
pending → connected → (onclose) → pending (重连)
       ↓
    failed/needs-auth
```

### 重连策略
- 指数退避: 1s → 2s → 4s → 8s → 16s
- 最多 5 次重试
- 仅远程传输

## 配置加载

**优先级**:
```
Enterprise (exclusive)
  ↓
Local > Project > User > Plugin > Claude.ai
```

## 认证机制

### OAuth 2.0 + PKCE
1. 元数据发现
2. 授权流程（code_challenge）
3. 令牌交换
4. 自动刷新

### XAA (Cross-App Access)
- RFC 8693 Token Exchange
- RFC 7523 JWT Bearer Grant
- 无浏览器认证链

## 工具暴露

```typescript
fetchToolsForClient(serverName)
  → client.listTools()
  → 规范化名称
  → 构建 MCPTool
  → 截断描述（2048 字符）
```

## Elicitation 协议

**URL 模式**: 浏览器交互
**表单模式**: 结构化数据

处理流程: 请求 → Hook → UI 队列 → 用户响应 → 完成通知
