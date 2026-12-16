---
description: Audits Claude Code skills in ~/.claude/commands/ for overlap, naming problems, missing frontmatter, and separation issues. Use when asked to audit, review, or improve the skill library.
allowed-tools: Read, Glob, Grep, Bash(ls:*), Edit, Write
disable-model-invocation: true
---
<!-- © 2026 Chania Beke (chaniabeke). audit-skills — MIT licensed, attribution required. https://github.com/chaniabeke/claude-skills -->

# Audit Skills

> **Scope**: Audits the skill library itself, not project code.

You are auditing a set of Claude Code skills. Your goal is to identify overlap, poor separation, naming problems, and misplaced rules — then recommend a cleaner structure and apply agreed changes.

---

## Step 1 — Collect scope and depth

Before reading any files, ask the user both questions in a single message:

**1. Which skill?**
Name a skill from `~/.claude/commands/` — or say "all" to audit the full library.

**2. Quick check or full audit?**
- **Quick** *(default)*: finds things that make Claude behave incorrectly — wrong dispatch, unexpected side effects, ambiguous triggers between skills.
- **Full**: everything above plus instruction quality, input handling, naming, output format, and step structure.

Wait for the answer, then proceed based on the chosen mode.

---

**If scope = one skill**: verify the file exists in `~/.claude/commands/` before proceeding. If not found, stop and list available skills from `ls ~/.claude/commands/` so the user can correct the input. If found, read only that file. Skip the overlap check (it requires at least two skills).

**If scope = all skills**: run `ls ~/.claude/commands/` and read every `.md` file. If fewer than 2 files are found, stop and report: "The commands directory contains fewer than 2 skills — nothing to audit for overlap."

---

**If depth = quick**: run only Step 2 (quick checks), then go to Step 5.

**If depth = full**: read each file and record the following for the inventory table, then run Steps 2–4:
- **Name** (filename without `.md`)
- **Purpose** — one sentence: what task does it perform?
- **Thinking mode** — what kind of reasoning does it apply? (e.g. "generate code", "review against rules", "produce a report", "load reference knowledge")
- **Input** — what does it act on? (e.g. current branch diff, a file path the user provides, no input)
- **Output** — what does it produce? (e.g. report, edited files, generated file)
- **Has `description` frontmatter?** — yes / no
- **Has `allowed-tools`?** — yes / no
- **Has `disable-model-invocation`?** — yes / no / not needed

---

## Step 2 — Quick checks (always run)

These three checks cover the issues that make Claude behave incorrectly. Run them regardless of mode.

**Check 1 — Missing `description` frontmatter**
Claude uses this field to decide when to auto-invoke a skill. Without it, Claude falls back to the first paragraph (usually a role declaration like "You are a...") which matches nothing a user would naturally say.
Flag any skill missing a `description` field.

**Check 2 — Action skill without `disable-model-invocation: true`**
An action skill edits files, generates output, or has other side effects. Without this flag, Claude may auto-invoke it mid-conversation unexpectedly.
Flag any skill that edits files or produces output as a side effect but lacks `disable-model-invocation: true`.
Use the invocation categories table at the bottom of this skill to classify correctly.

**Check 3 — Overlap between skills (all-skills mode only)**
Thinking mode is the primary separation axis — same thinking mode + same input type = overlap. Flag a pair as overlapping only if a reasonable user's trigger phrase would match both skills with ≥50% likelihood. Stylistic similarity in step structure is NOT overlap — flag only when the thinking mode AND the input type are both identical.
Be specific about which trigger phrases cause ambiguity.

---

*If depth = quick: skip to Step 5 now.*

---

## Step 3 — Separation quality *(full mode only)*

For each skill individually, ask:

**Structure and responsibility**
- Does it answer exactly one question, or does it mix concerns?
- Is there a section that belongs in a different skill?
- Is there content that is reference material (facts, tables, findings) rather than instructions for a task? Reference material is not a skill — it belongs in a `references/` file or archived elsewhere.
- Does it have a scope note (a `> **Scope**: ...` blockquote near the top)? If not, flag it — every skill should declare what it does NOT do. The scope note is for boundary guidance during execution; it should not restate the `description` field.
- Does the `description` frontmatter duplicate content from the scope note? They serve different moments: `description` is the dispatch signal (keywords a user would say); the scope note is boundary guidance during execution. Duplicating between them wastes trigger-signal characters. Flag if they share sentences.
- Is it an action skill (edits files, generates output, has side effects) without `disable-model-invocation: true`? Flag it — Claude auto-invoking an action skill mid-conversation would be surprising.
- Is the file over 500 lines? Flag it and recommend moving large reference tables or example blocks to a supporting file.
- Does the skill have more than 6 top-level steps? Each step boundary beyond 6 is a potential early-exit or skip. Flag and recommend collapsing consecutive steps that address the same concern.

