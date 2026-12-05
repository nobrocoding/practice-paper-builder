# Practice Paper Builder

**Turn any chapter PDFs or study notes into a print-ready, exam-formatted practice paper — complete with a cover page, subjective question paper, illustrated objective worksheet, and combined answer keys.**

Practice Paper Builder is a **single-file AI skill** ([`SKILL.md`](SKILL.md)) that works across any school subject and grade. Given uploaded chapters or notes, it runs a quick 4-question intake, calculates an exact marks-and-time blueprint, extracts or generates diagrams and maps, and builds a cleanly formatted Word document (`.docx`, exportable to `.pdf`) with an optional non-repeating follow-up mode for Paper 2, Paper 3, and beyond.

<p align="left">
  <a href="SKILL.md"><img src="https://img.shields.io/badge/Download-SKILL.md-0067E5?style=for-the-badge&logo=markdown&logoColor=white" alt="Download SKILL.md" /></a>
</p>

*Click **Download SKILL.md** above to open [`SKILL.md`](SKILL.md) on GitHub, then use GitHub's **Download raw file** button (top right of the file view) to save it.*

---

## Promotional Video

<p align="center">
  <a href="https://github.com/nobrocoding/practice-paper-builder/blob/main/assets/media/practice-paper-builder-promo-16x9.mp4">
    <img src="assets/media/practice-paper-builder-promo-preview.gif" alt="Practice Paper Builder promo preview: click to watch the full 1080p60 trailer with sound" width="100%" />
  </a>
  <br />
  <sub><a href="https://github.com/nobrocoding/practice-paper-builder/blob/main/assets/media/practice-paper-builder-promo-16x9.mp4">Watch full 1080p60 trailer with sound (56s)</a></sub>
</p>

---

## Visual Showcase

Rendered directly from real Grade 8 Social Science papers generated with this skill (90 marks, 5 chapters, 50:50 Objective : Subjective split):

### 1. Cover Page & Part 1 (Subjective Question Paper)

| Cover Page | Part 1 — Question Paper (45 Marks) |
| :---: | :---: |
| ![Cover Page](assets/previews/cover-page.png) | ![Part 1 Question Paper](assets/previews/part1-question-paper.png) |
| *Subject/grade header, marks breakdown, student details, chapter list, and contents* | *Sections A (5×2m), B (5×3m), and C (5×4m) with light-blue section bars and right-aligned marks* |

### 2. Part 2 (Objective Worksheet) & Picture / Diagram Questions

| Part 2 — Worksheet MCQs (45 Marks) | Part B — Historical Map Question |
| :---: | :---: |
| ![Part 2 Worksheet MCQs](assets/previews/part2-worksheet-mcq.png) | ![Part 2 Worksheet Historical Map](assets/previews/part2-worksheet-pictures.png) |
| *Part A MCQs with aligned `(a)–(d)` options and continuous numbering* | *Cropped textbook map with 3 one-mark analytical sub-questions* |

| Paintings & Mineral Maps (Paper 1) | Satellite Photo, Data Table & Pie Chart (Paper 2) |
| :---: | :---: |
| ![Paintings and Mineral Distribution Map](assets/previews/part2-worksheet-pictures-2.png) | ![Satellite Image, Table, and Pie Chart](assets/previews/paper2-picture-diagram.png) |
| *1778 East India Company painting + India mineral distribution map* | *Non-repeating follow-up Paper 2: Rajasthan solar park, structured shop-inputs table, and Lok Sabha pie chart* |

### 3. Combined Answer Keys & Marking Scheme

<p align="center">
  <img src="assets/previews/answer-keys.png" alt="Combined Answer Keys and Marking Scheme" width="560" />
</p>

*Both Part 1 (step-wise marking schemes such as `(1 + 1)` and acceptable points) and Part 2 (compact MCQ letters, picture sub-answers, True/False corrections, and Assertion–Reason explanations) are grouped together at the end of the document.*

---

## Key Features

