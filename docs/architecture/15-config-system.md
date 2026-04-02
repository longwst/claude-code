# 配置系统

## 配置源层次

**优先级（低→高）**:
```
userSettings (全局)
  ↓
projectSettings (项目)
  ↓
localSettings (本地)
  ↓
flagSettings (CLI)
  ↓
policySettings (企业，最高)
```

## 企业策略

**"第一源获胜"**:
1. 远程托管设置
2. MDM（macOS plist / Windows Registry）
3. 文件系统托管
4. HKCU 注册表

## 配置文件

**位置**:
- User: `~/.claude/settings.json`
- Project: `.claude/settings.json`
- Local: `.claude/settings.local.json`
- Managed: `/etc/claude-code/managed-settings.json`

## 实时变更检测

**文件监听**:
- 稳定性阈值: 1000ms
- 删除宽限期: 1700ms
- 内部写入窗口: 5000ms

**MDM 轮询**: 30 分钟

## 验证

- Zod schema 验证
- 权限规则过滤
- 路径遍历检查
