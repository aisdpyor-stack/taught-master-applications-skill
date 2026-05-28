# Taught Master Applications Skill

一个面向授课型硕士申请的本地 Codex Skill。它把申请拆成可复用流程：先沉淀资料，再做选校、文书、时间规划和申请追踪；作品集、writing sample、project sample 只在项目需要时启用。

![Workflow](assets/notion/workflow.svg)

## 核心思路

多数申请卡住不是因为缺少一个提示词，而是资料、学校要求、材料状态和时间线分散在不同地方。这个 skill 的设计目标是：让用户先填一份本地 Markdown 资料表，然后由 AI 持续生成可检查、可更新、可导出的申请计划。

## 亮点

| 模块 | 产出 |
|---|---|
| 本地资料表 | 用户先填 Markdown，减少来回问答，资料默认留在本地 |
| 申请画像 | 方向、预算、地区、GPA、语言、材料状态、风险点 |
| 项目筛选 | longlist / shortlist / A-B-C 优先级、下一步动作 |
| 文书规划 | SOP、PS、motivation letter、CV、推荐信素材 |
| 时间线 | 按入学季和 deadline 倒排任务 |
| Tracker | 本地 Markdown / CSV / Notion-ready |

## 适合谁

- 想申请 MSc / MA / MDes / MFA / MEd / MPP / professional master's 的用户
- 适合商科、社科、工科、教育、传媒、设计、数据、公共政策、交叉学科等授课型硕士方向
- 想少一点来回问答，希望先填资料表，再让 AI 一次性规划
- 希望申请材料优先保存在本地，只在需要时导出到 Notion 等工具

## 能做什么

- 申请画像：方向、地区、预算、GPA、语言、材料状态
- 项目搜索：longlist / shortlist / A-B-C 优先级
- 文书规划：SOP、PS、motivation letter、study plan、CV、推荐信素材
- 时间规划：按入学季和 deadline 倒排任务
- 可选材料策略：仅在项目需要时启用 portfolio / writing sample / project sample
- 参考案例：官网、student work、Issuu、Pinterest、小红书链接去噪和拆解
- 输出方式：本地 Markdown/CSV、Notion-ready、Notion 可用时再写入

![Intake Preview](assets/notion/intake-preview.svg)

![Tracker Preview](assets/notion/tracker-preview.svg)

## 安装

把 `taught-master-applications` 文件夹复制到你的 Codex skills 目录：

```bash
mkdir -p ~/.codex/skills
cp -R taught-master-applications ~/.codex/skills/
```

重启 Codex 后即可使用。

## 推荐第一句

```text
帮我规划授课型硕士申请
```

Skill 会先给两个入口：

1. 生成本地 Markdown 资料表（推荐）
2. 继续对话式一步步问

## 注意

- 不保证录取，不替代官网核查。
- 不编经历、分数、奖项或项目成果。
- Notion 不是硬依赖；无法授权时会自动落本地文件。
- 非官网内容，如小红书、Pinterest、Issuu，只作为经验和表达参考。
