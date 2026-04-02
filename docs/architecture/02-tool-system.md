# 工具系统架构

## 概述

Claude Code 拥有 40+ 内置工具，支持文件操作、命令执行、代码搜索等功能。

## 工具基础架构

**核心类型** (`src/Tool.ts`):
```typescript
interface Tool {
  name: string
  description: string
  inputSchema: ZodSchema
  execute(input, context): Promise<ToolResult>
  isEnabled(): boolean
  mcpInfo?: MCPServerInfo
}
```

## 核心工具

### BashTool
- 执行 shell 命令
- 支持超时管理
- 沙箱模式
- 后台执行（15秒后自动）
- 安全解析（AST-based）

### FileReadTool
- 支持文本、PDF、图像、Notebook
- LRU 缓存
- Token 限制
- 格式检测

### FileEditTool
- 字符串查找替换
- Diff 生成
- 并发编辑检测
- LSP 诊断清理

### FileWriteTool
- 原子写入
- 编码保留
- 行尾检测

### GrepTool
- Ripgrep 包装
- 上下文行支持
- 多种输出模式
- 权限过滤

### GlobTool
- 快速文件匹配
- 按修改时���排序
- 排除模式

## 工具注册

```typescript
// src/tools.ts
export function getAllBaseTools(): Tool[] {
  return [
    BashTool,
    FileReadTool,
    FileWriteTool,
    FileEditTool,
    GlobTool,
    GrepTool,
    // ... 40+ 工具
  ]
}
```

## 工具执行流程

```
1. 验证输入 (Zod schema)
2. 权限检查
3. 执行工具逻辑
4. 错误处理
5. 结果格式化
6. 大结果存储到磁盘
```

## 工具限制

**异步 Agent 允许的工具**:
```typescript
ASYNC_AGENT_ALLOWED_TOOLS = [
  'Read', 'Glob', 'Grep', 'Bash',
  'Agent', 'SendMessage', 'TaskCreate',
  // ...
]
```

**Coordinator 模式工具**:
```typescript
COORDINATOR_MODE_ALLOWED_TOOLS = [
  'Agent', 'SendMessage', 'TeamCreate',
  'TaskList', 'TaskGet', 'TaskUpdate'
]
```

## MCP 工具集成

- 动态发现 MCP 服务器工具
- 规范化工具名称
- 超时管理（默认 ~27.8 小时）
- 结果持久化
