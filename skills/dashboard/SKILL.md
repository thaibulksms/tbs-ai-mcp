---
name: dashboard
description: Use when reading ThaiBulkSMS reports, contacts, contact groups, templates or senders, or when creating or deleting contacts, managing contact groups, renaming or deleting email templates, or deleting campaigns. Its change tools can create, change or delete records in the account.
---

## Reading

`get_my_profile`, `get_my_credit`, `list_my_sms_senders`, `list_email_senders` and
`list_email_templates` answer the common questions. Other reads are named
`dashboard_get_...`, `dashboard_list_...` and `dashboard_check_...`. Dates are
`YYYY-MM-DD`. Contact and report results contain personal data: show only what the
question needs.

## Changing

Every `dashboard_` tool that changes something runs from a stored preview:

1. Call the matching `preview_dashboard_` tool, for example
   `preview_dashboard_create_contact_group`. It returns the stored request and a
   `preview_id`, and changes nothing.
2. Tell the user what will change. For a deletion, name the record: these tools
   cannot restore it.
3. When they agree, call `dashboard_create_contact_group` with that `preview_id`,
   `confirmed` set to true and a new UUID `operation_id`.

A preview lasts ten minutes and is used once. Repeating a call with the same
`operation_id` returns the first result. If the outcome is unknown,
`get_dashboard_action_status` shows it.

## Details that matter

- A new contact needs a phone number or an email address that no other contact
  has.
- `dashboard_remove_contact_group_member` takes the `audienceContactId` from
  `dashboard_list_contact_group_members`, not the contact's own ID. It keeps the
  contact.
- Editing a saved contact, importing or exporting files, registering sender names,
  API keys and account settings are done on the ThaiBulkSMS website.
