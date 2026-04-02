# 内存系统

## 内存类型

1. **user**: 用户角色、偏好、知识
2. **feedback**: 工作指导、行为模式
3. **project**: 进行中工作、目标、截止日期
4. **reference**: 外部系统指针

## 目录结构

```
~/.claude/projects/<project>/memory/
├── MEMORY.md (索引，最多200行)
├── user_*.md
├── feedback_*.md
├── team/
│   ├── MEMORY.md
│   ├── feedback_*.md
│   ├── project_*.md
│   └── reference_*.md
└── logs/ (Kairos 模式)
```

## Frontmatter 格式

```yaml
---
name: memory-title
description: one-line description
type: user|feedback|project|reference
---
```

## 提取机制

**后台提取代理**:
- 在查询循环结束运行
- Fork 主对话（共享缓存）
- 分析最近消息
- 更新持久化内存

**互斥策略**:
- 主代理写入 → 提取代理跳过
- 主代理未写入 → 提取代理捕获

## 检索流程

```
1. scanMemoryFiles() - 扫描目录
2. selectRelevantMemories() - Sonnet 选择
3. 返回文件路径 + mtime
```

## 新鲜度管理

- 计算天数差
- >1天显示警告
- 提示验证当前状态
