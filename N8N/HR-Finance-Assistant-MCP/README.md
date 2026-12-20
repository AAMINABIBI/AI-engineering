# HR & Finance Assistant (n8n + MCP + RAG)

An AI agent that handles interview scheduling, salary calculation and company policy questions through chat. An n8n **MCP Server** exposes the tools, a Gemini-powered agent in a second workflow (the **MCP Client**) decides which tool to call, and a **RAG** layer lets the agent answer policy questions from an approved PDF, with sources.

- **Live demo:** [aaminahrportal.ai.studio](https://aaminahrportal.ai.studio)
- **LinkedIn post:** [Project write-up](PASTE_YOUR_LINKEDIN_POST_URL_HERE)

> Prototype. The demo uses sample data and a fictional company policy document only.

## What this project demonstrates

| Requirement | Implementation |
|---|---|
| AI Agent | n8n AI Agent (Google Gemini) with session memory that chooses the right tool for each request |
| MCP integration | An MCP Server Trigger exposes 8 tools; the agent reaches them through an MCP Client tool |
| RAG | Policy PDF in Google Drive, split into sections with metadata, embedded with Gemini, stored in a vector store and retrieved through an MCP tool |

## How it works

```
Chat website -> Webhook -> AI Agent (Gemini + memory) -> MCP Client ---> MCP Server -> Tools
                                                                          |- Google Sheets (read / update interviews)
                                                                          |- Gmail (send interview emails)
                                                                          |- Google Calendar (create events)
                                                                          |- Salary calculator (code tool)
                                                                          |- Tavily (web search)
                                                                          '- search_hr_finance_policies (RAG)

RAG ingestion (run once, or when a policy changes):
Google Drive PDF -> Extract text -> Split into sections + metadata -> Gemini embeddings -> Vector store
```

## Files

| File | Role |
|---|---|
| `mcp-server-workflow.json` | MCP Server Trigger that exposes all tools, including the RAG retrieval tool |
| `mcp-client-workflow.json` | Webhook, AI Agent, Simple Memory and MCP Client, with the system prompt and RAG rules |
| `rag-ingestion-workflow.json` | Reads the policy PDF from Google Drive, creates embeddings and stores them |
| `HR_Finance_Policy_Handbook_2026.pdf` | Sample knowledge base (fictional company policies) |

## Tools

| Tool | What it does |
|---|---|
| `get_scheduled_interviews` | Reads the Interviews sheet |
| `send_interview_email` | Sends the interview email through Gmail |
| `create_calendar_event` | Creates the Google Calendar event |
| `mark_email_sent` | Sets Email Sent = Yes for an Interview ID |
| `mark_calendar_created` | Sets Calendar Event Created = Yes and stores the event ID |
| `calculate_salary` | Gross, absent deduction, tax, other deductions and net salary |
| `tavily_search` | Web search for current information such as tax rules |
| `search_hr_finance_policies` | RAG: searches the approved policy documents and returns text with title, section and version |

## RAG design

- **Knowledge base:** `HR_Finance_Policy_Handbook_2026.pdf` with 5 policies (leave, attendance, interview guidelines, payroll and deductions, expense reimbursement), stored in Google Drive.
- **Structured chunking:** a Code node splits the extracted text by section heading (23 sections) and attaches metadata to each one.

| Metadata field | Example |
|---|---|
| `doc_id` | `HR-POL-001` |
| `title` | Leave Policy 2026 |
| `department` | HR or Finance |
| `doc_type` | policy or guideline |
| `version` | 2026-v1 |
| `section` | 1.2 Casual leave |

- **Embeddings:** Google Gemini embedding model (the same model is used for ingestion and retrieval).
- **Vector store:** n8n Simple Vector Store (in memory) with memory key `hr_policies_2026`, retrieving the top 4 chunks. For production, replace this one node with Pinecone, Supabase (pgvector) or Qdrant.
- **Answer rules (in the agent system prompt):** answer only from the retrieved text, end with a Sources list (title, section, version), and say "not found" when the documents do not cover the question.

### RAG test questions

| Question | Expected answer |
|---|---|
| Casual leave kitni milti hain? | 10 days per year, Leave Policy section 1.2 |
| 3 baar late aane par kya hota hai? | Counted as a half-day absence, half-day salary deducted |
| Weekday overtime ka rate kya hai? | 1.5 times hourly basic salary |
| Expense claim ki deadline kya hai? | Within 30 days |
| Office parking ki policy kya hai? | Not found in approved documents (no invented answer) |

## Example prompts

- `INT-001 batao`
- `Salary calculate karo`
- `Schedule the interview for INT-001` (the agent shows a summary and asks for confirmation before sending anything)
- `Pakistan tax slabs 2026`
- `3 baar late aane par kya hota hai?`

The agent replies in the language you write in, English or Roman Urdu.

## Google Sheet format

Create a sheet named `Interviews` with these columns:

`Interview ID, Candidate Name, Candidate Email, Position, Department, Interview Date (YYYY-MM-DD), Start Time (HH:MM), End Time (HH:MM), Timezone, Interviewer, Interviewer Email, Mode, Meeting Link / Location, Status, Email Sent, Calendar Event Created, Calendar Event ID, Notes`

## Setup

1. **RAG ingestion first.** Upload `HR_Finance_Policy_Handbook_2026.pdf` to Google Drive. Import `rag-ingestion-workflow.json`, connect Google Drive and Google Gemini credentials, set the file ID in the Download node, and execute the workflow. Check that the Code node returns 23 items and the vector store node succeeds.
2. Import `mcp-server-workflow.json` and connect your credentials: Google Sheets, Gmail, Google Calendar, Google Gemini (for the embeddings node) and a Tavily header-auth credential (`Authorization: Bearer <key>`).
3. Replace the placeholders `YOUR_GOOGLE_SHEET_ID` and `YOUR_CALENDAR_EMAIL@gmail.com`. In the `search_hr_finance_policies` node select the memory key `hr_policies_2026`. Use the same embedding model as in the ingestion workflow. Activate the workflow and copy its production MCP URL.
4. Import `mcp-client-workflow.json`, connect a Google Gemini credential, and paste the MCP URL into the MCP Client node (`endpointUrl`).
5. Activate the workflow and send `POST` requests to the webhook URL with `{ "chatInput": "...", "sessionId": "..." }`. The reply is returned as `{ "output": "..." }`.

## Notes

- Credentials, sheet ID, calendar email, endpoints and instance ID are removed from the exported files.
- The MCP URL gives access to the tools directly, so keep it private.
- The Simple Vector Store lives in memory. After an n8n restart or a long idle time, run the ingestion workflow again.
- Confirmation before sending email is enforced only by the agent's system prompt. For a public app, add authentication and rate limiting, and restrict the allowed origins on the webhook.
- Salary tax uses a flat percentage entered by the user, so results are estimates. Check current FBR rates before real payroll.
- The policy PDF is a fictional sample; its numbers are not real company or legal rules.
