# 命令系统

## 命令类型

- `PromptCommand`: 模型可调用
- `LocalCommand`: 本地执行
- `LocalJSXCommand`: React 组件

## 命令注册

**来源优先级**:
1. 捆绑技能
2. 内置插件技能
3. 技能目录
4. 工作流
5. 插件
6. 内置命令

## 命令解析

```typescript
parseSlashCommand(input: string)
// 返回: { commandName, args, isMcp }
```

## 执行流程

**同步**:
```
解析 → 查找 → 执行 → 返回结果
```

**异步（提示命令）**:
```
解析 → 查找 → 生成提示 → 发送给模型
```

**分叉**:
```
解析 → 创建子 Agent → 执行 → 返回
```

## 内置命令

- `/commit`: Git 提交
- `/mcp`: MCP 配置
- `/memory`: 内存编辑
- `/config`: 配置管理
