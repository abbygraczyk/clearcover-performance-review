# Clearcover 2026 Summer Cycle Performance Review

Internal performance review forms for Clearcover's 2026 Summer Performance Review cycle, hosted via GitHub Pages.

---

## self-review.html

An employee-facing self-review form.

- Employees rate their own performance on a 1–5 scale (Poor Performance → Sets a New Standard) and describe up to 5 key contributions from the review period
- An AI-assisted panel helps employees draft a polished written narrative from their contribution notes
- On submission, responses are sent via Zapier webhook and written to the **Clearcover Summer Review 2026 Master Tracker** (Master Reviews tab) in Google Sheets
- Employee name, role, department, and manager are pre-populated via URL query parameters

**Live URL:**
```
https://abbygraczyk.github.io/clearcover-performance-review/self-review.html
```

**URL parameter format:**
```
self-review.html?name=Jordan+Mitchell&role=Claims+Adjuster&dept=Claims&manager=Ashton+Temby
```

---

## manager-review.html

A manager-facing form for rating direct reports across 4 performance questions plus a SPOF (Single Point of Failure) assessment.

- Managers rate each direct report 1–5 across 4 questions: Role Performance, Team Performance, Company Performance, and AI Adoption
- Each question displays the employee's self-review rating and notes alongside the manager's rating field for easy comparison, including a gap indicator when ratings diverge
- Includes a SPOF assessment section for managers to flag key-person risk, areas of concern, and a mitigation plan
- Employee self-review responses are pre-loaded from URL parameters built by Zap 1 and delivered via the manager notification email — the manager does not need to look anything up
- On submission, responses are sent via Zapier webhook (Zap 2) and written to the **Clearcover Summer Review 2026 Master Tracker** (Master Reviews tab) in Google Sheets

**Live URL:**
```
https://abbygraczyk.github.io/clearcover-performance-review/manager-review.html
```

**URL parameter format (built by Zap 1 and embedded in the manager notification email):**
```
manager-review.html?emp=Name&role=Title&dept=Dept&mgr=ManagerName
  &sr1=4&sl1=Excellent+Performance&sn1=Notes
  &sr2=3&sl2=Strong+Performance&sn2=Notes
  &sr3=4&sl3=Excellent+Performance&sn3=Notes
  &sr4=3&sl4=Strong+Performance&sn4=Notes
```

| Param | Description |
|-------|-------------|
| `emp` | Employee full name |
| `role` | Employee job title |
| `dept` | Department |
| `mgr` | Manager name |
| `sr1`–`sr4` | Self-review numeric rating (1–5) for each of the 4 questions |
| `sl1`–`sl4` | Self-review rating label (e.g. "Strong Performance") |
| `sn1`–`sn4` | Self-review notes/elaboration for each question |

**Zap 2 webhook:** `https://hooks.zapier.com/hooks/catch/25663373/4om0r3a/`

**Zap 2 field mapping (sent to Google Sheets):**

| Field | Description |
|-------|-------------|
| Employee Name | From URL param `emp` |
| Manager Name | From URL param `mgr` or manager input |
| Department | From URL param `dept` |
| Employee Role | From URL param `role` |
| Manager Rating 1–4 | Manager's numeric rating for each question |
| Manager Label 1–4 | Rating label for each question |
| Manager Notes 1–4 | Manager's written assessment for each question |
| SPOF | Yes / No — whether the employee is a single point of failure |
| SPOF Areas of Risk | Free-text description of key-person risk areas |
| SPOF Mitigation Plan | Free-text mitigation plan |
| Manager Review Submitted At | Timestamp of submission |

---

## File structure

```
clearcover-performance-review/
├── README.md
├── self-review.html    # Employee-facing self-review form
├── manager-review.html # Manager-facing review form with SPOF assessment
└── .gitignore
```

## Deployment

Hosted via GitHub Pages — source: `main` branch, root folder.
