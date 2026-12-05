---
name: practice-paper-builder
description: Builds a school exam practice paper for ANY subject (Social Science, Mathematics, Science, Physics, Chemistry, Biology, English, Hindi, Computer Science, etc.) from the student's uploaded chapters or notes. First checks the student actually wants this skill (yes/no), then asks 4 quick questions (total marks 10-100, objective:subjective ratio, picture/map questions yes/no, answer key yes/no), then outputs ONE Word document - cover page, Part 1 Question Paper (subjective: Sections A 2-mark, B 3-mark, C 4-mark), Part 2 Worksheet (objective: MCQ, picture/map/data based, true-false, assertion-reason) and, if wanted, both answer keys together at the end. Use when a student asks for a practice paper, mock test, sample paper, worksheet or "make me another paper" from their chapters, including follow-up papers with no repeated questions.
---

# Practice Paper Builder (all subjects)

> Single-file skill: everything needed (instructions, subject guides, marks calculator, helper code, example) is in this one document. Appendices A-D are at the bottom.

Works with any AI that can read files and, ideally, run code. If code is unavailable, produce the same structure as Markdown (section 10). Always start with the gate question in section 0.

## 0. Gate question: use this skill or not?
Before anything else, ask ONE question: **"Do you want me to build this test with the Practice Paper Builder, or would you like to do it another way?"** Options: **Yes, use the builder** | **No, another way**.
- **Yes** -> continue to section 1.
- **No** -> stop immediately. Do not ask the 4 intake questions, do not apply this layout or blueprint, and do not mention the skill again unless asked. Simply fall back to normal behaviour and handle the student's request the way they want (follow whatever they say next, or answer as you normally would).
- If the student's very first message already makes the choice clear (e.g. "use the skill", "don't use the skill / just do it normally"), do not ask the gate question again; act on it.

## 1. Intake: ask these 4 questions FIRST (only after the gate answer is Yes)
Ask before building (skip any the student already answered). Show tappable options if the interface supports it, otherwise a numbered list. **The student may always type their own value instead of picking an option.** Ask all four together in one message when possible; if the interface limits you to 3 questions at once, ask Q1-Q3 first, then Q4.

**Q1. Total marks?** (range 10 to 100). Options: **20 | 30 | 50 | 80 | 90 | 100**, or type any number from 10 to 100. (Clamp to 10-100; say so if outside.)

**Q2. Objective : Subjective ratio?** Objective = Part 2 Worksheet (MCQ, picture, true/false, assertion-reason). Subjective = Part 1 Question Paper (short and long written answers). Options:
- **50 : 50** (e.g. 90 marks -> 45 objective + 45 subjective) - default
- **60 : 40**
- **70 : 30**
- **40 : 60**
- **30 : 70**
- **100 : 0** (all objective) / **0 : 100** (all subjective)
- or type a custom split, e.g. "65-35". Read "X-Y" as objective-subjective. If the student types something like "70-40" that does not add to 100, treat it as 70:30 and state that in one line.

**Q3. Picture-based questions and maps?** Options: **Yes, pictures and maps** | **Pictures/diagrams only (no maps)** | **No picture or map questions**. (If maps are not meaningful for the subject, e.g. algebra, offer diagrams/graphs/data tables instead and say so.)

**Q4. Answer key?** Options: **Yes, at the end of the document** (default) | **No answer key**.

Defaults if the student does not answer: 90 marks, 50:50, pictures and maps yes, answer key yes. Subject, grade and chapters come from the uploaded files; ask only if they are really missing.

