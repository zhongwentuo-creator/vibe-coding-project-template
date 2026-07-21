# Voice Reader
 - `docs/DESIGN.md`：MVP 设计规范
 - `PROJECT_STRUCTURE.md`：项目结构总览
一个浏览器内运行的单文件 HTML 翻译朗读工具。

## 功能

- 输入英文，自动翻译为中文
- 一键朗读原文或译文
- 支持浏览器内置语音、OpenAI TTS、豆包兼容接口
- API Key 本地保存，无需后端

## 快速开始

1. 下载或复制 `voice-reader.html`
2. 双击用浏览器打开
3. 点击右上角设置图标，填入 API Key 和接口地址
4. 在输入框粘贴英文，自动翻译后点击朗读按钮

## 文件结构

- `AGENTS.md`：Codex 协作规则
- `README.md`：项目入口
- `voice-reader.html`：主程序（单文件 HTML）
- `docs/SPEC.md`：产品需求
- `docs/SDD.md`：技术设计
- `docs/PLAN.md`：里程碑与状态
- `docs/ACCEPTANCE.md`：验收记录

## 配置说明

| 模式 | 需要配置 | 说明 |
|---|---|---|
| 浏览器语音 | 无需配置 | 使用系统语音合成，免费 |
| OpenAI TTS | Base URL + API Key + Model | 兼容 OpenAI `/audio/speech` |
| 豆包 / 自定义 | Endpoint + API Key + 音色 | 按你的控制台文档填写 |

## 注意事项

- API Key 仅保存在浏览器 `localStorage`，换浏览器或清除缓存需重新配置。
- 使用云端 TTS/翻译可能产生费用，请注意用量。
- 由于浏览器安全策略，某些接口可能需要在支持 CORS 的环境下使用。

## 项目文档

- 需求与验收：见 `docs/SPEC.md`
- 技术设计：见 `docs/SDD.md`
- 计划与状态：见 `docs/PLAN.md`
- 验收记录：见 `docs/ACCEPTANCE.md`
