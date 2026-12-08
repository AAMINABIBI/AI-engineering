# AI Career & Scholarship Matcher (n8n)

An AI agent built with n8n that reads a candidate's resume, searches the web for matching jobs, internships or scholarships, scores each match, saves it to a Google Sheets tracker and emails a digest with application tips.

![Workflow canvas](workflow-canvas.png)

## What it does
1. A web form (built with Lovable) collects the resume text, opportunity type, target location, target role and email.
2. The form sends this data to an n8n **Webhook**.
3. An **AI Agent** (Google Gemini) reads the resume and uses tools to:
   - search the web for current listings (Tavily Search),
   - open each listing page to find the real deadline (Tavily Extract),
   - read the tracker to avoid duplicates (Google Sheets),
   - save new matches to the tracker (Google Sheets),
   - send an email digest (Gmail).
4. The agent replies to the web form with the matches.

Flow: Form -> Webhook -> AI Agent (Gemini + tools) -> Respond to Webhook

## Agent rules (set in the system prompt)
- Only the requested opportunity type and target location.
- Skip expired listings, using today's date passed into the prompt.
- Use only official employer or university pages, not aggregator sites.
- Whole-number match score with a minimum of 70%.
- Skip senior-level roles that do not fit the resume.
- No email is sent when there are no new matches.

## Tracker columns (Google Sheets)

| Location | Date Added | Type | Title | Organization | Deadline | Match Score | Status | Apply Link |
|---|---|---|---|---|---|---|---|---|

Status values: New, Applied, Interview, Rejected, Offer.

![Tracker sheet](tracker-sheet.png)

## Tech stack
n8n, Google Gemini, Tavily API, Google Sheets, Gmail, Lovable (frontend)

## Setup
1. Import `career-scholarship-matcher-workflow.json` into n8n.
2. Create these credentials in n8n:
   - Google Gemini API key
   - Google Sheets (OAuth2)
   - Gmail (OAuth2)
   - Header Auth for Tavily: name `Authorization`, value `Bearer <your Tavily key>`
3. Create a Google Sheet with the columns above and select it in the Google Sheets nodes.
4. Publish the workflow and send a POST request to the webhook with this JSON body: `type`, `location`, `role`, `email`, `resumeText`.

## Limitations
- Job pages often do not show a deadline, so many results show "Not specified".
- Results depend on web search quality and on the free API limits of Gemini and Tavily.
- The canvas also contains an experimental resume-ingestion branch (form, embeddings, vector store) that the current version does not need.

## Future work
- Daily deadline reminder email
- Cover letter generator for top matches
- Tracker dashboard in the web app