- **Subject-Agnostic with Tailored Subject Guides (Appendix A):** Dedicated rules for **Mathematics**, **Science** (General, Physics, Chemistry, Biology), **Social Science** (History, Civics/Political Science, Geography, Economics), **Languages** (English, Hindi, and other scripts via Noto Sans Devanagari / Mangal), and **Computer Science / IT** (Courier New code blocks, output prediction, error finding, truth tables), plus fallback mapping for other subjects.
- **Gate Question & 4-Question Interactive Intake:** Always confirms whether you want the builder first, then collects only 4 quick preferences (total marks `10–100`, objective:subjective ratio, picture/map preference, and answer key toggle) with sensible defaults (`90` marks, `50:50`, pictures & maps enabled, answer key at the end).
- **Deterministic Marks & Time Blueprint (`blueprint.js`):** Automatically solves exact integer question counts for Sections A/B/C and Worksheet Parts A/B/C/D so marks always sum to your chosen total, and computes suggested durations (~2 min/subjective mark, ~1.33 min/objective mark, rounded to 5 minutes).
- **Cropped & Generated Visuals:** Extracts figures from chapter PDFs (`pdftoppm` + Pillow cropping) or generates clean white-background diagrams, graphs, circuits, and charts (`matplotlib`/SVG at 150+ DPI) for Part B (3 marks per figure, split into `(a)`, `(b)`, `(c)` sub-parts).
- **Non-Repeating Follow-Up Papers:** When asked for Paper 2, Paper 3, etc., avoids repeating any previous question, number set, scenario, fact-angle, or picture.
- **Consistent A4 Exam Typography (`lib.js`):** Builds an A4 `.docx` (`Arial 10.5 pt`, `1.76 cm` margins, `#D9E2F3` shaded section bars, right-aligned `[marks]` tab stops, inline `**bold**`, `^{superscript}`, and `_{subscript}` formatting, and page-numbered footers).
- **No-Code Markdown Fallback:** If code execution isn't available in the host AI environment, produces the exact same structure and blueprint as a single formatted Markdown document with figure placeholders.

---

## How the Workflow Works

```text
  0. Gate Check ──► "Use Practice Paper Builder?" (Yes / No)
         │
         ▼ (Yes)
  1. 4-Question Intake ──► Total Marks (10–100) · Obj:Subj Ratio · Pictures/Maps · Answer Key
         │
         ▼
  2. Blueprint Solver (Appendix B) ──► Exact section counts, mark totals, and time limits
         │
         ▼
  3. Content & Visuals (Section 3 + Appendix A) ──► Read full chapters, adapt to subject, crop/draw figures
         │
         ▼
  4. Document Build & QA (Appendices C–D) ──► Assemble .docx, convert to PDF via LibreOffice, verify every page
```

### Intake Options & Defaults

| Question | Options | Default |
| :--- | :--- | :--- |
| **Q1. Total marks** | `20 \| 30 \| 50 \| 80 \| 90 \| 100` or any integer `10–100` | `90` |
| **Q2. Objective : Subjective** | `50:50`, `60:40`, `70:30`, `40:60`, `30:70`, `100:0`, `0:100`, or custom `X-Y` | `50:50` |
| **Q3. Pictures & maps** | `Yes, pictures and maps` \| `Pictures/diagrams only (no maps)` \| `No picture or map questions` | `Yes, pictures and maps` |
| **Q4. Answer key** | `Yes, at the end of the document` \| `No answer key` | `Yes, at the end of the document` |

---

## Output Structure & Blueprint Breakdown

Every generated document follows a fixed 4-part layout (omitting Part 1 if `S = 0`, Part 2 if `O = 0`, and Answer Keys if Q4 = No):

1. **Cover Page** — Subject & grade header, paper number, Part 1 / Part 2 mark split, Total Marks, Student Info (`Name`, `Class / Sec`, `Roll No.`), numbered chapter list, and document contents.
2. **Part 1 — Question Paper (Subjective, `S` marks)**
   - **Section A** (2 marks each, ~22% of `S`) — Very short answers (~30 words / 1–2 steps)
   - **Section B** (3 marks each, ~33% of `S`) — Short answers (~60 words / 3–4 steps)
   - **Section C** (4 marks each, ~45% of `S`) — Long answers (~100 words / full working or proof)
3. **Part 2 — Worksheet (Objective, `O` marks)**
   - **Part A — MCQs** (1 mark each, ~33% of `O` with pictures; ~50% without) — Four options `(a)–(d)`
   - **Part B — Picture / Map / Data Based** (3 marks each = 3 × 1-mark sub-parts, ~33% of `O` when enabled and `O ≥ 9`)
   - **Part C — True or False** (1 mark each, ~22% of `O` with pictures; ~33% without) — Includes ≥40% subtly false items
   - **Part D — Assertion and Reason** (1 mark each, ~12% of `O` with pictures; ~17% without) — Standard `(a)–(d)` reasoning options
4. **Answer Keys (End of Document, Optional)** — Part 1 marking scheme with per-step/per-point marks, followed on a new page by Part 2 answers (including corrections for every False statement).

### Default 90-Mark Blueprint (`50:50` with Pictures/Maps)

| Part | Section / Subsection | Marks / Question | Count | Section Total | Suggested Time |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Part 1** | Section A — Very Short Answer | 2 | 5 | 10 | **1 h 30 min** (90 min) |
| **Part 1** | Section B — Short Answer | 3 | 5 | 15 | |
| **Part 1** | Section C — Long Answer | 4 | 5 | 20 | |
| **Part 2** | Part A — Multiple Choice (MCQs) | 1 | 15 | 15 | **1 h 00 min** (60 min) |
| **Part 2** | Part B — Picture / Map / Data Based | 3 (`3 × 1`) | 5 | 15 | |
| **Part 2** | Part C — True or False | 1 | 10 | 10 | |
| **Part 2** | Part D — Assertion and Reason | 1 | 5 | 5 | |
| **Total** | | | **50 items** | **90 marks** | **2 h 30 min** |

