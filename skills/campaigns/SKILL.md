---
name: campaigns
description: Use when preparing, scheduling, sending or reviewing a ThaiBulkSMS SMS or email campaign to saved contact groups. Its submit tools send real messages to every member of the chosen groups and spend credit.
---

A campaign goes to contact groups already saved in the account, chosen by ID from
`dashboard_list_contact_groups`. Lists of numbers, lists of addresses and
recipient files are not accepted. People who are not in a group yet are added
first, with the dashboard skill.

## SMS campaign

1. `list_my_sms_senders` and `get_my_credit` show the approved senders and the
   balance for each credit type (`STANDARD` or `CORPORATE`).
2. `preview_sms_campaign` takes the name, credit type, sender, message,
   `contact_group_ids` and an optional `scheduled_delivery`. It returns the
   recipient count, the credits required and the balance left. Nothing is sent.
3. Show the user those figures. When they agree to send, `create_sms_campaign`
   with that `preview_id` sends at once, or at the scheduled time.

A preview lasts ten minutes and is used once. ThaiBulkSMS accepts one new SMS
campaign about every five seconds; after a rate limit, start from a new preview.

`list_sms_campaigns` shows campaigns that have started or finished.
`get_sms_campaign` reads a scheduled one by its `campaign_id`.
`dashboard_get_sms_campaign_insights` reports on a finished one.

## Email campaign

1. `create_email_campaign` makes a draft from a ready template
   (`list_email_templates`) and an approved sender (`list_email_senders`).
   `update_email_campaign` changes it. Nothing is sent.
2. `preview_dashboard_save_email_campaign_review_details`, then
   `dashboard_save_email_campaign_review_details`, save the contact groups together
   with the campaign's `id`, `campaignName`, `emailSubject`, `templateId`,
   `emailUserSenderId` and `senderEmail`. Each group in `recipients.audience` has
   its `audienceId`, `label` and `total` number of email contacts.
3. `get_email_campaign` returns the summary and `expected_revision`. Show the user
   the sender, subject, recipient count and time.
4. When they agree to send, `submit_email_campaign` with that `expected_revision`
   sends or schedules it. If the campaign changed meanwhile, read it again.

Accepted does not mean delivered, and processing can still fail: the state in
`get_email_campaign` then reads failed.
`dashboard_get_email_campaign_delivery_overview` and
`dashboard_list_email_campaign_recipient_results` report on a sent campaign.

## Cancelling

`dashboard_delete_sms_campaign` and `dashboard_delete_email_campaign`, each with
its preview tool, remove a scheduled campaign or a draft. A message already sent
cannot be recalled.
