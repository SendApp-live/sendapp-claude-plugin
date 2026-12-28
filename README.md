# SendApp for Claude

SendApp is a WhatsApp-first customer messaging platform with AI assistants for small and mid-sized businesses. This plugin connects your SendApp workspace to Claude, so you can work on conversations, campaigns, appointments and orders by asking for what you need.

## What you can ask

- "Give me my SendApp brief for today."
- "Show my unread WhatsApp conversations and draft the replies."
- "Prepare a WhatsApp campaign for my VIP customers. Don't send it yet."
- "How did my last campaign perform, and why did some messages fail?"
- "What appointments do I have this week? Move Anna's to Friday at 5 pm."
- "Test my AI assistant on the ten questions customers ask most."

## Skills

| Skill | What it does |
| - | - |
| `daily-brief` | Sums up conversations to answer, appointments, orders and campaigns for the day |
| `inbox-triage` | Sorts the conversations waiting for a reply and drafts the answers |
| `campaign-draft` | Turns a goal into a campaign draft: audience, approved template, schedule |
| `campaign-report` | Explains campaign results and the reasons for failed messages |
| `appointments` | Finds free times and books, moves or cancels appointments |
| `train-assistant` | Tests the AI assistant, finds what it cannot answer and teaches it |

## Before you start

You need a SendApp account with an active plan. WhatsApp features need a WhatsApp Business number connected in SendApp. When you connect, SendApp opens its sign-in page and you choose **read only** or **read and act** access. You never paste a password or an API key into Claude.

## Actions on real customers

Sending a message, launching a campaign, or changing an appointment has an immediate effect on real people, and some actions use message or AI credits. The skills in this plugin show you what is about to happen and wait for your approval first. Campaigns are saved as drafts until you ask to launch them.

## Data

- The plugin contains only text instructions and the address of the SendApp server. It runs no code on your computer, has no hooks, and stores nothing.
- Claude talks to one service, `https://app.sendapp.ai`, operated by Everysoft s.r.l.s. It sends the parameters of the action you asked for and receives the matching data from your own workspace, which can include customer names, phone numbers, email addresses and messages.
- Messages you approve are delivered by SendApp through the channel you chose, such as WhatsApp or SMS.
- The plugin does not read Claude's memory, chat history or your files.
- To disconnect, open SendApp **Settings → Connected AI assistants**, or remove the connector in Claude.

[Privacy policy](https://app.sendapp.ai/privacy-policy) · [Terms](https://sendapp.live/en/terms/)

## Troubleshooting

- **Claude asks you to connect again:** the access was revoked or has expired. Connect SendApp again and sign in.
- **An action is refused on a read-only connection:** disconnect, connect again and choose read and act access.
- **A WhatsApp message is refused outside 24 hours:** WhatsApp allows free text only within 24 hours of the customer's last message. Use an approved template instead.
- **A feature is not available:** it may not be included in your SendApp plan.

[Documentation](https://app.sendapp.ai/docs/integrazioni/sendapp-mcp) · [Support](https://sendapp.live/en/contact/)
