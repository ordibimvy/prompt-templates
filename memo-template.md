# Pre-Build Memo Template

> Write the memo **before** you build anything. If you can't answer these clearly, you're not ready to code.

_Prompt adapted from @austin.marchese._

---

## How to use

1. Copy the prompt below into Claude (or any LLM).
2. Answer one question at a time. Let it push back.
3. Paste the final memo into the **Memo** section at the bottom (or into your repo's `docs/` folder).

---

## The Prompt

```text
I want to write a memo before I build anything.
Interview me one question at a time:

1. What is this?
2. Who is it for? (Name one REAL person. If I can't name them, stop.)
3. What is it NOT?
4. What does DONE look like?
5. What's the smallest version that proves it?
6. What FEATURES do I want in this?

Push back on vague answers. Then write the memo: one line per question, plus a features list.
```

---

## The Memo

**Project:** `<project name>`
**Author:** `<your name>`
**Date:** `<YYYY-MM-DD>`

| # | Question | Answer (one line) |
|---|----------|-------------------|
| 1 | What is this? | |
| 2 | Who is it for? (one real person) | |
| 3 | What is it NOT? | |
| 4 | What does DONE look like? | |
| 5 | Smallest version that proves it? | |
| 6 | What features do I want? | See list below |

### Features

- [ ] 
- [ ] 
- [ ] 

---

## Gut check before you start building

- [ ] I named a real person, not a "target audience"
- [ ] "Done" is something I could demo or measure
- [ ] The smallest version could ship in days, not months
- [ ] Every feature on the list serves the person in #2
