# 语音与多模态输入

## 语音输入

**捕获机制**:
- 原生模块（audio-capture-napi）
- 后备: arecord (Linux), SoX (macOS/Linux)
- 采样: 16kHz, 16-bit, mono PCM

## Speech-to-Text

**WebSocket 连接**:
- 端点: `/api/ws/speech_to_text/voice_stream`
- OAuth 认证
- Deepgram Nova 3 支持

**消息协议**:
- 二进制音频帧
- JSON 控制消息
- KeepAlive (8秒)
- TranscriptText (中间/最终)

## 关键词识别

**提升内容**:
- 全局编码术语
- 项目根目录名
- Git 分支名
- 最近文件名（最多 50 个）

## 图像输入

**处理**:
- 原生模块优先
- 后备: sharp 库
- 支持: JPEG/PNG/WebP/GIF

**调整**:
- 最大尺寸限制
- Base64 限制
- 颜色插值

## PDF 支持

- 页面范围解析
- Claude 3 Haiku+ 支持
- 所有提供商支持
