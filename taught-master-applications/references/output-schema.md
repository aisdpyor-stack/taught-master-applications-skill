# Output Schema

Use these structures for reports, Notion pages, CSV exports, or local Markdown inboxes.

## Program Inbox Fields

| Field | Meaning |
|---|---|
| Degree Route | Undergraduate / Taught Master's / Research Master's / PhD / Offer Comparison |
| Program | Official program name |
| School | University or institution |
| Country/City | Location |
| Degree | MSc / MA / MDes / MFA / MEd / MPP / professional master / other |
| Track | Business / social sciences / engineering / education / media / design / data / public policy / interdisciplinary / other |
| URL | Official program page |
| Source Type | Official page / Official showcase / Student site / Issuu / Behance / Pinterest / Xiaohongshu / Other |
| Intake | Year and term |
| Deadline | Official deadline or `待官网确认` |
| Duration | Length and full-time/part-time mode |
| Tuition | International tuition or `待官网确认` |
| Portfolio/Sample | Required / Optional / Not required / Unclear |
| Portfolio/Sample Format | PDF/site/slides/video/writing sample/project sample/page count/file size/prompt |
| Evidence Status | `官网已核查` / `待官网确认` |
| Fit | A / B / C |
| Recommended Projects | User projects to feature |
| Gap | Missing artifacts or eligibility questions |
| Next Action | One concrete next step |
| Checked At | Date of latest requirement check (YYYY-MM-DD) |

## Reference Log Fields

| Field | Meaning |
|---|---|
| Claim | The specific statement being used |
| Source Type | Official page / Official showcase / Student site / Issuu / Behance / Pinterest / Xiaohongshu / Other |
| Source | URL or source name |
| Checked At | Verification date (YYYY-MM-DD) |
| Evidence Level | `官网已核查` / `二级来源-仅参考` / `待官网确认` |
| Notes | How to use this source without over-claiming |

## Application Tracker Fields

| Field | Meaning |
|---|---|
| Degree Route | Undergraduate / Taught Master's / Research Master's / PhD / Offer Comparison |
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
| Checked At | Date of latest requirement check (YYYY-MM-DD) |

## Report Layout

```markdown
# Taught Master Application Scout - YYYY-MM-DD

## 今日结论

[1-3 sentence recommendation]

## 快速决策表

| Fit | Program | Country | Key Materials | Deadline | Evidence Status | Checked At | Why |
|---|---|---|---|---|---|---|---|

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

## Evidence Map Fields

| Field | Meaning |
|---|---|
| Ability | Capability shown by the applicant |
| Evidence | Coursework, project, internship, research, writing, portfolio, or professional proof |
| Strength | Strong / Medium / Weak |
| Programs It Supports | Program categories or specific programs this evidence can support |
| Gap | Missing proof, artifact, metric, reflection, or verification |

## Application OS Workspace

```markdown
# Application Workspace - YYYY-MM-DD

## Current State
| Layer | Object | Status | Last Updated | Next Refresh |
|---|---|---|---|---|
| Profile | applicant-profile.md | Missing / Draft / Current | YYYY-MM-DD | ... |
| Evidence | evidence-map.md | Missing / Draft / Current | YYYY-MM-DD | ... |
| Program Pool | program-pool.md | Missing / Draft / Current | YYYY-MM-DD | ... |
| Documents | document-plan.md | Missing / Draft / Current | YYYY-MM-DD | ... |
| Tracker | tracker.md | Missing / Draft / Current | YYYY-MM-DD | ... |

## Change Log
| Change | Upstream Layer | Downstream Refresh Needed |
|---|---|---|

## Next Action
- ...
```

## Agent-Ready Pack Fields

| Field | Meaning |
|---|---|
| Official Application URL | Portal or official application page |
| Submission Round | Round name and date, or `待官网确认` |
| Portal Field | Expected form field or section |
| Source of Truth | User profile, official requirement, document file, or `待确认` |
| Draft Value / Notes | Prepared answer or notes for user review |
| Pause Point | Account / upload / declaration / payment / final submit / recommender send |
