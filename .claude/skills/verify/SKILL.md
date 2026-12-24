---
name: verify
description: Check that this paper hub's article and docs still say what its components and code actually support. Runs the mechanical `invoke verify` checks (pins, the article's data, handbook log, privacy, docs), then reads the article and the docs for claims no check can evaluate — numbers typed by hand, prose against the tables it cites, captions against what a figure is, statements that contradict a handbook decision, and components whose settings or runs the handbook does not record. Use before committing, before a submission, or after a pin moves.
---

# Verify (paper hub)

## Overview

An article drifts from its evidence quietly. A number is typed in once "for now" and
never replaced by an `{eval}`; a pin moves and a sentence still describes the old result;
a caption describes the figure that was there two versions ago; the article states as
settled something the handbook records as open; a component is run, or its settings
change, and the handbook never hears of it. Nothing fails, the site builds, and a
reviewer is misled.

Two layers:

1. **`invoke verify`** — mechanical checks. Fast, and it cannot forget.
2. **The judgment pass** — reading the article and the docs against the tables, figures,
   code and handbook they rest on, and the components against the handbook.

Report findings. **Do not fix anything unless the user asks.** A drifted claim has two
valid repairs — change the text, or change the analysis — and only the author knows which.

---

## Step 1 — Mechanical checks

```bash
uv run invoke status
uv run invoke verify
```

Report each `FAIL` and `WARN` without re-verifying it by hand. Expected in a fresh clone:
components not fetched (run `uv run invoke fetch`), and `privacy` skipped when `review/`
is not cloned. Say which of these apply.

If a component is not fetched, fetch it before Step 2 (`uv run invoke fetch`): the judgment
pass reads its tables.

---

## Step 2 — The judgment pass

Read in full: every page in the `toc` of `myst.yml`, `paper/_results.py`, README.md,
CLAUDE.md, `tasks.py`, the comments of `invoke.yaml` and `myst.yml`. For each component,
read its `output_data/CONTENT.md` (under `data/<name>/`). Read the handbook's
`decisions/index.md`, the records it marks Accepted or Proposed, `open-questions.md`,
`runs/index.md` with its entries, and the Status of `index.md`. For each component with
tasks, also read the settings in its `invoke.yaml` and its commits since the previous pin
(`git -C data/<name> log --stat <previous pin>..HEAD`; the previous pin is in
`git log -p invoke.yaml`).

Check, in this order:

### Numbers typed by hand

Every number in the article that is a **result** (a count, a mean, a p-value, an
accuracy, a percentage, a duration of data) must be an `{eval}` on `RESULTS` or come from
a figure or table drawn by a page. Flag each literal result number with `file:line`, and
say which table it should come from if you can find it. Numbers that are not results
(a year, a section number, a parameter the method sets by design and the handbook records)
are fine; say why you left them.

### Prose against the tables it cites

For each sentence that describes a result — "higher", "most", "all subjects", "no
difference" — open the table behind it (through `_results.py`) and check the claim holds
on the data at the current pins. Absolutes ("all", "never", "every") first.

### Captions against figures

For each figure, compare its caption with what the component's `output_data/CONTENT.md`
says that file is (for a static image) or with what the drawing code in the page plots
(for a redrawn figure): axes, units, the subset shown, the number of panels.

### The article against the handbook

Flag any statement in the article that contradicts an Accepted decision record, or that
presents as settled something still in `open-questions.md` or in a Proposed record. The
handbook decides; the article reports.

### The components against the handbook

The mechanical check only compares commit hashes and dates. It passes while the handbook
is left behind, so read both sides. Flag:

- **A run with no entry.** A component holds computed tables (tracked outputs, a
  provenance record, or a commit or README that says calls or runs were made) and no run
  entry names the commit that produced them. An empty `runs/index.md` beside a component
  with results is the plainest case.
- **A pin, or a clone ahead of its pin, that no entry names**, when the commits since the
  previous pin changed tracked output tables or what a run does. A handbook edited the
  same day for another reason hides this from `handbook_link`.
- **A setting that no record carries.** A value in a component's `invoke.yaml` or
  `CONTENT.md` that sets what the experiment is (subjects, models, rates, thresholds, the
  conditions run) and differs from an Accepted record, or appears in none. Settings that
  are only plumbing (paths, retries, log sizes) are fine; say why you left them.
- **An open question that a run has answered.** A row of `open-questions.md`, or a
  sentence of the Status of `index.md`, that the components now contradict ("no key
  yet", "nothing has been run", "no code exists").
- **A run entry without its cost**, when the component writes a cost table: the entry
  should say where that table is.

The repair is in the handbook, or in the component: never here. Say which page or record
would carry it, and do not write a decision for the author.

### The docs against the code

README.md and CLAUDE.md claims about tasks (what `fetch`, `run`, `clean`, `bump` do, what is
skipped, what refuses) against `tasks.py` and `airoh.paper`. Claims in `paper/_results.py`'s
docstring ("computes nothing") against its code: a groupby or a model fit there is
computation that belongs in a component.

### For each finding, report

- The claim, quoted, with `file:line`.
- The evidence that contradicts it (table, file, code, record), with its path.
- Which one you believe is wrong, and why.

---

## Step 3 — Report

Lead with the counts: mechanical failures, hand-typed numbers, drifted claims, any
contradiction with the handbook, and anything in a component the handbook does not record. List mechanical and judgment findings separately. Keep
each finding to a couple of lines.

If nothing has drifted, say so in one sentence. Then stop and let the author decide.