## 2. Compute the marks blueprint
Run the calculator in **Appendix B** (`node blueprint.js <total> <objectivePercent> <yes|no>`) or follow the rules by hand. It returns objective marks O, subjective marks S, question counts and suggested times.
- **O = round(total x objective%)**, **S = total - O**. Examples: 90 at 50:50 -> 45 + 45; 100 at 60:40 -> 60 + 40; 50 at 70:30 -> 35 + 15.
- **Subjective (Part 1):** counts of 2-mark (A), 3-mark (B), 4-mark (C) questions with 2a + 3b + 4c = S, aiming for about 22% / 33% / 45% of S. Default at S = 45: A 5, B 5, C 5.
- **Objective (Part 2):** MCQ (1 mark each), picture/map/data based (3 marks each = 3 sub-parts of 1 mark), True/False (1), Assertion-Reason (1), aiming for about 33% / 33% / 22% / 12% of O. Default at O = 45: MCQ 15, picture 5 (15 marks), T/F 10, A-R 5.
- **If Q3 = No pictures/maps:** no picture questions; give the marks to MCQ (about 50%), T/F (about 33%), A-R (about 17%). A case-based text question (passage/data in words) may replace a picture item only if the student has not refused those.
- **If Q3 = pictures only:** no map questions (diagrams, paintings, charts, graphs, data tables are fine).
- **If S = 0 or O = 0:** omit that part entirely and fix the cover/contents text.
- Suggested time: about 2 min per subjective mark and about 1.3 min per objective mark (round to 5 min; cap 3 h / 2 h).
- Spread questions over all chapters as evenly as the counts allow (with 5 chapters and 5 questions, exactly one per chapter). Use heavier chapters for long questions. State the blueprint to the student in one line when you deliver.

## 3. Inputs and setup
- Read ALL supplied chapters/notes fully before writing. Questions come only from them. Use the material's own facts, names, formulas, values and units exactly.
- Identify the **subject type** and read **Appendix A (Subject guides)** below (maths, science, social science, languages, computer science) and apply it. The layout in sections 4-6 stays identical for every subject.
- For paper 2, 3...: list questions already used and make sure **no question, number set, scenario, fact-angle or picture repeats**.

## 4. Document layout (keep identical every time)
Order of the single document:
1. **Cover page**: "SUBJECT | GRADE", big title "PRACTICE PAPER n", subtitle "Part 1: Question Paper (S marks) + Part 2: Worksheet (O marks)", "Total Marks: T", Name / Class-Sec / Roll No., chapter list, contents (mention answer keys only if Q4 = yes).
2. **Part 1 - Question Paper** (new page, "PART 1 - QUESTION PAPER").
3. **Part 2 - Worksheet** (new page, "PART 2 - WORKSHEET").
4. **Answer Keys** (only if Q4 = yes; new page): heading "ANSWER KEYS", Part 1 marking scheme, then (new page) Part 2 answer key. **Keys always go at the end of the document, never after each part.** If Q4 = no, add no key pages at all.

Style: A4, margins about 1.76 cm, Arial 10.5 pt, footer "Subject Grade - Practice Paper n | Page X". Section bars: centred bold on light-blue shading (D9E2F3) with an italic note showing the real counts, e.g. "SECTION A  Very Short Answer Type Questions (5 x 2 = 10 marks)". Every question: number, text, marks right-aligned in brackets [2]. Bold key terms with **...**. Superscripts/subscripts via `^{2}` and `_{2}`; use Unicode symbols for maths/science notation.

## 5. Part 1 - Question Paper (subjective)
Header: "SUBJECT | GRADE", "PRACTICE TEST PAPER n", Name/Class/Roll, Time Allowed, Maximum Marks = S, chapters, General Instructions (all compulsory; A about 30 words / 1-2 steps; B about 60 words / 3-4 steps; C about 100 words / full working; neat presentation; calculators only if the subject allows).
- **Section A** very short (2 marks), **Section B** short (3 marks), **Section C** long (4 marks), with the counts from the blueprint. Drop a section if its count is 0.
- Vary command words (define, differentiate, explain, state any n, calculate, solve, prove, derive, draw and label, justify). Use "any n" wording so the scheme can give 1 mark per point; for calculations give marks per step.

## 6. Part 2 - Worksheet (objective)
Header "PRACTICE WORKSHEET n", Maximum Marks = O, one-line instructions.
- **Part A - MCQ** (1 mark each): four options (a)-(d), correct letters spread out, numerical/application MCQs where the subject allows.
- **Part B - Picture / map / data based** (3 marks each, sub-parts (a)(b)(c) of 1 mark): only if Q3 allows. Figure cropped from the chapter PDF, or drawn/generated (geometry, graph, circuit, apparatus, data table) when the chapter has none. Map questions only if Q3 = pictures and maps. Everything answerable from the figure plus the chapter.
- **Part C - True/False** (1 mark): at least 40% false, subtly wrong (number, unit, reversed relation).
- **Part D - Assertion-Reason** (1 mark): options (a) both true and R explains A; (b) both true, R does not explain A; (c) A true, R false; (d) A false, R true. Use all four types when there are 4+ items.
- Renumber questions continuously through Part 2 and update each part heading's marks line to the real counts.

