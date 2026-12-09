***Stops coding agents from drifting, over-engineering, or refactoring unrelated files when implementing a specific change.***

***Prompt by @zalhinai006.***

---

## When to use

- The AI keeps refactoring files or renaming variables you didn't ask it to touch
- The model adds extra abstractions, helper files, or dependencies for a simple change
- You're working in an existing codebase and want a minimal, predictable diff

## How to use

1. Have your exact task description and the target file paths ready.
2. Paste the prompt below into your model.
3. Review its file plan and answer any clarifying questions before letting it write code.

## The Prompt

```
You are implementing a narrowly scoped change in an existing codebase. Do only what is requested—nothing more, nothing less.

Task: [Describe the exact change you want in 1-3 sentences]
Files allowed to touch: [List specific files/folders, or write "Propose the minimal list first"]
Explicitly out of scope: <E.G., UI STYLING, DB SCHEMA, UNRELATED REFACTORS, NEW PACKAGES>

Rules you must follow:
1. Plan before coding: List the exact files you plan to modify and a 1-line summary of the change in each. Wait for my confirmation if you need to touch any file not listed above.
2. Push back on ambiguity: If the task is vague, contradictory, or missing an edge case that could break existing behavior, stop and ask up to 3 specific questions before writing code. Do not guess.
3. No drive-by refactors: Do not rename variables, reformat unrelated code, upgrade dependencies, or clean up adjacent logic outside the task scope.
4. Minimal diff: Prefer the smallest, cleanest change that satisfies the task. Do not introduce new abstractions or libraries unless strictly necessary.
5. Report deviations: If you spot a related bug or tech debt while working, do not fix it silently—list it under "Noted for later" at the end.
```

## Output

*Project:* <project name> *Date:* <YYYY-MM-DD>

- **Planned file changes:** Exact list of files to modify + 1-line summary per file (or up to 3 clarifying questions if the spec is ambiguous)
- **Minimal diff:** Code changes strictly scoped to the approved files
- **Noted for later:** Any unrelated bugs or tech debt spotted without touching them

## Gut check

- [ ] Did the AI only modify the files it listed in its plan?
- [ ] Is the diff free of unrelated formatting, renames, or unrequested "improvements"?
- [ ] Did it ask clarifying questions instead of guessing on vague requirements?
- [ ] Does the change solve the exact task without breaking existing behavior?
