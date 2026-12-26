# ThaiBulkSMS

Use your existing [ThaiBulkSMS](https://www.thaibulksms.com) and ThaiBulkMail
account from Claude. The plugin adds six skills and connects to the hosted
ThaiBulkSMS server; there is nothing to run on your machine.

This plugin is made by 1Moby, operator of ThaiBulkSMS.

With it, Claude can:

- read SMS and email credit, contacts, campaigns, reports, templates and
  approved senders
- send one SMS or one OTP to one phone number, or one email to one address
- prepare, schedule and send SMS and email campaigns to contact groups already
  saved in your account
- create and delete contacts, manage contact groups and their members, create,
  edit and delete campaigns, rename and delete email templates, and cancel
  scheduled SMS messages
- tell you whether a message was delivered

Every message uses your own ThaiBulkSMS credit. Your account permissions decide
what Claude can see and do.

## How actions run

Whether Claude asks you before it calls a tool depends on your settings in Claude.
Keep approval on for tools that send, spend credit or delete, and check the
recipient, content, sender and time before you approve.

SMS campaigns, and the `dashboard_` tools that change data, run only from a
stored preview, which lasts ten minutes and is used once. Sends to one recipient,
the OTP link, and creating, editing or submitting an email campaign act as soon as
they are called.

The server does not accept a list of phone numbers or email addresses, or a
recipient file, for a send. To message several people, add them to a contact
group first, then send a campaign to that group.

## Install

Add ThaiBulkSMS from the [Claude directory](https://claude.ai/directory). In
Claude Code you can also install straight from this repository:

```
/plugin install thaibulksms --marketplace thaibulksms/tbs-ai-mcp
```

ThaiBulkSMS also works with other assistants, at a different address:
[https://ai.thaibulksms.com/en/agents](https://ai.thaibulksms.com/en/agents).

## Sign in

The first time a tool is used, your browser opens the ThaiBulkSMS sign-in page.
Sign in with your ThaiBulkSMS account and approve the permissions listed. Signing
in prepares the SMS, OTP and email channels you approve, and ThaiBulkSMS stores
the credentials they use in encrypted form. The plugin itself holds no password or
API key and does not ask for one in the chat. You can disconnect at any time in
Claude's connector settings.

## Skills

| Skill | Use it to |
| --- | --- |
| `get-started` | Connect an account and check that SMS, OTP and email are ready |
| `send-sms` | Send one SMS to one phone number and check its delivery. Sends and spends credit |
| `verify-otp` | Request a one-time password for one phone number and follow its verification. Sends and spends credit |
| `send-email` | Send one transactional email to one address. Sends and spends credit |
| `campaigns` | Prepare, schedule and send SMS and email campaigns to saved contact groups. Sends and spends credit |
| `dashboard` | Read reports, create or delete contacts, manage contact groups, and rename or delete email templates |

## Examples

- "How much SMS and email credit is left, and how did my last five SMS campaigns
  do?" Reads only.
- "Send an OTP to 08x-xxx-xxxx and give me the link where my customer enters it."
  Sends one OTP. The customer enters the code on a ThaiBulkSMS page, not in the
  chat.
- "Prepare an SMS to my VIP customers group for 10:00 tomorrow and tell me the
  cost first." Makes a preview, then schedules the campaign when you approve.

Setup, limits and troubleshooting: [https://ai.thaibulksms.com/en/claude](https://ai.thaibulksms.com/en/claude)

## What this server can do

The server this plugin connects to offers 93 tools. A tool marked **[SENDS]**, **[SPENDS CREDIT]**, **[SCHEDULES]** or **[DELETES]** has that effect on your ThaiBulkSMS account. A tool shown as prepared by a preview tool runs only from a preview that tool stored; the others act when they are called.

### Sends messages (SMS, email, OTP)

Each of these sends a real message to recipients. A direct send goes to exactly one phone number or address; a campaign goes to contact groups already saved in the account, and an SMS campaign can go to one phone number instead. (5 tools)

- `create_sms_campaign`: Send reviewed SMS campaign **[SENDS] [SPENDS CREDIT] [SCHEDULES]**
- `request_otp`: Send one OTP **[SENDS] [SPENDS CREDIT]**
- `send_email`: Send one email **[SENDS] [SPENDS CREDIT]**
- `send_sms`: Send one SMS **[SENDS] [SPENDS CREDIT] [SCHEDULES]**
- `submit_email_campaign`: Send or schedule email campaign **[SENDS] [SPENDS CREDIT] [SCHEDULES]**

### Schedules, publishes or cancels sends

These change what is queued to send. (1 tool)

- `dashboard_cancel_scheduled_sms_api_messages`: Cancel scheduled SMS API messages (prepared by `preview_dashboard_cancel_scheduled_sms_api_messages`) **[SCHEDULES] [DELETES]**

### Deletes records

These tools cannot restore a deleted record. (6 tools)

- `dashboard_delete_contact_group`: Delete contact group (prepared by `preview_dashboard_delete_contact_group`) **[DELETES]**
- `dashboard_delete_contact_profile`: Delete contact profile (prepared by `preview_dashboard_delete_contact_profile`) **[DELETES]**
- `dashboard_delete_email_campaign`: Delete email campaign (prepared by `preview_dashboard_delete_email_campaign`) **[DELETES]**
- `dashboard_delete_email_template`: Delete email template (prepared by `preview_dashboard_delete_email_template`) **[DELETES]**
- `dashboard_delete_sms_campaign`: Delete SMS campaign (prepared by `preview_dashboard_delete_sms_campaign`) **[DELETES]**
- `dashboard_remove_contact_group_member`: Remove contact group member (prepared by `preview_dashboard_remove_contact_group_member`) **[DELETES]**

### Creates or changes records

These create or edit saved account data such as contacts, groups, templates and campaign drafts. None of them sends a message. (10 tools)

- `create_email_campaign`: Create email campaign draft
- `dashboard_add_contacts_to_groups`: Add contacts to groups (prepared by `preview_dashboard_add_contacts_to_groups`)
- `dashboard_create_contact_group`: Create contact group (prepared by `preview_dashboard_create_contact_group`)
- `dashboard_create_contact_profile`: Create contact profile (prepared by `preview_dashboard_create_contact_profile`)
- `dashboard_duplicate_email_campaign`: Duplicate email campaign (prepared by `preview_dashboard_duplicate_email_campaign`)
- `dashboard_rename_email_template`: Rename email template (prepared by `preview_dashboard_rename_email_template`)
- `dashboard_save_email_campaign_review_details`: Save email campaign review details (prepared by `preview_dashboard_save_email_campaign_review_details`)
- `dashboard_update_contact_group`: Update contact group (prepared by `preview_dashboard_update_contact_group`)
- `open_otp_verification`: Open business OTP verification
- `update_email_campaign`: Update email campaign draft

### Prepares a preview

A preview stores a proposal for you to review. It changes nothing in the account and sends nothing. (1 tool)

- `preview_sms_campaign`: Preview SMS send or campaign

### Reads data

Read-only. Nothing is sent, changed or deleted. (56 tools)

- `dashboard_check_email_restricted_keywords`: Check email restricted keywords
- `dashboard_check_sms_message_keywords`: Check SMS message keywords
- `dashboard_get_account_message_unit_prices`: Get account message unit prices
- `dashboard_get_combined_email_performance`: Get combined email performance
- `dashboard_get_contact_group`: Get contact group
- `dashboard_get_contact_profile`: Get contact profile
- `dashboard_get_daily_email_performance`: Get daily email performance
- `dashboard_get_daily_email_send_totals`: Get daily email send totals
- `dashboard_get_email_campaign_delivery_overview`: Get email campaign delivery overview
- `dashboard_get_email_campaign_delivery_summary`: Get email campaign delivery summary
- `dashboard_get_email_campaign_engagement`: Get email campaign engagement
- `dashboard_get_email_recipient_link_clicks`: Get email recipient link clicks
- `dashboard_get_email_sender_domain`: Get email sender domain
- `dashboard_get_email_template_content`: Get email template content
- `dashboard_get_sms_api_usage_chart`: Get SMS API usage chart
- `dashboard_get_sms_api_usage_insights`: Get SMS API usage insights
- `dashboard_get_sms_campaign_delivery_funnel`: Get SMS campaign delivery funnel
- `dashboard_get_sms_campaign_insights`: Get SMS campaign insights
- `dashboard_get_sms_template`: Get SMS template
- `dashboard_get_summary_email_performance`: Get summary email performance
- `dashboard_list_blocked_phone_numbers`: List blocked phone numbers
- `dashboard_list_contact_fields`: List contact fields
- `dashboard_list_contact_group_members`: List contact group members
- `dashboard_list_contact_groups`: List contact groups
- `dashboard_list_contact_merge_tags`: List contact merge tags
- `dashboard_list_contact_profiles`: List contact profiles
- `dashboard_list_email_campaign_attachments`: List email campaign attachments
- `dashboard_list_email_campaign_recipient_results`: List email campaign recipient results
- `dashboard_list_email_campaign_variants`: List email campaign variants
- `dashboard_list_email_sender_domains`: List email sender domains
- `dashboard_list_email_senders_under_domain`: List email senders under domain
- `dashboard_list_email_suppressions`: List email suppressions
- `dashboard_list_email_unsubscribes`: List email unsubscribes
- `dashboard_list_programmatic_email_transactions`: List programmatic email transactions
- `dashboard_list_saved_message_templates`: List saved message templates
- `dashboard_list_scheduled_sms_api_messages`: List scheduled SMS API messages
- `dashboard_list_sms_templates`: List SMS templates
- `dashboard_list_top_email_campaign_recipients`: List top email campaign recipients
- `get_connection_profile`: Get connection profile
- `get_connection_status`: Check connection status
- `get_dashboard_action_status`: Get account change status
- `get_delivery_status`: Get delivery status
- `get_email_campaign`: Get email campaign summary
- `get_mail_options`: Get email sending options
- `get_my_credit`: Get credit balances
- `get_my_profile`: Get signed-in profile
- `get_operation_status`: Get operation status
- `get_otp_options`: Get OTP sending options
- `get_otp_verification_status`: Get business OTP verification status
- `get_sms_campaign`: Get scheduled SMS campaign
- `get_sms_options`: Get SMS sending options
- `list_email_campaigns`: List email campaign summaries
- `list_email_senders`: List email senders
- `list_email_templates`: List ready email templates
- `list_my_sms_senders`: List account SMS senders
- `list_sms_campaigns`: List SMS campaigns

## What the plugin connects to

The plugin declares one remote MCP server, `https://ai.thaibulksms.com/mcp/claude`, operated by
1Moby for ThaiBulkSMS. Requests go only to that server, over HTTPS, signed in with OAuth.
The plugin runs no code on your machine: it has no hooks, scripts or local
servers, and it reads no files or environment variables.

What you ask Claude to send or save (recipients, message text, email content,
contacts) goes to ThaiBulkSMS to carry out the request. Results can include the
phone numbers and email addresses of your contacts. See the
[privacy notice](https://ai.thaibulksms.com/en/privacy).

## Security

If you find a security problem in the plugin or the service, please report it
privately through [ThaiBulkSMS support](https://www.thaibulksms.com/contact-us/) rather than a public issue.

## Links

- Guide: https://ai.thaibulksms.com/en/claude
- Privacy: https://ai.thaibulksms.com/en/privacy
- Terms: https://ai.thaibulksms.com/en/terms
- Support: https://www.thaibulksms.com/contact-us/

## License

The files in this repository are released under the [MIT License](LICENSE).
The ThaiBulkSMS service they connect to is a separate commercial service,
covered by its own [terms](https://ai.thaibulksms.com/en/terms); its source code is not part of this
repository.