## 7. Answer keys (only if Q4 = yes)
- Part 1: model answer with mark split in brackets, e.g. (1 + 1). Calculations show every step with units and marks per step. "Any n" questions list acceptable points.
- Part 2: MCQ letters on one compact line; picture/data answers per sub-part; True/False with a one-line correction for each false item; Assertion-Reason letters plus a short reason for tricky ones.
- If Q4 = no, still verify answers internally, but do not output them.

## 8. Quality rules
- Re-derive every numerical answer; check units, signs, formulas, symbols, balanced equations, dates, names, numbers. No outside facts beyond the chapters (standard curriculum methods are fine in maths/science).
- No two questions test the same fact or skill. Difficulty about 50% easy, 35% medium, 15% hard-thinking. Language simple and age-appropriate.
- Marks add up exactly: Part 1 = S, Part 2 = O, total = T. Before finishing: count marks per section, check chapter spread, check keys at the end (or absent if declined), figures not cut off, no stray text, superscripts/subscripts rendered.

## 9. Building the file (with code execution)
Reference code is included in this file: **Appendix B** (marks calculator, `blueprint.js`), **Appendix C** (formatting helpers, `lib.js`; Node + `npm install docx`) and **Appendix D** (minimal build example). Save each appendix as the named file (put `lib.js` and `blueprint.js` in a `scripts/` folder, the example in `examples/`), then copy the example and replace the sample questions.
1. Figures: `pdftoppm -r 150 -png -f PAGE -l PAGE chapter.pdf out`, crop with Pillow (find figure by colour/density; trim captions/side text). New diagrams: matplotlib/SVG at 150+ dpi, white background.
2. Helpers: `q`, `sub`, `opt`, `bar`, `img`, `para`, `center`, `infoTable`, `table`, `answerLines`, `gap`; inline `^{ }` / `_{ }`.
3. Keep each part's body and key as separate arrays, then combine: cover + Part 1 body + page break + Part 2 body, and only if keys are wanted: page break + "ANSWER KEYS" + Part 1 key + page break + Part 2 key. Save `Subject_Practice_Paper_n.docx`.
4. Convert to PDF (LibreOffice) and look at every page. Deliver the .docx. `python-docx` is fine if Node is unavailable. For Devanagari or other scripts use a font that supports them (Noto Sans Devanagari / Mangal).

## 10. No-code fallback
Output one Markdown document in the same order: cover block, Part 1, Part 2, Answer Keys at the end (if wanted). For figures write "[Insert Fig. X: description, page number]" and still give sub-questions and answers.

## 11. Reply to the student
Short: what is in the file, the blueprint (e.g. "90 marks: 45 objective + 45 subjective"), any assumption, and an offer to make another paper (new questions only), a PDF, or a harder/easier version.

---

## Appendix A: Subject guides (how the same layout adapts)

The visual layout never changes. Only the question style, figures and key format change.

## Mathematics
- **Section A (2):** direct application: evaluate, simplify, find the value, state the property/identity, one-step word problem.
- **Section B (3):** 2-3 step problems: solve an equation, factorise, find area/volume, simple proof step, percentage/ratio problem.
- **Section C (4):** multi-step or proof: construction steps, word problem with equations, mensuration combination, data handling with table, theorem-based reasoning.
- **MCQ:** include numerical MCQs; distractors from common errors (sign slip, wrong formula, unit confusion).
- **Part B (figure/data):** geometry diagram with labelled lengths/angles, number line, graph, table of data or bar chart/pie chart for reading values and computing mean/median/mode. Draw figures clearly with matplotlib (equal aspect for geometry, white background).
- **True/False:** property statements (e.g. "Every square is a rhombus"). **A-R:** theorem/property and its reason.
- **Key:** show formula -> substitution -> result with unit. Mark per step. For proofs list statement-reason pairs. Verify each answer by recomputing. Choose "nice" numbers unless the chapter wants otherwise.
- Use ^{ } for powers, \u221a for roots, \u00d7 \u00f7, fractions as a/b (or "3/4"). Avoid calculators unless the syllabus allows.

