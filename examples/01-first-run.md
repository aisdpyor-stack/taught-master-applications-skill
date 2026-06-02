# Example 01 - First Run

## User Prompt

```text
帮我规划 2027 Fall 留学申请。目前方向还不确定，可能是 HCI / UX / AI design / education technology。
```

```text
Help me plan my 2027 Fall study abroad applications. I am considering HCI, UX, AI design, or education technology.
```

## Expected Skill Behavior

The skill should not start with a long questionnaire. It should:

- Identify likely route: taught master's unless the user says otherwise.
- Produce a first usable plan with assumptions.
- Use `已知 / 假设 / 待确认` for Chinese output, or `Known / Assumption / To Verify` for English output.
- Ask only one next question.
- Offer the local Markdown intake form option.
- Follow the user's language for planning; switch to English for formal application drafts when needed.

## Example Output Shape

```markdown
## Route Triage

- Likely route: Taught Master's
- Why: user mentions 2027 Fall and applied/professional/interdisciplinary master's directions
- What this changes: focus on program fit, evidence map, SOP/PS/CV, deadlines, and material readiness

## First Plan

### 已知
- Target intake: 2027 Fall
- Possible fields: HCI / UX / AI design / education technology

### 假设
- Degree route: taught master's
- Regions: open until user confirms

### 待确认
- Target regions
- Current academic background and material source folder

## Next Step

我先只确认一个问题：你更想优先看英国/港新/欧洲/澳洲/北美，还是先全部开放搜索？
```
