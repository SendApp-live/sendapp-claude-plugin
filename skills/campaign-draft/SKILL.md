---
name: campaign-draft
description: Prepare a WhatsApp, SMS, RCS or email campaign in SendApp as a draft. Use when the user wants to message many contacts, promote an offer, invite or win back customers, choose an audience, or schedule a campaign.
---

# Campaign draft

The result of this skill is a draft. Launching is a separate step that the user asks for.

## 1. Agree on the goal

Establish the goal, audience, channel and timing. Ask only for what the request does not already say.

## 2. Choose the audience

- Look at `get_tags` and `get_segments` first, and reuse what exists.
- Use `search_contacts_advanced` to count and sample contacts that match a condition. To target that condition, save it with `create_segment` after telling the user.
- Report how many contacts match. Contacts who unsubscribed are left out by SendApp; leave them out of any manual list too.
- If the only match is every contact in the workspace, ask whether that is intended.

## 3. Choose the content

- **WhatsApp:** call `get_whatsapp_templates` with `status: "APPROVED"`, then `get_whatsapp_template` for its variables and media. If none fits, propose a text and, once the user approves it, submit it with `create_whatsapp_template`. Meta reviews it before it can be sent. Use MARKETING for promotions; an offer presented as UTILITY can be rejected.
- **SMS and RCS:** write a short text. Placeholders such as `{{first_name}}` are filled per contact.
- **Email:** choose a saved template with `get_email_templates`.

Write in the audience's language. Use only prices, dates and conditions the user gave you.

## 4. Save and review

Call `create_campaign_draft`, then `get_campaign` to read back what was saved. Show the name, channel, audience and count, the message as a customer will see it, the schedule with its timezone, and any daily limit.

## 5. Launch, only when asked

`launch_campaign` sends real messages and uses credits. Before calling it, repeat the recipient count, the message and the time, and get a clear yes for this campaign. "Prepare a campaign" is not approval to launch it. Afterwards, `get_campaign` shows progress and `pause_campaign` stops what has not been sent yet.