## Science (general, and Physics/Chemistry/Biology)
- **Section A (2):** define, give two examples/uses, state a law, write a formula/unit, name the part/process.
- **Section B (3):** differentiate between, give reasons, simple numerical (physics), balanced equation + type (chemistry), process explanation (biology), "state three properties/functions".
- **Section C (4):** explain with labelled diagram, derive/solve numericals with data, describe an experiment (aim-procedure-observation-conclusion), compare processes, case-based application.
- **MCQ:** concept and numerical items; include unit and symbol traps.
- **Part B (figure/data):** labelled diagram to name parts (cell, organ, apparatus), circuit diagram, ray diagram, experimental setup, graph (v-t, solubility), data table to interpret, periodic-table extract. Source from the chapter or draw it.
- **True/False:** misconception-style statements. **A-R:** phenomenon and its scientific reason (very natural for science).
- **Key:** formulas with SI units, balanced equations, labelled-part lists, diagram marks (labels 1, correctness 1). Re-check every number (e.g. g = 10 or 9.8 as the chapter uses; atomic masses as printed).
- Use _{ } and ^{ } for chemical formulas and ions (H_{2}SO_{4}, Ca^{2+}), \u2192 and \u21cc for reactions, \u00b0C for temperature.

## Social Science (History, Civics/Political Science, Geography, Economics)
- **Section A:** define terms, who/what/when, one-sentence significance. **B:** reasons/features/causes (any three). **C:** explain/describe/compare with 4 points; map or source-based where the chapter has them.
- **Part B:** maps (locate/identify), paintings, cartoons, charts, flow charts, photographs, data tables. **A-R** on cause-effect.
- **Key:** points-based (1 mark per point), with acceptable alternatives and exact dates/numbers from the text.

## Languages (English, Hindi, other)
- **Section A (2):** vocabulary, parts of speech, one-line comprehension, quotation reference. **B (3):** short answers from prose/poetry, grammar transformation sets, short writing (notice/message). **C (4):** long answers on theme/character, letter/paragraph/story writing, unseen passage questions.
- **Part B:** unseen passage / poem extract / notice / advertisement / data (picture) based with 3 sub-questions; label as "passage-based".
- **MCQ:** grammar and comprehension; **True/False:** statements on the text; **A-R:** character/theme and reason.
- **Key:** model answers or content points, marks split by content/expression/accuracy for writing tasks. Do not reproduce long copyrighted passages: quote under about 15 words, paraphrase, or use short original passages.

## Computer Science / IT
- Code snippets in a monospace style (Courier New) with correct indentation; "predict the output", "find the error", flowchart reading, truth tables, short programs in Section C.
- Key: expected output, corrected code, marking per logic step. Test code mentally or by running it.

## Other subjects (Commerce, Environmental Studies, Art, etc.)
Map the subject to the closest guide above, keep the layout, and state your assumption in one line.

---

## Appendix B: `scripts/blueprint.js` (marks calculator)

