---
name: get-started
description: Use when connecting ThaiBulkSMS to Claude, fixing a missing SMS, OTP or email channel, or resolving OAuth, scope or tool-list problems. Connecting sends nothing; setup tools can create or replace channel keys only when the owner asks.
---

This plugin, made by 1Moby, operator of ThaiBulkSMS, connects with account
OAuth at https://ai.thaibulksms.com/mcp (Streamable HTTP). No API key or
client secret is required, in chat or in settings.

First call `get_connection_status` and reuse an active connection. Complete
sign-in, CAPTCHA, MFA and permission consent only in the ThaiBulkSMS browser.
Never request passwords, JWTs, API secrets or verification codes in chat.
ห้ามขอรหัสผ่าน JWT, CAPTCHA, MFA, รหัส OTP หรือ API secret ในแชต

Setup guides for each client: https://ai.thaibulksms.com/agents

## If a channel is not ready

Account tools require the current login and permissions. Direct SMS, business
OTP and transactional mail also require an owned channel connection. OAuth
consent prepares those channels when available. An account login alone does
not authorize a direct send, and an SMS channel cannot replace OTP or mail.

For the account owner, inspect `get_ai_connection` and use
`create_ai_connection` only for requested setup. Before `update_ai_connection`,
review its current version, scopes, limits, expiry and IP restrictions with the
owner: updating replaces settings and can disable integrations. Never rotate,
revoke or replace a key merely to repair a read or test a connection.

If automatic setup is unavailable, open
https://ai.thaibulksms.com/connections and let the owner complete setup in the
browser. Never ask them to paste a key or secret. IAM members and subaccounts
must ask their owner to make changes outside their existing permissions.

## What the tools can do

Reading tools change nothing. A tool that sends a message, spends credit,
changes a setting or deletes a record says so at the end of its description
("Side effects: ...") and in its annotations, and runs only after the user
confirms. A direct send goes to exactly one phone number or address. A campaign
goes only to contact groups already saved in the account, chosen by ID; lists
of numbers or addresses and recipient files are never accepted for a send.

## Use the available tools

Use focused SMS, OTP, email and campaign skills for messaging. Each account
operation is individually listed with its full input schema; use the dashboard
skill for its fixed tool and matching preview. Never invent missing tools,
methods, URLs or schemas. Tool lists may span ordinary MCP pages; the host loads
them. If the host still shows a stale list after a server update, refresh or
reconnect the plugin, then inspect connection status. A missing scope requires
new consent; repeated token refreshes cannot grant it.

Business OTP recipients enter their code only in the link returned by
`open_otp_verification`. No ThaiBulkSMS login is needed by that recipient.
The original account grant must remain valid. A link never grants account
access or permission to send another message.
