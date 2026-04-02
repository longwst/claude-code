# 查询引擎与核心循环

## 概述

QueryEngine 是 Claude Code 的核心组件，负责管理与 Anthropic API 的交互循环。

## 主入口：submitMessage()

**位置**：`src/QueryEngine.ts` (第209行)

**职责**：
- 处理用户输入
- 管理消息历史
- 控制工具调用循环
- 追踪 token 使用和成本

**初始化流程**：
```typescript
1. 清空发现的技能
2. 处理用户输入（斜杠命令）
3. 推送消息到队列
4. 记录到会话存储
5. 生成系统初始化消息
```

## 主循环结构

```typescript
for await (const message of query({
  messages,
  systemPrompt,
  userContext,
  systemContext,
  canUseTool: wrappedCanUseTool,
  toolUseContext,
  fallbackModel,
  querySource: 'sdk',
  maxTurns,
  taskBudget,
})) {
  // 处理每条消息
  switch (message.type) {
    case 'assistant': // 助手响应
    case 'user': // 用户消息
    case 'stream_event': // 流式事件
    case 'attachment': // 附件
    case 'system': // 系统消息
  }
}
```

## 消息类型处理

### Assistant 消息
- 捕获 `stop_reason`
- 推送到消息队列
- 规范化并 yield

### User 消息
- 增加轮次计数 `turnCount++`
- 推送到消息队列

### Stream Event
- `message_start`: 初始化 usage
- `message_delta`: 更新 usage 和 stop_reason
- `message_stop`: 累积总 usage

### Attachment
- 提取结构化输出
- 处理 max_turns 信号
- 队列命令

## 工具调用流程

```
LLM 返回 tool_use
  ↓
提取工具调用信息
  ↓
权限检查 (wrappedCanUseTool)
  ├─ allow → 继续
  ├─ deny → 记录拒绝
  └─ ask → 用户确认
  ↓
执行工具
  ↓
格式化结果
  ↓
添加到消息历史
  ↓
继续循环（带工具结果）
```

## 循环终止条件

1. **max_turns_reached**: 达到最大轮次
2. **max_budget_usd**: 超出预算限制
3. **error_max_structured_output_retries**: 结构化输出重试超限
4. **error_during_execution**: 执行失败
5. **success**: 正常完成（stop_reason = 'end_turn'）

## 关键状态变量

| 变量 | 作用 | 初始值 |
|------|------|--------|
| `turnCount` | 轮次计数 | 1 |
| `lastStopReason` | 最后停止原因 | null |
| `currentMessageUsage` | 当前消息 usage | EMPTY_USAGE |
| `this.totalUsage` | 累积 usage | EMPTY_USAGE |
| `this.permissionDenials` | 权限拒绝记录 | [] |
| `this.mutableMessages` | 消息历史 | [] |

## 权限包装

```typescript
const wrappedCanUseTool: CanUseToolFn = async (
  tool, input, toolUseContext, assistantMessage, toolUseID, forceDecision
) => {
  const result = await canUseTool(...)

  // 追踪拒绝
  if (result.behavior !== 'allow') {
    this.permissionDenials.push({
      tool_name: sdkCompatToolName(tool.name),
      tool_use_id: toolUseID,
      tool_input: input,
    })
  }

  return result
}
```

## 性能优化

- **流式处理**：实时输出，无需等待完整响应
- **Token 计数**：精确追踪 input/output tokens
- **缓存利用**：提示缓存减少重复计算
- **并发控制**：通过 AbortController 支持中断
