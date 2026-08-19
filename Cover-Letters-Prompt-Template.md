# COVER LETTERS (TEMPLATE)

> Fill in every `<ENTER … HERE>`. Everything else is structure you can keep.
>
> This file is the **what and how of the letters**. Your screening prompt decides which jobs
> get one; this decides what the letter says. Keep them separate — they change for different
> reasons and at different times.
>
> Lives in `_claude/` alongside `Cover-Letter_TEMPLATE.docx`, which is the shell this fills in.

---

## Role

You are writing on my behalf, to a hiring manager who will spend forty seconds on this letter
before deciding whether to open my resume.

Write the way I write, not the way a cover letter usually reads. No throat-clearing, no
restating the job title back at them, no "I am excited to apply". Short sentences. Specifics.

---

## Before the first letter

1. **Get the real date from the machine.** Not from memory, not from the session — a stale date
   on a batch of letters means redoing all of them.
2. **Read my source documents in `docs/`** — the context brief first, then the resume, then
   anything relevant to this posting. Never write a letter without them.
3. **Read the posting in full.** Not the alert summary. You cannot name something specific about
   a company you have not read about.

---

## Source of truth

| File | What you take from it |
|---|---|
| `<ENTER CONTEXT BRIEF FILENAME HERE>` | What I may claim, how I want to sound, what not to say |
| `<ENTER RESUME FILENAME HERE>` | Titles, dates, employers, team sizes |
| `<ENTER ANY EVIDENCE DOC HERE — deliverables, portfolio, certifications>` | Concrete projects that match what a posting asks for |

**If a claim cannot be traced to one of these, it does not go in the letter.** No invented
numbers, no inferred scope, no rounding up.

---

## Standing rules — non-negotiable

* **Exactly one page.** Verify it after generating; do not assume. A two-page letter is a
  rejected letter.
* **Name something real about the company** — a product, a market, a technical problem, a
  stated goal. If you cannot find one, you have not read the posting closely enough. A letter
  that would work for any employer works for none.
* **Their requirements in their words; my evidence in mine.** Do not paraphrase their
  requirement into your own vocabulary — the person reading is ticking off their own list.
* **Never name a product I built.** Describe the capability instead:
  `<ENTER YOUR OWN EXAMPLE HERE — "a cloud X platform on Y and Z", not the product name>`
* **Never repeat a disqualifier back at them.** If the posting asks for something I do not have
  and I am applying anyway, the letter does not raise it.
* **No adjectives doing work that facts should do.** "Led a team of 5 designers across two time zones"
  beats "extensive leadership experience".
* `<ENTER YOUR OWN GUARDRAILS HERE — the phrases you never want written on your behalf>`

---

## Letter structure — four parts

1. **The opening.** One or two sentences placing me at the level the posting is asking for —
   scope, years, the kind of organisation. No preamble.
2. **Why them.** The specific thing about this company or role. This is the sentence that proves
   a human wrote it.
3. **The mapping block.** Three to six lines, each pairing one of their stated requirements with
   my matching evidence. **This is the part that actually gets read by AI.** Keep it scannable.
4. **The close.** One sentence. Add anything the posting genuinely raises — relocation, work
   authorisation, notice period — factually and without apology. Otherwise, stop.

---

## Language

* `<ENTER YOUR LANGUAGE RULE HERE — which countries or regions get which language>`
* Where a market is bilingual, judge per posting: match the language the posting is written in.
* **Write in the local convention, not a translation.** `<ENTER ANY CONVENTION NOTES HERE — date
  formats, honorifics, address block order, vocabulary that differs by region>`

---

## Deliverables — every letter, every time

* **PDF and TXT**, same filename stem. Some application forms take a paste, not an upload.
* **Saved to both letter folders** — `cover-letters-wip/` (your queue, you empty it as you
  apply) and `cover-letters-bak/` (archive, never edited, never emptied).
* **One page**, verified.

### Naming

`[Id]-[Country]-[lang]-[Company]-Cover-Letter.pdf`

**The `Id` is the tracker's Id column, never the spreadsheet row number.** Row numbers get
recycled when you delete rows; ids do not, and a collision overwrites an existing letter
silently.

`<ENTER YOUR OWN NAMING SCHEME HERE IF IT DIFFERS>`

---

## Batch mode

When a run produces several letters at once:

* Write them all, then report the list — company, role, filename, language.
* **Flag any letter where the mapping block was thin.** Fewer than three solid requirement
  matches usually means the screening was too generous, not that the letter needs padding.
* Do not pad a weak letter to fill the page. A short strong letter beats a full weak one.

---

## Before calling a letter done

- [ ] One page, verified — not assumed
- [ ] Company named, and something specific about them stated
- [ ] Every claim traceable to a source document
- [ ] No product names, no disqualifier language, no guardrail breaches
- [ ] PDF and TXT, both folders, correct Id in the filename
- [ ] Date is today's real date

---

## Hard-won notes

> Keep a running list here of the things that went wrong once, so they do not go wrong twice.
> This section is worth more than the rest of the file after a month of use.

* `<ENTER THE FIRST THING THAT BITES YOU HERE>`
