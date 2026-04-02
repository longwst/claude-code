# API 客户端实现

## 核心特性

**位置**: `src/services/api/claude.ts` (125K 行)

## 请求构建

- 动态 Beta 头管理
- 模型特定参数
- Thinking 配置
- 缓存控制

## 流式响应处理

**架构**:
- 使用原始 Stream（避免 O(n²) JSON 解析）
- 流式空闲超时监视狗（90秒）
- 手动累积工具输入 JSON

**事件类型**:
- `message_start`: 初始化
- `content_block_start`: 文本/工具块开始
- `content_block_delta`: 增量内容
- `message_delta`: 更新 usage
- `message_stop`: 完成

## 错误处理

**可重试错误**:
- 529 速率限制
- 连接超时
- 临时网络故障

**不可重试**:
- 认证错误
- 4xx 客户端错误

## 重试策略

- 指数退避 + 抖动
- 最多 3 次重试
- 流式→非流式回退

## Prompt Cache

- 1h TTL（订阅用户）
- 缓存破坏检测
- 缓存编辑集成