---

## Quick Start & Installation

Because [`SKILL.md`](SKILL.md) is a self-contained single-file skill (instructions + Appendix A subject guides + Appendix B `blueprint.js` + Appendix C `lib.js` + Appendix D `build_example.js`), installation takes one file copy.

### 1. Use with Claude (Claude.ai / Claude Code)

- **Claude.ai (Projects / Skills):** Upload [`SKILL.md`](SKILL.md) to your Project knowledge or import it as a custom Skill, then upload your chapter PDFs/notes and ask: *"Make a practice paper from these chapters."*
- **Claude Code:** Copy [`SKILL.md`](SKILL.md) into your skills folder (e.g., `~/.claude/skills/practice-paper-builder/SKILL.md` or `.claude/skills/practice-paper-builder/SKILL.md`).

### 2. Use with Antigravity / Gemini

Copy [`SKILL.md`](SKILL.md) into your Antigravity skills directory:

- **Global skill:** `~/.gemini/antigravity/skills/practice-paper-builder/SKILL.md` (Windows: `%USERPROFILE%\.gemini\antigravity\skills\practice-paper-builder\SKILL.md`)
- **Workspace skill:** `<your-workspace>/.agents/skills/practice-paper-builder/SKILL.md`

Then upload or point to your chapter PDFs/notes and ask for a practice paper or mock test.

### 3. Standalone Node.js Usage (`scripts/blueprint.js` + `scripts/lib.js`)

If you want to run the marks calculator or `.docx` builder directly on your machine:

1. Create `scripts/` and `examples/` directories and save the code blocks from [`SKILL.md`](SKILL.md):
   - **Appendix B** → `scripts/blueprint.js`
   - **Appendix C** → `scripts/lib.js`
   - **Appendix D** → `examples/build_example.js`
2. Install the [`docx`](https://www.npmjs.com/package/docx) package (and optionally `pdftoppm`, Python `Pillow`/`matplotlib`, and LibreOffice for figure cropping and `.docx` → `.pdf` conversion):

```bash
npm install docx
```

3. Run the blueprint calculator (`node scripts/blueprint.js <totalMarks 10-100> <objectivePercent 0-100> <yes|no>`):

```bash
node scripts/blueprint.js 90 50 yes
```

Example output:

```json
{
 "total": 90,
 "objective": 45,
 "subjective": 45,
 "subj": {
  "a": 5,
  "b": 5,
  "c": 5
 },
 "obj": {
  "m": 15,
  "p": 5,
  "t": 10,
  "r": 5
 },
 "timeSubjectiveMin": 90,
 "timeObjectiveMin": 60
}
```

4. Build the minimal sample `.docx`:

```bash
cd examples
node build_example.js
# -> saved Practice_Paper_1.docx
```

---

## Sample Outputs Summary

The preview images in [`assets/previews/`](assets/previews/) are rendered from two full-length **Grade 8 Social Science** papers built across five chapters (*The Rise of the Marathas*, *The Colonial Era in India*, *Natural Resources and Their Use*, *Factors of Production*, and *Universal Franchise and India's Electoral System*):

- **Practice Paper 1 (90 marks, 11 A4 pages):** Full Cover Page, Part 1 Question Paper (45 marks: `5×2`, `5×3`, `5×4`), Part 2 Worksheet (45 marks: 15 MCQs, 5 picture/map/flowchart questions including Shivaji's ~1680 kingdom map, Spiridione Roma's 1778 painting, India's mineral map, mobile phone assembly flowchart, and Election Commission hierarchy, 10 True/False, 5 Assertion–Reason), and combined Answer Keys at the end.
- **Practice Paper 2 (90 marks, 10 A4 pages):** Non-repeating follow-up paper covering the exact same 5 chapters with 100% fresh questions and figures (Shivaji's *Aṣhṭa Pradhāna Maṇḍala* diagram, 1877 Madras grain-export illustration, Rajasthan solar park satellite photo, local-shop inputs table, and Lok Sabha constituencies pie chart).

---

## Repository Contents

```text
practice-paper-builder/
├── README.md                  # Project overview, visual previews, and quick start
├── SKILL.md                   # Complete single-file skill (instructions + Appendices A–D)
└── assets/
    ├── media/
    │   ├── practice-paper-builder-promo-16x9.mp4     # Full 56s 1080p60 trailer (<9.5 MB)
    │   └── practice-paper-builder-promo-preview.gif  # Inline animated README preview GIF
    └── previews/              # High-resolution PNG previews rendered from sample PDFs
        ├── cover-page.png
        ├── part1-question-paper.png
        ├── part2-worksheet-mcq.png
        ├── part2-worksheet-pictures.png
        ├── part2-worksheet-pictures-2.png
        ├── paper2-picture-diagram.png
        └── answer-keys.png
```
