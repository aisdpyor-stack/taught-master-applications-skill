# Execution Tracker

Use this when the user wants ongoing application management, Notion/local inbox output, status updates, or a concrete task board.

## Statuses

| Status | Meaning |
|---|---|
| Exploring | Program discovered, not yet verified |
| Verified | Official requirements checked |
| Shortlisted | User may apply |
| Preparing | Materials in progress |
| Review | Drafts need review/proofread |
| Submitted | Application submitted |
| Archived | No longer active |

## Tracker Table

| Program | Priority | Status | Deadline | Materials | Next Action | Risk |
|---|---|---|---|---|---|---|

## Weekly Review

```markdown
## Weekly Application Review - YYYY-MM-DD

### State Changes
- Profile:
- Evidence:
- Program pool:
- Documents:
- Tracker:

### Progress
- Done:
- Updated:
- New risks:

### This Week
- [ ] One concrete task
- [ ] One concrete task
- [ ] One concrete task

### Decisions Needed
- [ ] ...

### Archive / Pause
- Program:
- Reason:
```

## Notion / Local Output

- If Notion is available, fetch schema before writing.
- If Notion auth or schema fails, write a local Markdown report and tell the user the path.
- Keep local outputs under a clear folder such as `.master-scout/results/` unless the user chooses another workspace.
- Do not create duplicate trackers without checking for existing files/pages.
- For a durable application operating system, prefer the compact workspace described in `system-architecture.md`: applicant profile, evidence map, program pool, document plan, tracker, and application packs.