**Instruction quality**
- Does it use negative instructions — phrases like *Do NOT*, *Never*, *Don't*, *Avoid*? Negative instructions activate the prohibited behavior rather than suppress it (the "Pink Elephant" mechanism). Flag each one and recommend a positive reframing: "Do X" instead of "Don't do Y".
- Does it contain qualitative guardrails with no concrete bar? A guardrail is qualitative if it uses words like *only important*, *too verbose*, *prefer fewer*, *significant*, or *excessive* without a number or defined threshold. These cause Claude to silently filter rather than surface findings. Flag and recommend replacing with a concrete criterion.
- Are the most critical rules stated only at the top of the file, without being restated near the step that uses them? Attention decays across a long skill — a rule at line 5 may not govern Step 9. Flag if a critical rule in Notes or Guardrails has no corresponding reminder at the step it applies to.
- Does it use bullet lists for steps that must run in order? Bullets signal parallelism — the model treats them as interchangeable. Ordered steps belong in numbered lists. Checklists buried inside a step ("for each X, check: a, b, c") will have items skipped more often than if they were promoted to numbered sub-steps. Flag mismatched list types.

**Input handling**
- Does Step 1 verify that required inputs and artifacts exist before proceeding? A skill that runs all steps on empty or missing input produces vacuous output. Flag if Step 1 has no stop gate for missing prerequisites.
- Does the skill declare which inputs are required (must ask before proceeding) vs. defaulted (proceed with a stated value)? Undeclared inputs lead Claude to invent plausible values. Flag if the skill needs external input but has no required/default table.

**Output quality**
- Does the output section contain a filled-in example, or only column headers and placeholder rows (`| ... |`)? A single real example row acts as few-shot conditioning and conditions output format far better than a description alone. Flag placeholder-only output sections.
- Does the output section declare who consumes it — user reads in chat, pasted into a merge request, consumed by another skill? The consumer determines the correct format. Flag if the skill produces structured output but doesn't declare its consumer.

---

## Step 4 — Naming *(full mode only)*

For each skill name, ask:
- Does the name describe what the skill *does*, or just what it *is about*?
- Could the name be confused with another skill?
- Does the prefix (e.g. `myapp-`, `sql-`) accurately reflect the scope — is the skill truly scoped to that system, or does it apply more broadly?

Flag names that are vague, misleading, or too similar to a sibling skill.

---

## Step 5 — Produce the report

This report is shown in chat for the user to read and act on. Use Markdown headers and bullets — no prose paragraphs. If a section has no findings, omit it entirely — absence is valid output.

Report every issue detected. Assign priority after detection — priority is a triage label, not a filter. An issue you judge low-priority may be high-priority to the user; surface it and let them decide.

---

**Quick mode output format**

For each skill audited, list only the issues found from the 3 quick checks. Use plain language — no P1/P2/P3 labels.

<example>
**`sql-migration-review`**
- No `description` frontmatter — Claude won't know when to invoke this skill automatically.
- Edits files but missing `disable-model-invocation: true` — Claude could auto-trigger it mid-conversation.
</example>

If no issues found: "`skill-name` — no correctness issues found."

End the quick report with:
> "Run a full audit to check instruction quality, input handling, naming, and output format."

---

**Full mode output format**

Priority scale — add to every finding:
- **P1 — Correctness**: Claude would invoke the wrong skill, skip a step, or trigger side effects unexpectedly. Fix before next use.
- **P2 — Quality**: Output degrades, findings are silently dropped, or the skill is harder to invoke correctly. Fix soon.
- **P3 — Hygiene**: Naming, style, or maintenance problems with no immediate impact. Fix when convenient.

---

### Skill inventory

| Skill | Purpose | Thinking mode | Input | Output | `description`? | `allowed-tools`? | `disable-model-invocation`? |
|---|---|---|---|---|---|---|---|
| `audit-skills` | Audits the skill library for overlap, naming problems, missing frontmatter, and separation issues, then applies agreed changes. | Review against rules + apply changes | User-specified scope (one skill name or "all") and depth (quick/full) | Report in chat + file edits on confirmation | yes | yes — Read, Glob, Grep, Bash(ls:*), Edit, Write | true |

