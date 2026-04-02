# 权限系统

## 权限模式

**外部模式**:
- `default`: 标准交互
- `plan`: 计划模式
- `acceptEdits`: 自动接受编辑
- `bypassPermissions`: 绕过检查
- `dontAsk`: 不提示

**内部模式**:
- `auto`: 自动模式
- `bubble`: 冒泡模式

## 权限检查流程

```
工具执行请求
  ↓
选择处理器
  ├─ Coordinator Handler
  ├─ Swarm Worker Handler
  └─ Interactive Handler
  ↓
多竞争者竞速
  ├─ 本地用户交互
  ├─ Bridge 响应
  ├─ Channel 中继
  ├─ 权限钩子
  └─ Bash 分类器
  ↓
先响应者获胜
  ↓
记录决策 + 持久化
```

## 决策存储

```typescript
toolDecisions.set(toolUseID, {
  source: 'user_permanent' | 'hook' | 'classifier',
  decision: 'accept' | 'reject',
  timestamp: Date.now()
})
```

## 拒绝追踪

- 最多 3 次连续拒绝
- 1 分钟重置时间
- 超限回退到提示
