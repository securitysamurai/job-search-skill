# job-company-research

An agent skill that researches a company and a job posting for someone on a job search. Give it a company name, a role, or a posting link, and it reports on the role, the company, employee sentiment, how your background fits, conflicts between sources, and questions to ask the recruiter.

## What it does

When you ask something like "research Acme and the Engineer role", the skill walks the agent through seven steps:

1. Read the posting (and fall back to aggregator copies when a job board will not load).
2. Confirm it is the right company before using any figure.
3. Gather company background: what it does, founded year, size, funding, public or private, recent news.
4. Collect employee input from several sources, with sample sizes.
5. Compare the role to your resume, and pay against your minimum.
6. Flag disagreements between sources instead of silently picking one.
7. Suggest two to four questions for the recruiter or hiring manager.

It ends with a list of the sources it used. It is designed to say "not stated" rather than invent a number.

## Install

The skill is the `job-company-research/` folder, which contains one file, `SKILL.md`.

- Any agent that loads skills from a folder containing a `SKILL.md` file can use it. Copy the folder into that agent's skills directory.
- For Claude, zip the `job-company-research/` folder and upload it in your skills settings, if your plan and organization allow custom skills.

The skill needs an agent that can search the web and read pages. It works better when it can also read your resume.

## Settings

The skill asks for these only when it needs them:

- **Minimum acceptable pay.** Used to compare a posted salary range. There is no default.
- **Resume or profile.** Used for the fit assessment.
- **Application tracker (optional).** If you keep a tracker the agent can write to, the "Application tracking" section tells it how to record applications. Delete that section if you do not want it.

## Example

See [examples/sample-output.md](examples/sample-output.md) for what a result looks like. The company, posting and numbers in it are fictional.

## Customize

Edit `SKILL.md` directly. Common changes: add sources you trust (for example a regional job board), change the format section if you prefer tables, or adjust the questions in step 7 for your field.

## Limits

- Results depend on what the agent can find and read. Sites that block automated access cannot be used, and the skill tells the agent not to work around blocks.
- Figures from aggregators, press releases and review sites can be stale or wrong. Check anything you will rely on, especially pay and headcount.
- This is research help, not financial, legal or career advice.
- Respect each website's terms of use.

## License

MIT. See [LICENSE](LICENSE).
