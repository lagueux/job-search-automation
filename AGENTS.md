# job-search-automation — Agent Guide

## Purpose & Architecture
- Public standalone template repository for automating daily job-search screening and cover-letter drafting with an AI assistant.
- Contains **no application code** — only reusable prompt templates, companion PDF exports, a cover-letter Word template, and an Excel job-search tracker template:
  - `README.md` — setup guide and usage overview.
  - `GetJobs-Prompt-Template.md` & `GetJobs-Prompt-Template.pdf` — RACE-structured daily job-screening prompt template (`C1`–`C11` criteria, dedupe, `Tracker` / `Rejected` logging, and folder conventions).
  - `Cover-Letters-Prompt-Template.md` & `Cover-Letters-Prompt-Template.pdf` — cover-letter writing rules, guardrails, naming conventions, and pre-send checklist.
  - `Cover-Letter_TEMPLATE.docx` — Word cover-letter shell with bracketed slots.
  - `Job-Search_Tracker_Template.xlsx` — empty Excel tracker workbook (`Tracker`, `Rejected`, and `Data` tabs with wired dropdowns).

## Commands (Deterministic Verification)
- Setup: None required (no code, package manager, build system, or runtime dependencies).
- Build / Test: No automated build or CI workflows are configured.
- Preflight checks:
  - Verify all template files remain generic (no personal resume data, real applications, emails, credentials, or local machine paths).
  - Verify Markdown prompt templates (`GetJobs-Prompt-Template.md`, `Cover-Letters-Prompt-Template.md`) stay aligned with their companion PDFs (`GetJobs-Prompt-Template.pdf`, `Cover-Letters-Prompt-Template.pdf`) and `README.md`.
  - Validate `orca.yaml` syntax if modified:
    ```sh
    ruby -ryaml -e 'YAML.safe_load_file("orca.yaml")'
    ```

## Hard Invariants (Never Violate)
- **No AI attribution lines** anywhere — commits, PR titles, PR bodies, code, or docs (no co-author trailers or tool-generation notices).
- **Squash-merge only** into `main`.
- **Red -> Green regression test on bug fixes** — if a bug fix touches executable scripts or verifiable template logic, add or run a failing reproduction check before fixing and confirm it passes afterward.
- **Never commit secrets** — this is a public repository. Never commit credentials, tokens, personal machine paths, or internal host details.
- **Never run `git clean -x` or `git clean -X`**.
- **Templates only — zero personal data** — never commit personal resumes, context briefs, filled-in trackers, real cover letters, or private job-alert content; keep user-specific fields as `<ENTER … HERE>` placeholders.
- **Preserve template workbook integrity** — `Job-Search_Tracker_Template.xlsx` carries `Tracker`, `Rejected`, and `Data` tabs with wired data-validation dropdowns; never overwrite it with tools that strip validations or formatting.
- **Keep Markdown and PDF template pairs in sync** — when editing either `.md` prompt template, verify or update its companion `.pdf` export.
