# 任务与计划模式

## 任务数据结构

```typescript
interface Task {
  id: string
  subject: string
  description: string
  activeForm?: string
  owner?: string
  status: 'pending' | 'in_progress' | 'completed'
  blocks: string[]
  blockedBy: string[]
  metadata?: Record<string, unknown>
}
```

## 任务创建

**流程**:
1. 获取文件锁
2. 读取高水位标记
3. 写入 JSON 文件
4. 执行 TaskCreated 钩子

**存储位置**: `~/.claude/tasks/{taskListId}/{id}.json`

## 依赖管理

- `blocks`: 此任务阻止的任务
- `blockedBy`: 阻止此任务的任务
- 自动清理已完成的阻塞者

## 计划模式

**只读规划阶段**:
- 禁止文件创建/修改/删除
- 允许 Glob、Grep、Read、Bash（只读）
- 输出实现计划

**计划恢复**:
1. 直接读取计划文件
2. 从文件快照恢复
3. 从消息历史恢复

## 后台任务

**类型**:
- `local_bash`: 本地 shell
- `local_agent`: 本地代理
- `remote_agent`: 远程代理
- `in_process_teammate`: 进程内队友

**轮询**: 1000ms 间隔
