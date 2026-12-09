# Contributing

Thanks for helping out. This repo stays small and practical on purpose, so here's what makes a good contribution.

## Adding a template

Name the file `<thing>-template.md` and follow the same shape as the existing ones:

1. **Title + one-line blockquote.** Say what the template is for and where it fits in the workflow.
2. **Credit line.** If you adapted the prompt from someone else, name them. If you wrote it yourself, leave this out.
3. **How to use.** Give numbered steps.
4. **The Prompt.** Put it in a ```` ```text ```` block so it copies cleanly.
5. **Fill-in section.** Add placeholders like `<project name>` and `<YYYY-MM-DD>` where people record the output.
6. **Gut check.** Write checkboxes the reader can honestly answer yes or no to before moving on.

After that, add a row for it to the table in `README.md`.

## Improving an existing template

Open a PR with the change and a sentence on why it's better. If you can, include an example of what the prompt produced.

## Ground rules

- Only submit prompts you wrote yourself or have the right to share. Always credit the source.
- Keep prompts model-agnostic. They should work in any LLM, not only one.
- Each PR should cover one template or one change.

By contributing, you agree your contribution is licensed under the [MIT License](LICENSE).
