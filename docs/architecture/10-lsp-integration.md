# LSP 集成

## 四层架构

1. **LSPClient**: 进程通信
2. **LSPServerInstance**: 单服务器管理
3. **LSPServerManager**: 多服务器路由
4. **应用集成**: 诊断、通知

## 服务器生命周期

**状态机**:
```
stopped → starting → running
       ↓           ↓
    error ←────────┘
       ↓
    starting (重试)
```

**重试策略**:
- 最多 3 次
- 指数退避: 500ms → 1000ms → 2000ms
- 仅 ContentModified 错误

## 文件同步

```
openFile() → didOpen
changeFile() → didChange
saveFile() → didSave
closeFile() → didClose
```

## 诊断处理

**去重策略**:
1. 批内去重
2. 跨轮去重（LRU 缓存）
3. 体积限制（每文件 10 条，总计 30 条）

## 支持的功能

- 代码补全
- 悬停提示
- 转到定义
- 查找引用
- 文档符号
- 代码格式化
