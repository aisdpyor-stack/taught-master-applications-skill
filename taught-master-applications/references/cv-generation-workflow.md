# CV Generation Workflow

Use this when the user asks to create, rewrite, anonymize, tailor, or review a CV/resume for study-abroad applications.

## Default Asset

Use `assets/templates/stem-cv-template-fully-generic.docx` as the default starting point when the user wants a privacy-safe or neutral STEM-oriented CV.

The template is intentionally generic. It must not expose the user's personal identity, original discipline, design background, specific projects, competitions, school names, company names, tools, numeric scale, or recognizable achievements unless the user explicitly asks to add approved facts.

For a quick preview before producing DOCX, use `assets/templates/stem-cv-preview-sample.md`. This Markdown preview shows the recommended section order and the level of detail expected for a concise STEM master's CV.

## When to Use

- "帮我生成申请 CV"
- "做一个硕士申请 CV"
- "把我的经历整理成 CV"
- "这个项目需要 CV，帮我准备"
- "做一版理工科 / 数据 / 工程方向 CV"
- "匿名化 / 模糊化我的 CV"
- "按这个项目要求改 CV"

## Workflow

### 0. Source CV Intake

When the user provides an existing CV/resume/PDF, treat it as source material, not as a final structure to copy.

Extraction rules:
- Read the source file first. For PDFs, extract text and inspect layout if possible.
- Identify sections, repeated entries, metrics, roles, dates, tools, awards, and privacy-sensitive names.
- Preserve source-backed facts, but do not preserve the original order if it is too long or not application-oriented.
- Never copy all entries by default. Select, compress, and reorder for admissions value.
- If the user says "参考这个里面的内容", interpret this as "use it as evidence and select the important parts", not "paste the same resume into a new template".

Source CV triage output:

| Source Entry | Signal | Keep / Compress / Omit | Reason | Verification Need |
|---|---|---|---|---|
|  | Academic readiness / research / engineering / leadership / service / weak |  |  |  |

### 1. Decide CV Mode

Choose the smallest mode that fits the request:

| Mode | Use when | Output |
|---|---|---|
| Generic template | User wants a reusable blank CV | DOCX template or Markdown skeleton |
| Applicant base CV | User wants a real application CV | Evidence-backed CV draft |
| Program-specific CV | User has a target program | Tailored CV emphasis and final draft |
| Privacy-safe CV | User wants to hide identity/background | Anonymized/generalized CV |
| Preview-first CV | User wants to see the selected content before a file | Markdown preview and selection rationale |
| Review mode | User provides an existing CV | Issues, fixes, and revised version |

### 2. Gather Minimal Inputs

Ask only for missing essentials. If the user already provides files, inspect them first.

Minimum packet:
- Target route: taught master's / broader study abroad / unknown.
- Target direction: STEM, data, engineering, HCI/design, business, education, media, policy, interdisciplinary, or open.
- Target program or country if known.
- Source material: existing CV, transcript highlights, project list, internship list, writing/research outputs, portfolio, GitHub/site, or local folder.
- Privacy level: normal / anonymized / fully generic.

If the user has already supplied a CV file and asks for a preview/template, do not ask for more information before producing a first selected preview. Mark unknown target direction or program as assumptions.

### 3. Build Evidence Map

Before writing a real CV, map every entry to evidence:

| CV Section | Candidate Evidence | Source | Use? | Gap |
|---|---|---|---|---|
| Education |  |  |  |  |
| Technical / Research Experience |  |  |  |  |
| Projects |  |  |  |  |
| Publications / Outputs |  |  |  |  |
| Awards |  |  |  |  |
| Skills |  |  |  |  |

Rules:
- Do not invent facts, tools, outcomes, numbers, awards, grades, roles, or responsibilities.
- If an entry is weak but potentially useful, label it as a gap instead of polishing it into a claim.
- For program-specific CVs, keep only evidence that supports the target program's requirements or learning outcomes.

### 3a. Select High-Signal Content

When the source CV is long, do not convert every entry. Select material by admissions value:

| Priority | Keep | Compress or omit |
|---|---|---|
| P0 | Education, core coursework, strongest research/technical projects, relevant internships, verified awards | Personal details, repeated activity entries, generic self-evaluations |
| P1 | Publications, technical reports, open-source outputs, leadership with technical substance | Volunteer entries unless they support the target field |
| P2 | Teaching, community, club, or event work that proves communication or leadership | Long descriptions, unverified metrics, project names that expose privacy |

For STEM master's applications, prefer entries that prove:
- academic readiness
- research or engineering depth
- data/model/system thinking
- implementation ability
- evaluation or testing practice
- technical communication

Selection heuristics:
- Keep at most 2-4 major projects in the first preview.
- Keep at most 1-3 professional/applied experiences unless the user is targeting a professional program.
- Keep awards only when they add academic, technical, or leadership credibility.
- Compress long volunteer lists into one leadership/service line unless the target program values education, public service, or social impact.
- Remove duplicated proof. If two entries prove the same ability, keep the stronger or more recent one.
- Convert long paragraphs into 2-4 bullets per entry.
- Replace uncertain metrics with `[verified metric]` or omit them until confirmed.

