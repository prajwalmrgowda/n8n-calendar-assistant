# Calendar Assistant (n8n)

An n8n workflow that emails you a short morning briefing. Every day at 6 AM, an AI agent reads that day's Google Calendar events, picks the two most important ones, explains why they matter, and sends it all as a formatted email through Gmail.

## How it works

| Step | n8n node | What it does |
|---|---|---|
| 1 | Schedule Trigger | Starts the workflow every day at 6 AM |
| 2 | AI Agent | Looks at each event's title, description and attendees to pick the top two |
| 3 | Groq Chat Model | The language model the agent uses |
| 4 | Google Calendar tool | Gets the events for the next 24 hours |
| 5 | Gmail tool | Sends the briefing email |

## Setting it up

1. In n8n, go to **Workflows → Import from file** and choose `Calendar Assistant.json`.
2. Add your own credentials for Groq, Google Calendar and Gmail.
3. In the Google Calendar node, choose your calendar. In the AI Agent prompt, change the email address to your own. Then activate the workflow.

No credentials are stored in this repository.
