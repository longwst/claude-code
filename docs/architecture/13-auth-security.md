# 认证与安全

## OAuth 2.0 流程

**PKCE 支持**:
- 生成 43 字节 code_verifier
- SHA256 哈希 → code_challenge
- Base64URL 编码

**双流程**:
1. 自动: 本地 HTTP 服务器
2. 手动: 用户复制粘贴

## JWT 管理

**Token 结构**:
```typescript
{
  accessToken: string
  refreshToken: string
  expiresAt: number
  scopes: string[]
  subscriptionType: string
}
```

**刷新策略**:
- 5 分钟提前刷新
- 支持作用域扩展

## macOS Keychain

**存储**:
- 服务名称隔离
- 十六进制编码
- stdin 传递（防止监控）

**缓存**:
- 30 秒 TTL
- 生成号防止陈旧覆盖
- 并发读去重

## 会话认证

**本地回调服务器**:
- 仅 localhost 绑定
- OS 分配端口
- 状态验证（CSRF）
