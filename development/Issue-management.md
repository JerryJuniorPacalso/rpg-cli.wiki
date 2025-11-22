# Issue Management Guidelines (GitHub Projects)

These guidelines define how to create, structure, and progress issues in GitHub Projects for this repository. They ensure enhancements are scoped properly and execution remains traceable and predictable.

---

## 1. Issue Types

We distinguish between:

1. Enhancement Issue (parent) – the smallest coherent unit of feature value delivered to users or readers. It may require several atomic changes.
2. Subtask Issue (child) – an atomic activity that directly contributes to completing the enhancement. Each subtask is actionable and should be finishable without further decomposition.

An enhancement issue should never be vague (e.g., "Improve docs"). It must express a focused outcome (e.g., "Add crystal stress lifecycle section to Setting.md").

---

## 2. Enhancement Issue Creation

When creating an enhancement issue:

1. Start the issue in the Backlog state.
2. Write a clear title summarizing the final outcome.
3. Provide full description content using the 5W framing:
	- Who: roles affected (players, designers, contributors, races, systems).
	- What: the concrete result (files added/edited, new sections, removed redundancies).
	- Where: target file paths or directories (`lore/world/Setting.md`, `gameplay/Player-Actions.md`).
	- When: any sequencing constraints (must follow prior refactor, ties to milestone or date).
	- Why: rationale (clarity, consistency, story alignment, gameplay validation).
4. List acceptance criteria as bullet points.
5. Break into subtask issues (see next section).
6. Move the enhancement to Ready once description, subtasks, and acceptance criteria meet standards.

Template:
```
Title: Add crystal stress lifecycle section to Setting.md

Who: Designers, lore contributors
What: Add lifecycle table and stress progression narrative
Where: lore/world/Setting.md (new subsection "Crystal Stress Lifecycle")
When: Before balancing mutation encounter pacing
Why: Provide canonical reference for stress thresholds

Acceptance Criteria:
- Subsection added with headings normalized
- Table includes yearly thresholds % values
- Cross-link to Energy-System.md instead of duplicating mechanics
- No emoji in headings
```

---

## 3. Subtask Issue Creation

Each subtask is atomic. Use one issue per discrete edit or verification step. Every subtask title must begin with a role prefix in square brackets:

Common role prefixes:
- `[DEV]` – software-oriented changes (scripts, tooling if added later)
- `[DOC]` – documentation authoring/editing
- `[QE]` – validation (link scan, consistency check)
- `[LORE]` – world-building content additions
- `[GAME]` – gameplay mechanics definitions

Subtask naming pattern:
```
[ROLE] <enhancement-short-ref>: <atomic action>
```
Example subtasks for the enhancement above:
```
[DOC] crystal-stress: add lifecycle table
[LORE] crystal-stress: write narrative thresholds paragraph
[QE] crystal-stress: run link and heading normalization scan
```

Required description fields (concise):
- Goal (1–2 sentences)
- Target Files
- Steps / Approach (if non-trivial)
- Dependencies (other subtasks or external approvals)
- Done Criteria

Start every new subtask in Backlog. Move to Ready once description is complete and dependencies resolved.

---

## 4. States Lifecycle

We use these workflow states:

| State       | Applies To          | Meaning |
|-------------|---------------------|---------|
| Backlog     | Enhancement, Subtask| Created; not fully specified yet |
| Ready       | Enhancement, Subtask| Fully specified; available to pick up |
| In-progress | Enhancement, Subtask| Active work has started |
| Review      | Enhancement, Subtask| PR open (for tech/feature merge) or awaiting verification |
| Done        | Enhancement, Subtask| Work merged/validated; acceptance criteria met |

Rules:
1. Enhancement moves to In-progress when its first subtask moves to In-progress.
2. Enhancement cannot move to Review until all subtasks are Done or in Review collectively.
3. Enhancement moves to Done only after ALL subtasks are Done and final integration checks pass.
4. Subtasks move to Review when work committed and PR opened (or verification run for QE tasks).

---

## 5. Information Standards (5W)

Every enhancement issue must answer 5W clearly:

| Element | Guiding Question | Example |
|---------|------------------|---------|
| Who     | Who benefits / performs? | Designers and lore contributors |
| What    | What is delivered? | Lifecycle table + narrative section |
| Where   | Where are changes made? | `lore/world/Setting.md` new subsection |
| When    | Any timing or ordering? | Before mutation balance pass |
| Why     | Why is it needed? | Canonical reference; reduce duplication |

Subtasks can shorten this to Goal + Done Criteria + Target Files if the enhancement already covers full 5W1Y context.

---

## 6. Acceptance Criteria & Done Definition

Enhancement Done definition (all must be true):
- All subtasks in Done state
- Headings follow repository style (no bold, no emoji)
- Internal links validated (no broken file or anchor references)
- Cross-references prefer linking over duplication
- Peer review completed (at least one approval)
- Any automated checks (linter/link scan) green

Subtask Done definition:
- Atomic change implemented
- Self-reviewed for style consistency
- Linked PR merged OR verification output attached (QE)

---

## 7. Issue Hygiene

Keep issues up to date:
- Update state promptly when work starts or moves to review.
- Edit description if scope changes; avoid scope creep—create new enhancement if expansion exceeds original boundaries.
- Close stale subtasks or reclassify if obsolete.

Avoid pitfalls:
- Do not combine multiple unrelated file edits in one subtask.
- Do not leave enhancement in Done with lingering inactive subtasks.
- Do not skip Ready; ensure clarity before starting In-progress.

---

## 8. Cross-Linking & Traceability

In each PR description:
- Link the enhancement issue (`Closes #<id>`).
- List subtask issues addressed.
- Summarize delta (files changed, sections added).

In enhancement issue footer, maintain an optional checklist of subtasks:
```
- [ ] [DOC] crystal-stress: add lifecycle table (#123)
- [ ] [LORE] crystal-stress: write narrative thresholds paragraph (#124)
- [ ] [QE] crystal-stress: run link and heading normalization scan (#125)
```

Update checkboxes as subtasks reach Done.

---

## 9. Example Enhancement With Subtasks

Enhancement Issue:
```
Title: Add crystal stress lifecycle section to Setting.md
Who: Designers, lore contributors
What: Lifecycle table and narrative thresholds
Where: lore/world/Setting.md
When: Before mutation balance pass
Why: Provide canonical stress progression reference
Y: Table renders; cross-links valid; review approved
Acceptance Criteria:
- Table with yearly stress % thresholds
- Section includes explanatory paragraph
- Linked to Energy-System.md (no duplicate mechanics)
- Headings normalized; no emoji
- All subtasks Done
State: Ready
```

Subtasks:
```
[DOC] crystal-stress: add lifecycle table
Goal: Add table with years and % stress thresholds
Target Files: lore/world/Setting.md
Done: Table added; headings normal; PR opened
State: Ready

[LORE] crystal-stress: write narrative thresholds paragraph
Goal: Explain meaning of thresholds (mutation risk, implosion timeline)
Target Files: lore/world/Setting.md
Done: Paragraph added under table; cross-link added
State: Backlog

[QE] crystal-stress: run link and heading normalization scan
Goal: Validate new section links; ensure no bold/emoji headings
Target Files: lore/world/Setting.md
Done: Scan results attached; no issues found
State: Backlog
```

---

## 10. Revision & Continuous Improvement

Review and refine these guidelines if:
- New roles emerge (add new prefixes)
- Automation added (adjust Y criteria)
- Complexity increases (consider extra states like Blocked)

Propose changes via a dedicated enhancement issue and follow the same process.

---


