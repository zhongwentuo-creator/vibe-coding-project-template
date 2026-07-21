# PROJECT_STRUCTURE.md

Voice Reader 项目结构与文件总览。新增文件夹或调整目录结构时，请同步更新本文档。

## 根目录

```
/Users/zhongwentuo/Codex Kimi Model/Agent 语音&翻译/
├── AGENTS.md              # Codex 协作规则与设计协作规则
├── MEMORY.md              # 项目稳定决策与关键事实
├── PROJECT_STRUCTURE.md   # 本文件：项目结构总览
├── README.md              # 项目入口、快速开始、文档索引
├── voice-reader.html      # 主程序：单文件 HTML 翻译朗读工具
└── docs/                  # 项目文档目录
    ├── ACCEPTANCE.md      # 验收用例、预期结果、实际证据
    ├── DESIGN.md          # MVP 设计规范与视觉 Token
    ├── PLAN.md            # 里程碑、任务状态、下一步
    ├── SDD.md             # 技术设计与实现边界
    └── SPEC.md            # 产品需求与验收口径
```

## 文件职责

| 文件 | 职责 | 更新时机 |
|---|---|---|
| `AGENTS.md` | 约束 Codex 协作、修改边界、验证要求、设计协作规则 | 协作规则变化时 |
| `MEMORY.md` | 记录稳定决策、关键事实、技术约束、设计来源 | 关键决策确定或变更时 |
| `README.md` | 项目入口、快速开始、文件索引 | 启动方式或结构变化时 |
| `voice-reader.html` | 单文件 HTML 主程序 | 功能迭代时 |
| `docs/ACCEPTANCE.md` | 验收用例、实际结果、证据 | 实现后补证据、新增验收点时 |
| `docs/DESIGN.md` | 视觉 Token、组件规则、设计禁忌 | 设计规范变化时 |
| `docs/PLAN.md` | 里程碑、当前状态、阻断项、下一步 | 任务进展或范围变化时 |
| `docs/PROJECT_STRUCTURE.md` | 项目目录结构总览 | 新增/删除/重命名文件夹或文件时 |
| `docs/SDD.md` | 技术架构、API 设计、安全、异常、部署 | 技术方案变化时 |
| `docs/SPEC.md` | 用户问题、范围、流程、验收口径 | 需求范围变化时 |

## 维护规则

- 新增一级或二级文件夹时，必须在本文件中补充说明。
- 文件职责发生变化时，同步更新上表。
- 本项目坚持「单文件 HTML」原则，非必要不新增运行时依赖目录。
