# Vibe Coding Project Template

一个给非技术背景人士使用的 Vibe Coding 项目模板。

让产品经理、设计师、独立创作者也能用 AI Agent（Codex、Cursor、Kimi、Cloud Code 等）把想法稳定地落地成可运行、可验证、可维护、可交接的产品。

## 这是什么

不是代码教程，而是一套**项目骨架和协作语言**：

- 项目开始前：先写清要做什么、不做什么、怎么验收。
- 项目进行中：按文档边界推进，范围变更可追溯。
- 项目结束后：留下可复现、可继续迭代的完整记录。

## 快速开始

1. 复制 `template/` 目录到你的新项目。
2. 按 `GETTING_STARTED.md` 的顺序填写文档。
3. 把你的 Agent 工具指向 `AGENTS.md`（或复制内容到自定义指令）。
4. 开始实现，验收，交付。

## 文件结构

```
template/
├── AGENTS.md              # Agent 协作规则
├── README.md              # 项目入口
├── MEMORY.md              # 稳定决策与关键事实
├── PROJECT_STRUCTURE.md   # 项目结构总览
├── main.*                 # 你的主程序（占位文件）
└── docs/
    ├── SPEC.md            # 产品需求与验收口径
    ├── SDD.md             # 技术设计与实现边界
    ├── PLAN.md            # 里程碑与交付状态
    ├── ACCEPTANCE.md      # 验收记录
    └── DESIGN.md          # 设计规范
```

## 为什么这样设计

参考 [OpenAI Codex 文档](https://learn.chatgpt.com/docs/agent-configuration/agents-md) 和 Vibe Coding 项目交付实践。

核心原则：**前期用 SPEC/SDD 定义边界，用 AGENTS 约束 Agent；中期用 PLAN 管理状态，用 ACCEPTANCE 积累证据；后期以真实验收完成交付。**

## 贡献

欢迎提交想法、案例和改进。见 `.github/CONTRIBUTING.md`。

## 许可证

MIT
