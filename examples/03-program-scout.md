# Example 03 - Program Scout

## User Prompt

```text
帮我比较这些授课硕项目，按 A/B/C 优先级给出申请策略、材料缺口和下一步。
```

## Expected Skill Behavior

The skill should separate official facts from unverified claims and include concrete checked dates.

## Example Output Shape

```markdown
# Study Abroad Application Scout - YYYY-MM-DD

## 今日结论

[1-3 sentence recommendation]

## 快速决策表

| Fit | Program | Country | Key Materials | Deadline | Evidence Status | Checked At | Why |
|---|---|---|---|---|---|---|---|

## Reference Log

| Claim | Source Type | Source | Checked At | Evidence Level | Notes |
|---|---|---|---|---|---|

## Next Actions

- [ ] Verify official deadline for programs marked `待官网确认`
- [ ] Select A programs for document planning
- [ ] Update tracker with owner and next action
```
