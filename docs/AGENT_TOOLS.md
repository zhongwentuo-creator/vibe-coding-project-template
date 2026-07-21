# 不同 Agent 工具适配指南

这套模板的核心是**文档纪律**，本身与工具无关。不同工具读取规则的方式不同，下面是常见工具的适配方法。

## OpenAI Codex

Codex 会自动读取项目根目录下的 `AGENTS.md`。

操作：
1. 把模板复制到项目目录。
2. 填写 `AGENTS.md`。
3. 开始新的 Codex 任务，Codex 会自动加载规则。

## Cursor

Cursor 读取 `.cursorrules` 或 `.cursor/rules`。

操作：
1. 把本仓库根目录的 `.cursorrules` 复制到你的项目根目录。
2. 或把 `AGENTS.md` 内容粘贴到 Cursor Settings → Rules for AI。

## Claude Code

Claude Code 会读取 `CLAUDE.md`。

操作：
1. 复制 `AGENTS.md` 内容为 `CLAUDE.md`。
2. 放在项目根目录。

## Kimi Coding（月之暗面）

Kimi 目前没有一个统一的本地规则文件约定。

操作：
1. 把 `AGENTS.md` 内容粘贴到 Kimi 的系统提示词或对话开头。
2. 每次新对话时重复粘贴，或让 Kimi 先读取 `AGENTS.md` 文件。

## Cloud Code（Google）

Cloud Code 依赖 IDE 配置，没有默认本地规则文件。

操作：
1. 把 `AGENTS.md` 内容复制到 Cloud Code 的 system instructions 或 prompt 中。
2. 或在项目里创建一个 `.ai-rules.md` 文件，并在对话中明确让 Cloud Code 读取它。

## 通用建议

如果你的工具不自动读取 `AGENTS.md`，在项目对话开头粘贴这句话：

> 请先阅读项目根目录的 AGENTS.md，并严格遵守其中的协作规则、修改边界和文档同步规则。
