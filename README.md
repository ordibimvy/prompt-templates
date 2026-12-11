# prompt-templates

**Open-source prompts for building real projects with AI. They help you design the system, keep the model on track while it builds, and catch it when it gets things wrong.**

Free for everyone. Written by the community. [MIT licensed](LICENSE).

---

## Where this came from

I strongly believe in planning before you even get to build. I use a model I got from a Principal Engineer, Vamshi Pokala: the **60-30-10 model**. You spend 60% of your time planning, 20–30% actually building, and 10% validating. It gives you a much better understanding of your project and a lot less vibe coding.

The real reason I started this was a friend I met, Nicolas Ouch (prev Microsoft and WEX). He asked me how we can narrow things down so the model produces good output, and how we can align our prompts so the model knows where to search and what to actually change. That got me thinking, and we landed on semantics, naming conventions, and giving the model more context about what we want to achieve and where to look. That was my inspiration.

— Ordi

## Why this exists

AI writes code faster than you can read it, and that's the problem.

When an AI-built project falls apart, it's usually not because the model can't code. It's because:

- **Nobody designed the system.** The AI generated a pile of features with no architecture holding them together.
- **The model drifted.** Halfway through, it quietly stopped following the plan and nobody caught it.
- **Bad output looked confident.** Code that only looked right got shipped and broke later.

One-liners like "act as a senior engineer" won't fix any of that. What does work is a structured prompt that forces clear thinking before you build, keeps the model aligned to your spec while it works, and makes it prove its output before you trust it.

This repo collects those prompts so nobody has to reinvent them for every project. They come from developers who've hit these problems and found something that works.

## The three phases

The repo follows the 60-30-10 model. Every core template belongs to one phase:

| Phase | Time | Folder | The question it answers |
|-------|------|--------|-------------------------|
| **Plan** | ~60% | [`plan/`](plan/) | What are we building, and how should the system be designed? |
| **Build** | ~20–30% | [`build/`](build/) | How do I keep the AI aligned to the spec while it works? |
| **Verify** | ~10% | [`verify/`](verify/) | How do I catch it when the output is wrong, incomplete, or made up? |

## What's inside

```
plan/
  project-planning/
    01-memo.md          ← define the project before touching code
    02-poc-scope.md     ← cut it to the smallest build that proves it works
build/
  scope-guardrails/
    01-scope-guardrails.md  ← stop the AI from drifting or touching unrelated files
verify/
  hardening/
    01-harden.md        ← cut scope, test the must-do list, stop when it all passes
collections/
  career-vault/         ← 50 career prompts by Disleve Kanku
```

Every **topic** gets its own folder. A topic can hold one prompt or a whole sequence. When the order matters, the files are numbered (`01-`, `02-`, ...) so you know where to start.

## Collections

Collections are complete themed prompt packs. They live in [`collections/`](collections/), separate from the plan/build/verify core.

| Collection | Created by | What it's for |
|------------|------------|---------------|
| [**The Career Vault**](collections/career-vault/) | **Disleve Kanku**, creator of AI Career Coach Pro | 50 prompts to find your direction, sharpen your CV and LinkedIn, land interviews, ace them, and grow after the offer |

## How to use a template

1. **Pick your phase.** Are you planning, building, or checking output?
2. **Open a topic folder.** If it has several prompts, go in number order.
3. **Paste the prompt** into the model you use: Claude, ChatGPT, Gemini, Cursor, anything. Every template is written to work with any model.
4. **Save the output** in the template's fill-in section, or put it in your project's `docs/` folder.
5. **Do the gut check.** Every template ends with a short checklist. If a box doesn't get checked, fix that before you move on.

## Help wanted

These are the topics we most want templates for. If you have a prompt that works for any of them, [contribute it](CONTRIBUTING.md).

**Plan: system design**
- [ ] Architecture review (have the AI critique a design before you build it)
- [ ] Data modeling and schema design
- [ ] API and interface contracts
- [ ] Tech stack trade-offs

**Build: keeping the AI aligned**
- [ ] Project context handoff (what to tell the AI at the start of every session)
- [ ] Breaking a spec into small tasks the AI can finish
- [x] Scope guardrails (stop the AI from adding things nobody asked for) → [`build/scope-guardrails/`](build/scope-guardrails/)
- [ ] Naming conventions and "where to look" maps for your codebase
- [ ] Resuming work after a long or broken session

**Verify: catching bad output**
- [ ] Code review against the original spec
- [ ] Hallucination checks (made-up APIs, libraries, or functions)
- [x] Test generation that actually tests behavior → [`verify/hardening/`](verify/hardening/)
- [ ] Debugging loops (when the AI keeps "fixing" the same bug)
- [ ] Security review of AI-written code

Have a topic idea but no prompt for it yet? [Open an issue](https://github.com/ordibimvy/prompt-templates/issues/new/choose) so someone else can pick it up.

## Contributing

Three steps:

1. **Fork** this repo.
2. **Copy [`TEMPLATE.md`](TEMPLATE.md)** into a topic folder under `plan/`, `build/`, or `verify/`. Make a new folder if the topic doesn't exist yet.
3. **Open a pull request.**

The full guide is in [CONTRIBUTING.md](CONTRIBUTING.md). The short version: share prompts you've actually used, keep them working in any model, include a gut check, and credit where you got the idea.

## What makes a good template

- **It solves a real problem.** You used it on an actual project and it helped.
- **It's specific.** "Review my code" is a wish. "Compare this code to the spec, then list every requirement it misses" is a prompt.
- **It pushes back.** The best prompts tell the AI to challenge vague answers instead of going along with them.
- **It tells you whether it worked.** Every template ends with a gut check.

## Credits

- **The Career Vault** was created by **Disleve Kanku** (creator of AI Career Coach Pro) and is shared here under the MIT License with his permission.
- The `project-planning` and `hardening` prompts are adapted from content by Austin Marchese (@austin.marchese).
- The `scope-guardrails` prompt was contributed by @zalhinai006.
- The 60-30-10 model comes from Vamshi Pokala.
- Every contributor is credited in the templates they write.

## History

How the repo got here, newest first.

| Date | Change |
|------|--------|
| 2026-12-11 | Added [`verify/hardening/01-harden.md`](verify/hardening/01-harden.md), the first Verify template: cut scope, build a must-do test table, iterate until every row passes. Filled in the `build/` and `verify/` topic indexes. |
| 2026-12-09 | Added [`build/scope-guardrails/`](build/scope-guardrails/), the first Build template, by @zalhinai006 (PR #3). |
| 2026-12-09 | Added [The Career Vault](collections/career-vault/), 50 career prompts by Disleve Kanku (PR #2). |
| 2026-12-09 | Restructured the repo into `plan/`, `build/`, and `verify/` phases around the 60-30-10 model, added `TEMPLATE.md` plus issue and PR templates, and rewrote this README around the community mission. |
| 2026-12-09 | Open-source prep: MIT license, contributor guide, public-facing README (PR #1). |
| 2026-12-08 | First upload: the pre-build memo and proof-of-concept scope templates. |
| 2026-12-08 | Initial commit. |

Full details are in the [commit history](https://github.com/ordibimvy/prompt-templates/commits/main).

## License

[MIT](LICENSE). You can use these templates for anything, personal or commercial, and copy, change, or share them freely. If you redistribute the repo's contents, keep the license notice.
