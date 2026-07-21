# SDD.md

## 架构

Voice Reader 是一个纯前端的单文件 HTML 应用。所有 HTML、CSS、JavaScript 内联在一个文件中，无外部依赖、无构建步骤。应用运行时直接从浏览器向翻译/TTS 服务商发送请求。

## 技术栈

- HTML5
- CSS3
- 原生 JavaScript（ES2020+）
- Web Speech API（降级方案）
- Fetch API

## 数据流

1. 用户在 `textarea` 中输入或粘贴英文。
2. 输入停止 500ms 后触发 debounce 翻译请求。
3. 调用翻译 API（OpenAI 兼容 `/chat/completions`），将结果写入译文区域。
4. 用户点击「朗读原文」或「朗读译文」。
5. 根据设置选择 TTS Provider：
   - `browser`：使用 `SpeechSynthesisUtterance`。
   - `openai`：调用 `/audio/speech`，返回音频 Blob 后播放。
   - `doubao`：调用自定义 endpoint，解析音频后播放。
6. 播放音频或提示错误。

## API 适配

### 翻译
- 方法：`POST`
- 路径：`{baseUrl}/chat/completions`
- 请求体：OpenAI 兼容格式，`messages` 包含系统提示和用户输入
- 响应：解析 `choices[0].message.content`

### TTS（OpenAI 兼容）
- 方法：`POST`
- 路径：`{baseUrl}/audio/speech`
- 请求体：`{ model, input, voice }`
- 响应：二进制音频流（MP3）

### TTS（豆包自定义）
- 方法：`POST`
- 路径：用户在设置中填写的完整 endpoint
- 请求头：`Authorization: Bearer {apiKey}`
- 请求体：根据豆包接口要求自定义
- 响应：音频二进制或 JSON 中的 base64 音频字段

## 状态管理

用户配置持久化到 `localStorage`，键名为 `voiceReaderSettings`。包含：
- `provider`：TTS 服务商
- `apiKey`：API Key
- `baseUrl`：OpenAI 兼容基地址
- `model`：翻译模型 / TTS 模型
- 豆包自定义字段

## 安全

- API Key 仅保存在浏览器 `localStorage`。
- 不在 URL、DOM、console 中输出 API Key。
- 不将用户输入发送到除配置服务商以外的任何地址。

## 异常处理

| 异常 | 处理 |
|---|---|
| 网络超时 | 10 秒超时，提示检查网络 |
| API 返回错误 | 显示状态码和返回信息 |
| CORS 失败 | 提示用户接口可能不支持浏览器直接访问 |
| 浏览器不支持语音合成 | 提示配置 TTS API |
| 空输入 | 提示先输入文本 |
| 音频播放失败 | 提示播放异常 |

## 部署

- 直接双击 `voice-reader.html` 用浏览器打开。
- 或上传到任意静态文件服务器/对象存储。
- 不需要后端、不需要构建。
