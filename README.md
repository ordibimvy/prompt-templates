# prompt-templates

I strongly believe in planning before you even get to build, I use this model that I got from a Principal Engineer, Vamshi Pokala. It is the 60-30-10 model which goes by 60% of your time for planning, 20%-30% of your time to actually build and 10% of your time for validation. Through this we can increase understanding of our project and less vibe coding. 

The strong reason for me starting this was because of a friend I met, Nicolas Ouch(prev Microsoft and Wex), and he asked me, how can we narrow down and make sure that the model is producing god output and how can we align our prompts in a way whereby the model knows where to search and what to actually change. It had me to think, and we came down to semantics and naming conversions and having the model have more context of what we want to achieve and where to look. That was my inspiriation. 

Reusable prompt templates for planning software projects with an LLM (Claude, ChatGPT, whatever you use) **before** you write any code.

Each template has three parts. There's a prompt you paste into the model, a fill-in section where you save what comes out, and a gut-check list that tells you whether you're ready for the next step.

## Templates

| Step | Template | What it gets you |
|------|----------|------------------|
| 1 | [`memo-template.md`](memo-template.md) | A one-page memo covering what you're building, who it's for, what "done" means, and the features list. |
| 2 | [`poc-scope-template.md`](poc-scope-template.md) | Your memo cut down to what you have to build to prove the idea, plus what you can buy, borrow, or skip. |

Use them in order: the memo comes first, and its output feeds the scope step. These are just examples of the tables that I will be creating, and the prompts will be accessible to everybody and anybody, feel free to add yours. 

## How to use

1. Copy a template into your project (for example `docs/memo.md`), or just open it here.
2. Paste the prompt from **The Prompt** section into your LLM and answer its questions.
3. Put the result in the fill-in section.
4. Go through the gut check. If any box stays unchecked, go back and fix that before moving on.

## Contributing

New templates and improvements are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## Credits

The memo and proof-of-concept prompts are adapted from content by Austin Marchese (@austin.marchese). The template structure and wording around those prompts are original to this repo.

## License

[MIT](LICENSE). You can use, copy, and modify these templates as you like, including commercially; just keep the license notice.
