# Degree Routes

Use this when the user's request is broader than taught master's applications or when the route is unclear. The goal is to expand the skill's usefulness without mixing incompatible application logic.

## Route Table

| Route | Use When | Core Decision | Main Outputs |
|---|---|---|---|
| Undergraduate | UCAS, Common App, foundation, bachelor, high-school profile | Fit between academic preparation, activities, essays, country system, and affordability | Profile, activity/evidence map, school list, essay plan, deadline tracker |
| Taught Master's | MSc, MA, MDes, MFA, MEd, MPP, professional master's | Program fit, requirements, cost, career path, materials, and timeline | Program scout, SOP/PS/CV strategy, evidence map, tracker, application pack |
| Research Master's | MRes, MPhil, research proposal, thesis route | Research fit, proposal readiness, supervisor/lab relevance, funding feasibility | Research fit brief, proposal plan, supervisor/program shortlist, funding checks |
| PhD | PhD, funded project, supervisor, PI, lab, doctoral application | Supervisor fit, research evidence, funding, proposal, and outreach strategy | Ability network, PI/lab shortlist, proposal outline, email strategy, interview prep |
| Offer Comparison | offers received, deposit, choose school, ROI | Which offer best fits cost, career, visa/work route, curriculum, and life constraints | Offer matrix, risk analysis, decision recommendation, deposit timeline |

## Routing Rules

- If the user says "study abroad application" without a degree level, start with route triage and ask only one next question.
- If the user mentions a taught master's degree label such as MSc, MA, MDes, MFA, MEd, MPP, or professional master's, default to taught master's.
- If the user mentions supervisor, PI, lab, funding, proposal, MRes, MPhil, or PhD, switch to research/PhD logic and do not use taught-master-only assumptions.
- If the user already has offers, use offer comparison before producing new application plans.
- If multiple routes are plausible, give a short comparison and recommend the next route to explore first.

## First Route Triage Output

```markdown
## Route Triage

- Likely route:
- Why:
- What this changes:
- What I can draft now:
- One question:
```

## Undergraduate Notes

Focus on:

- Academic record and curriculum system.
- Standardized tests if relevant.
- Activities, awards, leadership, projects, and personal context.
- Country-specific systems: UCAS, Common App, direct applications, foundation routes.
- Essay/activity strategy and deadline calendar.

Avoid:

- Treating undergraduate essays like master's SOPs.
- Over-weighting ranking without affordability, fit, and country-system constraints.

## Taught Master's Notes

This is the most complete route in the skill. Focus on:

- Program curriculum, admissions requirements, deadline, tuition, language, documents.
- Fit between applicant evidence and program goals.
- SOP/PS/CV/references, portfolio or writing sample only when relevant.
- Weekly execution and application packs.

Avoid:

- Adding PI cold-email or funded-only logic unless the program explicitly requires research supervision.

## Research Master's / PhD Notes

Focus on:

- Research question, methods, writing/research evidence, publications or thesis work.
- Supervisor/lab/program fit.
- Funding, proposal, interview, and outreach readiness.
- Ethical and factual precision in claims.

Avoid:

- Promising funding or admission.
- Treating supervisor fit as a generic school-ranking problem.

## Offer Comparison Notes

Focus on:

- Total cost, scholarship, deposit date, visa/work route, city, curriculum, brand, career alignment.
- Irreversible deadlines and uncertainty.
- User's personal constraints and risk tolerance.

Output:

```markdown
## Offer Comparison Matrix

| Offer | Cost | Curriculum Fit | Career Fit | Visa/Work Route | Risk | Decision |
|---|---|---|---|---|---|---|

## Recommendation
- Best default:
- Best low-risk option:
- Best long-term option:
- Deposit / reply deadline:
- Unknowns to verify:
```
