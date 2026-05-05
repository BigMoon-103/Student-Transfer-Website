# Academic Transfer Planning Tool — Documentation

> **Ilia State University · School of Technology & Engineering**  
> Version 1.0 · May 2026

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Features](#2-features)
3. [Technical Implementation](#3-technical-implementation)
4. [Equivalency Algorithm](#4-equivalency-algorithm)
5. [Usage Guide](#5-usage-guide)
6. [Future Improvements](#6-future-improvements)
7. [Appendix](#appendix)

---

## 1. Project Overview

The **Academic Transfer Planning Tool** is a single file web application built for Ilia State University students. It allows a student in the **Computer Engineering** program to visualize their completed coursework and instantly see which courses are recognized as equivalents in another ISU degree program.

### Supported Transfer Targets

- Computer Science (CS)
- Civil Engineering (CE)
- Electrical and Electronics Engineering (EEE)

### Design Philosophy

The interface follows the Ilia State University iconic colors — a **wine-red, black, and white** color palette — presenting a professional, institution-grade look while keeping all logic self-contained in one HTML file.

---

## 2. Features

### Implemented Features

| Feature | Description |
|---|---|
| **Course Table** | Auto-generated on load; shows every course with pass / in-progress status |
| **Statistics Cards** | Three summary cards: Total Courses, Passed, In Progress |
| **Program Display** | Current program clearly shown in the header hero strip |
| **Program Dropdown** | Three transfer options excluding the student's own program |
| **Transfer Button** | Triggers equivalency table for passed courses only |
| **ISU Branding** | Wine-red / black / white palette matching ISU visual identity |
| **Responsive Layout** | Works on desktop and mobile viewports |

### Statistics Dashboard

Three stat cards appear at the top of the page:

- **Total Courses** — full count of all courses (passed + in-progress)
- **Passed** — courses with a score ≥ 51
- **In Progress** — courses currently being taken (score = 0)

### Visual Design Details

- ISU logo mark in wine-red (`#7B1C2E`)
- Black top header and footer with subtle branding
- Wine-red hero strip identifying the student's current program
- Tables with black headers and alternating hover highlights in a light wine tint
- `✓` / `○` indicators for pass status instead of plain text
- Smooth `slideUp` animation when the equivalency table appears

---

## 3. Technical Implementation

### Technology Stack

```
HTML5       —  Structure and content
CSS3        —  ISU-branded styling, CSS custom properties, animations
JavaScript  —  Course data, equivalency logic, DOM manipulation
```

### Single-File Architecture

```
transfer_planner.html
├── <head>
│   ├── Meta / viewport tags
│   ├── <title>
│   └── <style>          ← All CSS (CSS variables, layout, responsive)
└── <body>
    ├── .top-banner      ← University portal label
    ├── <header>         ← ISU logo mark + academic year badge
    ├── .hero            ← Tool title + current-program chip
    ├── <main>
    │   ├── .stats-row   ← Three stat cards
    │   ├── #coursesTable
    │   ├── .transfer-card  ← Dropdown + Transfer button
    │   └── #equivalencySection  ← Hidden until Transfer is clicked
    ├── <footer>
    └── <script>         ← All JavaScript
```

### CSS Custom Properties (ISU Palette)

```css
:root {
    --wine:       #7B1C2E;   /* Primary ISU wine red     */
    --wine-dark:  #5A1221;   /* Darker shade for banner  */
    --wine-light: #9E2540;   /* Hover / accent            */
    --wine-faint: #f9f1f3;   /* Row hover background      */
    --black:      #111111;   /* Header, table head        */
    --gray-dark:  #2c2c2c;
    --gray-mid:   #6b6b6b;
    --gray-light: #e8e8e8;   /* Borders, dividers         */
    --white:      #ffffff;
    --green:      #1a7a4a;   /* Passed indicator          */
    --red:        #c0392b;   /* In-progress indicator     */
}
```

### Key JavaScript Components

#### Course Data Structure

```javascript
const courses = [
    { name: "Calculus I", passed: true  },
    { name: "Senior Design Project B", passed: false },
    // ...
];
```

`passed: false` covers both currently-in-progress courses (score 0) and any failed course.

#### Equivalency Map Structure

```javascript
const equivalencyMaps = {
    "Computer Science": {
        "Calculus I": "Calculus I",
        "Circuit Analysis I": "N/A",
        // ...
    },
    "Civil Engineering": { /* ... */ },
    "Electrical and Electronics Engineering": { /* ... */ }
};
```

#### Core Functions

| Function | Purpose |
|---|---|
| `populateCoursesTable()` | Renders the course list and updates stat cards on page load |
| `generateTransferPlan()` | Filters passed courses, looks up equivalencies, renders the table, scrolls to it |

---

## 4. Equivalency Algorithm

### Overview

The equivalency system uses a **rule-based static mapping**. For each pair *(source program, target program)*, every course in the student's transcript is manually assigned either a matching course name in the target program, or `"N/A"` if no reasonable match exists.

### Decision Rules Applied

#### Rule 1 — Identical Name Match

If a course exists in both programs under the same title, it is a direct equivalent.

```
"Calculus I"  →  "Calculus I"        (all programs)
"Calculus II" →  "Calculus II"       (all programs)
```

#### Rule 2 — General Education Equivalency

Core foundational courses (mathematics, sciences, languages, academic writing) are recognized across every program.

**Always transferable:**

- Calculus I, II, III
- Basics of Physics I, II
- Introduction to Linear Algebra
- Introduction to General Chemistry
- English Language C1-1 / C1-2
- Introduction to Modern Thought I
- Academic Techniques

#### Rule 3 — Topic-Based Similarity

Courses covering the same topic area but with slightly different names receive an equivalent mapping.

```
"Senior Design Project A"  →  "Senior Design Project (Semester 1)"   [CS]
"Senior Design Project A"  →  "Senior Design Project Conception"      [EEE]
```

#### Rule 4 — Specialization Mismatch → N/A

Highly hardware-specific or domain-specific courses are marked `N/A` when the target program does not cover that specialization.

| CE Course | → CS | → EEE | Reason |
|---|---|---|---|
| Circuit Analysis I | N/A | ✓ Match | CS has no circuit theory |
| Digital Circuits | N/A | N/A | CE-specific lab content |
| Embedded Systems | N/A | N/A | No direct equivalent offered |
| Signals and Systems | N/A | ✓ Match | EEE core; not in CS |
| Object Oriented Programming | ✓ Match | N/A | EEE has minimal OOP focus |

#### Rule 5 — Prerequisite Chain Alignment

Courses that share the same prerequisite chain across programs are strong equivalency candidates.

```
MATH150 → MATH151 → MATH252
 (Calculus I → II → III — common to all four programs)
```

### Decision Matrix

```
┌──────────────────────────────────────────────────────────────┐
│  1. Identical name?            →  Direct equivalent          │
│  2. General education course?  →  Equivalent in all targets  │
│  3. Same topic, different name? → Equivalent (noted)         │
│  4. Hardware / domain-specific? → N/A in unrelated programs  │
└──────────────────────────────────────────────────────────────┘
```

### Known Limitations

- **Manual mapping** — equivalencies are hardcoded; curriculum updates require code edits.
- **No partial credit** — no handling for cases where one course covers half of another.
- **No ECTS weighting** — credit-hour differences are not considered.
- **Binary pass/fail** — partial completions or grade thresholds beyond 51 pts are not modelled.

---

## 5. Usage Guide

### Step 1 — View Courses

The course table and statistics load automatically. Courses show a `✓` (green) for passed and `○` (red) for in-progress.

### Step 2 — Select a Target Program

Scroll to the **Transfer Planning** card. Open the dropdown and choose one of:

- Computer Science
- Civil Engineering
- Electrical and Electronics Engineering

### Step 3 — Generate Transfer Plan

Click the **Transfer →** button. The page smoothly scrolls to the equivalency table, which shows only your passed courses.

### Step 4 — Read the Results

- **Left column** — your CE course title
- **Right column** — matching course in the target program, or *N/A* (shown in grey italics) if no equivalent exists

---

## 6. Future Improvements

### Overview

The current system relies on a manually curated equivalency map. While functional, it cannot scale to new programs or adapt to curriculum changes without developer intervention. The future direction is an **AI-powered automatic syllabus comparison engine**.

---

### 6.1 Automatic Syllabus Comparison — System Design

The proposed system would replace the static map with a pipeline that:

1. **Ingests** course syllabi (PDF / HTML) from university portals
2. **Extracts** structured topic lists and learning outcomes using NLP
3. **Embeds** topics as vectors and computes semantic similarity
4. **Produces** an equivalency table with confidence scores

#### High-Level Architecture

```
┌───────────────────────────────────────────────────────────────┐
│                    AI Transfer Advisor                        │
│                                                               │
│  [Syllabus PDFs]                                              │
│       │                                                       │
│       ▼                                                       │
│  [Document Parser]  ←── PDF / HTML extraction                 │
│       │                                                       │
│       ▼                                                       │
│  [NLP Topic Extractor]  ←── Named-entity + keyword analysis   │
│       │                                                       │
│       ▼                                                       │
│  [Embedding Engine]  ←── sentence-transformers / OpenAI API   │
│       │                                                       │
│       ▼                                                       │
│  [Similarity Engine]  ←── cosine similarity + threshold       │
│       │                                                       │
│       ▼                                                       │
│  [Equivalency Table + Confidence Scores]                      │
└───────────────────────────────────────────────────────────────┘
```

---

### 6.2 Syllabus Ingestion Algorithm

```python
import requests
from pypdf import PdfReader
from io import BytesIO

def fetch_syllabus(url: str) -> str:
    """Download a syllabus PDF and return its plain text."""
    response = requests.get(url, timeout=15)
    reader = PdfReader(BytesIO(response.content))
    return "\n".join(page.extract_text() or "" for page in reader.pages)

def extract_topics(text: str, model) -> list[str]:
    """Use an NLP model to pull key topics from raw syllabus text."""
    prompt = (
        "Extract a concise list of academic topics covered in this syllabus. "
        "Return only the topic names, one per line.\n\n" + text[:4000]
    )
    result = model.generate(prompt)
    return [line.strip() for line in result.splitlines() if line.strip()]
```

---

### 6.3 Semantic Similarity Matching

Each course's topic list is converted to a single embedding vector. Cosine similarity between two courses' vectors determines equivalency.

```python
from sentence_transformers import SentenceTransformer
from sklearn.metrics.pairwise import cosine_similarity
import numpy as np

model = SentenceTransformer("all-MiniLM-L6-v2")

def embed_topics(topics: list[str]) -> np.ndarray:
    embeddings = model.encode(topics)
    return embeddings.mean(axis=0)

def course_similarity(topics_a: list[str], topics_b: list[str]) -> float:
    vec_a = embed_topics(topics_a).reshape(1, -1)
    vec_b = embed_topics(topics_b).reshape(1, -1)
    return float(cosine_similarity(vec_a, vec_b)[0][0])
```

#### Confidence Thresholds

| Similarity Score | Equivalency Decision |
|---|---|
| ≥ 0.90 | Strong match — direct equivalent |
| 0.70 – 0.89 | Partial match — equivalent with conditions |
| 0.50 – 0.69 | Weak match — advisor review recommended |
| < 0.50 | No equivalent — N/A |

---

### 6.4 AI-Assisted Comparison (LLM Layer)

For borderline cases (similarity 0.50–0.89), a large language model reviews the two syllabi side-by-side and provides a human-readable justification:

```python
def llm_compare(syllabus_a: str, syllabus_b: str, client) -> dict:
    prompt = f"""
You are an academic advisor. Compare these two course syllabi and decide
whether Course A is a reasonable equivalent for Course B.

COURSE A:
{syllabus_a[:2000]}

COURSE B:
{syllabus_b[:2000]}

Respond in JSON:
{{
  "equivalent": true | false,
  "confidence": 0.0–1.0,
  "reasoning": "short explanation",
  "missing_topics": ["topic1", ...]
}}
"""
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}]
    )
    import json
    return json.loads(response.choices[0].message.content)
```

---

### 6.5 Full Pipeline

```python
def build_equivalency_table(
    source_courses: list[dict],
    target_courses: list[dict],
    threshold: float = 0.70
) -> list[dict]:
    results = []
    for src in source_courses:
        best_match = None
        best_score = 0.0
        for tgt in target_courses:
            score = course_similarity(src["topics"], tgt["topics"])
            if score > best_score:
                best_score = score
                best_match = tgt
        results.append({
            "source":     src["title"],
            "target":     best_match["title"] if best_score >= threshold else "N/A",
            "confidence": round(best_score, 2),
            "status":     "match" if best_score >= threshold else "no_match"
        })
    return results
```

---

### 6.6 Continuous Curriculum Monitoring

Syllabi change every academic year. The system should run a weekly job that re-fetches syllabi, detects changes, and re-evaluates affected equivalencies automatically — notifying students whose transfer plan may have changed.

---

### 6.7 Implementation Roadmap

#### Phase 1 — Data Collection (Month 1–2)
- [ ] Build syllabus scraping / download infrastructure
- [ ] PDF and HTML parsers for all four programs
- [ ] Data validation and deduplication pipeline

#### Phase 2 — AI Model Development (Month 3–4)
- [ ] Integrate `sentence-transformers` for embedding
- [ ] Evaluate LLM providers (OpenAI, Anthropic, open-source)
- [ ] Build topic extraction prompts and validate output

#### Phase 3 — Matching Engine (Month 5–6)
- [ ] Implement cosine similarity + threshold logic
- [ ] Add LLM fallback for borderline cases
- [ ] Validate against the current manual equivalency map

#### Phase 4 — User Interface (Month 7–8)
- [ ] Expose confidence scores in the equivalency table
- [ ] Add gap-analysis section ("courses you still need")
- [ ] PDF export of the full transfer plan

#### Phase 5 — Testing & Deployment (Month 9–10)
- [ ] Beta test with real student transcripts
- [ ] Accuracy sign-off by academic advisors
- [ ] GDPR / university data-privacy compliance review
- [ ] Production deployment

---

### 6.8 Benefits Summary

#### For Students
- Instant equivalency results (seconds, not weeks)
- Confidence scores so they know how reliable each match is
- Gap analysis showing exactly which courses they still need

#### For Academic Advisors
- Data-driven first-pass recommendation
- Standardized, auditable reasoning for every decision
- Significant time savings on routine transfer requests

#### For the Institution
- Scalable to any number of programs without extra staff
- Analytics on common transfer pathways and bottlenecks
- Curriculum comparison insights (overlaps, gaps between programs)

---

### 6.9 Privacy & Ethics

- Student transcripts encrypted at rest and in transit (TLS 1.3+)
- AI provides recommendations only — final decisions remain with advisors
- Anonymized data for model training and improvement
- Regular bias audits to ensure equitable equivalency decisions
- Clear appeal process for contested results

---

## Appendix

### A. ISU Color Palette Used

| Variable | Hex | Usage |
|---|---|---|
| `--wine` | `#7B1C2E` | Primary accent, stat cards, borders |
| `--wine-dark` | `#5A1221` | Top banner background |
| `--wine-light` | `#9E2540` | Hover states |
| `--wine-faint` | `#f9f1f3` | Row hover, info banners |
| `--black` | `#111111` | Header, table headers, body text |
| `--white` | `#ffffff` | Card backgrounds |

### B. Course Code Reference

| Prefix | Department |
|---|---|
| CS | Computer Science |
| CE | Computer Engineering |
| EE | Electrical Engineering |
| MATH | Mathematics |
| PHYS | Physics |
| CHEM | Chemistry |
| DE | Dual Engineering (CS / CE shared) |

### C. Grading System

| Grade | Range | Status |
|---|---|---|
| A | 91–100 | Excellent |
| B | 81–90 | Very Good |
| C | 71–80 | Good |
| D | 61–70 | Satisfactory |
| E | 51–60 | Sufficient |
| FX | 41–50 | Insufficient |
| F | 0–40 | Fail |

**Passing threshold:** 51 points (Grade E or above).

---

**Last Updated:** May 2026  
**Version:** 1.0  
**Author:** Computer Engineering Student, Ilia State University  
