# 远程协作

## 远程会话

**创建流程**:
```
POST /v1/sessions
  ↓
返回 session.id
  ↓
建立 WebSocket 连接
  ↓
消息交互
```

## Teleport 功能

**会话 API**:
- 列表会话
- 获取会话
- 发送消息
- 更新标题

**重试机制**:
- 指数退避: 2s → 4s → 8s → 16s
- 最多 4 次重试

## 会话共享

**环境选择**:
- `anthropic_cloud`: 云端
- `byoc`: 自带容器
- `bridge`: Bridge 模式

## 会话同步

**WebSocket 状态**:
```
closed → connecting → connected
              ↓
          reconnecting
```

**重连策略**:
- 初始延迟: 2s
- 上限: 120s
- 放弃: 600s

## Git 包上传

**降级策略**:
```
--all (完整历史)
  ↓ (超限)
HEAD (当前分支)
  ↓ (超限)
squashed-root (单提交)
```

**限制**: 100MB（可配置）
