---
name: send-sms
description: Use when preparing, scheduling or sending one ThaiBulkSMS SMS, choosing a sender or credit type, cancelling a scheduled SMS, or checking an SMS result. Its send tools send a real message to one phone number and spend credit.
---

## Before sending

Agree on the phone number, the message and, for a scheduled message, the date,
time and time zone. A request to write or improve a text is not a request to
send it. Keep Thai text exactly as given.

`send_sms` needs `recipient` (one phone number) and either `message` or
`template_id` with its `template_values`. `sender`, `sender_id` and `force`
(credit type: `standard` or `corporate`) are optional; without them the account's
defaults are used and the result reports both. `get_sms_options` lists the
approved senders, credit types and templates, and `get_my_credit` the balances.

A schedule is an RFC 3339 time with its offset, for example
`2027-01-15T09:00:00+07:00` for 09:00 in Bangkok.

## Without an SMS channel

If `send_sms` reports that the channel is not connected, one SMS can go out as a
campaign with the account sign-in alone: `list_my_sms_senders`, then
`preview_sms_campaign` with `recipient`, then `create_sms_campaign` with the
returned `preview_id`. The preview shows the cost and the remaining balance.

Several people are reached through contact groups: see the campaigns skill.

## After sending

`operation_id` is a new UUID for each intended message. Repeating a call with the
same one returns the first result and does not send twice.

| Result | Meaning |
| --- | --- |
| accepted | ThaiBulkSMS took the message. Delivery is separate: `get_delivery_status` with `channel` `sms` and the `message_id`, after about a minute |
| rejected | Nothing was sent. The result says why |
| rate limit reached | Nothing was sent. A later attempt needs a new `operation_id`, and a campaign a new preview |
| outcome unknown | It may have been sent. `get_operation_status` with the same `operation_id`, and `get_delivery_status`, show what happened. A new `operation_id` could send it twice |

A scheduled SMS is listed by `dashboard_list_scheduled_sms_api_messages` and
cancelled with `preview_dashboard_cancel_scheduled_sms_api_messages`, then
`dashboard_cancel_scheduled_sms_api_messages`.
