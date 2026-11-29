---
name: workspace-hygiene
description: "Runs a systems-architect hygiene audit of the user's full Claude workspace, or of one named project. Use when the user says 'audit my workspace', 'hygiene check', 'clean up my files', 'workspace audit', 'system architect review', 'find redundancies' or wants a structural review of files, memory, routing, dashboards or state files and scheduled tasks. Also reads what scheduled-task instructions say and reports any that have gone stale, without changing them. Not for first-time or repeat setup, which belongs to the ease-setup skill: that one adds what is missing, this one audits what is already there. Produces a severity-ranked report at outputs/system-audits/hygiene-audit-YYYY-MM-DD.md, asks about each high and medium finding and proposes low-risk fixes for approval. Also restores a file from its backup or from `_archive/` on 'restore [file] from its backup' or 'move [file] back from the archive'. Different from session-audit (which is end-of-session)."
---

# Workspace hygiene audit

## Files this skill reads

- `outputs/system-audits/hygiene-audit-*.md (most recent only)`
- `about-me/custom-workflows.md`
- `Root CLAUDE.md` (read it if it is not already in context)
- `about-me/about-me.md, memory.md` (read them if not already in context)
- `about-me/disabled-skills.md` (if it exists)


End-to-end systems audit of the user's Claude workspace. Goal: fewer tokens, less drift, more predictable routing. Findings are workspace-shaped: file structure, memory layers, routing maps, dashboards or state files, scheduled tasks, skill drift.

---

## When to run

- The user asks for a hygiene check, workspace audit, system review or "clean up my files"
- A symptom: sessions feel slow, the same rule is asked for twice, a folder feels unmanageable
- After any major reorganisation. Monthly is healthy; quarterly is the minimum.

Do not run mid-task.

---

## Token-efficiency rules (apply throughout)

- **No full Read of a routing file unless content review is the goal.** Use `wc -l`, `head -30`, `du -sh`, `ls -lh`. The audit measures structure, not content.
- **Batch reads:** several Read calls in one tool turn, not one per turn.
- **Consolidate bash:** 2 to 3 well-built commands for the whole inventory, not 6 to 10 narrow ones.
- **Skip what doesn't apply.** An optional scan with no actionable signal within about 30 seconds is abandoned.
- **A zero must say what it looked at.** Every scan reports how many files or tasks it inspected. A scan that inspected nothing has failed; report it as failed, never as clean.

---

## Procedure

## Safety: propose-only, never assume (read this first)

The most important rule here. This skill runs on a workspace that may not be the one it was written for, and that the user has invested in.

- **Never delete, move or rewrite a file without the user's explicit, item-by-item approval.** There is no unattended change mode. Every change is shown first. Every delete or move is its own approval item, never folded into other fixes; the one grouped item is "remove all N `.DS_Store` files", with every path listed. Other fixes are approved one at a time or as a yes on a list the user has read line by line (Step 10).
- **Never assume a path is safe to clean up.** Paths named below (for example `outputs/old-reports/`) are only examples: here they may not exist, or may hold work that matters. Confirm a path exists and is genuinely disposable, then PROPOSE it; never act on it blind.
- **This skill only ever proposes.** The user decides and approves. When in doubt, leave it alone and flag it.
- **Nobody there to answer means report only.** If a scheduled task starts this skill, or no one can answer in this run, write the report and stop. Ask nothing, fix nothing, move or delete nothing. If you cannot tell whether the user is there, assume they are not.

### Step 0.5: Is there a workspace to audit yet?

If none of `about-me/`, `projects/`, `workstations/` or a root `CLAUDE.md` exists, setup has not run here yet. Say so in one line, point the user at "optimise my workspace" and stop. No scans and no severity-ranked report about an empty folder: "High severity" findings about a workspace not yet built teach a new user nothing and alarm them needlessly.

Where some structure exists but a step's target does not, that step skips and says so in the report. No step errors on a missing path.

### Step 0: Read the prior audit FIRST

Before any inventory, find the most recent dated audit report anywhere in the workspace, archived copies included:

```
find . -name 'hygiene-audit-[0-9]*.md' ! -path '*/.git/*' | awk -F/ '{n=$NF; sub(/\.md$/,"",n); print n"\t"$0}' | sort | tail -1 | cut -f2
```

Read it in full. Search the whole tree, because an approved archive move puts old reports under `_archive/outputs/system-audits/`, and searching the live folder alone wrongly concludes this is a first run. Matching the dated form `hygiene-audit-[0-9]*.md` keeps a file whose name merely starts the same way from becoming the baseline. Use only this skill's own reports.

