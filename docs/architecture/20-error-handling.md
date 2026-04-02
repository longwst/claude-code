# 错误处理

## 错误分类

**12 种类型**:
- VALIDATION: 输入验证
- AUTHENTICATION: 认证失败
- AUTHORIZATION: 权限不足
- NOT_FOUND: 资源未找到
- RATE_LIMIT: 速率限制
- TIMEOUT: 超时
- NETWORK: 网络错误
- EXTERNAL_SERVICE: 外部服务
- DATABASE: 数据库错误
- INTERNAL: 内部错误
- CONFLICT: 冲突
- UNKNOWN: 未知

## 重试机制

**指数退避**:
```typescript
delay = min(
  initialDelay * (multiplier ^ attempt),
  maxDelay
) + jitter
```

**配置**:
- 最多 3 次
- 初始延迟: 100ms
- 最大延迟: 10s
- 抖动因子: 0.1

## 断路器

**状态**:
- CLOSED: 正常
- OPEN: 熔断
- HALF_OPEN: 恢复测试

**阈值**:
- 失败阈值: 5
- 成功阈值: 2
- 超时: 60s
