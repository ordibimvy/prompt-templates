# Contributing

Thanks for helping. The goal is a library of prompts that make AI-assisted projects better designed, better aligned, and easier to check. Every template should earn its place.

## Where your template goes

Pick the phase first, then the topic:

```
<phase>/<topic>/<prompt>.md
```

| Phase | Put it here if the prompt... |
|-------|------------------------------|
| `plan/` | helps define, scope, or design the system before code gets written |
| `build/` | keeps the AI aligned to the spec while it writes code |
| `verify/` | catches wrong, incomplete, insecure, or made-up output |

**Folder rules:**

- **Every topic gets its own folder**, even if it only has one prompt so far. That leaves room for more later.
- **Folder and file names** are lowercase-with-hyphens, like `build/scope-guardrails/`.
- **When the order matters**, number the files: `01-...md`, `02-...md`.
- **A topic with two or more prompts** gets a short `README.md` that explains what's in the folder and the order to use it in. See [`plan/project-planning/README.md`](plan/project-planning/README.md).
- **If the topic already exists**, add your prompt to that folder rather than starting a new one.

## Writing the template

Copy [`TEMPLATE.md`](TEMPLATE.md) and fill in every section:

1. **Title and a one-line summary** of what it does.
2. **Credit:** your handle, or the source you adapted it from.
3. **When to use:** the problem it solves.
4. **How to use:** numbered steps.
5. **The Prompt:** inside a ```` ```text ```` block so it copies cleanly.
6. **Output:** a fill-in section for saving the result.
7. **Gut check:** yes/no checks that tell the reader whether it worked.

## Before you open a PR

- [ ] You've used this prompt on a real project, and it helped
- [ ] It works with any model, not only one
- [ ] It has a gut check
- [ ] You wrote it yourself or credited the source
- [ ] If it fills a topic from the **Help wanted** list, you ticked that box in the main `README.md`

Each PR should add one topic or make one change. If you're improving an existing template, add a sentence on why it's better, and include a before/after example if you can.

## Adding a collection

A collection is a complete themed pack, like [The Career Vault](collections/career-vault/). Collections go under `collections/<pack-name>/`:

- **A `README.md` at the top** that credits the creator, explains how to use the pack, and lists every prompt.
- **Numbered section folders** (`01-section-name/`), each with its own `README.md`.
- **One file per prompt**, numbered across the whole pack (`01-...md` up to `50-...md`), so people can refer to "#33".
- **Permission:** if you didn't create the pack, the creator has to agree to release it under MIT. Say so in the PR.

Open an issue before you start on a big pack, so we can agree on the structure first.

## No prompt yet?

Open an issue with the **Template request** form. Describe the problem you keep running into, and someone else might already have a prompt for it.

## License

By contributing, you agree your contribution is released under the [MIT License](LICENSE), so it stays free for everyone.
