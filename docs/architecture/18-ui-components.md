# UI 组件系统

## React + Ink 架构

**三层 Provider**:
1. FpsMetricsProvider
2. StatsProvider
3. AppStateProvider

## 核心组件

### ProgressBar
- Unicode 块字符: `[' ', '▏', '▎', '▍', '▌', '▋', '▊', '▉', '█']`
- 平滑进度显示
- 颜色支持

### SpinnerGlyph
- 帧动画循环
- 减速模式（闪烁）
- 卡顿模式（颜色插值）

### Dialog
- 标题 → 副标题 → 内容 → 输入指南
- 快捷键集成
- 条件激活

## 主题系统

**流程**:
```
themeSetting (用户) → systemTheme (检测) → currentTheme (渲染)
```

**特性**:
- 自动主题（OSC 11）
- 预览模式
- 配置持久化

## 性能优化

- React Compiler 缓存
- 依赖追踪
- 条件渲染
