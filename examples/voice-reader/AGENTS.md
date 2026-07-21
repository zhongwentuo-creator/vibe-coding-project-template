# AGENTS.md

## 项目定位

Voice Reader 是一个浏览器内运行的单文件 HTML 工具，用于英文翻译和自然语音朗读。它不是系统级应用、浏览器扩展或 AI 聊天产品。

## 沟通规则

- 默认中文回复；代码、文件名、配置名使用英文。
- 结论先行，少说铺垫；需求不明确时采用最合理默认方案。
- 所有范围变更必须先更新 `docs/SPEC.md`，再同步代码。
- 不输出凭据值，只说明配置名和位置。

## 修改边界

### 允许修改
- `voice-reader.html`
- `docs/` 下文档
- `README.md`、`AGENTS.md`

### 不允许修改
- 用户系统配置、全局环境、浏览器安全策略
- 其他项目目录

### 不允许引入
- 构建工具（Webpack、Vite、Parcel 等）
- 前端框架（React、Vue、Tailwind 等）
- 后端服务、数据库、Node/Python 运行时
- 测试框架（保持最小验证，浏览器手工验证即可）

## 技术偏好

- UI：原生 HTML + CSS，内联 SVG 图标。
- 交互：原生 JavaScript，优先使用浏览器原生 API。
- 翻译：调用 OpenAI 兼容的 chat completions 接口。
- 朗读：优先浏览器内置 `Web Speech API`；支持配置 OpenAI/豆包兼容 TTS。
- 存储：API Key 仅使用 `localStorage`，不写入文件或 URL。

## 验证要求

每次修改 `voice-reader.html` 后，必须用浏览器打开验证以下场景：
- 正常翻译并朗读
- 空输入时给出明确提示
- 错误 API Key 时显示错误信息
- 网络超时或 CORS 失败时有降级提示
- 文本较长时 UI 不溢出、不卡顿

## 设计协作规则

- `docs/DESIGN.md` 是本项目唯一设计规范来源；所有 UI 改动必须先对齐其中 Token、间距、圆角和组件规则。
- 修改设计 Token 或组件样式前，先更新 `docs/DESIGN.md`，再同步 `voice-reader.html`。
- 图标使用内联 SVG，不引入外部图标库或字体。
- 新增界面元素时需同时考虑桌面端与移动端显示，不出现横向滚动。
- 状态、错误、加载提示必须同时有文字说明，不单独依赖颜色表达含义。

## 文档同步规则

- 实现与文档不一致时，先改文档再改代码。
- `SPEC.md` 是需求基线，`SDD.md` 是技术基线；未经确认不得擅自扩大范围。
- 验收结果写入 `docs/ACCEPTANCE.md`。
- 新增或调整文件夹结构时，同步更新 `PROJECT_STRUCTURE.md`。
