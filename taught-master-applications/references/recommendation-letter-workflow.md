# Recommendation Letter Workflow

Use this when the user asks for recommendation-letter format, referee support material, academic reference letters, recommender packets, or recommendation strategy for study-abroad applications.

## Default Asset

Use `assets/templates/academic-recommendation-letter-template.docx` as the reusable academic recommendation-letter format template.

The template is intentionally generic. It must not include real referee names, school names, phone numbers, email addresses, course names, grades, projects, or student details unless the user provides and approves them.

## Boundary

The safest output is usually a **referee support pack**, not a final letter pretending to be written by the referee.

Allowed:

- Recommend a letter structure.
- Prepare a support pack for the recommender.
- Draft optional reference points the referee can adapt.
- Create a privacy-safe template with placeholders.
- Map user evidence to recommendation themes.

Do not:

- Invent recommender identity, relationship, title, contact details, courses, grades, or comments.
- Send recommendation requests without explicit user approval.
- Claim the recommender said something unless the user provides it.
- Finalize a letter as if it were already approved by the recommender.

## Inputs

Ask for only what is needed:

- Target programme / route.
- Referee relationship: instructor, advisor, supervisor, employer, project mentor.
- Courses, projects, or work observed by the referee.
- 2-3 qualities the referee can honestly support.
- Concrete evidence: assignment, project, research, teamwork, presentation, grade, feedback.
- Deadline and submission method.
- Whether the school requires direct recommender upload, email, or applicant-uploaded letter.

## Evidence-to-Theme Map

Before drafting, create:

| Theme | Evidence | Referee can verify? | Use / Avoid |
|---|---|---|---|
| Academic readiness | Course, assignment, research, project | Yes / No / Unclear | Keep / Compress / Omit / Verify |
| Independence | Self-directed task or project | Yes / No / Unclear | Keep / Compress / Omit / Verify |
| Communication | Presentation, writing, teamwork | Yes / No / Unclear | Keep / Compress / Omit / Verify |
| Fit for programme | Field-specific evidence | Yes / No / Unclear | Keep / Compress / Omit / Verify |

If the referee cannot plausibly verify a claim, do not put it in the letter draft. Put it in the student's SOP/CV instead.

## Output Modes

### 1. Recommendation Support Pack

```markdown
# Recommendation Support Pack - [Student Name]

## Target
- Programme:
- University:
- Deadline:
- Submission method:

## Referee Relationship
- Referee:
- Relationship:
- Context:

## Suggested Themes
| Theme | Evidence | Why this referee can support it |
|---|---|---|

## Specific Examples
- Example 1:
- Example 2:
- Example 3:

## Points to Avoid
- Claims outside the referee's direct knowledge:
- Unverified metrics:
- Overly personal/private details:

## Draft Structure
1. Relationship and context
2. Academic performance / observed ability
3. One concrete example
4. Personal qualities with evidence
5. Fit for target programme
6. Closing and contact invitation
```

### 2. Template-Based Letter Draft

Use only user-approved facts. Keep placeholders for missing information.

```markdown
Dear Admissions Committee,

[Relationship context]

[Academic evidence paragraph]

[Specific example paragraph]

[Personal qualities paragraph]

[Programme fit and closing]

Sincerely,
[Referee Name]
```

### 3. File Output

If the user wants a Word file:

- Start from `assets/templates/academic-recommendation-letter-template.docx`.
- Keep unconfirmed fields as placeholders.
- Do not copy personal/private examples from the user's old letter unless explicitly approved.
- Tell the user which placeholders remain.

## Quality Gate

Before final output, check:

- Does every claim map to a fact the referee can plausibly know?
- Are all names, school names, contact details, dates, and course names user-approved?
- Is the letter specific enough to be useful but not exaggerated?
- Are submission/pause points clear?
