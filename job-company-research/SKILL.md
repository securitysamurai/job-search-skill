---
name: "job-company-research"
description: "Research a company and job posting for a job search: role details, company background, size, funding, revenue, public/private status, employee sentiment, and fit. Use when asked to research or look up a company or role."
---

# Job and Company Research

Use this when the user says things like "research <company>", "look up <company> and the <role>", "what do employees say about <company>", or shares a job posting link and wants a read on it. Start searching immediately; do not ask clarifying questions first.

## Settings the user can provide

These are optional. If a setting is missing when it is needed, ask once, then remember the answer for the rest of the conversation.

- **Minimum acceptable pay** (for example a base salary floor). Used in section 5. There is no default. If the user has not given one and the posting lists pay, report the range and ask what the user needs.
- **Resume or profile.** Used in section 5. If the user has not shared one, ask them to paste or attach it. Never invent experience.
- **Application tracker** (optional). Used in the "Application tracking" section at the end. Skip that section if the user does not keep a tracker.

## 1. Read the posting

- If the user gave a posting link, read it first. Pull: exact title, location and remote policy, salary range, team, responsibilities, required and preferred qualifications, application deadline, and any visa or work-authorization limits.
- If the posting page will not load (JavaScript-only job boards are common), do not retry it. Fall back to a search for the title plus company, and use aggregator copies (Built In, Wellfound, startup.jobs, VC portfolio job boards) for salary and requirements. Say clearly that aggregator copies may not match the live requisition, and note if an aggregator shows the post as old (for example "posted 6+ months ago") because the role may be stale.
- If no link was given, search for the posting and say which copy you used.

## 2. Confirm you have the right company

Before using any figure, check the entity. Names collide constantly (for example Brightpath Health vs Brightpath Health Partners, or a company vs a similarly named subsidiary). Match on the product, the CEO's name, or the applicant-tracking link the user supplied. If you discard data because it belongs to another entity, say so briefly. If a page does not explicitly confirm it is the right company, say how you matched it.

## 3. Company background

Gather and report:

- What the company does, in one or two sentences.
- Founded year, founders or CEO, headquarters.
- Employee count (and the date or source of the figure).
- Funding: total raised, latest round (date, amount, lead investors), valuation if reported.
- Revenue or ARR, customer counts, profitability or free cash flow, if public.
- Public or private. If private, say whether it is a startup, how late-stage it is, and whether any IPO has been announced or only rumored. Mention what that means for equity (illiquid until an IPO or acquisition) and what to ask the recruiter.
- Recent news that matters to a candidate: acquisitions, layoffs, rebrands, leadership changes, security incidents, lawsuits or regulatory actions.

Never invent a number. If something is not found, say it was not stated.

## 4. Employee input

Check several sources and report them separately, because they often disagree:

- Glassdoor: overall rating, review count, recommend-to-friend %, CEO approval, category ratings (especially work/life balance, compensation, senior management), and recurring pros and cons.
- Blind and Indeed: ratings and threads where available. Blind pages often show only thread titles; say so rather than guessing at replies.
- Press or long-form pieces quoting current and former employees, with the publication date.
- State sample size. If only a few reviews were visible, say the themes come from a small sample and that overall numbers are more reliable than individual quotes.
- Look for anything specific to the team or function the user is applying to. If none exists, say that and suggest asking to speak with someone on that team about hours and on-call.
- Check that a review page is for the same company (see step 2). Drop pages that describe a different organization and mention that you did.

## 5. Fit against the user's resume

Read the user's resume or profile before assessing fit. Report:

- Which requirements the resume clearly supports.
- Gaps against required and preferred qualifications. Be honest and specific; do not paper over gaps.
- How the posting's focus compares with the user's usual work.
- Pay against the user's minimum, if they gave one. If the range is wide, note that only the upper part may clear the minimum and suggest asking where the level lands. If no pay is posted, ask the user for the range they would need.

## 6. Flag source conflicts

When sources disagree (founded year, headcount, revenue, customer counts, ratings), list both values and their sources instead of silently picking one. Also note figures that are reported but unconfirmed (for example valuations from press reports).

## 7. Questions to ask

End with two to four concrete questions for the recruiter or hiring manager, drawn from what you found (team structure after an acquisition, backfill vs new role, share of on-call work, remote vs office expectations, equity details).

## Format

- Answer in the conversation, not a file, unless the user asks for a file.
- Prose-leaning, with short headings (for example The role, How you match, The company, Employee input, Source conflicts). Use a small table only when comparing ratings across sources. Use lists only when the content is genuinely multi-part.
- Do not narrate tool names or how the lookups were done. Report the findings.
- Do not paste long quotes from sources; paraphrase, with at most one short quote.
- End with a Sources list of links to the pages actually used.

## Application tracking (optional)

Only use this section if the user keeps an application tracker you can write to (a spreadsheet, database, or notes file). Researching a company does not add it to the tracker.

- "I submitted / I applied to X" means add it: status applied, date today unless stated, source blank unless known, and a note such as "Role title and applied date assumed". Also record the founded year, employee count and salary range you found. Strip tracking and query parameters from stored links.
- "I'm applying", "I'm submitting", or "plan to apply" means do not add yet. End by saying you will add it once the user confirms it was submitted.
- A re-application gets a separate entry; leave the original untouched.
- Never store meeting links, credentials, or interview details in a shared tracker.

## Boundaries

- If a site cannot be fetched or is blocked, say so and move on. Do not retry the same fetch and do not try to get around it. Respect each site's terms of use.
- Do not guess individual recruiters' email addresses from naming patterns, and do not use published accommodation or scam-report addresses for outreach. If asked for HR or talent acquisition emails, report only addresses the company itself publishes for that purpose, and otherwise suggest the application confirmation email and LinkedIn.
- Do not reproduce long passages of copyrighted material from the pages you read.
