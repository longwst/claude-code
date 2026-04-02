# Git 集成

## Worktree 管理

**创建流程**:
```
1. 路径验证（防止遍历攻击）
2. 快速恢复检查
3. git worktree add -B
4. 后创建设置（复制配置、符号链接）
```

**安全特性**:
- 路径遍历防护
- 符号链接验证
- 权限检查（0o700/0o600）

## Commit 工作流

**流程**:
1. 获取 git 状态
2. 分析变更
3. 生成提交信息
4. 使用 HEREDOC 创建提交

**安全协议**:
- 禁止 `--amend`（除非显式）
- 检测秘密文件
- 空提交检测

## PR 创建

```
1. 创建分支（如需要）
2. 创建提交
3. 推送到 origin
4. 创建 PR（gh pr create）
```

## Stale Worktree 清理

**模式匹配**:
- `agent-*`: Agent worktrees
- `wf_*`: Workflow worktrees
- `bridge-*`: Bridge worktrees

**安全检查**:
- 仅临时 worktree
- 无未推送提交
- 无未追踪文件
