# 特性管理与分析

## GrowthBook 集成

**客户端管理**:
- 单例模式
- 远程评估
- 三层缓存（内存、磁盘、环境变量）

**用户属性**:
- 设备标识、平台、版本
- 组织、订阅类型
- GitHub Actions 元数据

## A/B 测试

**实验数据流**:
1. 远程评估响应
2. 存储实验结果
3. 曝光日志（去重）

## 死代码消除

```typescript
const BUILTIN_MCP = feature('CHICAGO_MCP')
  ? [COMPUTER_USE_MCP_SERVER_NAME]
  : []
```

Bun bundler 在构建时移除未使用分支。

## OpenTelemetry

**1P 事件日志**:
- 独立 LoggerProvider
- BatchLogRecordProcessor
- 批量上传

**配置**:
- 导出间隔: 10s
- 批大小: 200
- 队列大小: 8192

## 事件采样

按事件名称配置采样率（0-1）
