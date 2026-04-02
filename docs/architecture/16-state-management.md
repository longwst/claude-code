# 状态管理

## AppState 结构

**分层**:
- 配置层（settings、model）
- UI 状态层（expandedView、spinner）
- 权限层（toolPermissionContext）
- 任务层（tasks、agents）
- MCP/插件层
- 远程连接层

## Store 实现

```typescript
type Store<T> = {
  getState: () => T
  setState: (updater: (prev: T) => T) => void
  subscribe: (listener: Listener) => () => void
}
```

**特性**:
- 函数式更新
- 浅比较优化
- 订阅者模式

## React Hooks

```typescript
// 订阅切片
useAppState(selector)

// 更新不订阅
useSetAppState()

// 获取 store
useAppStateStore()
```

## 状态持久化

**三层**:
1. 用户设置 → `settings.json`
2. 全局配置 → `globalConfig`
3. 会话元数据 → CCR/SDK
