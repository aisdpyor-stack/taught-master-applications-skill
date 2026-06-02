# Agent-Ready Application Pack

Use this when the user has target programs and wants help preparing, checking, or later guiding application portal work. This is for preparation and review; sensitive or final actions require explicit user approval.

## Capability Levels

| Level | Allowed Work |
|---|---|
| Preparation | Create program packs, DDL trackers, material checklists, draft form-answer notes, and file naming plans |
| Guided form work | Help the user interpret portal fields and prepare answers using verified user data |
| User-approved final action | Only after explicit approval, and only when the environment and policy permit it |

## Pause Points

Pause and ask for explicit user confirmation before:

- Creating accounts with personal email or phone.
- Uploading sensitive documents.
- Certifying truthfulness or agreeing to legal declarations.
- Paying fees or entering payment details.
- Submitting final applications.
- Sending recommendation requests or emails.

## Inputs

- Program and official application URL.
- Deadline, round, and target submit date.
- Applicant profile fields.
- Education history.
- Test scores.
- CV and document file list.
- Recommender requirements if relevant.
- Essay prompts and word limits.
- Open questions from official pages or the portal.

## Output

```markdown
# Agent-Ready Application Pack - [Program]

## Official Links
- Program:
- Application portal:
- Requirements:
- Checked At:
- Evidence Status:

## Submission Plan
| Item | Requirement | Current Status | Next Action | Owner |
|---|---|---|---|---|

## Portal Field Prep
| Field | Source of Truth | Draft Value / Notes | Risk |
|---|---|---|---|

## Documents
| File | Required | Current File | Naming / Format | Open Issue |
|---|---|---|---|---|

## Essays / Short Answers
| Prompt | Limit | Evidence to Use | Draft Status | Verification |
|---|---|---|---|---|

## Review Before Final Action
- Missing fields:
- Uploaded documents to verify:
- Fee/payment status:
- Deadline/round:
- Legal declarations to review:
- Explicit approval needed for:
```

## Rules

- Use only user-provided or officially verified data for portal fields.
- If a field is unclear, mark it as an open question instead of guessing.
- Do not fabricate answers, credentials, awards, work experience, recommender details, or documents.
- Treat `fit_score` and priority as planning aids, not admission probability.
- Keep the pack useful as a checklist even if the agent never opens a portal.