Red flags to remove or query:
- Overly broad claims such as "strong comprehensive quality" with no evidence.
- Non-verifiable numbers, rankings, or impact metrics.
- Project names or organization names that the privacy level says to hide.
- Entries that look AI-generated or inflated and need source confirmation.

### 4. Choose CV Structure

Default taught-master CV order:

1. Header
2. Education
3. Technical / Research Experience
4. Projects
5. Publications / Research Outputs
6. Awards / Achievements
7. Leadership / Activities
8. Technical Skills

Adjust when needed:
- For research-heavy programs, move publications/research outputs higher.
- For professional programs, move internships and applied projects higher.
- For portfolio-heavy programs, include portfolio/project sample links if the user approves.
- For privacy-safe versions, keep only generalized placeholders and remove identifying context.

### 5. Draft Bullets

Use a compact evidence-first style:

```text
[Action verb] [method/tool/system] to address [problem/objective], producing [verified outcome/deliverable].
```

Bullet rules:
- One bullet should prove one capability.
- Prefer methods, systems, evaluation, and deliverables over vague passion.
- Keep claims defensible under admissions review.
- Do not add metrics unless present in the source or confirmed by the user.
- Keep English application CV wording concise and formal.
- Avoid translating dense Chinese resume paragraphs sentence-by-sentence. Rewrite into admissions-ready English bullets.
- If a source entry is strong but too detailed, preserve the capability and method, not every implementation detail.

### 5a. Preview Before File Generation

For source-CV-to-application-CV tasks, produce a preview before generating DOCX unless the user explicitly asks for the file immediately.

Preview should include:
- selected section order
- selected entries and omitted/compressed categories
- a concise Markdown CV draft
- gaps that require user confirmation
- privacy risk notes if anonymization is requested

Use `assets/templates/stem-cv-preview-sample.md` as the preview shape, then adapt the content to the user's target.

### 6. Tailor to Program

For a target program, extract official requirements first:

| Requirement / Keyword | CV Evidence to Highlight | Action |
|---|---|---|
|  |  |  |

Then decide:
- What to foreground.
- What to shorten.
- What to omit.
- Which gaps need user input.

### 7. Produce Deliverable

Preferred outputs:
- DOCX when the user wants a usable file.
- Markdown when the user wants fast review, Notion/local notes, or iterative drafting.
- Both when preparing an application pack.

When producing DOCX:
- Start from `assets/templates/stem-cv-template-fully-generic.docx` if the user wants neutral STEM or privacy-safe framing.
- Start from `assets/templates/stem-cv-preview-sample.md` when the user asks for a preview sample or wants to review the content before DOCX.
- Preserve a clean, readable, ATS-friendly format.
- Avoid decorative portfolio-style formatting unless a design/portfolio program explicitly benefits from it.

DOCX gate:
- Do not generate the final DOCX until the preview content is selected, unless the task is explicitly "make the file now".
- If using a source PDF, do not embed private details into the template unless the user asked for a real, non-anonymized CV.
- Strip or overwrite DOCX metadata when producing anonymized or generic versions.

### 8. Privacy and Residual Check

Always run a final privacy pass when the user asks for anonymization, generic templates, or non-identifying samples.

Check for:
- Names, phone numbers, email, address, IDs, social handles.
- School, company, organization, team, lab, project, product, competition, publication, patent, or partner names.
- Highly specific dates, numbers, locations, tools, awards, slogans, or unique phrasing.
- Metadata in DOCX properties.

Privacy levels:

| Level | Meaning |
|---|---|
| Normal | Keep true applicant facts for real applications |
| Anonymized | Replace direct identifiers but keep general evidence shape |
| Fully generic | Remove all concrete background traces and use placeholders only |

## Source CV Selection Checklist

Use this checklist whenever the user provides a long CV/resume:

- [ ] Extract all sections from the source.
- [ ] Identify the target route and assumed target direction.
- [ ] Mark privacy level.
- [ ] Choose 2-4 strongest projects.
- [ ] Choose 1-3 strongest applied/research/professional experiences.
- [ ] Compress leadership/service/volunteer content.
- [ ] Verify or bracket metrics.
- [ ] Remove direct identifiers if anonymized.
- [ ] Draft Markdown preview first.
- [ ] Ask for confirmation before final DOCX when content selection is uncertain.

## Output Templates

### CV Strategy

```markdown
## CV Strategy - [Program / Direction]

- CV mode:
- Target direction:
- Privacy level:
- Source materials:
- Evidence to use:
- Evidence to avoid:
- Missing facts:

### Section Plan
| Section | Evidence | Priority | Notes |
|---|---|---|---|

### Drafting Risks
- 
```

### Source CV Selection Preview

```markdown
## CV Selection Preview

- Source file:
- Assumed target:
- Privacy level:

### Keep
| Entry | Why it matters | Section |
|---|---|---|

### Compress
| Entry group | How to compress | Reason |
|---|---|---|

### Omit for now
| Entry | Reason |
|---|---|

### Confirmation Needed
- [ ] Metric / ranking / date:
- [ ] Program target:
- [ ] Privacy decision:
```

### CV Delivery Summary

```markdown
## CV Deliverable

- File:
- Mode:
- Target:
- Privacy level:
- What changed:
- Residual risk:
- Next action:
```