```js
// Marks blueprint calculator.
// Usage:  node blueprint.js <totalMarks 10-100> <objectivePercent 0-100> <pictures yes|no>
//   e.g.  node blueprint.js 90 50 yes   ->  45 objective + 45 subjective, with picture-based questions
// Also usable as a module:  const { blueprint } = require('./blueprint');
//
// Objective  = Part 2 Worksheet (MCQ 1 mark, Picture/map/data based 3 marks, True/False 1, Assertion-Reason 1)
// Subjective = Part 1 Question Paper (Section A 2 marks, Section B 3 marks, Section C 4 marks)

function blueprint(total, objPct, pictures = true) {
  total = Math.max(10, Math.min(100, Math.round(total)));
  let O = Math.round(total * objPct / 100);
  let S = total - O;

  // ---- Subjective: choose counts a (2-mark), b (3-mark), c (4-mark) with 2a+3b+4c = S
  let subj = null;
  if (S > 0) {
    const target = { a: 0.22, b: 0.33, c: 0.45 }; // share of marks, mirrors 10/15/20 of 45
    let best = Infinity;
    for (let c = 0; 4 * c <= S; c++) for (let b = 0; 3 * b + 4 * c <= S; b++) {
      const rest = S - 4 * c - 3 * b;
      if (rest % 2) continue;
      const a = rest / 2;
      // want section A questions to be answerable (>=2) when S allows, and sensible counts
      const cost = Math.abs(2 * a / S - target.a) + Math.abs(3 * b / S - target.b) + Math.abs(4 * c / S - target.c)
        + (S >= 20 && (a < 3 || b < 2 || c < 2) ? 1 : 0) + 0.002 * (a + b + c);
      if (cost < best) { best = cost; subj = { a, b, c }; }
    }
  }

  // ---- Objective: counts m (MCQ), p (picture/map/data, 3 marks each), t (True/False), r (Assertion-Reason)
  let obj = null;
  if (O > 0) {
    const usePic = pictures && O >= 9;
    const target = usePic ? { m: 0.33, p: 0.33, t: 0.22, r: 0.12 } : { m: 0.50, p: 0, t: 0.33, r: 0.17 };
    let best = Infinity;
    for (let p = 0; 3 * p <= O; p++) {
      if (!usePic && p > 0) break;
      if (usePic && p < 1) continue;
      for (let r = 0; r + 3 * p <= O; r++) for (let t = 0; t + r + 3 * p <= O; t++) {
        const m = O - 3 * p - r - t;
        const cost = Math.abs(m / O - target.m) + Math.abs(3 * p / O - target.p) + Math.abs(t / O - target.t) + Math.abs(r / O - target.r)
          + (O >= 20 && (r < 2 || t < 3 || m < 5) ? 1 : 0);
        if (cost < best) { best = cost; obj = { m, p, t, r }; }
      }
    }
  }

  // suggested time: ~2 min/mark subjective, ~1.3 min/mark objective, rounded to 5
  const r5 = x => Math.max(5, Math.round(x / 5) * 5);
  const timeS = S ? Math.min(180, r5(S * 2)) : 0, timeO = O ? Math.min(120, r5(O * 1.33)) : 0;
  return { total, objective: O, subjective: S, subj, obj, timeSubjectiveMin: timeS, timeObjectiveMin: timeO };
}

module.exports = { blueprint };

if (require.main === module) {
  const [t, o, pic] = process.argv.slice(2);
  console.log(JSON.stringify(blueprint(Number(t || 90), Number(o ?? 50), (pic || 'yes') !== 'no'), null, 1));
}
```

---

## Appendix C: `scripts/lib.js` (formatting helpers)

Inline markup supported in text: `**bold**`, `^{superscript}`, `_{subscript}`.

