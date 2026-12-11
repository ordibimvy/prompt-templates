# Harden What You Built

> You have a working proof of concept. Cut it down, list the few things it MUST do, test exactly those, and stop when they all pass.

_Prompt adapted from Austin Marchese (@austin.marchese)._

---

## When to use

- You finished building List A from [`02-poc-scope.md`](../../plan/project-planning/02-poc-scope.md) and it "kind of works"
- You keep adding features instead of making the existing ones reliable
- You don't know when to stop polishing, so you never ship
- The AI says "it works" but you haven't actually checked

## How to use

1. Have the project open in a coding agent (Claude Code, Cursor, Codex, etc.), plus your memo and PoC scope if you have them.
2. Paste the prompt below.
3. **Stop at step 2.** Read the test table before anything runs. Push back if a row is vague ("it works") or isn't something the project MUST do.
4. Let it build the test skill, run it, fix, and re-run.
5. Save the final table and report in the **Output** section below.

> **What's a "skill" here?** In Claude Code, a skill is a reusable folder of instructions (`SKILL.md`) the agent can run again later. In other tools, ask for a reusable test script or saved prompt instead. Either way, the point is the same: one command you can re-run to get a pass/fail report.

---

## The Prompt

```text
Help me harden what I built. Walk through these steps:

1. Ruthlessly cut scope. Flag anything I can remove entirely.
2. Make a table with 5-10 rows of things to test: the TOP things it MUST do. Show me the table before testing.
3. Create a skill that tests this table and produces a report of what worked and what didn't.
4. Fix what failed and re-run. Iterate until every row passes. If a row keeps failing, suggest cutting that feature.
5. When every row passes, stop. Good is good enough.
```

---

## Output

**Project:** `<project name>`
**Scope doc:** `<path or link to 02-poc-scope>`
**Date:** `<YYYY-MM-DD>`

### Cut list

> Everything the AI flagged for removal, and what you decided.

| Feature / code | Cut? | Why |
|----------------|------|-----|
| | yes / no | |
| | yes / no | |

### Must-do test table

> 5 to 10 rows. Each row is one thing the project MUST do, written so anyone could check it.

| # | It must... | How we test it | Result | Runs to pass |
|---|------------|----------------|--------|--------------|
| 1 | | | ✅ / ❌ | |
| 2 | | | ✅ / ❌ | |
| 3 | | | ✅ / ❌ | |
| 4 | | | ✅ / ❌ | |
| 5 | | | ✅ / ❌ | |

### Features cut because they kept failing

- 

**Test skill / script location:** `<path, e.g. .claude/skills/harden-tests/>`

---

## Gut check

- [ ] I read and approved the test table **before** any tests ran
- [ ] Every row is a must-have, not a nice-to-have, and has a clear pass/fail
- [ ] The test skill/script is saved so I can re-run it after future changes
- [ ] If a row kept failing, I cut the feature instead of patching it forever
- [ ] Every row passed and I stopped. No "one more feature" afterward
