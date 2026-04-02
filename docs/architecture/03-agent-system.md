# Agent 系统架构

## 子 Agent 创建

**核心函数**: `runAgent()` (src/tools/AgentTool/runAgent.ts)

**Agent 类型**:
- **同步 Agent**: 共享父级 AbortController
- **异步 Agent**: 独立 AbortController，后台运行

## 生命周期

```
创建 → 初始化 MCP → 执行 query 循环 → 清理资源 → 完成
```

## Agent 间消息传递

### 1. 直接消息（同步）
- 通过 `forkContextMessages` 传递历史
- 继承 `readFileState` 缓存

### 2. 异步通知
```xml
<task-notification>
  <task-id>agent-xyz</task-id>
  <status>completed</status>
  <result>输出内容</result>
</task-notification>
```

### 3. Teammate 邮箱
- 文件系统邮箱
- 权限请求往返
- 优先级队列

## 上下文隔离

```typescript
createSubagentContext({
  readFileState: clone(parent.readFileState),
  abortController: new AbortController(),
  getAppState: wrapped(parent.getAppState),
  setAppState: noop,
  contentReplacementState: clone(parent.state)
})
```

## Coordinator 模式

- 研究阶段：并行 Worker
- 综合阶段：Coordinator 理解
- 实现阶段：单个 Worker
- 验证阶段：独立 Worker

## 缓存共享

- 字节相同的 API 请求前缀共享缓存
- Fork Agent 使用 `useExactTools`
- 最大化缓存命中率
