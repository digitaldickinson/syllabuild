# Syllabuild

<img width="859" height="588" alt="image" src="https://github.com/user-attachments/assets/ada0c305-12f1-4688-ab67-82550c167c2a" />

**[Try it live](https://digitaldickinson.github.io/syllabuild/syllabuild.html)** — no download or install required.

**[Quick Guide](https://docs.google.com/document/d/1gR_-4hdF8953cd3MJNFHJvjkWrZjbKCPfRtdgezOcAA/edit?usp=sharing)** — a short walkthrough of the key features.

A local-first, zero-dependency, single-file curriculum design application tailored for UK Higher Education modules. 

Syllabuild bridges the gap between pedagogical software planning and rigid academic administrative compliance. It allows unit leaders to construct rich linear schedules, calculate notional student workloads, map curriculum requirements, and export clean snippets directly to Virtual Learning Environments (VLEs) or validation documents.

---

## Key Features

### 1. Dynamic Workload Analytics
* **Automated Hour Calculations:** Instantly tracks total contact hours against credit sizing metrics (1 credit = 10 notional learning hours) in a sticky dashboard.
* **Independent Study Guidance:** Automatically generates suggested independent study targets based on class contact times.
* **Per-Week Hour Overrides:** Adjust Lecture/Workshop/Seminar/Tutorial hours for an individual week when it genuinely differs from the default, with a clear "custom" indicator and one-click reset back to inheriting the Configure value. Total Contact Hours reflects the real per-week total, not just the default multiplied out.

### 2. Built for VLE & Validation Workflows
* **Granular VLE Export:** Clean, inline-sanitised HTML snippets produced specifically for Moodle or alternative platform text areas.
* **Document Synchronisation:** Visual "Export Drift" indicators highlight if content has been modified since it was last copied to external platforms.
* **Macro Exports:** Generates fully stylised `.docx` files for formal curriculum validation processes and `.ics` calendar files with one event per confirmed Contact Day.
* **Per-Week Contact Days:** Mon–Fri checkboxes on each week card, each showing its actual calendar date, so class weeks can be marked independently (e.g. for reading weeks or bank holidays).

### 3. Native Policy & Evidence Mapping
* **Curriculum Checklists:** Explicit fields to track Work Informed Learning (**WIL**) and Education for Sustainable Development (**ESD**) indicators.
* **RIPIAG Week by Week:** Each week card records the assessment-literacy activity planned that week (marking criteria, exemplar discussion, group marking, key tips, support workshop or feed-forward) with an optional staff evidence note. A live coverage panel in Configure shows which weeks each activity is planned in and flags gaps, such as a Summative week with no earlier criteria, exemplar or group marking activity, or a Feedback Return with no feed-forward. It records what is planned, not its effect on outcomes. Older saves that only have the unit-level "RIPIAG reviewed" flag still export that line.
* **Student Milestones:** An optional "By the end of this week, students should have…" line per week, included in the Moodle week HTML and the Word export. The RIPIAG activity and evidence note stay staff-only and never go into the Moodle week HTML.
* **Compliance Flags:** Unit-level DELTA review tracking.
* **Automated Appendix Generation:** WIL, ESD and RIPIAG evidence notes are gathered into a Pedagogical Evidence section in the Word export. Only weeks with a written note are listed; a ticked week with a blank note is left out rather than given a made-up sentence.

### 4. Lightweight & Secure
* **Local-First State:** Full module configurations save down to a portable, lightweight `.syllabuild` JSON format. Loading a file restores every week field exactly as saved and fully replaces the unit that was open, with nothing carried over.
* **Safe Exports:** Everything you type is escaped before it goes into the Moodle HTML or the Word export, so characters such as `<` and `&` appear as written instead of being treated as markup.
* **Accidental-Close Protection:** Warns before an accidental back button or tab close if there are unsaved changes, and silently drafts your in-progress work to the browser so it can be recovered after a crash.
* **Keyboard & Screen Reader Accessible:** Dialogs and panels follow standard WAI-ARIA patterns (focus trapping and restoration in modals, `aria-expanded`/`inert` disclosure for the Configure panel, full Escape-key support).
* **Zero Infrastructure Requirements:** Written in vanilla JavaScript with an architecture requiring no Node engine runtime, external databases, or server configurations.

### 5. Multiple Planning Views
* **Cards / Timeline / Status Board:** Switch the week strip between a card-per-week view, a row-based timeline showing a stacked contact-hours chart and assessment markers across every week at a glance, and a status board that groups weeks by readiness (Pending / Partial / Completed / External Factor).

---

## Technical Stack

* **Core Language:** Native Vanilla HTML5 / ES6 JavaScript / CSS3 Variables.
* **Rich Text Editing:** Quill.js WYSIWYG editor engine (tailored run context with filtered asset sanitisation allowlists).
* **Document Processing:** html-docx-js / FileSaver.js for client-side blob generation.

---

## Getting Started

1. Use the [hosted version](https://digitaldickinson.github.io/syllabuild/syllabuild.html) directly in your browser, or download/clone the `syllabuild.html` source file and double-click it to launch it natively inside any contemporary modern web browser.
2. Open the **Configure** drawer to set structural metadata (such as credits, target terms, or weekly teaching contact allocation).
3. Save your progress down locally as a `.syllabuild` backup asset at any point using the top-level control panel.

### Note for existing users

Before 1 December 2026, loading a `.syllabuild` file could lose a week's External Factor notes and per-week hour overrides. It could also carry those values over from the unit that was open before. This is now fixed. If you saved a unit soon after loading it in an earlier version, open it and check its External Factor notes and any week marked "custom".

---

## Development Notes

Parts of this application were developed with the assistance of AI coding agents.
