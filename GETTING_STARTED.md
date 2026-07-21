# 新手上路：从零开始使用这个模板

如果你不是程序员，但想用 AI Agent 做一个产品，跟着这份指南走。

## 第一步：复制模板

把 `template/` 文件夹复制到新项目目录，改名为你的项目名。

## 第二步：填写六份核心文档（按顺序）

| 顺序 | 文档 | 你要回答的问题 |
|---|---|---|
| 1 | `AGENTS.md` | 你希望 Agent 怎么跟你协作？哪些不能改？ |
| 2 | `SPEC.md` | 你要解决什么问题？范围是什么？不做什么？ |
| 3 | `SDD.md` | 技术方案是什么？用什么 API？数据怎么流？ |
| 4 | `README.md` | 别人打开项目，第一眼应该知道什么？ |
| 5 | `PLAN.md` | 分几个阶段？现在在哪一步？ |
| 6 | `ACCEPTANCE.md` | 怎么证明这个项目做完了？ |

## 第三步：让 Agent 读取规则

不同 Agent 工具方式不同：

- **OpenAI Codex**：自动读取 `AGENTS.md`
- **Cursor**：复制 `AGENTS.md` 内容到 `.cursorrules`
- **Claude Code**：复制到 `CLAUDE.md`
- **Kimi / Cloud Code**：把 `AGENTS.md` 内容粘贴到系统提示词或对话开头

详见 `docs/AGENT_TOOLS.md`。

## 第四步：开始实现

对 Agent 说类似这样的话：

> 「请基于 docs/SPEC.md 和 docs/SDD.md，开始实现主程序。每次修改前先更新对应文档。」

## 第五步：验收

每完成一个功能，在 `docs/ACCEPTANCE.md` 里记录：

- 测试了什么
- 预期结果
- 实际结果
- 证据（截图、日志、URL）

## 遇到问题？

看 `docs/FAQ.md`。