```js
// Helper library for building the practice paper .docx (Node + `npm install docx`)
const fs = require('fs');
const {
  Document, Packer, Paragraph, TextRun, ImageRun, Tab, TabStopType, AlignmentType,
  ShadingType, BorderStyle, PageBreak, Footer, PageNumber, Table, TableRow, TableCell, WidthType
} = require('docx');

const FONT = 'Arial';
const W = 9906; // content width in DXA (A4, 1000 margins)

const run = (t, o = {}) => new TextRun({ text: t, font: FONT, size: o.size || 21, bold: o.bold, italics: o.italics, color: o.color });

// Inline markup: **bold**, ^{superscript}, _{subscript}   e.g. "x^{2} + H_{2}O", "**Find** the value of 3^{4}"
function rich(t, o = {}) {
  const out = [];
  t.split('**').forEach((seg, i) => {
    const bold = i % 2 === 1 ? true : o.bold;
    const re = /(\^\{[^}]*\}|_\{[^}]*\})/g;
    seg.split(re).forEach(piece => {
      if (!piece) return;
      if (piece.startsWith('^{')) out.push(new TextRun({ text: piece.slice(2, -1), font: FONT, size: o.size || 21, bold, italics: o.italics, superScript: true }));
      else if (piece.startsWith('_{')) out.push(new TextRun({ text: piece.slice(2, -1), font: FONT, size: o.size || 21, bold, italics: o.italics, subScript: true }));
      else out.push(run(piece, { ...o, bold }));
    });
  });
  return out;
}

const para = (t, o = {}) => new Paragraph({
  children: rich(t, o), alignment: o.align,
  spacing: { before: o.before ?? 0, after: o.after ?? 80, line: 276 },
  indent: o.indent, keepNext: o.keepNext,
});

// question line with marks at right, e.g. q(1, 'Text', 2)
function q(num, text, marks, o = {}) {
  return new Paragraph({
    children: [...rich(`${num}.\t${text}`, o), ...(marks !== undefined ? [new TextRun({ children: [new Tab(), `[${marks}]`], font: FONT, size: 21, bold: true })] : [])],
    tabStops: [{ type: TabStopType.LEFT, position: 450 }, { type: TabStopType.RIGHT, position: W }],
    indent: { left: 450, hanging: 450 },
    spacing: { before: o.before ?? 120, after: o.after ?? 60, line: 276 },
    keepNext: o.keepNext,
  });
}

// sub-question (a), (b), (c)
const sub = (label, text, marks) => new Paragraph({
  children: [...rich(`${label}\t${text}`), ...(marks !== undefined ? [new TextRun({ children: [new Tab(), `[${marks}]`], font: FONT, size: 21, bold: true })] : [])],
  tabStops: [{ type: TabStopType.LEFT, position: 900 }, { type: TabStopType.RIGHT, position: W }],
  indent: { left: 900, hanging: 450 },
  spacing: { before: 0, after: 50, line: 276 },
});

// MCQ option
const opt = (label, text) => new Paragraph({
  children: rich(`${label}\t${text}`),
  tabStops: [{ type: TabStopType.LEFT, position: 1000 }],
  indent: { left: 1000, hanging: 500 },
  spacing: { before: 0, after: 30, line: 264 },
});

// shaded section bar
const bar = (text, sub2) => new Paragraph({
  children: [run(text, { bold: true, size: 23 }), ...(sub2 ? [run('   ' + sub2, { italics: true, size: 19 })] : [])],
  alignment: AlignmentType.CENTER,
  shading: { type: ShadingType.CLEAR, fill: 'D9E2F3', color: 'auto' },
  spacing: { before: 240, after: 120 }, keepNext: true,
});

const rule = () => new Paragraph({ children: [], border: { bottom: { style: BorderStyle.SINGLE, size: 8, color: '444444', space: 1 } }, spacing: { before: 0, after: 100 } });
const center = (t, o = {}) => new Paragraph({ children: [run(t, o)], alignment: AlignmentType.CENTER, spacing: { before: o.before ?? 0, after: o.after ?? 60 } });
const pageBreak = () => new Paragraph({ children: [new PageBreak()] });

// picture + caption (width/height in pixels)
function img(path, width, height, caption) {
  const out = [new Paragraph({
    children: [new ImageRun({ type: 'png', data: fs.readFileSync(path), transformation: { width, height }, altText: { title: caption || 'figure', description: caption || 'figure', name: 'fig' } })],
    alignment: AlignmentType.CENTER, spacing: { before: 60, after: 40 }, keepNext: true,
  })];
  if (caption) out.push(new Paragraph({ children: [run(caption, { italics: true, size: 18 })], alignment: AlignmentType.CENTER, spacing: { after: 100 }, keepNext: true }));
  return out;
}

const noBorder = { style: BorderStyle.NONE, size: 0, color: 'FFFFFF' };
const noBorders = { top: noBorder, bottom: noBorder, left: noBorder, right: noBorder };

// two-column borderless info table: infoTable([[left,right],[left,right]])
function infoTable(rows) {
  const half = W / 2;
  return new Table({
    width: { size: W, type: WidthType.DXA }, columnWidths: [half, half],
    rows: rows.map(r => new TableRow({
      children: r.map(c => new TableCell({
        width: { size: half, type: WidthType.DXA }, borders: noBorders,
        margins: { top: 40, bottom: 40, left: 60, right: 60 },
        children: [new Paragraph({ children: rich(c) })],
      })),
    })),
  });
}


// Generic bordered table: table([['Head1','Head2'],['a','b']], [3000, 6906], { header: true })
function table(rows, colWidths, o = {}) {
  const bd = { style: BorderStyle.SINGLE, size: 4, color: '888888' };
  const borders = { top: bd, bottom: bd, left: bd, right: bd };
  const total = colWidths.reduce((a, b) => a + b, 0);
  return new Table({
    width: { size: total, type: WidthType.DXA }, columnWidths: colWidths,
    rows: rows.map((r, ri) => new TableRow({
      cantSplit: true,
      children: r.map((t, ci) => new TableCell({
        width: { size: colWidths[ci], type: WidthType.DXA }, borders,
        shading: (o.header !== false && ri === 0) ? { type: ShadingType.CLEAR, fill: 'D9E2F3', color: 'auto' } : undefined,
        margins: { top: 50, bottom: 50, left: 90, right: 90 },
        children: [new Paragraph({ alignment: o.center ? AlignmentType.CENTER : undefined, children: rich(String(t), { size: o.size || 19, bold: o.header !== false && ri === 0 }) })],
      })),
    })),
  });
}

// Blank ruled lines for written answers (use sparingly; practice papers usually say "write in your notebook")
const answerLines = (n = 3) => Array.from({ length: n }, () => new Paragraph({
  children: [], border: { bottom: { style: BorderStyle.DOTTED, size: 4, color: '999999', space: 1 } }, spacing: { before: 140, after: 0 }, indent: { left: 450 },
}));

// Small gap
const gap = (after = 80) => new Paragraph({ children: [], spacing: { after } });

function build(children, footerText) {
  return new Document({
    creator: 'Practice Paper Builder', title: footerText,
    styles: { default: { document: { run: { font: FONT, size: 21 } } } },
    sections: [{
      properties: { page: { size: { width: 11906, height: 16838 }, margin: { top: 1000, bottom: 1000, left: 1000, right: 1000 } } },
      footers: { default: new Footer({ children: [new Paragraph({ alignment: AlignmentType.CENTER, children: [run(footerText + '  |  Page ', { size: 17, color: '666666' }), new TextRun({ children: [PageNumber.CURRENT], font: FONT, size: 17, color: '666666' })] })] }) },
      children,
    }],
  });
}

async function save(doc, path) { fs.writeFileSync(path, await Packer.toBuffer(doc)); console.log('saved', path); }

module.exports = { para, q, sub, opt, bar, rule, center, pageBreak, img, infoTable, table, answerLines, gap, build, save, run, rich, W };
```