Extract:
- Headline numbers (file count, size, biggest sinks): the delta baseline
- Findings H1, H2, H3: verify these first
- "Recommended fix sequence" items never executed: candidates for THIS audit
- Structural weaknesses raised before; note any that recur
- The `SESSION-START-COST:` line, if present
- Fixes the user declined (section 7): report each as "known, kept on [date]", not as new. A finding on that report's `Not answered` list was never decided: raise it again as open, at its own severity, never as "known, kept"

No prior audit means first run: note it and proceed.

### Step 1: Scope the audit (use AskUserQuestion)

If the user just said "audit my workspace", or the request already answers the questions below, do not ask: take the defaults (whole workspace, recommended depth, report plus interactive approval), say them in one line and start; the user can change any by replying. With nobody there to answer (see Safety), take the defaults with report only.

Otherwise ask in one go (in plain text, waiting for answers, if AskUserQuestion is not available):

1. **Scope:** Whole workspace (recommended) or one project. A named project ("hygiene check on [project]") runs Step 1b.
2. **Depth:** Structural scan + content sampling (recommended, ~85% of value), Deep content read (slower, exhaustive) or Quick structural only (folder tree + sizes).
3. **Output mode:** Report + interactive approval (recommended), or Report only. Every proposed change is shown first, every deletion or move is its own approval item and the skill acts only on approved items.

### Step 1b: One project only

Audit only the project's footprint: `projects/[name]/`, `outputs/[name]/`, any scheduled task whose name or instructions mention the project and any file pointing at its paths (search for `projects/[name]/`). Steps 2 to 8 run on that footprint; skip the whole-workspace session-start cost figure. Report, approvals and safety rules are unchanged.

Save as `outputs/system-audits/hygiene-audit-project-[name]-YYYY-MM-DD.md`. The word "project" keeps it out of Step 0's search, so a one-project report never becomes a whole-workspace baseline.

### Step 2: Map structure (one bash call)

One bash command capturing: file count (excluding `*.backup-*`, `_archive/*`, `.git/*`, `.DS_Store`), total size, breakdown by top-level folder, top 20 biggest files, files older than 30 days, empty folders, `.DS_Store` count. At most 45 lines of output.

In a separate tool turn, only if a scheduled-tasks tool is available (`list_scheduled_tasks` or `list_triggers`, whichever this session has, including completed tasks where offered), list the tasks. If none is available, skip this and Step 5.

### Step 3: Sample-read routing-critical files (parallel, metadata-first)

