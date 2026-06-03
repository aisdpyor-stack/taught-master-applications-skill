# Application OS Architecture

Use this when the user wants the skill to behave like a long-running application system, not a one-off answer. It borrows the useful structure of complex personal/workflow skills and translates it into study-abroad application work.

## Core Idea

The system has three connected layers:

| Layer | Local object | Purpose |
|---|---|---|
| Intake layer | Applicant profile + raw material inbox | Capture facts, constraints, uploaded files, links, and unknowns |
| Reasoning layer | Evidence map + route decision + program pool | Convert raw materials into application evidence and program strategy |
| Execution layer | Document plan + tracker + application pack | Turn strategy into CV/SOP/tasks/deadlines and portal-ready checklists |

Do not let these layers drift apart. Whenever one layer changes, name what downstream objects should be refreshed.

## First-Run Onboarding

For a broad new request, run a light onboarding instead of a long questionnaire:

1. Give a draft route assumption.
2. Ask one next question only.
3. Offer the local intake template.
4. Create or update the application workspace if the user wants a durable system.

Suggested first-run output:

```markdown
## First Pass
- Assumed route:
- What I can already plan:
- What is still unknown:

## Recommended Workspace
- Applicant profile:
- Evidence map:
- Program pool:
- Tracker:

## One Question
[Ask only the most blocking question.]
```

## Evidence Flow

Every raw item should move through this chain:

```text
Raw material -> Evidence node -> Route/program relevance -> Document use -> Tracker task
```

For each material, decide:

| Decision | Meaning |
|---|---|
| Keep | Strong, relevant, safe to use |
| Compress | Useful but too detailed, duplicated, or too personal |
| Omit | Weak, irrelevant, unverifiable, or privacy-risky |
| Verify | Potentially useful, but needs official/user confirmation |

## Operating Modes

| Mode | When to use | Output |
|---|---|---|
| Scout mode | User asks what to apply for | route decision, program pool, evidence gaps |
| Builder mode | User asks for materials | CV/SOP/document plan and drafts |
| Tracker mode | User asks what to do next | weekly board, blockers, next actions |
| Review mode | User has existing outputs | issue list, fixes, final checklist |
| Portal prep mode | User is close to submission | agent-ready pack with pause points |

## Quality Gates

Run these checks before presenting serious application outputs:

### L1: Fact Boundary

- Official requirements, deadlines, tuition, language rules, and portfolio formats must come from official sources or be marked `待官网确认`.
- Personal facts must come from user-provided files, explicit statements, or approved local records.

### L2: Evidence Integrity

- No invented projects, awards, scores, employers, metrics, recommenders, or schools.
- Every CV/SOP claim should map to an evidence node.
- Weak evidence should be framed as learning/process, not exaggerated as impact.

### L3: Route Consistency

- Taught master's, research master's, PhD, undergraduate, scholarship, and offer-comparison logic must stay separate.
- If the route changes, refresh the evidence map, document plan, and tracker.

### L4: Privacy

- If the user asks for anonymization, remove or generalize names, schools, companies, locations, exact dates, project titles, tools, numeric scale, and recognizable personal history unless explicitly approved.
- For public templates, avoid specific applicant signals.

### L5: Execution Readiness

- Every report should end with one concrete next action.
- Every application pack should include owners, status, risks, and pause points.

## Weekly Review Loop

For ongoing applications, use this loop:

```markdown
## Weekly Application Review - YYYY-MM-DD

### State Changes
- Profile:
- Evidence:
- Program pool:
- Documents:
- Tracker:

### Decisions Needed
- ...

### This Week
- [ ] ...
- [ ] ...
- [ ] ...

### Archive / Pause
- ...
```

## Workspace File Set

When the user wants a durable local workspace, create or update this compact file set:

```text
application-workspace/
├── applicant-profile.md
├── evidence-map.md
├── program-pool.md
├── document-plan.md
├── tracker.md
└── application-packs/
```

Keep the file set small. Do not create extra docs unless they directly support an active application decision.
