# Skill 与 Plugin 系统

## Skill 系统

**定义结构**:
```typescript
{
  name: string
  description: string
  allowedTools: string[]
  context: 'inline' | 'fork'
  getPromptForCommand: async (args, ctx) => ContentBlockParam[]
}
```

**来源**:
- Bundled: 编译进二进制
- File-based: 从磁盘加载
- MCP: 远程技能

**Frontmatter**:
```yaml
---
description: "描述"
when-to-use: "使用场景"
allowed-tools: [Read, Bash]
context: fork
---
```

## Plugin 系统

**组件**:
1. Commands: 斜杠命令
2. Agents: 代理定义
3. Skills: 技能定义
4. Hooks: 生命周期钩子
5. MCP Servers: MCP 服务器
6. LSP Servers: LSP 服务器

**清单** (`plugin.json`):
```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "commands": ["./commands"],
  "skills": ["./skills"],
  "hooks": "./hooks/hooks.json"
}
```

**生命周期钩子**:
- PreToolUse / PostToolUse
- SessionStart / SessionEnd
- TaskCreated / TaskCompleted
- 等 20+ 事件

## 安全机制

- 路径遍历检查
- Marketplace 验证
- 权限隔离
