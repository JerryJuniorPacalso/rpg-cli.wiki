# Development Guide

This guide defines the branching strategy and lightweight workflow conventions used when evolving the wiki or (future) code that supports it. Even though this repository is currently Markdown‑only, using consistent branches, statuses, and merge flow keeps collaboration clear.

---

## 1. Overview

Enhancement work begins with an Issue ("enhancement issue"). Each enhancement may have multiple subtasks ("tech subtasks") tracked as separate issue items. We use two branch types:

* `feature/` branches: one per enhancement issue
* `tech/` branches: one per subtask of that enhancement, based off its feature branch

Merge progression: `tech/*` → `feature/*` → `develop` → (optional release) → `master`.

All merges require peer review and passing automated checks (e.g., link scan, lint, or CI if added later).

---

## 2. Branch Types & Naming

| Type      | Purpose                                 | Base Branch           | Naming Pattern                                      |
|-----------|------------------------------------------|-----------------------|----------------------------------------------------|
| feature   | Aggregates all subtasks for an enhancement | `develop` (or `master` if no develop yet) | `feature/<ISSUE-ID>-<kebab-short-desc>` |
| tech      | Implements a single subtask of a feature | corresponding `feature/*` branch         | `tech/<ISSUE-ID>-<subtask-kebab>`       |

Naming rules:
1. Always prepend with `feature/` or `tech/`.
2. Use the main enhancement issue ID for both feature and its tech branches (subtasks share ID or use composite ID if tracker differentiates).
3. Keep descriptions short: words separated by hyphens, no spaces, no emoji.

Examples:
* `feature/ISSUE-231-add-crystal-stress-doc`
* `tech/ISSUE-231-anchor-audit`
* `tech/ISSUE-231-table-normalization`

---

## 3. Creation Workflow

### 3.1 Create Feature Branch (GitHub UI)
1. Open the enhancement issue.
2. Use GitHub UI "Create branch" (or manually via web) from `develop`.
3. Name it using pattern above.
4. Copy the checkout command GitHub provides.

Local checkout:
```powershell
git fetch origin
git checkout -b feature/ISSUE-231-add-crystal-stress-doc origin/develop
```

### 3.2 Create Tech Branches (Per Subtask)
For each subtask under the enhancement issue:
1. Ensure you are on the feature branch locally.
2. Create a branch via GitHub UI (base: feature branch) named with `tech/` pattern.
3. Checkout locally:
```powershell
git fetch origin
git checkout feature/ISSUE-231-add-crystal-stress-doc
git checkout -b tech/ISSUE-231-anchor-audit origin/feature/ISSUE-231-add-crystal-stress-doc
```

---

## 4. Status Tracking

Each issue and subtask maintains a status:
* `In-progress` – active development
* `Review` – PR open, awaiting peer feedback
* `Done` – merged and validated

Update status when:
* Starting work → `In-progress`
* Opening PR → `Review`
* Post-merge + verification → `Done`

Keep feature issue status in sync with aggregate of its subtasks; feature moves to `Review` only after all tech branches are merged and its own integration PR is open.

---

## 5. Merge Flow & Pull Requests

1. Tech Branch → Feature Branch
	* Open PR: base = `feature/<...>`; compare = `tech/<...>`.
	* Requirements: at least one reviewer approval; all checks green.
	* Merge: squash or rebase (choose team standard; default squash to keep concise history).

2. Feature Branch → Develop
	* After all subtasks merged and smoke verified.
	* Open PR: base = `develop`; compare = `feature/<...>`.
	* Requirements: reviewers confirm completeness + docs updated.
	* Merge: squash or merge commit (if multi-subtask granular history desired).

3. Develop → Master (Release / Periodic Sync)
	* Optional for this wiki; perform when publishing a stable milestone.
	* Tag version with semantic or date format (e.g., `wiki-2025-11-23`).

No direct merges from tech to develop or master are allowed.

---

## 6. Local Commands Cheat Sheet

Create feature branch locally (if not using UI):
```powershell
git checkout develop
git pull
git checkout -b feature/ISSUE-231-add-crystal-stress-doc
git push -u origin feature/ISSUE-231-add-crystal-stress-doc
```

Start a tech subtask:
```powershell
git checkout feature/ISSUE-231-add-crystal-stress-doc
git pull
git checkout -b tech/ISSUE-231-anchor-audit
git push -u origin tech/ISSUE-231-anchor-audit
```

Commit & push changes:
```powershell
git add .
git commit -m "ISSUE-231 anchor audit: normalize internal links"
git push
```

Update feature after tech merges:
```powershell
git checkout feature/ISSUE-231-add-crystal-stress-doc
git pull origin feature/ISSUE-231-add-crystal-stress-doc
```

Rebase tech branch (if needed):
```powershell
git checkout tech/ISSUE-231-anchor-audit
git fetch origin
git rebase origin/feature/ISSUE-231-add-crystal-stress-doc
git push --force-with-lease
```

---

## 7. Commit Message Guidelines

Format:
```
ISSUE-<ID> <subtask summary>: <action verb> <concise change>
```

Examples:
* `ISSUE-231 crystal stress doc: add lifecycle table`
* `ISSUE-231 anchor audit: remove outdated heading links`

Avoid vague messages like "update" or "fix" without context.

---

## 8. Example End-to-End Flow

1. Create enhancement issue (ISSUE-231) with subtasks.
2. Create feature branch `feature/ISSUE-231-add-crystal-stress-doc` from `develop`.
3. Create first tech branch `tech/ISSUE-231-anchor-audit` from feature.
4. Develop, commit, push; open PR to feature; status → `Review`.
5. Reviewer approves; checks pass; merge into feature; status → `Done` for subtask.
6. Repeat for remaining tech branches.
7. After all tech branches merged, open PR from feature to `develop`; status feature → `Review`.
8. Post approval and merge; feature issue → `Done`.
9. (Optional) Periodically merge `develop` to `master` with tag.

---

## 9. Pre-Merge Checklist (Each PR)

| Item                               | Done? |
|------------------------------------|-------|
| Branch name matches pattern        |       |
| Issue / subtask status updated     |       |
| Description links relevant issue   |       |
| Markdown headings normalized       |       |
| No decorative emoji in new headings|       |
| Internal links valid (anchor audit)|       |
| Reviewer assigned                  |       |
| All checks green                   |       |

---

## 10. FAQ

**Why not commit directly to develop?**
Using feature + tech branches isolates parallel work and keeps review focused.

**When to delete branches?**
Delete tech branches after merging. Delete feature branch after feature merges into `develop`.

**What if a subtask spans multiple features?**
Split it or associate with primary enhancement; avoid one tech branch merging into multiple feature branches.

---

End of guide.

