---
name: appointments
description: Manage appointments in the SendApp Agenda. Use when the user asks what is booked, looks for a free time, or wants to book, move or cancel a customer's appointment in SendApp.
---

# Appointments

Call `get_account` for the workspace timezone. State times in it, with the weekday and date, so that "Friday" is never ambiguous.

## See the agenda

Use `get_bookings` with `from` and `to`, or `search` for a customer's name, phone or booking code.

## Book

1. Call `get_booking_pages`. When a page fits the service, use `get_available_slots` and offer up to five times.
2. Collect the customer's name and a phone number or email. Look the customer up with `get_contacts` before asking the user.
3. Show the service, time, length and customer. After approval, call `book_appointment`. The customer receives the page's confirmation.

When there is no booking page, use `create_booking`. It does not check for conflicts the way a booking page does, so read `get_bookings` for that day first and point out any overlap. Automations and reminders set up in SendApp may message the customer.

## Move or cancel

Find the appointment with `get_bookings`. If more than one matches, ask which. Say who will be told about the change, then after approval call `reschedule_booking` or `cancel_booking`. Cancelling also removes the linked calendar event. To change a time, reschedule; do not cancel and book again.

Pass an `idempotency_key` on each change, and reuse it if you retry. Finish with the new state as SendApp returned it.
