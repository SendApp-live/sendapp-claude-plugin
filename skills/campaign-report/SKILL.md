---
name: campaign-report
description: Explain the results of SendApp campaigns. Use when the user asks how a campaign performed, compares campaigns, wants delivery, read or reply rates, or asks why messages failed and what to do next.
---

# Campaign report

1. Find the campaign with `get_campaigns` (`search` for a name, or the newest completed one for "my last campaign"). For a period, use `get_campaign_performance`.
2. Call `get_campaign` for counts, rates and failure reasons. If the user asks who, use `get_campaign_recipients` with a `status`.
3. For sales, use `get_website_stats` when the workspace has SendApp Pixel.

## Reading the numbers

- Give counts together with rates, and say what each rate is a share of.
- "Read" is a minimum: customers can turn read receipts off.
- For email, "read" means opened, and some mail apps open messages automatically.
- With few recipients, or a campaign still running, say that the numbers are not conclusive.
- Compare with the workspace's own earlier campaigns on the same channel. Do not quote industry averages from memory.

## The report

Start with the result in one sentence. Then the key numbers, the main failure reasons in plain words with how many each, and one or two next steps that follow from the data.

This skill only reads. If the user wants to try the failed messages again, explain which failures can succeed on a second attempt: a number without WhatsApp or a contact who unsubscribed will fail again. `retry_failed_campaign` sends real messages, uses credits and replaces the recorded failure reasons, so state the number of recipients and get a clear yes first.