Routing files: root `CLAUDE.md`, every file its session-start section names (read the section; the user may have changed the kit's default list), each workstation and project `CLAUDE.md`, `custom-workflows.md`.

**Metadata first.** One bash command returning `wc -lc` + `head -3` for every routing file. Compare line counts with the ceilings in root CLAUDE.md's `## Memory ceilings` section (or wherever this workspace keeps them; else the kit defaults 50 / 150 / 200 lines), and last-updated dates with today.

**Report bytes as well as lines.** Line ceilings miss entries growing heavier, which happens when an entry is added to rather than replaced. Compare bytes per line with the prior audit: a rising figure means a file is gathering history, not topics. For a file over its ceiling, name its largest section, because splitting it is usually the fix.

**Early warning:** if the room left under the ceiling is smaller than one typical entry, flag the file as nearly full now. (The kit's one test for "full" is unchanged: line count plus the waiting entry reaches or passes the ceiling.)

**Name the writer.** When proposing to shrink a file, name what keeps adding to it (a skill, a task or a habit) and propose capping it as its own item; otherwise the file is back over within days.

**Rank by read cost, not by distance over the ceiling.** Read cost is roughly size times load frequency: root `CLAUDE.md` says what loads every session, a task's instructions say what it reads. Where that order differs from the over-ceiling order, say so. A session-start file can be worth trimming under its ceiling; a large on-demand reference file is usually not a finding.

**Read in full ONLY when:**
- A line count breaches its ceiling. For a `memory.md`, the fix to propose is "run consolidate-memory on [file]" (the user says "tidy my memory for [file]"), which archives before it compresses; never compress a memory file from this skill
- A header date is >30 days old with no newer dated entry (an old header over recent entries is not stale)
- Step 0 flagged the file as a recurring problem
- A bash command surfaced an unexpected anomaly
- Bytes are high for the line count, or rose since the prior audit

Batch full reads in one tool turn. Look for:
- Rules duplicated across files (same banned word list, same audience definition)
- Stale pointers (references no longer matching a file's name or location; ignore template rows marked `_(example)_`)
- Overrides not marked as overrides
- "Load on demand" promises broken by pre-loading

### Step 3.5: CLAUDE.md drift checks (the six)

Six logic-vs-data checks on CLAUDE.md files and always-loaded MDs: keep volatile state, restated rules and stacked changelogs out of files that load every session. Three tiers:

- **Every run:** Checks C, D and F (cheap, usually find something).
- **Every run, short report on repeats:** Check A. A hit the prior audit raised and the user kept (section 7) is one line, "known, kept on [date]", not a new finding.
- **Only when something changed:** Checks B and E (B finds copied rules after a rule edit; E finds docs trailing a changed skill or task). List the files changed since the prior audit and state the count:

    find . -name '*.md' -newer "[path of the prior audit]" ! -path '*/.git/*' ! -path '*/_*/*' ! -name '*.backup-*' ! -path './outputs/system-audits/*' | sort

  Run B if that list holds a CLAUDE.md, an `about-me/` file or a session-start file. Run E if it holds a SKILL.md, the task list holds a task the prior report did not list, or the user says a skill or task changed. Otherwise skip them and say so. With no prior audit, run both.

All six are propose-only: detect, show the fix, wait for approval.

**Check A - State in the charter.** A CLAUDE.md holds routing plus stable rules; volatile state (a live status, a near-term date) belongs in a `memory.md` with a one-line pointer. The tell: a status changed and a CLAUDE.md had to be edited. Detect:

```
grep -rinE "current status|pending|deadline|awaiting|this week|next step:|as of [0-9]" --include=CLAUDE.md projects workstations 2>/dev/null
```

Flag a CLAUDE.md carrying a live status or a date that will change within weeks. Fix (on approval): move those lines to the project's `memory.md` (apply the kit's one test for "full" first; if they would not fit, propose "tidy my memory for [file]" first) and leave "Current status in `memory.md`". A single rarely-changing line ("DORMANT", "Closed") is fine; rolling weekly status is not.

**Check B - Cross-file restatement.** A rule, list or definition copied into several files instead of owned by one and pointed to. Detect with a known rule's signature phrase and count the files that restate it:

```
grep -rl "[signature phrase of a rule that should live in one file]" --include=CLAUDE.md .
```

A full restatement (whole rule or list copied) is a breach; a one-line reminder or pointer is fine, and often cheaper than the cross-link it replaces, so do not over-normalise. Fix (on approval): replace the restatement with a pointer to the owning file, keeping at most a one-line summary.

**Check C - Inline changelog bloat.** A `_Last updated` header grown into a multi-entry changelog at the head of an often-loaded file costs tokens on every read. Stacked history is two or more labels (`Previous:`, `Previously:`, `Prior:`, `Earlier:`), or one label followed by semicolon-separated dated entries. Length alone is not the trigger: a single current entry can run long and is never truncated.

Check the first ten lines of each file (frontmatter or a blank line pushes the header down), and let the folder tree choose the files rather than a typed list, which misses project `memory.md` files and anything kept elsewhere:

```
n=0; hits=0
while IFS= read -r f; do
  n=$((n+1))
  L=$(sed -n '1,10p' "$f")
  c=$(printf '%s' "$L" | grep -oE "Previously:|Previous:|Prior:|Earlier[^:]{0,20}:" | wc -l | tr -d ' ')
  if [ "$c" -ge 2 ]; then echo "BLOAT ${c} labels: $f"; hits=$((hits+1)); continue; fi
  LU=$(printf '%s\n' "$L" | grep -m1 -i "last updated")
  [ -n "$LU" ] || continue
  d=$(printf '%s' "$LU" | grep -oE "[0-9]{4}-[0-9]{2}-[0-9]{2}" | wc -l | tr -d ' ')
  [ "$d" -ge 3 ] && { echo "BLOAT ${d} dates: $f"; hits=$((hits+1)); }
done < <(find . -name '*.md' ! -path '*/.git/*' ! -path '*/_*/*' ! -path './library/*' ! -name '*-changelog-archive.md' ! -name 'memory-archive.md' ! -name 'contact-log.md' ! -name '*.backup-*')
echo "files inspected: $n | hits: $hits"
```

`*/_*/*` skips every underscore folder, `_archive/` included, so archived history is never handed back. Adapt the date pattern if this workspace writes dates differently. A zero-hit run must say how many files it opened; if it inspected 0 files while a `CLAUDE.md` or `about-me/` exists, the search failed: say so, never report clean. Before proposing a trim, confirm the stack sits in a real `Last updated` header; "Previous:" in body text is a false positive.

Fix: apply Check D.

**Check D - the changelog-archive rule.** The fix for Check C, and the standing convention for every `_Last updated` line:

- Keep only the newest 1 to 2 entries inline. Never truncate the newest entry's own content; only the stacked history is archived.
- Move the older history verbatim to `_archive/[name]-changelog-archive.md` (create the folder or file if absent, on the approval that covers this fix). Add each moved block at the top, above older history; never delete anything there. For a CLAUDE.md, prefix the name with its folder so names never collide (`root-claude-...`, `[workstation]-CLAUDE-...`); an `about-me/*.md` basename is already unique.
- End the inline line with: "Older history in `_archive/[name]-changelog-archive.md`."
- Log it: append `date | [file] changelog history | _archive/[name]-changelog-archive.md | changelog trim` to `_archive/archive-log.md`.

**Check E - Doc-vs-executable lag.** A rule, policy or connector-access change reached the things that *run* (skill sources, task prompts), but a CLAUDE.md routing table, connector table or "pulls from / reads / uses" line still describes the old behaviour. The tell: an executable was updated for a rule change and a CLAUDE.md describing it was not. Detect: for each CLAUDE.md line saying a named skill "pulls from / reads / uses [X]", open that skill's source and confirm it still does. Fix (on approval): update the doc to match the live executable and the established rule. Standing habit: when a rule changes, grep the CLAUDE.md routing and connector tables in the same sweep, because the prose layer is the one that silently lags.

**Check F - A file restating a fact the workspace can measure.** B and E compare files with files; this compares a file with the live workspace. A line restating something countable (how many projects or skills, a file's size, a task's schedule) goes stale when the thing changes, and no search for a second copy finds it. Detect: in each routing file, find numbers attached to something this run can measure (folders under `projects/`, skills in this session's list, tasks, file sizes) and measure them. Flag every mismatch. Fix (on approval): prefer a pointer to the live figure over a corrected number, which starts drifting the next day. Keep a number only where the reader cannot see the live source, and say why.

### Step 3.6: Clock-time drift in docs that describe tasks

A doc that *describes* a scheduled or recurring task (a registry, a how-to note, a template's empty-state copy) should name the task, never restate its clock time or day: the time rots when the task reschedules, and the describing doc rarely gets updated.

Detect:
```
n=0
while IFS= read -r f; do
  n=$((n+1))
  grep -nE "[0-9]{1,2}:[0-9]{2}( ?(am|pm|AM|PM))?" "$f" | grep -viE "changelog|Last updated" | while IFS= read -r h; do printf '%s:%s\n' "$f" "$h"; done
done < <(find about-me workstations projects -name '*.md' ! -path '*/_*/*' ! -name '*.backup-*' 2>/dev/null)
echo "files inspected: $n"
```
Adjust the folders to where this workspace keeps task docs. Compare each hit near a named task with its live schedule (the scheduled-tasks tool if available, or `custom-workflows.md` if a fresh list is impractical mid-audit). Flag mismatches, and flag every hit as a candidate even if correct today, because it drifts once the task reschedules.

Fix (on approval): strip the time, name the task and, where useful, point to the registry for the cadence. Exempt: frozen changelog entries, dated records in log or tracker rows ("sent 2026-05-25 10:30") and example timestamps in sample data. Only a live statement of when a task runs is stripped.

### Step 3.7: Open items left open (report only)

Walk every `memory.md` and `CLAUDE.md` for lines or sections headed "Open items", "Pending", "To do" or "Decisions needed". List each item open longer than 30 days (or the window the user's `CLAUDE.md` sets): file, item, days open. An undated item is reported as undated, never guessed. The user decides whether each is done, dropped or live.

### Step 4: Audit the outputs folder

If `outputs/` exists, list its subfolders read-only and note obviously old or dated state files as cleanup candidates to PROPOSE (never act). Otherwise skip. Do not assume any specific subfolder exists.

### Step 5: Audit scheduled tasks (propose registry reconciliation)

With no scheduled-tasks tool, skip this step and note in the report: "scheduled-task audit skipped: no scheduled-tasks tool in this workspace." Do not error.

**Never trust an empty or short task list at face value.** If it is empty, or shorter than `about-me/custom-workflows.md` records (count real rows only, never a placeholder like `_(add a row when you create a scheduled task)_`), treat it first as a failed read: from inside the audit the two look identical. Re-check once; if the counts still differ, report "task list could not be read reliably", never "clean".

**Read every page.** If the tool says more results exist, keep reading before counting: a first page alone looks exactly like a short list.

**If the list shows whether a task needs this computer**, flag (never change) any task whose instructions read or write files in this folder but is not set to run on this computer: it can run without the folder and quietly do nothing.

From the task list:
- Sort by enabled / disabled. Disabled one-time tasks that fired are normal; disabled tasks that should be running are broken.
- For each enabled task, check its last run against its cadence; older suggests it is stuck. Prefer the list's own last-run time. If judging by a file the task writes, check the name it writes today, from its instructions: a renamed output looks exactly like a run that never happened.
- **Cross-check against `about-me/custom-workflows.md`.** If it does not exist, note that the workspace keeps no task registry and skip the diff; do not create one. Otherwise diff two columns: live but not registered, registered but not live.

Flag the diff and PROPOSE reconciling the registry (missing tasks, changed schedules, in the existing table format), showing the exact rows and getting the user's approval before writing. Never write to the registry unattended. **This step never touches live tasks: it reconciles the written registry and nothing more.** It never pauses, edits, reschedules or deletes a task. Step 11 may CREATE a new task, only one the user saw and approved in Step 10; that is the only scheduled-task write anywhere in this skill.

### Step 5b: Read what the task instructions say (report only)

Step 5 checks a task exists and is recorded; this checks its instructions still make sense, because each defect below leaves a task running and reporting normally while doing the wrong thing. Run it only if the task list includes instructions; otherwise skip and say so. With more than about ten tasks, read a sample (oldest first, plus any whose project changed since the last audit) and say which were read and why, so a sample is never mistaken for a full sweep. Check 1 is cheap: run it on every task.

1. **Broken paths:** a file or folder named that no longer exists.
2. **Retired skills:** a skill called that is not in this session's skill list, or is in `about-me/disabled-skills.md`.
3. **Expired dates and frozen counts:** "as of [date]", "the three projects", "all five tasks". A count about something that grows will be wrong later and look like a fault in the thing counted.
4. **Schedule restated in the instructions:** "every Monday at 9" beside the task's own schedule setting gives two sources of truth. A kit reminder naming its purpose ("time for your weekly review") is not a restated schedule.
5. **Questions in a run nobody watches:** asking the user or waiting for approval in a task that fires on its own stalls the run or answers without the user.
6. **Lists and settings typed into the instructions:** names or a number that changes. Suggest moving it to a file the task reads, so the user edits the file instead.
7. **A one-time reminder with no "already done" branch:** suggest one line such as "If this is already done, say so and stop." Exempt: a reminder whose full instructions are only the kit's fixed reminder line (`Tell the user: [...]. Do nothing else: read no files and ask no questions.`), which can never act on finished work.

Report each finding with task name, exact line and suggested wording. This step never edits a task: the user makes the change, as Steps 5 and 11 say.

### Step 6: Audit skills (source vs installed, proposing a Pending reinstall update)

One bash command: `ls outputs/skills/`, only if that folder exists; if absent, skip the source comparison (the stale-row check below still runs). Cross-check sources against this session's runtime `<available_skills>` list (matching names under any plugin namespace, e.g. `[plugin-name]:*`).

For each source skill not in the runtime list:
- Confirm the SKILL.md has substantive content (`wc -l` >= 30, has frontmatter)
- Categorise: never installed, removed or not reinstalled, intentionally disabled (check `about-me/disabled-skills.md`)

A source folder whose skill has a `Custom skills` row in `custom-workflows.md` saying it is not uploaded yet (skill-builder writes it that way), or with a matching `outputs/skills/[name].zip` and no Pending reinstall row, is an uninstalled draft: one Low line with the upload route (Customize, then Skills, then "+", "+ Create skill", "Upload a skill"), not drift. Ignore `outputs/skills/backups/`. Any other missing skill is a high-severity drift finding; surface the count. Show the exact rows, then on the user's yes add them to the `Pending reinstall` table in `custom-workflows.md` (skill name, source line count, why-it-matters, date logged, status). If that table is missing (older setups), show the heading and header row `| Skill | Source lines | Why it matters | Date logged | Status |` with the rows and add both on the same yes. If `custom-workflows.md` does not exist, say so and stop there; do not create it, as in Step 5. A reversible documentation update, still made only on approval of rows the user has seen.

**Then close the loop the other way.** For each open `Pending reinstall` row whose skill now appears in this session's list, the row is stale and invites a needless reinstall: propose setting Status to `resolved [today's date]: now installed`, showing the row before and after. Never remove the row. It is an edit to an existing file, so it follows the Step 11 backup rule and needs the user's yes. A skill still missing keeps its row. This check runs whenever the table exists, even without `outputs/skills/`.

**Same skill name under two plugins** (for example `plugin-a:report` and `plugin-b:report`): which one runs cannot be predicted. Report each pair as Medium with both full names. The fix is the user's (turn one off, or rename their own); this skill never turns off or edits a plugin.

### Step 7: Identify dead weight (use the ALWAYS SAFE list)

The items below are the ONLY ones the skill may propose to clean up, never executed without approval. List each by full path and ask about each on its own: a delete or move is never approved in a batch of other fixes (the one exception is `.DS_Store` files, below). **Impact check first:** search every `CLAUDE.md`, `about-me/custom-workflows.md` and any task prompts the scheduled-tasks tool lists for the path. If anything points at it, name that dependent in the approval item and recommend keeping the file, because moving it breaks the pointer silently. Confirm any named path exists here and is genuinely disposable: example paths are illustrations only.

**Safe to propose DELETING (system clutter only, never anything the user wrote; confirm the path exists first):**
- `.DS_Store` files (macOS folder metadata the system recreates), as ONE item: "remove all N `.DS_Store` files", every path listed in the report
- Empty folders (no `.gitkeep`, `.keep`, hidden file or anything else inside), **except structure the kit expects even when empty**: the top-level `about-me/`, `workstations/`, `projects/`, `inbox/`, `outputs/`, `library/` and `_archive/` folders, any folder inside `projects/` or `workstations/` and any `outputs/[name]/` whose project exists. Those are never proposed

**Safe to propose MOVING to `_archive/` (never deleting; the file stays recoverable):**
- Files whose name contains `(old)`, `(obsolete)`, `-legacy`, `-deprecated`
- Clearly superseded files the user confirms are dead. **Successor or it stays:** name the newer file that replaced it in the approval item; with no nameable successor it is not superseded and stays
- Old dated state or brief files in an outputs subfolder the user confirms are archives
- `INSTALL.md` files where a registry like `about-me/custom-workflows.md` is the canonical source

Nothing the user wrote is ever deleted by this skill, only moved to `_archive/`. Removing an archived file for good is the user's own action outside the kit.

**Always flag, never act on:**
- Multiple drafts of one document (report-v1 to v7): the user's call which to keep
- Image folders with rejected options: needs image-by-image judgement
- Plans in `outputs/system-audits/` other than this skill's own `hygiene-audit-*` reports: the user's call which were executed
- Anything not on the ALWAYS SAFE list

When executing an approved delete in Step 11 (a `.DS_Store` file or an empty folder, nothing else), if the sandbox refuses with "Operation not permitted," call `mcp__cowork__allow_cowork_file_delete` then retry. If that tool is unavailable or the user declines the prompt, leave the item and list it in the report as "approved, not removed: delete not permitted in this workspace". Never work around the block. Only reach this point for an item approved in Step 10; never grant delete permission or remove anything during this propose step.

### Step 8: Sparring-partner mode (structural weaknesses)

Step away from the file list and look at the system as a whole:
- Is the "load on demand" architecture actually enforced?
- Are voice rules unified, or scattered with overlap?
- Does each high-frequency workflow have a written procedure, or only some?
- Is skill-trigger telemetry available? If not, how would the user know a skill fails to trigger?
- Are scheduled tasks growing without the registry keeping pace?
- Are output sub-folders accumulating without an archival cadence?
- Is there a master health check beyond this skill?
- Does the same theme, correction or blind spot appear in two or more memory files without ever being written down as one rule? Flag at most three, each with the files it appears in and the one file the rule belongs in. None is a fine answer; never force one.

This step is where the audit earns its keep. Spend real attention here.

### Step 9: Write the report

Save to `outputs/system-audits/hygiene-audit-YYYY-MM-DD.md` (if that name exists from an earlier run today, add `-HHMM`; never overwrite an earlier report). Structure:

1. **Headline numbers** (file count, size, biggest sinks, task count), as a delta table against the prior audit if Step 0 found one.
   Include one **session-start cost** figure: bytes of root `CLAUDE.md` plus every file its session-start section names (derived from that section each run, never a typed list), divided by four as rough tokens, with the file count. An estimate to watch, not a gate: it never fails or recommends on its own. Write it as one literal line the next audit can find: `SESSION-START-COST: ~<tokens> tokens | files:<n> | bytes:<n>`. Show the change if the prior audit has that line; otherwise say "first reading".
2. **What was changed this session (approved fixes only)**: one table row per fix, filled in at Step 12. Skip if report-only.
3. **Delta from prior audit**: resolved, regressed, new. Skip on a first run.
4. **Findings ranked H/M/L**: each with detail, cost, consequence, fix, severity.
5. **Structural weaknesses (sparring-partner)**: patterns, not individual files.
6. **Recommended fix sequence (cheapest first)**: so the user can stop mid-list and still have value.
7. **Estimated savings**: tokens per session, disk (Step 12 appends the actual).
8. **Token cost of this audit run**: rough estimate, to calibrate future runs.

The report is the deliverable and stands alone even if no fixes are approved.

### Step 10: Run AskUserQuestion for risky findings (interactive mode only)

Skip if report-only.

Use AskUserQuestion (or the same questions in plain text, one at a time, waiting for each answer). Batch high-severity decisions into one call of up to 4 questions, each with a Recommended option; phrase every option as a concrete action with its consequences spelled out. A Recommended option is a suggestion, never an answer: a blank or dismissed answer is a no, so leave that item as it is and list it in the report's `Not answered` list (Step 12).

For M-severity findings, **show the full list first**, one line per fix naming the file and exactly what changes, then ask one "apply these?" question: do all as shown, approve individually, or skip all (a deliberate choice: every item goes on the `Declined fixes` list). **The list is never collapsed into a count**: "do all" is a yes on items the user has read, as Safety requires, and this skill never asks for a yes on a hidden batch. Never put in the "do all" batch a change to a CLAUDE.md, a memory.md or an `about-me/` file, a delete, a move, a changelog trim (which moves text into `_archive/`) or a new scheduled task: each is shown in full (a task with its full instructions) and approved on its own.

If no reminder for this audit is set and a scheduled-tasks tool is available, offer one as its own question: its name, schedule, full instructions (Step 11), where it will appear and how to stop it (the Scheduled area of Claude's left menu, where they can pause or delete it at any time; in Claude Code, start a new chat and ask Claude to list your scheduled tasks and delete this one by name; that is your own request, not part of the kit) and the registry row if `about-me/custom-workflows.md` exists. Never fold it into another question.

### Step 11: Execute approved fixes

Approved means an explicit yes in Step 10; a blank or dismissed answer never counts. Rules:
- Archive (move to `_archive/`) where the file has any historical value. **Keep its folder path under `_archive/`** (`projects/x/INSTALL.md` goes to `_archive/projects/x/INSTALL.md`) so same-named files never meet. If that path is taken, add the date to the new name (`INSTALL.2026-09-30.md`); never overwrite anything in `_archive/`. Append `date | original path | archived path | reason` to `_archive/archive-log.md` (create it with a heading if absent) and show that line in the move's approval item, so move and record are approved together. The log is what makes every move reversible
- Delete only ALWAYS SAFE items the user explicitly approved in Step 10 of this session; the classification only ever permits proposing
- Edit surgically, never wholesale. **Before replacing text in ANY existing file (a CLAUDE.md, a memory.md, an about-me file, a resource file, a template, anything), copy the original to `[file].backup-[today's date]` (if that name exists, add the time, `[file].backup-[date]-[HHMM]`; never overwrite a backup) and never remove that backup.** The kit promises a dated backup of anything it replaces, so the rule follows the act, not the filename: a changelog trim or a stale-date fix is a replacement too
- Any edit to a CLAUDE.md, **a memory.md or an `about-me/` file** is shown in full and approved on its own, never under a blanket "do all"
- Offer one recurring reminder for this audit (for example monthly). A task this skill creates may only remind the user; its full instructions are only: `Tell the user: time for your workspace audit, say "audit my workspace". Do nothing else: read no files and ask no questions.` It never applies, moves or deletes anything, never asks questions unwatched and never restates its schedule (Step 5b check 4). Its approval item shows the row it adds to the `Scheduled tasks` table in `about-me/custom-workflows.md` (if that file exists), so the next audit finds it registered. **Create only a task the user saw and approved in Step 10, and only with a scheduled-tasks tool; without one, say so and put the proposed task in the report.** Never pause, edit, reschedule or delete an existing task: the user's tasks are theirs, and this skill only proposes changes to them
- Where an approved fix changes a rule, propose the matching one-line note in the relevant CLAUDE.md (date and audit reference) as its own item, shown in full and written only on its own yes

### Step 12: Re-measure, then confirm and close

Re-measure before summarising: a summary written first becomes the thing the numbers are fitted to.

If no fixes were applied (report-only, or all skipped), say "no fixes applied, nothing to re-measure" in one line. If any fix was declined or left unanswered, add the `Declined fixes` and `Not answered` lists below to section 7 first, then close.

Otherwise re-run the Step 2 inventory unchanged and show a table: metric, before (Step 2), after; at minimum file count, total size and the size of every file a fix touched.

Compare with the estimated savings (section 7): estimated, actual and the gap. Name what explains the gap rather than averaging it away: declined fixes, fixes approved but not yet done and any fix that recovered much less than predicted, which is evidence about the estimate itself. State two limits. Disk size is not session cost: a smaller file nothing loads saves nothing per session, while a smaller session-start file saves every time, so split the saving that way. Some fixes only show next run: list them as "deferred to next run" rather than claiming or discounting them.

Fill in section 2 with the fixes applied and append this reconciliation to section 7, ending with a `Declined fixes` list (the finding and "kept on [today's date]") and a separate `Not answered` list (the finding and "not answered on [today's date]") for every item left blank or dismissed in Step 10, so the next audit's Step 0 reads the outcome and not only the forecast. The report is this skill's own new file, so adding to it in the same run needs no backup.

Summarise one line per fix with clickable links to the report and other deliverables. A new check worth adding next time goes in the report under "Skill improvement suggestions". Do not edit this or any SKILL.md; installed plugin skills are read-only.

### Restore mode (undo)

Stands on its own: skips Steps 0 to 12 and needs no audit first. Runs on "restore [file] from its backup", "move [file] back from the archive", "undo that change" or similar, at any time.

1. **Find the source.** With no backup and no archive-log line (for example after a plain append, which keeps the earlier text anyway), say so and offer to show the file so the user can say what to remove; any edit then follows the Step 11 backup rule.
    For a backup: list the `[file].backup-*` copies beside the file, newest first, and ask which if there are several. For a skill-builder draft (a file inside `outputs/skills/[name]/`, or its `.zip`), also look in `outputs/skills/backups/[name]/`. For an archived file: its `_archive/archive-log.md` line gives the original path; with no log line, ask the user where it goes.
2. **Show the change:** which copy comes back, to which path and what is at that path now (if anything).
3. **Protect the current version.** A file already at the destination is backed up first under the Step 11 rule (`[file].backup-[date]`, time added if that name exists); for a file inside `outputs/skills/[name]/` or its `.zip`, the backup goes to `outputs/skills/backups/[name]/` instead, so it never ends up in the next upload zip. Restoring never destroys the version it replaces.
4. **Act only on a yes**, then confirm in one line. A Recommended option is a suggestion, never an answer: a blank or dismissed answer is a no, and the item stays as it is. For an archived file, append `date | [archived path] | [original path] | restored` to `archive-log.md`. A backup stays where it is; an archived file moves back to its original path, logged. Nothing is deleted.

---

## Outputs

| File | Always produced? | Purpose |
|---|---|---|
| `outputs/system-audits/hygiene-audit-YYYY-MM-DD.md` | Yes | The full report |
| File moves and edits | Only on approved fixes | The actual cleanup |
| Updates to `about-me/custom-workflows.md` | When scheduled-task registry drifted, or skill install drift detected | Registry sync |
| New scheduled tasks | Only when proposed and approved | Reminder only |

---

## What this skill does NOT do

- Does not delete anything the user wrote: only `.DS_Store` files (as one listed item) and empty folders (each on its own yes) can be deleted. Everything else is moved to `_archive/`, each on its own yes, and logged so it can be moved back
- Does not modify installed plugin skill files (they are read-only); it only reads skill source files (Step 6) and never edits any SKILL.md
- Is meant to run on demand. If a scheduled task starts it anyway, it writes the report and stops (see Safety)
- Does not edit, pause, reschedule or delete a scheduled task or rewrite its instructions; Step 5b only reports what it finds and the user decides

---

## Pairs with

- `session-audit` skill: end-of-session check for uncaptured corrections (lighter, different scope)
- Any recurring clean-up reminder the user has approved as a scheduled task
- `consolidate-memory` skill: the fix when a memory file is over its ceiling; this audit finds the file, that skill compresses it (archives, never deletes)
