# Unread Email Summariser (n8n AI Agent for Gmail)

Week 4 Day 1 assignment. An n8n workflow that picks up my latest 5 unread Gmail emails, asks an AI model to describe each one in a single line, and emails all five summaries back to me as one message.

**Tools:** n8n (Docker, self-hosted), Gmail (Google Cloud OAuth), Google Gemini chat model (`gemini-flash-lite-latest`)

## Workflow
`Manual Trigger → Gmail (Get Many, Unread, Limit 5, Simplify) → AI Agent + Gemini Chat Model → Aggregate (field: output) → Gmail (Send)`

![Workflow canvas](screenshots/workflow-canvas.png)

## Key settings
- **Gmail Get Many:** Return All off, Limit 5, Simplify on, Filter Read Status = Unread
- **AI Agent prompt** (Source for Prompt = Define below):
  ```
  Write ONE line (20 words maximum) describing this email.
  No greeting, no heading, no extra text.
  From: {{ $json.From }}    Subject: {{ $json.Subject }}
  Preview: {{ $json.snippet }}
  ```
  With Simplify on, n8n returns `From` and `Subject` with a capital letter, so the prompt uses those names.
- **Aggregate:** Individual Fields, input field `output` (where the AI Agent writes its answer)
- **Gmail Send:** to my own address, Email Type Text, n8n attribution off, message `{{ $json.output.join('\n\n') }}`

## Think it through
- **Where do 5 items become 1?** In the Aggregate node. Without it, Gmail Send would run 5 times and send 5 emails.
- **What does the AI need?** Only the sender, subject and snippet (preview), not the whole body. That keeps it fast and saves tokens.

## Result
![Summary email](screenshots/summary-email.png)

## Demo video
[Watch the 44-second walkthrough](video/Unread-Email-Summariser.mp4). It is a silent walkthrough made from the screenshots, not a live screen recording.

## Import it
n8n → Workflows → Import from File → `Unread Email Summariser.json`. Then connect your own Gmail OAuth2 and Gemini credentials, and change the **To** address in the Send node (`your-email@gmail.com` is a placeholder).

No API keys or secrets are in the JSON; n8n keeps them in its credentials.
