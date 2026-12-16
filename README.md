# claude-skills

Claude Code skills by Chania Beke.

## audit-skills

A Claude Code command (`/audit-skills`) that reviews your skill library, the `.md` files in `~/.claude/commands/`. It reviews skills only, not project code. It finds skills that make Claude behave wrongly or are badly organized, then helps you fix them.

**Install**

```
cp commands/audit-skills.md ~/.claude/commands/
```

**How a run goes**

1. It asks two things in one message: which skill (one name, or "all") and which depth (quick or full).
2. It reads the skill files.
3. It runs the checks for the chosen depth.
4. It prints a report in chat.
5. It proposes changes and applies them only after you confirm, one at a time.

### Quick check (default)

Finds only the problems that make Claude do the wrong thing:

- **Missing `description`.** Claude uses this field to decide when to run a skill by itself. Without it, the skill never triggers on what you say.
- **Side effects without `disable-model-invocation: true`.** A skill that edits files could otherwise start in the middle of a chat without you asking.
- **Overlap (all-skills mode only).** Two skills that would both match the same thing you say.

Output is a short bullet list per skill, with no priority labels.

### Full audit

Everything in the quick check, plus:

- **Inventory table.** Purpose, thinking mode, input, output and frontmatter fields for each skill.
- **Separation.**
  - Does the skill answer one question or several?
  - Does it have a scope note saying what it does not do?
  - Is reference material mixed in with instructions?
  - Is the file over 500 lines or more than 6 steps?
- **Instruction quality.**
  - "Don't..." phrasing, which tends to trigger the behavior it forbids.
  - Vague guardrails with no number.
  - Critical rules stated once at the top and never repeated where they apply.
  - Bullets used where a numbered order is needed.
- **Input handling.** Does it stop on missing input, and does it say which inputs are required and which have defaults?
- **Output quality.** Does it include a real example, and does it say who reads the output?
- **Naming.** Names that are vague, confusable with a sibling skill, or carry a wrong prefix.

Findings are ranked P1 (Claude does the wrong thing), P2 (output quality drops) or P3 (cleanup). The report ends with a recommended final skill list marked keep, rename, merge, split, delete or archive.

### Applying changes

Nothing changes until you confirm, and changes are applied one at a time. Renames copy the file, update the title and description, delete the old file and fix references in other skills. It can also add scope notes, add `description` frontmatter and move rules between skills.

---

© 2026 Chania Beke. MIT licensed. Please keep the attribution when sharing.
