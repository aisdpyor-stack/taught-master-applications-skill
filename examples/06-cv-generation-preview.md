# Example 06 - CV Generation Preview

This example shows how the skill turns a long technical resume into a concise master's application CV preview.

## User Request

```text
帮我生成一版授课硕申请 CV。可以参考这份技术简历，但只精选重要内容，不要整份照搬。
```

## Skill Behavior

1. Read the source CV/resume.
2. Identify high-signal evidence for master's applications.
3. Produce a source-entry triage table: keep / compress / omit / verify.
4. Remove repeated, weak, overly personal, or non-program-relevant entries.
5. Build an evidence-to-section map.
6. Draft a concise CV preview using `taught-master-applications/assets/templates/stem-cv-preview-sample.md`.
7. Ask the user to confirm content selection if facts, metrics, or privacy level are uncertain.
8. If the user wants a file, convert the approved preview into DOCX using `assets/templates/stem-cv-template-fully-generic.docx`.

## Evidence Selection Logic

| Keep / Compress / Omit | Type | Reason |
|---|---|---|
| Keep | AI / ML research project | Strong fit for CS, AI, data science, education technology, and software engineering programs |
| Keep | Data crawler + curriculum analysis | Shows data engineering, research writing, and study-abroad/program-analysis relevance |
| Keep | Recommendation engine | Shows algorithms, backend implementation, and evaluation thinking |
| Compress | Multiple internships | Keep the strongest backend/data/AI work; avoid repeating similar tasks |
| Compress | Technical club leadership | Useful for leadership and mentoring, but should not dominate a master's CV |
| Omit or shorten | Long volunteer list | Use only if it supports education technology, teaching, or social impact narrative |
| Verify first | Metrics and rankings | Do not include unless source-backed or user-confirmed |

## Source Entry Triage Preview

| Entry | Decision | Reason |
|---|---|---|
| AI / ML research project | Keep | Best proof of research, modeling, and evaluation ability |
| Data crawler + analysis project | Keep | Connects engineering work with academic planning and research writing |
| Recommendation engine | Keep | Shows algorithms plus full-stack implementation |
| Embedded / hardware project | Optional | Keep only for engineering or IoT-oriented programs |
| Several similar internships | Compress | Select the strongest backend/data/AI experience instead of listing all |
| Long volunteer/service list | Compress | Mention only if it supports education technology, teaching, or leadership |
| Personal identifiers | Remove or anonymize | Not needed for preview/sample use |

## Preview Output

Use the reusable sample at:

```text
taught-master-applications/assets/templates/stem-cv-preview-sample.md
```

The preview is intentionally anonymized. Names, schools, companies, locations, exact dates, and metrics should be replaced only with approved user facts.
