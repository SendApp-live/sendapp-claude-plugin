---
name: daily-brief
description: Summarize the day in a SendApp workspace. Use when the user asks for a SendApp brief, what happened in their business messaging, what needs attention today, or what is coming up across conversations, appointments, orders and campaigns.
---

# Daily brief

Read-only: this skill sends and changes nothing.

1. Call `get_account` for the workspace timezone and enabled features, and `get_tokens` for the accounts. With several accounts, cover all of them and name the account on each item.
2. Collect, skipping areas the workspace does not use:
   - `get_conversations` with `unread_only: true`, and again with `support_request: "requested"`
   - `get_bookings` from today to tomorrow
   - `get_orders` with `days: 1`
   - `get_campaigns` with `status: "running"`, then `"paused"`
   - `get_upcoming_events` with `days: 2`
   - `get_ai_status`, to notice an assistant that is off or blocked
3. Write the brief in the user's language, at most one screen:
   - **Needs you now:** customers who asked for a person, then the longest-waiting unread conversations, then anything blocked
   - **Today:** appointments in time order, in the workspace timezone
   - **Orders and campaigns:** one line each, with numbers
   - **Next step:** one suggestion

Report only what the tools return. When an area returns an error or is not in the plan, say so in a few words instead of guessing. When lists have more pages, give the total rather than implying you showed everything. Account tokens are internal identifiers: use account names in the reply.
