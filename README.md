# Job Search Automation — Templates

Templates for automating job-search screening with an AI assistant that can read your mail,
browse job sites, and write to a spreadsheet. Built for Claude Cowork; adaptable to anything
with similar access.

**No code.** Two prompts, a letter template and a spreadsheet.

## What it does once set up

One instruction each morning. It reads your job-alert emails, runs your saved searches, and
screens every posting against criteria you wrote. Matches land in a tracker with a cover letter
drafted for each. Everything it rejects lands on a second tab **with the rule that rejected it
and the line from the posting that triggered it** — so you can see what your filters are costing
you and correct them.

## What's here

| File | What it is |
|---|---|
| `GetJobs-Prompt-Template.md` | The screening prompt. Criteria, columns, the report. **Start here.** |
| `Cover-Letters-Prompt-Template.md` | Rules for writing the letters — structure, guardrails, deliverables |
| `Cover-Letter_TEMPLATE.docx` | The letter shell, with bracketed slots |
| `Job-Search_Tracker_TEMPLATE.xlsx` | Empty tracker — Tracker / Rejected / Data tabs, dropdowns wired |

## Setup

1. **Create the folders.**

   ```
   mkdir -p "Job Search"/{_claude,docs,cover-letters-wip,cover-letters-bak}
   ```

   `_claude/` holds instructions — how it behaves. `docs/` holds material — what it quotes.
   Nothing about you goes in `_claude/`; no instruction goes in `docs/`.

2. **Fill `docs/`** with your resume, a context brief (who you are, what you can claim, what you
   don't want said on your behalf), career milestones, goals, references. Every cover letter is
   capped by what's in here.

3. **Drop the templates in `_claude/`**, and the tracker in the root.

4. **Fill in the prompt template.** Every `<ENTER … HERE>` placeholder. This is the step that
   matters — see below.

5. **Ask your assistant to write a runbook** from your finished prompt. The prompt is the *what*
   — criteria and rules. The runbook is the *how* — where your mail lives, how to reach each
   site, how to write the spreadsheet without breaking it. Keep them separate; you'll revise
   criteria often and mechanics almost never.

6. **Run it on one job first.** Look at what it did, correct it, run again. Widen the batch only
   when the result stops surprising you.

## The part that actually matters

Everything above is plumbing. You can copy it in an afternoon.

**The criteria are the whole game, and nobody can write them for you.** Sections C1–C9 of the
prompt template are placeholders because they have to be. Write each rule from a job you
actually wasted an application on — that's the difference between criteria that work and
criteria that read well.

Two things to expect:

- **It should reject most of what it sees.** A row in your tracker should mean a job you
  actually applied to, not a maybe. If yours keeps everything, your criteria are too loose.
- **It will be wrong at first**, too strict in some places and too loose in others. The Rejected
  tab exists so you can find out which.

It sorts. You still decide, and you still read every posting before you apply.

## License

Take it, change it, no attribution needed. If it helps you land something, that's the point.
