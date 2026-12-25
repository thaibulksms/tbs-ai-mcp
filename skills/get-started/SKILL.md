---
name: get-started
description: Use when connecting ThaiBulkSMS to Claude, checking whether SMS, OTP or email is ready, or resolving a sign-in, permission or tool-list problem. Connecting sends nothing and changes no account record.
---

This plugin is made by 1Moby, operator of ThaiBulkSMS. It connects to
https://ai.thaibulksms.com/mcp/claude with account sign-in (OAuth). There is no
API key to enter, in chat or in settings.

`get_connection_status` shows whether the SMS, OTP and email channels are ready
for this sign-in. The user completes sign-in, CAPTCHA, two-step verification and
permission approval in the ThaiBulkSMS browser page. Passwords, tokens and
verification codes do not belong in the chat.
ไม่ต้องส่งรหัสผ่าน โทเค็น หรือรหัสยืนยันในแชต

## What the tools can do

- Read: profile, credit, prices, contacts, campaigns, reports, templates,
  senders and delivery status.
- Send and spend credit: `send_sms`, `request_otp` and `send_email` reach one
  recipient per call; `create_sms_campaign` and `submit_email_campaign` reach
  contact groups saved in the account.
- Create, change and delete: contact groups, their members and campaign drafts.
  Contacts can be created and deleted, email templates renamed and deleted, and
  scheduled SMS messages cancelled.

Each description ends with the tool's side effects. No tool accepts a list of
phone numbers, a list of addresses or a recipient file for a send.

## If something is not ready

| Problem | What helps |
| --- | --- |
| A channel is not connected | The account owner prepares it at https://ai.thaibulksms.com/connections/ai, or disconnects and reconnects ThaiBulkSMS |
| Permission denied | The account owner checks the user's permissions on the ThaiBulkSMS website. A permission that was not approved at sign-in needs a new connection |
| An old tool list | Disconnect and reconnect the connector |

Guide with examples and troubleshooting: https://ai.thaibulksms.com/en/claude
(ภาษาไทย: https://ai.thaibulksms.com/claude)
