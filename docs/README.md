# Claude Code 架构研究文档

## 项目概览

Claude Code 是一个基于 AI 的代码辅助工具，采用现代化的架构设计，支持多种扩展机制和企业级功能。

**项目规模：**
- 约 38 万行 TypeScript 代码
- 1900+ 文件
- 基于 Bun 运行时
- React + Ink 终端 UI

## 文档结构

### 核心架构
- [整体架构概览](./architecture/00-overview.md)
- [查询引擎与核心循环](./architecture/01-query-engine.md)
- [工具系统](./architecture/02-tool-system.md)
- [Agent 系统](./architecture/03-agent-system.md)

### 功能模块
- [上下文管理](./architecture/04-context-management.md)
- [MCP 集成](./architecture/05-mcp-integration.md)
- [API 客户端](./architecture/06-api-client.md)
- [任务与计划模式](./architecture/07-task-plan.md)
- [内存系统](./architecture/08-memory-system.md)
- [Git 集成](./architecture/09-git-integration.md)
- [LSP 集成](./architecture/10-lsp-integration.md)
- [语音与多模态](./architecture/11-voice-multimodal.md)

### 系统支持
- [特性管理与分析](./architecture/12-feature-analytics.md)
- [认证与安全](./architecture/13-auth-security.md)
- [权限系统](./architecture/14-permission-system.md)
- [配置系统](./architecture/15-config-system.md)
- [状态管理](./architecture/16-state-management.md)
- [命令系统](./architecture/17-command-system.md)
- [UI 组件](./architecture/18-ui-components.md)
- [Bridge 与 IDE 集成](./architecture/19-bridge-ide.md)
- [错误处理](./architecture/20-error-handling.md)
- [Skill 与 Plugin](./architecture/21-skill-plugin.md)
- [远程协作](./architecture/22-remote-collaboration.md)

## 关键设计原则

1. **模块化架构**：清晰的职责边界和接口定义
2. **性能优先**：并行预取、懒加载、缓存优化
3. **安全第一**：多层认证、权限检查、沙箱隔离
4. **可扩展性**：插件系统、MCP 协议、Hook 机制
5. **企业就绪**：MDM 支持、策略管理、远程设置

## 技术栈

- **运行时**：Bun
- **UI 框架**：React + Ink
- **API 客户端**：Anthropic SDK
- **协议**：MCP、LSP、OAuth 2.0
- **验证**：Zod
- **状态管理**：自定义 Zustand-like Store
- **特性管理**：GrowthBook
- **遥测**：OpenTelemetry

## 快速导航

- 想了解核心执行流程？查看 [查询引擎](./architecture/01-query-engine.md)
- 想了解工具如何工作？查看 [工具系统](./architecture/02-tool-system.md)
- 想了解多 Agent 协作？查看 [Agent 系统](./architecture/03-agent-system.md)
- 想了解安全机制？查看 [认证与安全](./architecture/13-auth-security.md)
- 想了解配置管理？查看 [配置系统](./architecture/15-config-system.md)

## 研究方法

本文档通过派出 22 个并行 subagent 深入探索 claude-code 项目的各个方面，采用"very thorough"级别的探索深度，确保覆盖所有关键架构和实现细节。
