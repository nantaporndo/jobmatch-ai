# JobMatch AI

An n8n workflow that finds new IT job postings every morning, scores how well each one matches my resume with an LLM, and emails me the top 10 ranked by match %.

## Why

Searching job boards by hand and comparing each job description against my resume took about an hour a day. This workflow does the search and the first-pass screening, so I only read a ranked summary.

## How it works

```
Schedule (07:00 daily)
  → Google Sheets: read the latest search settings (filled in through a Google Form)
  → Limit: keep only the newest settings row
  → Set: build the search query (position + city)
  → Google Docs: read the resume as plain text
  → HTTP Request: JSearch API (/search-v2)
  → Split Out (data.jobs) → Limit 10
  → Set: keep title, company, link, job description
  → LLM chain (Gemini + structured output): score 0–100, matched skills, missing skills, reason
  → Set: merge job fields with the AI result
  → Sort by score (descending)
  ├→ Google Sheets: append results (history)
  └→ Code: build an HTML table → Gmail: send the daily summary
```

**Design choice:** the LLM is used only where judgment is needed, which is reading a job description and comparing it with the resume. Query building, filtering, sorting and formatting are deterministic n8n nodes, so they are fast, free and reproducible.

**Changing the search:** submit the Google Form (position + location dropdown). The next run uses the newest response; no need to touch the workflow.

## Setup

1. Import `workflow/jobmatch-ai.json` into n8n.
2. Create these credentials and attach them to the matching nodes:
   - Google Sheets, Google Docs and Gmail (OAuth2)
   - Header Auth for JSearch: name `x-rapidapi-key`, value = your RapidAPI key
   - Google Gemini API key
3. Replace the placeholders:
   - `YOUR_GOOGLE_SHEET_ID` in both Google Sheets nodes
   - `YOUR_RESUME_DOC_ID` in the Google Docs node
   - `your-email@example.com` in the Gmail node
4. Prepare the Google Sheet:
   - `Form Responses 1`: linked to a Google Form with `Position` (short answer) and `Location` (dropdown, e.g. `Bangkok,Thailand`)
   - `Results`: header row `date | title | company | score | matched | missing | reason | link`
5. Set the workflow timezone to `Asia/Bangkok` and activate it.

## Limitations

- Niche roles (e.g. "AI Engineer") return few or no postings in Thailand through JSearch. Broader titles such as "web developer" work better; the LLM does the fine filtering.
- The `location` parameter must use the format that JSearch accepts (`Bangkok,Thailand`).
- The score is produced directly by the LLM, so it can vary between runs. Seniority mismatch is under-penalised (for example, a junior role can still score 85% for a senior candidate).
- The JSearch free tier has a monthly request cap; one run uses one request.

## Roadmap

- Deduplicate jobs already sent on previous days (check `link` in the `Results` sheet).
- Move the % calculation into a Code node: the LLM extracts structured requirements, and the score is computed with fixed weights.
- Cap the score when the role level differs from the candidate's level.
- Weekly summary of the most frequent missing skills, to plan what to learn next.

See `prompts/system-prompt.md` for the prompts and output schema.