---

## Appendix D: `examples/build_example.js` (minimal build)

Imports use `../scripts/lib` and assume the folder layout from section 9.

```js
// Minimal end-to-end example. First get the blueprint:  node ../scripts/blueprint.js 90 50 yes
// and set the flags below from the student's answers to the 4 intake questions.
const INCLUDE_KEY = true;   // Q4: answer key wanted?
// Minimal end-to-end example. Replace the sample questions with real ones (see SKILL.md).
// Run:  npm install docx && node build_example.js
const L = require('../scripts/lib');
const { para, q, sub, opt, bar, rule, center, pageBreak, infoTable, table, build, save } = L;
// Tip: use ^{2} / _{2} for powers and subscripts, L.table(rows, colWidths) for data tables, L.img(path, w, h, caption) for figures.
const k = (n, t) => para(`**${n}.**  ${t}`, { indent: { left: 400, hanging: 400 }, after: 70 });

// ---------- PART 1: QUESTION PAPER ----------
const p1 = [
  center('SUBJECT  |  GRADE', { bold: true, size: 30, after: 20 }),
  center('PRACTICE TEST PAPER 1', { bold: true, size: 26, after: 80 }),
  infoTable([['**Name:** ______________________', '**Class / Sec:** ________   **Roll No.:** _____'],
             ['**Time Allowed:** 1 hour 30 minutes', '**Maximum Marks:** 45']]),
  rule(),
  para('**Chapters covered:** Chapter 1  \u2022  Chapter 2  \u2022  Chapter 3  \u2022  Chapter 4  \u2022  Chapter 5', { size: 19 }),
  para('**General Instructions**', { after: 40 }),
  para('1.  All questions are compulsory.', { after: 20, indent: { left: 300 } }),
  bar('SECTION A', 'Very Short Answer Type Questions  (5 \u00d7 2 = 10 marks)'),
  q(1, 'Sample 2-mark question with a **bold term**? (maths: 3x^{2} + 2x; science: H_{2}O)', 2),
  // ... 5 questions (one per chapter)
  bar('SECTION B', 'Answer the Following in Brief  (5 \u00d7 3 = 15 marks)'),
  q(6, 'Sample 3-mark question: state any **three** ...', 3),
  bar('SECTION C', 'Long Answer Questions  (5 \u00d7 4 = 20 marks)'),
  q(11, 'Sample 4-mark question: describe any **four** ...', 4),
  center('\u2014 End of Question Paper \u2014', { italics: true, before: 200, size: 19 }),
];
const p1key = [
  center('QUESTION PAPER \u2014 MARKING SCHEME', { bold: true, size: 24, after: 60 }),
  bar('SECTION A  (2 marks each)'), k(1, 'Model answer (1 + 1).'),
  bar('SECTION B  (3 marks each)'), k(6, 'Any three points (1 each).'),
  bar('SECTION C  (4 marks each \u2014 1 mark per correct point)'), k(11, 'Any four points.'),
];

// ---------- PART 2: WORKSHEET ----------
const p2 = [
  center('PRACTICE WORKSHEET 1', { bold: true, size: 26, after: 80 }),
  bar('PART A \u2014 MULTIPLE CHOICE QUESTIONS', '(15 \u00d7 1 = 15 marks)'),
  q(1, 'Sample MCQ?', 1, { keepNext: true, after: 30 }),
  opt('(a)', 'Option A'), opt('(b)', 'Option B'), opt('(c)', 'Option C'), opt('(d)', 'Option D'),
  bar('PART B \u2014 PICTURE-BASED QUESTIONS', '(5 \u00d7 3 = 15 marks)'),
  q(16, '**Study the figure and answer:**', undefined, { keepNext: true }),
  // ...L.img('fig1.png', 430, 252, 'Fig. A: caption'),
  sub('(a)', 'Sub-question one.', 1), sub('(b)', 'Sub-question two.', 1), sub('(c)', 'Sub-question three.', 1),
  bar('PART C \u2014 TRUE OR FALSE', '(10 \u00d7 1 = 10 marks)'),
  q(21, 'Sample statement.', 1),
  bar('PART D \u2014 ASSERTION AND REASON', '(5 \u00d7 1 = 5 marks)'),
  q(31, '**Assertion (A):** ...', 1, { keepNext: true, after: 20 }),
  para('**Reason (R):** ...', { indent: { left: 450 } }),
  center('\u2014 End of Worksheet \u2014', { italics: true, before: 200, size: 19 }),
];
const p2key = [
  center('WORKSHEET \u2014 ANSWER KEY', { bold: true, size: 24, after: 60 }),
  bar('PART A \u2014 MCQs'), para('**1.** (b)     **2.** (c)  ...'),
  bar('PART B \u2014 Picture-based'), k(16, '(a) ...  (b) ...  (c) ...'),
  bar('PART C \u2014 True or False'), k(21, 'True'),
  bar('PART D \u2014 Assertion and Reason'), para('**31.** (a)  ...'),
];

// ---------- COMBINE: cover + Part 1 + Part 2 + ANSWER KEYS at the end ----------
const cover = [
  center('SUBJECT  |  GRADE', { bold: true, size: 32, after: 40, before: 1800 }),
  center('PRACTICE PAPER 1', { bold: true, size: 40, after: 200 }),
  center('Part 1: Question Paper (45 marks)  +  Part 2: Worksheet (45 marks)', { size: 24, after: 100 }),
  center('Total Marks: 90', { bold: true, size: 28, after: 300 }),
  infoTable([['**Name:** ______________________', '**Class / Sec:** ________   **Roll No.:** _____']]),
  rule(),
  ...(INCLUDE_KEY ? [para('Answer keys for both parts are at the end of this document.', { before: 200 })] : []),
  pageBreak(), center('PART 1 \u2014 QUESTION PAPER', { bold: true, size: 22, after: 60 }),
];
const all = [
  ...cover, ...p1,
  pageBreak(), center('PART 2 \u2014 WORKSHEET', { bold: true, size: 22, after: 60 }), ...p2,
  ...(INCLUDE_KEY ? [pageBreak(), center('ANSWER KEYS', { bold: true, size: 32, after: 40 }), ...p1key, pageBreak(), ...p2key] : []),
];
save(build(all, 'Subject Grade \u2013 Practice Paper 1'), 'Practice_Paper_1.docx');
```
