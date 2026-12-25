---
name: send-email
description: Use when drafting or sending one transactional ThaiBulkSMS email, choosing its sender, or checking whether it was delivered or opened. Its send tool sends a real email to one address and spends credit.
---

`send_email` sends one HTML email to one address. It needs `mail_to` (an object
with `email` and an optional `name`), `subject` and `html`. The sender is
optional: without `sender_id` or `mail_from` the account's default sender is used
and the result reports it. `get_mail_options` lists the approved senders and
`get_my_credit` the email credit.

A request to draft an email is not a request to send it. Agree on the address,
subject and content first, and keep Thai text exactly as given. Attachments are
not supported.

Email to several people is a campaign to contact groups saved in the account: see
the campaigns skill.

`operation_id` is a new UUID for each intended email. Repeating a call with the
same one returns the first result and does not send twice. If the outcome is
unknown, `get_operation_status` with that `operation_id` shows what happened.

Accepted does not mean delivered. `get_delivery_status` with `channel` `email` and
the recipient or `message_id` reports delivery, opens and clicks.
