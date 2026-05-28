# Prefilled Intake Workflow

Use this when reducing back-and-forth is important. The user fills a Markdown form first, then the assistant reads it and produces a plan without asking many questions.

## Template

Copy `assets/templates/授课硕申请资料表.md` into the user's chosen application folder.

Default destination if the user has no folder:

```text
~/Documents/授课硕申请系统/授课硕申请资料表.md
```

## First Interaction

Offer this low-friction setup:

```markdown
为了少问来问去，我可以先生成一份 Markdown 资料表。你填完后我再一次性做申请画像、选校、文书主线和时间规划。

1. 生成本地 Markdown 资料表（推荐）
2. 继续对话式一步步问
```

If the user chooses option 1, create/copy the template and stop after telling them the file path and the smallest next step.

## After User Fills the Form

Read the filled form and produce:

- Application profile
- Direction fit
- Program search strategy
- Document strategy
- Timeline
- Portfolio strategy if relevant
- Export/tracker choice

Only ask follow-up questions for blockers that prevent action, not for nice-to-have details.

## Form Reading Rules

- Treat blank fields as unknown, not as negative facts.
- Do not invent missing scores, deadlines, projects, or roles.
- If the user writes “不确定”, keep it as a planning uncertainty.
- Prefer extracting structured tables from the form rather than asking again.
- Preserve user wording for personal motivation and project descriptions.
