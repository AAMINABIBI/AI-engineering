# HR & Finance Assistant (n8n + MCP)

An AI agent that handles **interview scheduling** and **salary calculation** through chat. An n8n **MCP Server** exposes the tools, and a Gemini-powered agent in a second workflow (the **MCP Client**) decides which tool to call.

**Live demo:** [aaminahrportal.ai.studio](https://aaminahrportal.ai.studio/)
**LinkedIn post:** [Project write-up](https://www.linkedin.com/feed/update/urn:li:activity:7540098456044994560/)

> Prototype. The demo uses sample data only.

## How it works

```
Chat website → Webhook → AI Agent (Gemini + memory) → MCP Client ──► MCP Server → Tools
                                                                       ├─ Google Sheets (read / update interviews)
                                                                       ├─ Gmail (send interview emails)
                                                                       ├─ Google Calendar (create events)
                                                                       ├─ Salary calculator (code tool)
                                                                       └─ Tavily (web search)
```

| File | Role |
|---|---|
| `mcp-server-workflow.json` | MCP Server Trigger that exposes all tools |
| `mcp-client-workflow.json` | Webhook, AI Agent, Simple Memory and MCP Client that connects to the server |

## Tools

| Tool | What it does |
|---|---|
| `get_scheduled_interviews` | Reads the Interviews sheet |
| `send_interview_email` | Sends the interview email through Gmail |
| `create_calendar_event` | Creates the Google Calendar event |
| `mark_email_sent` | Sets `Email Sent = Yes` for an Interview ID |
| `mark_calendar_created` | Sets `Calendar Event Created = Yes` and stores the event ID |
| `calculate_salary` | Gross, absent deduction, tax, other deductions and net salary |
| `tavily_search` | Web search for current information such as tax rules |

## Example prompts

- `INT-001 batao`
- `Salary calculate karo`
- Schedule the interview for INT-001 (the agent shows a summary and asks for confirmation before sending anything)

The agent replies in the language you write in, English or Roman Urdu.

## Google Sheet format

Create a sheet named `Interviews` with these columns:

`Interview ID`, `Candidate Name`, `Candidate Email`, `Position`, `Department`, `Interview Date (YYYY-MM-DD)`, `Start Time (HH:MM)`, `End Time (HH:MM)`, `Timezone`, `Interviewer`, `Interviewer Email`, `Mode`, `Meeting Link / Location`, `Status`, `Email Sent`, `Calendar Event Created`, `Calendar Event ID`, `Notes`

## Setup

1. Import `mcp-server-workflow.json` into n8n and connect your credentials: Google Sheets, Gmail, Google Calendar and a Tavily header-auth credential (`Authorization: Bearer <key>`).
2. Replace the placeholders: `YOUR_GOOGLE_SHEET_ID` and `YOUR_CALENDAR_EMAIL@gmail.com`. Activate the workflow and copy its **production MCP URL**.
3. Import `mcp-client-workflow.json`, connect a Google Gemini credential, and paste the MCP URL into the **MCP Client** node (`endpointUrl`).
4. Activate the workflow and use the webhook URL with `{ "chatInput": "...", "sessionId": "..." }` as the POST body.

## Notes

- Credentials, sheet ID, endpoints and instance ID are removed from the exported files.
- The MCP URL gives access to the tools directly, so keep it private.
- Confirmation before sending email is enforced only by the agent's system prompt. For a public app, add rate limiting and restrict the allowed origins on the webhook.
- Salary tax uses a flat percentage entered by the user, so results are estimates.
