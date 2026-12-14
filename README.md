# ThaiBulkSMS

Send SMS, one-time passwords and email from your assistant with your existing
[ThaiBulkSMS](https://www.thaibulksms.com) and ThaiBulkMail account. The plugin
adds seven skills and connects to the hosted ThaiBulkSMS server; there is
nothing to run on your machine.

This plugin is made by 1Moby, operator of ThaiBulkSMS.

With it, your assistant can:

- check SMS and email credit, and list approved senders and templates
- send one SMS to one phone number, or request an OTP for one phone number
- send one transactional email to one address
- prepare, schedule and follow up SMS and email campaigns to contact groups
  already saved in your account
- create, change and delete contacts, groups, templates and other account
  records, and change account settings your sign-in is allowed to use
- tell you whether a message was delivered

Every send shows the recipient or contact groups, content, sender and cost
first and waits for your approval. Messages use your own credit, and your
account permissions decide what the assistant can see and do.

The server does not accept a list of phone numbers or email addresses, or a
recipient file, for a send. To message several people, save them as a contact
group first (importing contacts is a separate step you confirm), then send a
campaign to that group.

## Install

**Claude (claude.ai, Cowork, Claude Code):** add ThaiBulkSMS from the
[directory](https://claude.ai/directory). In Claude Code you can also install
straight from this repository:

```
/plugin install thaibulksms --marketplace thaibulksms/tbs-ai-mcp
```

**ChatGPT and Codex:** add ThaiBulkSMS from the
[plugin directory](https://chatgpt.com/plugins/).

**Any other MCP client:** add `https://ai.thaibulksms.com/mcp` as a remote (Streamable HTTP)
server. Setup for each client is at [https://ai.thaibulksms.com/agents](https://ai.thaibulksms.com/agents).

## Sign in

The first time a tool is used, your browser opens the ThaiBulkSMS sign-in page.
Sign in with your ThaiBulkSMS account and approve the permissions listed. The
plugin holds no password or API key, and you should never paste one into a
chat. The connection stays signed in while you use it and ends after seven days
without use. You can disconnect at any time from your assistant's connector
settings.

## Skills

| Skill | Use it to |
| --- | --- |
| `get-started` | Connect an account and choose the SMS, OTP and email channels to use |
| `send-sms` | Send one SMS to one phone number and check its delivery. Sends and spends credit |
| `verify-otp` | Request a one-time password for one phone number and follow its verification. Sends and spends credit |
| `send-email` | Send one transactional email to one address. Sends and spends credit |
| `campaigns` | Prepare, review and schedule SMS and email campaigns to saved contact groups. Sends and spends credit |
| `dashboard` | Read reports, and create, change or delete account records and settings |
| `dashboard-files` | Import contact files and download exports. Sends nothing |

## What this server can do

The hosted server offers the tools below. A tool marked **[SENDS]**, **[SPENDS CREDIT]**, **[SCHEDULES]**, **[DELETES]** or **[CHANGES SETTINGS]** has that effect on your ThaiBulkSMS account; every other tool reads data, prepares a preview or opens the account website. Every change to account data is prepared with its preview tool first and runs only after you confirm it.

### Sends messages (SMS, email, OTP, LINE)

Each of these sends a real message to recipients. A direct send goes to exactly one phone number or address; a campaign goes only to contact groups already saved in the account. (11 tools)

- `create_sms_campaign`: Send reviewed SMS campaign **[SENDS] [SPENDS CREDIT] [SCHEDULES]**
- `dashboard_publish_automation_workflow`: Publish automation workflow (prepared by `preview_dashboard_publish_automation_workflow`) **[SENDS] [SCHEDULES]**
- `dashboard_publish_line_notification_campaign`: Publish LINE notification campaign (prepared by `preview_dashboard_publish_line_notification_campaign`) **[SENDS] [SPENDS CREDIT] [SCHEDULES]**
- `dashboard_refresh_email_sender_verifications`: Refresh email sender verifications (prepared by `preview_dashboard_refresh_email_sender_verifications`) **[SENDS] [CHANGES SETTINGS]**
- `dashboard_request_email_sender_verification`: Request email sender verification (prepared by `preview_dashboard_request_email_sender_verification`) **[SENDS] [CHANGES SETTINGS]**
- `dashboard_start_automation_workflow`: Start automation workflow (prepared by `preview_dashboard_start_automation_workflow`) **[SENDS]**
- `dashboard_submit_reviewed_email_campaign`: Submit reviewed email campaign (prepared by `preview_dashboard_submit_reviewed_email_campaign`) **[SENDS] [SPENDS CREDIT] [SCHEDULES]**
- `request_otp`: Send one OTP **[SENDS] [SPENDS CREDIT]**
- `send_email`: Send one email **[SENDS] [SPENDS CREDIT]**
- `send_sms`: Send one SMS **[SENDS] [SPENDS CREDIT] [SCHEDULES]**
- `submit_email_campaign`: Send or schedule email campaign **[SENDS] [SPENDS CREDIT] [SCHEDULES]**

### Spends or moves account credit

These change a credit balance without sending a message. (2 tools)

- `dashboard_redeem_email_bonus_credit_bundle`: Redeem email bonus credit bundle (prepared by `preview_dashboard_redeem_email_bonus_credit_bundle`) **[SPENDS CREDIT]**
- `dashboard_transfer_account_credits`: Transfer account credits (prepared by `preview_dashboard_transfer_account_credits`) **[SPENDS CREDIT]**

### Schedules, publishes or cancels sends

These change what is queued to send. (2 tools)

- `dashboard_cancel_legacy_scheduled_sms`: Cancel legacy scheduled SMS (prepared by `preview_dashboard_cancel_legacy_scheduled_sms`) **[SCHEDULES] [DELETES]**
- `dashboard_cancel_scheduled_sms_api_messages`: Cancel scheduled SMS API messages (prepared by `preview_dashboard_cancel_scheduled_sms_api_messages`) **[SCHEDULES] [DELETES]**

### Deletes records

Deletions are permanent. (32 tools)

- `dashboard_delete_account_ip_allowlist_entry`: Delete account IP allowlist entry (prepared by `preview_dashboard_delete_account_ip_allowlist_entry`) **[DELETES] [CHANGES SETTINGS]**
- `dashboard_delete_contact_field`: Delete contact field (prepared by `preview_dashboard_delete_contact_field`) **[DELETES]**
- `dashboard_delete_contact_group`: Delete contact group (prepared by `preview_dashboard_delete_contact_group`) **[DELETES]**
- `dashboard_delete_contact_groups`: Delete contact groups (prepared by `preview_dashboard_delete_contact_groups`) **[DELETES]**
- `dashboard_delete_contact_profile`: Delete contact profile (prepared by `preview_dashboard_delete_contact_profile`) **[DELETES]**
- `dashboard_delete_email_campaign_variants`: Delete email campaign variants (prepared by `preview_dashboard_delete_email_campaign_variants`) **[DELETES]**
- `dashboard_delete_email_campaign`: Delete email campaign (prepared by `preview_dashboard_delete_email_campaign`) **[DELETES]**
- `dashboard_delete_email_sender_domain`: Delete email sender domain (prepared by `preview_dashboard_delete_email_sender_domain`) **[DELETES] [CHANGES SETTINGS]**
- `dashboard_delete_email_sender_under_domain`: Delete email sender under domain (prepared by `preview_dashboard_delete_email_sender_under_domain`) **[DELETES] [CHANGES SETTINGS]**
- `dashboard_delete_email_sender_verification`: Delete email sender verification (prepared by `preview_dashboard_delete_email_sender_verification`) **[DELETES] [CHANGES SETTINGS]**
- `dashboard_delete_email_template`: Delete email template (prepared by `preview_dashboard_delete_email_template`) **[DELETES]**
- `dashboard_delete_email_verification_config`: Delete email verification config (prepared by `preview_dashboard_delete_email_verification_config`) **[DELETES] [CHANGES SETTINGS]**
- `dashboard_delete_incoming_sms_app`: Delete incoming SMS app (prepared by `preview_dashboard_delete_incoming_sms_app`) **[DELETES] [CHANGES SETTINGS]**
- `dashboard_delete_incoming_sms_campaign`: Delete incoming SMS campaign (prepared by `preview_dashboard_delete_incoming_sms_campaign`) **[DELETES] [CHANGES SETTINGS]**
- `dashboard_delete_line_campaign_webhook`: Delete LINE campaign webhook (prepared by `preview_dashboard_delete_line_campaign_webhook`) **[DELETES] [CHANGES SETTINGS]**
- `dashboard_delete_line_notification_campaign`: Delete LINE notification campaign (prepared by `preview_dashboard_delete_line_notification_campaign`) **[DELETES]**
- `dashboard_delete_line_notification_content`: Delete LINE notification content (prepared by `preview_dashboard_delete_line_notification_content`) **[DELETES]**
- `dashboard_delete_phonebook_group`: Delete phonebook group (prepared by `preview_dashboard_delete_phonebook_group`) **[DELETES]**
- `dashboard_delete_sms_campaign`: Delete SMS campaign (prepared by `preview_dashboard_delete_sms_campaign`) **[DELETES]**
- `dashboard_delete_sms_sender_application`: Delete SMS sender application (prepared by `preview_dashboard_delete_sms_sender_application`) **[DELETES] [CHANGES SETTINGS]**
- `dashboard_delete_sms_template`: Delete SMS template (prepared by `preview_dashboard_delete_sms_template`) **[DELETES]**
- `dashboard_delete_subaccount`: Delete subaccount (prepared by `preview_dashboard_delete_subaccount`) **[DELETES] [CHANGES SETTINGS]**
- `dashboard_disconnect_line_official_account`: Disconnect LINE official account (prepared by `preview_dashboard_disconnect_line_official_account`) **[DELETES] [CHANGES SETTINGS]**
- `dashboard_remove_blocked_phone_number`: Remove blocked phone number (prepared by `preview_dashboard_remove_blocked_phone_number`) **[DELETES]**
- `dashboard_remove_blocked_phone_numbers`: Remove blocked phone numbers (prepared by `preview_dashboard_remove_blocked_phone_numbers`) **[DELETES]**
- `dashboard_remove_contact_group_member`: Remove contact group member (prepared by `preview_dashboard_remove_contact_group_member`) **[DELETES]**
- `dashboard_remove_contact_group_members`: Remove contact group members (prepared by `preview_dashboard_remove_contact_group_members`) **[DELETES]**
- `dashboard_remove_email_campaign_attachment`: Remove email campaign attachment (prepared by `preview_dashboard_remove_email_campaign_attachment`) **[DELETES]**
- `dashboard_remove_saved_message_template`: Remove saved message template (prepared by `preview_dashboard_remove_saved_message_template`) **[DELETES]**
- `recreate_ai_key`: Recreate AI key **[DELETES] [CHANGES SETTINGS]**
- `replace_managed_connection`: Replace managed channel connection **[DELETES] [CHANGES SETTINGS]**
- `revoke_ai_key`: Revoke AI key **[DELETES] [CHANGES SETTINGS]**

### Changes account settings, senders or access

These change how the account, its senders or its connections are set up. (32 tools)

- `create_ai_connection`: Create AI connection **[CHANGES SETTINGS]**
- `create_managed_connection`: Create managed channel connection **[CHANGES SETTINGS]**
- `dashboard_add_account_ip_allowlist_entry`: Add account IP allowlist entry (prepared by `preview_dashboard_add_account_ip_allowlist_entry`) **[CHANGES SETTINGS]**
- `dashboard_add_email_sender_to_subaccount`: Add email sender to subaccount (prepared by `preview_dashboard_add_email_sender_to_subaccount`) **[CHANGES SETTINGS]**
- `dashboard_add_email_senders_under_domain`: Add email senders under domain (prepared by `preview_dashboard_add_email_senders_under_domain`) **[CHANGES SETTINGS]**
- `dashboard_assign_sms_sender_to_subaccount`: Assign SMS sender to subaccount (prepared by `preview_dashboard_assign_sms_sender_to_subaccount`) **[CHANGES SETTINGS]**
- `dashboard_change_subaccount_email`: Change subaccount email (prepared by `preview_dashboard_change_subaccount_email`) **[CHANGES SETTINGS]**
- `dashboard_change_subaccount_username`: Change subaccount username (prepared by `preview_dashboard_change_subaccount_username`) **[CHANGES SETTINGS]**
- `dashboard_create_default_email_sender`: Create default email sender (prepared by `preview_dashboard_create_default_email_sender`) **[CHANGES SETTINGS]**
- `dashboard_create_email_verification_config`: Create email verification config (prepared by `preview_dashboard_create_email_verification_config`) **[CHANGES SETTINGS]**
- `dashboard_create_incoming_sms_app`: Create incoming SMS app (prepared by `preview_dashboard_create_incoming_sms_app`) **[CHANGES SETTINGS]**
- `dashboard_pause_bounce_blocked_email_senders`: Pause bounce blocked email senders (prepared by `preview_dashboard_pause_bounce_blocked_email_senders`) **[CHANGES SETTINGS]**
- `dashboard_refresh_email_domain_verification`: Refresh email domain verification (prepared by `preview_dashboard_refresh_email_domain_verification`) **[CHANGES SETTINGS]**
- `dashboard_register_sms_sender_link`: Register SMS sender link (prepared by `preview_dashboard_register_sms_sender_link`) **[CHANGES SETTINGS]**
- `dashboard_remove_email_sender_from_subaccount`: Remove email sender from subaccount (prepared by `preview_dashboard_remove_email_sender_from_subaccount`) **[CHANGES SETTINGS]**
- `dashboard_remove_sms_sender_from_subaccount`: Remove SMS sender from subaccount (prepared by `preview_dashboard_remove_sms_sender_from_subaccount`) **[CHANGES SETTINGS]**
- `dashboard_request_email_sender_domain`: Request email sender domain (prepared by `preview_dashboard_request_email_sender_domain`) **[CHANGES SETTINGS]**
- `dashboard_restart_email_domain_verification`: Restart email domain verification (prepared by `preview_dashboard_restart_email_domain_verification`) **[CHANGES SETTINGS]**
- `dashboard_save_account_onboarding_status`: Save account onboarding status (prepared by `preview_dashboard_save_account_onboarding_status`) **[CHANGES SETTINGS]**
- `dashboard_set_account_login_email_alerts`: Set account login email alerts (prepared by `preview_dashboard_set_account_login_email_alerts`) **[CHANGES SETTINGS]**
- `dashboard_set_email_verification_config_status`: Set email verification config status (prepared by `preview_dashboard_set_email_verification_config_status`) **[CHANGES SETTINGS]**
- `dashboard_set_subaccount_login_email_alerts`: Set subaccount login email alerts (prepared by `preview_dashboard_set_subaccount_login_email_alerts`) **[CHANGES SETTINGS]**
- `dashboard_submit_business_identity_documents`: Submit business identity documents (prepared by `preview_dashboard_submit_business_identity_documents`) **[CHANGES SETTINGS]**
- `dashboard_submit_sms_sender_application`: Submit SMS sender application (prepared by `preview_dashboard_submit_sms_sender_application`) **[CHANGES SETTINGS]**
- `dashboard_test_line_official_account_webhook`: Test LINE official account webhook (prepared by `preview_dashboard_test_line_official_account_webhook`) **[CHANGES SETTINGS]**
- `dashboard_update_account_consent_preferences`: Update account consent preferences (prepared by `preview_dashboard_update_account_consent_preferences`) **[CHANGES SETTINGS]**
- `dashboard_update_email_sender_under_domain`: Update email sender under domain (prepared by `preview_dashboard_update_email_sender_under_domain`) **[CHANGES SETTINGS]**
- `dashboard_update_email_verification_config`: Update email verification config (prepared by `preview_dashboard_update_email_verification_config`) **[CHANGES SETTINGS]**
- `dashboard_update_incoming_sms_app`: Update incoming SMS app (prepared by `preview_dashboard_update_incoming_sms_app`) **[CHANGES SETTINGS]**
- `dashboard_update_subaccount_note`: Update subaccount note (prepared by `preview_dashboard_update_subaccount_note`) **[CHANGES SETTINGS]**
- `select_channel_connection`: Select channel connection **[CHANGES SETTINGS]**
- `update_ai_connection`: Update AI connection **[CHANGES SETTINGS]**

### Creates or changes records

These create or edit saved account data such as contacts, groups, templates and campaign drafts. None of them sends a message. (34 tools)

- `create_email_campaign`: Create email campaign draft
- `dashboard_add_contacts_to_groups`: Add contacts to groups (prepared by `preview_dashboard_add_contacts_to_groups`)
- `dashboard_add_email_campaign_attachments`: Add email campaign attachments (prepared by `preview_dashboard_add_email_campaign_attachments`)
- `dashboard_add_saved_message_template`: Add saved message template (prepared by `preview_dashboard_add_saved_message_template`)
- `dashboard_archive_automation_workflow`: Archive automation workflow (prepared by `preview_dashboard_archive_automation_workflow`)
- `dashboard_cancel_automation_run`: Cancel automation run (prepared by `preview_dashboard_cancel_automation_run`)
- `dashboard_copy_campaign_recipients_to_group`: Copy campaign recipients to group (prepared by `preview_dashboard_copy_campaign_recipients_to_group`)
- `dashboard_create_automation_workflow`: Create automation workflow (prepared by `preview_dashboard_create_automation_workflow`)
- `dashboard_create_contact_field`: Create contact field (prepared by `preview_dashboard_create_contact_field`)
- `dashboard_create_contact_group`: Create contact group (prepared by `preview_dashboard_create_contact_group`)
- `dashboard_create_contact_profile`: Create contact profile (prepared by `preview_dashboard_create_contact_profile`)
- `dashboard_create_line_notification_campaign`: Create LINE notification campaign (prepared by `preview_dashboard_create_line_notification_campaign`)
- `dashboard_create_phonebook_custom_field`: Create phonebook custom field (prepared by `preview_dashboard_create_phonebook_custom_field`)
- `dashboard_create_phonebook_group`: Create phonebook group (prepared by `preview_dashboard_create_phonebook_group`)
- `dashboard_duplicate_email_campaign`: Duplicate email campaign (prepared by `preview_dashboard_duplicate_email_campaign`)
- `dashboard_import_contact_profiles`: Import contact profiles (prepared by `preview_dashboard_import_contact_profiles`)
- `dashboard_import_phonebook_contacts`: Import phonebook contacts (prepared by `preview_dashboard_import_phonebook_contacts`)
- `dashboard_prepare_line_triggered_campaign`: Prepare LINE triggered campaign (prepared by `preview_dashboard_prepare_line_triggered_campaign`)
- `dashboard_rename_email_template`: Rename email template (prepared by `preview_dashboard_rename_email_template`)
- `dashboard_save_email_campaign_review_details`: Save email campaign review details (prepared by `preview_dashboard_save_email_campaign_review_details`)
- `dashboard_set_contact_field_values`: Set contact field values (prepared by `preview_dashboard_set_contact_field_values`)
- `dashboard_set_phonebook_custom_field_status`: Set phonebook custom field status (prepared by `preview_dashboard_set_phonebook_custom_field_status`)
- `dashboard_update_contact_field`: Update contact field (prepared by `preview_dashboard_update_contact_field`)
- `dashboard_update_contact_group`: Update contact group (prepared by `preview_dashboard_update_contact_group`)
- `dashboard_update_contact_profile`: Update contact profile (prepared by `preview_dashboard_update_contact_profile`)
- `dashboard_update_email_campaign_variant`: Update email campaign variant (prepared by `preview_dashboard_update_email_campaign_variant`)
- `dashboard_update_phonebook_custom_field`: Update phonebook custom field (prepared by `preview_dashboard_update_phonebook_custom_field`)
- `dashboard_update_phonebook_group`: Update phonebook group (prepared by `preview_dashboard_update_phonebook_group`)
- `dashboard_upload_email_editor_asset`: Upload email editor asset (prepared by `preview_dashboard_upload_email_editor_asset`)
- `dashboard_upload_email_editor_images`: Upload email editor images (prepared by `preview_dashboard_upload_email_editor_images`)
- `dashboard_upload_email_media_attachment`: Upload email media attachment (prepared by `preview_dashboard_upload_email_media_attachment`)
- `dashboard_upload_line_content_image`: Upload LINE content image (prepared by `preview_dashboard_upload_line_content_image`)
- `open_otp_verification`: Open business OTP verification
- `update_email_campaign`: Update email campaign draft

### Saves files and reports

These store a file for the conversation or produce a report. They change no account record. (9 tools)

- `dashboard_download_email_campaign_recipient_export`: Download email campaign recipient export (prepared by `preview_dashboard_download_email_campaign_recipient_export`)
- `dashboard_export_sms_api_usage_report`: Export SMS API usage report (prepared by `preview_dashboard_export_sms_api_usage_report`)
- `dashboard_export_sms_campaign_reports`: Export SMS campaign reports (prepared by `preview_dashboard_export_sms_campaign_reports`)
- `dashboard_export_sms_campaign_usage_report`: Export SMS campaign usage report (prepared by `preview_dashboard_export_sms_campaign_usage_report`)
- `dashboard_export_subaccount_credit_transfers`: Export subaccount credit transfers (prepared by `preview_dashboard_export_subaccount_credit_transfers`)
- `dashboard_prepare_email_campaign_recipient_export`: Prepare email campaign recipient export (prepared by `preview_dashboard_prepare_email_campaign_recipient_export`)
- `dashboard_prepare_email_verification_export`: Prepare email verification export (prepared by `preview_dashboard_prepare_email_verification_export`)
- `transfer_dashboard_file`: Transfer file from a link
- `upload_dashboard_file`: Upload file for an account task

### Checks supplied input

These evaluate what you give them and save nothing. (6 tools)

- `dashboard_check_email_spam_score`: Check email spam score (prepared by `preview_dashboard_check_email_spam_score`)
- `dashboard_fetch_email_image_data`: Fetch email image data (prepared by `preview_dashboard_fetch_email_image_data`)
- `dashboard_prepare_email_domain_connect_link`: Prepare email domain connect link (prepared by `preview_dashboard_prepare_email_domain_connect_link`)
- `dashboard_prepare_phonebook_contact_import`: Prepare phonebook contact import (prepared by `preview_dashboard_prepare_phonebook_contact_import`)
- `dashboard_select_email_campaign_recipient_sources`: Select email campaign recipient sources (prepared by `preview_dashboard_select_email_campaign_recipient_sources`)
- `dashboard_verify_sender_registration_captcha`: Verify sender registration captcha (prepared by `preview_dashboard_verify_sender_registration_captcha`)

### Prepares a preview

A preview stores a proposal for you to review. It changes nothing in the account and sends nothing. (1 tool)

- `preview_sms_campaign`: Preview SMS send or campaign

### Opens the account website

These return a link to the ThaiBulkSMS account website and do nothing else. Passwords, API keys, two-factor settings and recipient-file uploads for a send are handled there, never in chat. (78 tools)

- `open_dashboard_add_phonebook_contacts_to_groups`: Open account to add phonebook contacts to groups
- `open_dashboard_change_account_password`: Open account to change account password
- `open_dashboard_change_account_username`: Open account to change account username
- `open_dashboard_change_subaccount_password`: Open account to change subaccount password
- `open_dashboard_connect_line_official_account`: Open account to connect LINE official account
- `open_dashboard_create_email_campaign`: Open account to create email campaign
- `open_dashboard_create_email_template`: Open account to create email template
- `open_dashboard_create_incoming_sms_campaign`: Open account to create incoming SMS campaign
- `open_dashboard_create_line_notification_content`: Open account to create LINE notification content
- `open_dashboard_create_phonebook_contact`: Open account to create phonebook contact
- `open_dashboard_create_sms_api_key`: Open account to create SMS API key
- `open_dashboard_create_sms_file_upload_link`: Open account to create SMS file upload link
- `open_dashboard_create_sms_otp_application`: Open account to create SMS OTP application
- `open_dashboard_create_sms_template`: Open account to create SMS template
- `open_dashboard_create_subaccount`: Open account to create subaccount
- `open_dashboard_delete_sms_api_key`: Open account to delete SMS API key
- `open_dashboard_delete_sms_otp_application`: Open account to delete SMS OTP application
- `open_dashboard_download_email_verification_export`: Open account to download email verification export
- `open_dashboard_download_sms_log_export`: Open account to download SMS log export
- `open_dashboard_export_legacy_sms_message_logs`: Open account to export legacy SMS message logs
- `open_dashboard_export_sms_api_key_usage`: Open account to export SMS API key usage
- `open_dashboard_export_sms_campaign_message_logs`: Open account to export SMS campaign message logs
- `open_dashboard_export_sms_message_logs`: Open account to export SMS message logs
- `open_dashboard_get_account_sign_in_link`: Open account to get account sign in link
- `open_dashboard_get_all_sms_api_key_insights`: Open account to get all SMS API key insights
- `open_dashboard_get_sms_api_key_insights`: Open account to get SMS API key insights
- `open_dashboard_get_sms_api_key`: Open account to get SMS API key
- `open_dashboard_get_sms_otp_application_report`: Open account to get SMS OTP application report
- `open_dashboard_get_sms_otp_application`: Open account to get SMS OTP application
- `open_dashboard_list_sms_api_key_choices`: Open account to list SMS API key choices
- `open_dashboard_list_sms_api_keys`: Open account to list SMS API keys
- `open_dashboard_list_sms_campaign_message_logs`: Open account to list SMS campaign message logs
- `open_dashboard_list_sms_log_exports`: Open account to list SMS log exports
- `open_dashboard_list_sms_message_logs`: Open account to list SMS message logs
- `open_dashboard_list_sms_otp_applications`: Open account to list SMS OTP applications
- `open_dashboard_prepare_personalized_sms_file`: Open account to prepare personalized SMS file
- `open_dashboard_prepare_sms_phone_number_preview`: Open account to prepare SMS phone number preview
- `open_dashboard_prepare_sms_recipient_file`: Open account to prepare SMS recipient file
- `open_dashboard_replace_email_campaign_variants`: Open account to replace email campaign variants
- `open_dashboard_replace_line_campaign_recipients`: Open account to replace LINE campaign recipients
- `open_dashboard_rotate_sms_api_secret`: Open account to rotate SMS API secret
- `open_dashboard_save_automation_workflow_graph`: Open account to save automation workflow graph
- `open_dashboard_save_line_campaign_webhook`: Open account to save LINE campaign webhook
- `open_dashboard_send_demo_email_to_account_owner`: Open account to send demo email to account owner
- `open_dashboard_send_line_content_test`: Open account to send LINE content test
- `open_dashboard_set_account_ip_allowlist_status`: Open account to set account IP allowlist status
- `open_dashboard_set_account_two_factor_auth`: Open account to set account two factor auth
- `open_dashboard_set_contact_profile_status`: Open account to set contact profile status
- `open_dashboard_set_contact_profile_statuses`: Open account to set contact profile statuses
- `open_dashboard_set_phonebook_contact_status`: Open account to set phonebook contact status
- `open_dashboard_set_phonebook_contact_statuses`: Open account to set phonebook contact statuses
- `open_dashboard_set_phonebook_group_member_status`: Open account to set phonebook group member status
- `open_dashboard_set_phonebook_group_status`: Open account to set phonebook group status
- `open_dashboard_set_sms_api_key_status`: Open account to set SMS API key status
- `open_dashboard_set_sms_otp_application_status`: Open account to set SMS OTP application status
- `open_dashboard_set_sms_template_status`: Open account to set SMS template status
- `open_dashboard_set_subaccount_two_factor_auth`: Open account to set subaccount two factor auth
- `open_dashboard_stage_line_recipient_file`: Open account to stage LINE recipient file
- `open_dashboard_start_personalized_sms_file_preview`: Open account to start personalized SMS file preview
- `open_dashboard_submit_sms_campaign`: Open account to submit SMS campaign
- `open_dashboard_update_account_ip_allowlist_entry`: Open account to update account IP allowlist entry
- `open_dashboard_update_account_profile`: Open account to update account profile
- `open_dashboard_update_email_template`: Open account to update email template
- `open_dashboard_update_incoming_sms_campaign`: Open account to update incoming SMS campaign
- `open_dashboard_update_line_notification_content`: Open account to update LINE notification content
- `open_dashboard_update_line_official_account`: Open account to update LINE official account
- `open_dashboard_update_or_submit_email_campaign`: Open account to update or submit email campaign
- `open_dashboard_update_phonebook_contact`: Open account to update phonebook contact
- `open_dashboard_update_sms_api_key`: Open account to update SMS API key
- `open_dashboard_update_sms_otp_application`: Open account to update SMS OTP application
- `open_dashboard_update_sms_sender_application_status`: Open account to update SMS sender application status
- `open_dashboard_update_sms_sender_application`: Open account to update SMS sender application
- `open_dashboard_update_sms_template`: Open account to update SMS template
- `open_dashboard_upload_email_personalization_recipients`: Open account to upload email personalization recipients
- `open_dashboard_upload_email_recipient_list`: Open account to upload email recipient list
- `open_dashboard_validate_and_mark_email_template_ready`: Open account to validate and mark email template ready
- `open_dashboard_validate_email_content`: Open account to validate email content
- `open_dashboard_validate_incoming_sms_sample`: Open account to validate incoming SMS sample

### Reads data

Read-only. Nothing is sent, changed or deleted. (181 tools)

- `create_dashboard_upload_link`: Create private upload link
- `dashboard_check_account_email_sender_setup`: Check account email sender setup
- `dashboard_check_email_campaign_recipient_export`: Check email campaign recipient export
- `dashboard_check_email_credit_bundle_eligibility`: Check email credit bundle eligibility
- `dashboard_check_email_domain_connect_support`: Check email domain connect support
- `dashboard_check_email_restricted_keywords`: Check email restricted keywords
- `dashboard_check_email_verification_export`: Check email verification export
- `dashboard_check_incoming_sms_keyword`: Check incoming SMS keyword
- `dashboard_check_sms_message_keywords`: Check SMS message keywords
- `dashboard_check_sms_sender_name_availability`: Check SMS sender name availability
- `dashboard_check_sms_text_search_access`: Check SMS text search access
- `dashboard_check_subaccount_visibility`: Check subaccount visibility
- `dashboard_count_finished_email_campaigns`: Count finished email campaigns
- `dashboard_download_monthly_usage_pdf`: Download monthly usage PDF
- `dashboard_export_email_campaign_overview`: Export email campaign overview
- `dashboard_export_email_campaign_recipient_activity`: Export email campaign recipient activity
- `dashboard_export_email_campaign_summary_overview`: Export email campaign summary overview
- `dashboard_export_email_suppressions`: Export email suppressions
- `dashboard_export_email_unsubscribes`: Export email unsubscribes
- `dashboard_export_incoming_sms_messages`: Export incoming SMS messages
- `dashboard_export_programmatic_email_transactions`: Export programmatic email transactions
- `dashboard_find_email_template_from_file`: Find email template from file
- `dashboard_get_account_credit_balances`: Get account credit balances
- `dashboard_get_account_ip_allowlist_entry`: Get account IP allowlist entry
- `dashboard_get_account_message_unit_prices`: Get account message unit prices
- `dashboard_get_account_onboarding_status`: Get account onboarding status
- `dashboard_get_account_profile`: Get account profile
- `dashboard_get_automation_run_summary`: Get automation run summary
- `dashboard_get_automation_run`: Get automation run
- `dashboard_get_automation_workflow`: Get automation workflow
- `dashboard_get_business_identity_verification`: Get business identity verification
- `dashboard_get_combined_email_performance`: Get combined email performance
- `dashboard_get_contact_field_values`: Get contact field values
- `dashboard_get_contact_group`: Get contact group
- `dashboard_get_contact_profile`: Get contact profile
- `dashboard_get_daily_email_performance`: Get daily email performance
- `dashboard_get_daily_email_send_totals`: Get daily email send totals
- `dashboard_get_email_campaign_content`: Get email campaign content
- `dashboard_get_email_campaign_delivery_overview`: Get email campaign delivery overview
- `dashboard_get_email_campaign_delivery_summary`: Get email campaign delivery summary
- `dashboard_get_email_campaign_engagement`: Get email campaign engagement
- `dashboard_get_email_campaign_summary_overview`: Get email campaign summary overview
- `dashboard_get_email_campaign_weekly_engagement`: Get email campaign weekly engagement
- `dashboard_get_email_campaign`: Get email campaign
- `dashboard_get_email_media_attachment`: Get email media attachment
- `dashboard_get_email_recipient_link_clicks`: Get email recipient link clicks
- `dashboard_get_email_sender_domain`: Get email sender domain
- `dashboard_get_email_template_content`: Get email template content
- `dashboard_get_email_variant_comparison`: Get email variant comparison
- `dashboard_get_email_verification_config`: Get email verification config
- `dashboard_get_email_verification_stats`: Get email verification stats
- `dashboard_get_filtered_email_campaign_performance`: Get filtered email campaign performance
- `dashboard_get_identity_renewal_prefill`: Get identity renewal prefill
- `dashboard_get_incoming_sms_app`: Get incoming SMS app
- `dashboard_get_incoming_sms_campaign_report`: Get incoming SMS campaign report
- `dashboard_get_incoming_sms_campaign`: Get incoming SMS campaign
- `dashboard_get_incoming_sms_quota`: Get incoming SMS quota
- `dashboard_get_line_campaign_webhook`: Get LINE campaign webhook
- `dashboard_get_line_content_template`: Get LINE content template
- `dashboard_get_line_notification_campaign`: Get LINE notification campaign
- `dashboard_get_line_notification_content`: Get LINE notification content
- `dashboard_get_line_notification_package`: Get LINE notification package
- `dashboard_get_line_notification_send_report`: Get LINE notification send report
- `dashboard_get_line_notification_usage`: Get LINE notification usage
- `dashboard_get_line_official_account`: Get LINE official account
- `dashboard_get_onboarding_email_sender_status`: Get onboarding email sender status
- `dashboard_get_phonebook_contact`: Get phonebook contact
- `dashboard_get_phonebook_custom_field`: Get phonebook custom field
- `dashboard_get_phonebook_group`: Get phonebook group
- `dashboard_get_selected_email_campaign_summaries`: Get selected email campaign summaries
- `dashboard_get_shared_email_domain_account_counts`: Get shared email domain account counts
- `dashboard_get_sms_api_usage_chart`: Get SMS API usage chart
- `dashboard_get_sms_api_usage_insights`: Get SMS API usage insights
- `dashboard_get_sms_campaign_daily_insights`: Get SMS campaign daily insights
- `dashboard_get_sms_campaign_default_text`: Get SMS campaign default text
- `dashboard_get_sms_campaign_delivery_funnel`: Get SMS campaign delivery funnel
- `dashboard_get_sms_campaign_insights`: Get SMS campaign insights
- `dashboard_get_sms_campaign_record`: Get SMS campaign record
- `dashboard_get_sms_campaign_schedule`: Get SMS campaign schedule
- `dashboard_get_sms_daily_delivery_funnel`: Get SMS daily delivery funnel
- `dashboard_get_sms_file_preview_job`: Get SMS file preview job
- `dashboard_get_sms_keyword_rules`: Get SMS keyword rules
- `dashboard_get_sms_otp_account_resources`: Get SMS OTP account resources
- `dashboard_get_sms_otp_application_analytics`: Get SMS OTP application analytics
- `dashboard_get_sms_sender_application`: Get SMS sender application
- `dashboard_get_sms_template`: Get SMS template
- `dashboard_get_subaccount`: Get subaccount
- `dashboard_get_summary_email_performance`: Get summary email performance
- `dashboard_list_account_access_events`: List account access events
- `dashboard_list_account_credit_transfers`: List account credit transfers
- `dashboard_list_account_ip_allowlist`: List account IP allowlist
- `dashboard_list_account_payment_history`: List account payment history
- `dashboard_list_automation_workflow_runs`: List automation workflow runs
- `dashboard_list_automation_workflows`: List automation workflows
- `dashboard_list_available_email_senders`: List available email senders
- `dashboard_list_blocked_phone_numbers`: List blocked phone numbers
- `dashboard_list_contact_fields`: List contact fields
- `dashboard_list_contact_group_choices`: List contact group choices
- `dashboard_list_contact_group_members`: List contact group members
- `dashboard_list_contact_groups`: List contact groups
- `dashboard_list_contact_merge_tags`: List contact merge tags
- `dashboard_list_contact_profiles`: List contact profiles
- `dashboard_list_email_campaign_attachments`: List email campaign attachments
- `dashboard_list_email_campaign_recipient_results`: List email campaign recipient results
- `dashboard_list_email_campaign_variants`: List email campaign variants
- `dashboard_list_email_campaigns`: List email campaigns
- `dashboard_list_email_sender_domains`: List email sender domains
- `dashboard_list_email_sender_requests_by_status`: List email sender requests by status
- `dashboard_list_email_sender_verification_requests`: List email sender verification requests
- `dashboard_list_email_senders_under_domain`: List email senders under domain
- `dashboard_list_email_suppressions`: List email suppressions
- `dashboard_list_email_templates`: List email templates
- `dashboard_list_email_unsubscribe_campaigns`: List email unsubscribe campaigns
- `dashboard_list_email_unsubscribes`: List email unsubscribes
- `dashboard_list_email_verification_configs`: List email verification configs
- `dashboard_list_email_verification_recipients`: List email verification recipients
- `dashboard_list_email_verification_transactions`: List email verification transactions
- `dashboard_list_incoming_sms_apps`: List incoming SMS apps
- `dashboard_list_incoming_sms_campaigns`: List incoming SMS campaigns
- `dashboard_list_incoming_sms_corporate_senders`: List incoming SMS corporate senders
- `dashboard_list_incoming_sms_messages`: List incoming SMS messages
- `dashboard_list_incoming_sms_numbers`: List incoming SMS numbers
- `dashboard_list_legacy_scheduled_sms`: List legacy scheduled SMS
- `dashboard_list_legacy_sms_message_logs`: List legacy SMS message logs
- `dashboard_list_line_campaign_webhook_attempts`: List LINE campaign webhook attempts
- `dashboard_list_line_content_templates`: List LINE content templates
- `dashboard_list_line_notification_campaigns`: List LINE notification campaigns
- `dashboard_list_line_notification_contents`: List LINE notification contents
- `dashboard_list_line_notification_message_logs`: List LINE notification message logs
- `dashboard_list_line_notification_transactions`: List LINE notification transactions
- `dashboard_list_line_official_accounts`: List LINE official accounts
- `dashboard_list_messaging_service_packages`: List messaging service packages
- `dashboard_list_phonebook_contacts`: List phonebook contacts
- `dashboard_list_phonebook_custom_fields`: List phonebook custom fields
- `dashboard_list_phonebook_group_choices`: List phonebook group choices
- `dashboard_list_phonebook_group_members`: List phonebook group members
- `dashboard_list_phonebook_group_phone_numbers`: List phonebook group phone numbers
- `dashboard_list_phonebook_groups`: List phonebook groups
- `dashboard_list_programmatic_email_transactions`: List programmatic email transactions
- `dashboard_list_saved_message_templates`: List saved message templates
- `dashboard_list_scheduled_sms_api_messages`: List scheduled SMS API messages
- `dashboard_list_sms_advanced_reports`: List SMS advanced reports
- `dashboard_list_sms_campaign_choices`: List SMS campaign choices
- `dashboard_list_sms_campaign_insights`: List SMS campaign insights
- `dashboard_list_sms_campaign_records`: List SMS campaign records
- `dashboard_list_sms_daily_campaign_insights`: List SMS daily campaign insights
- `dashboard_list_sms_sender_applications`: List SMS sender applications
- `dashboard_list_sms_sender_choices`: List SMS sender choices
- `dashboard_list_sms_sender_registration_purposes`: List SMS sender registration purposes
- `dashboard_list_sms_template_choices`: List SMS template choices
- `dashboard_list_sms_templates`: List SMS templates
- `dashboard_list_subaccount_choices`: List subaccount choices
- `dashboard_list_subaccounts`: List subaccounts
- `dashboard_list_top_email_campaign_recipients`: List top email campaign recipients
- `dashboard_search_phonebook_groups`: Search phonebook groups
- `dashboard_search_sms_message_text`: Search SMS message text
- `dashboard_validate_sms_sender_link`: Validate SMS sender link
- `get_ai_connection`: Get AI connection
- `get_connection_profile`: Get connection profile
- `get_connection_status`: Check connection status
- `get_dashboard_action_status`: Get account change status
- `get_delivery_status`: Get delivery status
- `get_email_campaign`: Get email campaign summary
- `get_mail_credit`: Get email key credit
- `get_mail_options`: Get email sending options
- `get_my_credit`: Get credit balances
- `get_my_profile`: Get signed-in profile
- `get_operation_status`: Get operation status
- `get_otp_options`: Get OTP sending options
- `get_otp_verification_status`: Get business OTP verification status
- `get_sms_campaign`: Get scheduled SMS campaign
- `get_sms_credit`: Get SMS key credit
- `get_sms_options`: Get SMS sending options
- `list_channel_connections`: List channel connections
- `list_email_campaigns`: List email campaign summaries
- `list_email_senders`: List email senders
- `list_email_templates`: List ready email templates
- `list_my_sms_senders`: List account SMS senders
- `list_sms_campaigns`: List SMS campaigns
- `list_sms_senders`: List SMS key senders
- `read_dashboard_file`: Read private file

## What the plugin connects to

The plugin declares one remote MCP server, `https://ai.thaibulksms.com/mcp`, operated by
1Moby for ThaiBulkSMS. Requests go only to that server, over HTTPS, signed in with OAuth.
The plugin runs no code on your machine: it has no hooks, scripts or local
servers, and it reads no files or environment variables.

What you ask the assistant to send (recipients, message text, email content,
uploaded contact files) goes to ThaiBulkSMS to carry out the request, as it
would from the ThaiBulkSMS website. See the [privacy notice](https://ai.thaibulksms.com/privacy).

## Security

The plugin stores and asks for no credentials. If you find a security problem
in the plugin or the service, please report it privately through
[ThaiBulkSMS support](https://www.thaibulksms.com/contact-us/) rather than a public issue.

## Links

- Website and setup guides: https://ai.thaibulksms.com
- Privacy: https://ai.thaibulksms.com/privacy
- Terms: https://ai.thaibulksms.com/terms
- Support: https://www.thaibulksms.com/contact-us/

## License

The files in this repository are released under the [MIT License](LICENSE).
The ThaiBulkSMS service they connect to is a separate commercial service,
covered by its own [terms](https://ai.thaibulksms.com/terms); its source code is not part of this
repository.
