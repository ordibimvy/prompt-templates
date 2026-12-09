# Proof-of-Concept Scope Template

> Step 2 after [`01-memo.md`](01-memo.md). Take your memo and cut it down to what actually proves the idea works.

_Prompt adapted from @austin.marchese._

---

## How to use

1. Finish your memo first (see [`01-memo.md`](01-memo.md)).
2. Paste the memo into Claude (or any LLM), then paste the prompt below.
3. Copy the two lists into the **Scope** section at the bottom.
4. Build ONLY List A. Everything in List B gets bought, borrowed, or skipped.

---

## The Prompt

```text
Read my memo and find what REALLY matters for my proof of concept.

Split it into two lists: what I have to build to prove it works, and what I DON'T want to build.

For the second list, call out any external tools that can streamline it.
```

---

## The Scope

**Project:** `<project name>`
**Memo link:** `<path or link to memo>`
**Date:** `<YYYY-MM-DD>`

### List A — Must build to prove it works

> The core. If this doesn't work, the idea doesn't work.

- [ ] 
- [ ] 
- [ ] 

### List B — Don't want to build

> Needed eventually (or never), but not what makes this project special.

| Thing I'm NOT building | External tool that handles it | Notes |
|------------------------|-------------------------------|-------|
| e.g. Auth | e.g. Clerk / Supabase Auth | |
| e.g. Payments | e.g. Stripe | |
| | | |

---

## Gut check before you start building

- [ ] List A is short enough to finish in days, not months
- [ ] Every item in List A ties back to "What does DONE look like?" in the memo
- [ ] Nothing in List A could be swapped for an existing tool
- [ ] I'm not secretly sneaking List B items into List A because they're fun to build
