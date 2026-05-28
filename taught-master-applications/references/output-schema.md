# Output Schema

Use these structures for reports, Notion pages, CSV exports, or local Markdown inboxes.

## Program Inbox Fields

| Field | Meaning |
|---|---|
| Program | Official program name |
| School | University or institution |
| Country/City | Location |
| Degree | MSc / MA / MDes / MFA / MEd / MPP / professional master / other |
| Track | Business / social sciences / engineering / education / media / design / data / public policy / interdisciplinary / other |
| URL | Official program page |
| Intake | Year and term |
| Deadline | Official deadline or `待官网确认` |
| Duration | Length and full-time/part-time mode |
| Tuition | International tuition or `待官网确认` |
| Portfolio/Sample | Required / Optional / Not required / Unclear |
| Portfolio/Sample Format | PDF/site/slides/video/writing sample/project sample/page count/file size/prompt |
| Fit | A / B / C |
| Recommended Projects | User projects to feature |
| Gap | Missing artifacts or eligibility questions |
| Next Action | One concrete next step |

## Application Tracker Fields

| Field | Meaning |
|---|---|
| Program | Official program name |
| School | University or institution |
| Priority | A / B / C |
| Status | Researching / Materials / Drafting / Review / Submitted / Archived |
| Deadline | Official deadline or `待官网确认` |
| Internal Deadline | Self-imposed completion date |
| Tuition | International tuition or `待官网确认` |
| Language | Requirement and user's current status |
| Documents | SOP/PS/CV/references/transcript/etc. |
| Portfolio | Required / Optional / Not required / Unclear |
| Owner | User / AI / recommender / school office |
| Next Action | One concrete next step |
| Risk | Cost / eligibility / deadline / weak fit / missing material |

## Report Layout

```markdown
# Taught Master Application Scout - YYYY-MM-DD

## 今日结论

[1-3 sentence recommendation]

## 快速决策表

| Fit | Program | Country | Key Materials | Deadline | Why |
|---|---|---|---|---|---|

## 材料策略

| Evidence | Role | Best-fit Programs | Missing Assets | Use Decision |
|---|---|---|---|---|

## A Candidates

### [Program] - [School]
- URL:
- Degree / duration:
- Portfolio/sample requirement:
- Tuition / deadline:
- Why it fits:
- Recommended material angle:
- Gaps:
- Next action:

## B / Watchlist

[same compact structure]

## Excluded

[program + reason]

## Document Plan

| Program | SOP/PS Angle | Evidence to Use | Missing Info | Draft Status |
|---|---|---|---|---|

## Timeline

| Week | Focus | Deliverable | Risk |
|---|---|---|---|
```

## Portfolio / Sample Outline

```markdown
## [Project Name]

- One-line positioning:
- Application category:
- User role:
- Problem and audience:
- Process evidence:
- Key contribution:
- Outcome or prototype evidence:
- Reflection:
- Assets needed:
- Best-fit programs:
```

## Program-Specific Application Pack

```markdown
# Application Pack - [Program]

## Snapshot
- Program:
- Deadline:
- Priority:
- Fit reason:
- Main risk:

## Materials
| Material | Requirement | Status | Next Action |
|---|---|---|---|

## Document Strategy
- SOP/PS angle:
- CV emphasis:
- Evidence to use:
- Evidence to avoid:
- Missing information:

## Portfolio / Sample Strategy if relevant
- Required:
- Recommended cases:
- Missing assets:

## Timeline
- This week:
- Next two weeks:
- Final review date:
```