---

### Overlap findings

For each problematic pair:
- **Skills**: `name-a` + `name-b`
- **Ambiguous trigger**: the phrase a user would say that could invoke either
- **Root cause**: why they overlap (same input, same thinking mode, shared rules)
- **Recommendation**: merge / keep separate with clearer triggers / move content between them
- **Priority**: P1 / P2 / P3

---

### Separation findings

For each skill with a mixed-responsibility or reference-material problem:
- **Skill**: `name`
- **Problem**: what is mixed or misplaced
- **Recommendation**: which content to move, and where it should go
- **Priority**: P1 / P2 / P3

---

### Naming findings

For each problematic name:
- **Current name**: `name`
- **Problem**: vague / misleading / scope mismatch / too similar to sibling
- **Suggested name**: `better-name`
- **Rationale**: one sentence
- **Priority**: P1 / P2 / P3

---

### Recommended final skill list

| Suggested name | Replaces | Role | Action |
|---|---|---|---|
| `skill-name` | `old-name` (or —) | One sentence. | keep as-is / rename / merge / split / delete / archive |

Present P1 findings first, then P2, then P3.

---

## Step 6 — Apply changes

Present the recommendations to the user. For each proposed change, state:
- What will happen (rename / delete / edit / create)
- Which files are affected

Wait for the user to confirm before making any changes. Apply one change at a time and confirm each before moving to the next.

When renaming:
1. Copy the file to the new filename.
2. Update the title and `description` frontmatter inside the new file.
3. Delete the old file.
4. Grep all other skill files for the old name; for each match, either update the reference to the new name or suggest removing it if the reference is no longer meaningful (e.g. a "see also" to a skill that has been merged away).

When moving a rule between skills:
1. Add the rule to the destination skill.
2. Verify it reads correctly in context.
3. Remove it from the source skill.

When archiving: ask the user where the file should be saved before moving it. Archive by moving to the user-specified location.

When adding a scope note: insert a `> **Scope**: ...` blockquote immediately after the title line. State only what the skill excludes and which sibling handles it instead. Keep it to one or two lines.

When adding `description` frontmatter: write it as a trigger signal — keywords a user would naturally say, followed by "Use when...". Write trigger keywords only — boundary guidance belongs in the scope note, not here. The two fields serve different moments: `description` is read before the skill loads (dispatch signal); `> **Scope**:` is read during execution (boundary guidance).

When adding an output example to a skill: wrap it in `<example>...</example>` tags rather than a fenced code block or blockquote. XML tags create an unambiguous boundary between "this is an example to follow" and "this is an instruction to execute" — a fenced code block inside a skill body is treated as verbatim content, not as a model for output.

---

## Skill invocation categories

Use this framework when auditing whether a skill should have `disable-model-invocation: true`:

| Category | Examples | `disable-model-invocation` |
|---|---|---|
| 🧠 **Cognitive** — model reasons, reviews, analyzes, designs | review, analyze, debug, design | `false` (or omit) |
| 🔧 **Execution** — model generates output, enforces structure, applies rules, runs steps that edit files | generate code, rename files, apply rules, run a multi-step process with side effects | `true` |

> A skill that starts cognitive but **ends with file edits or side effects** is an execution skill — flag it.

---

## Notes

- **Thinking mode is the primary separation axis.** Two skills that produce different outputs but apply identical reasoning to the same input should be merged. Two skills that produce similar outputs but reason differently should stay separate — but name them to make the difference obvious.
- **Split only when the two halves have genuinely different trigger conditions or thinking modes.** Length alone is not a reason to split.
- **Prefixes carry meaning.** `myapp-` should mean the skill requires knowledge of that specific app to function. `sql-` should mean it applies to any SQL codebase. A skill with `myapp-` that would give correct results on any SQL codebase has the wrong prefix.
- **`description` frontmatter is the dispatch signal, not documentation.** Claude uses this field to decide when to auto-invoke a skill. Write it as trigger keywords a user would naturally say, followed by "Use when...". A missing or vague `description` means Claude falls back to the first paragraph, which is usually a role declaration and matches nothing.

---

*audit-skills by Chania Beke — © 2026, MIT licensed. Keep this attribution when sharing.*
