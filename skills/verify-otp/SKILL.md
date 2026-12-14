---
name: verify-otp
description: Use when a user requests a ThaiBulkSMS business OTP, needs a recipient verification link, or asks for its verification status. Requesting an OTP sends a real message to one phone number and spends credit, only when the user asks for it.
---

The code belongs only in the recipient's browser. Never ask for it, echo it,
place it in a tool call, store it or relay it through the account owner. If a
code is pasted in chat, do not use or repeat it; direct the recipient to the
verification link. Account login MFA is handled only by the normal sign-in
browser and is outside this business OTP workflow.

Read `get_otp_options` when needed. The selected OTP application's sender,
template, brand, code length and expiry are fixed; a request cannot override
them. If the channel is missing, follow get-started. Never generate a code or
send a normal SMS to substitute for business OTP. Never send merely to test.

For explicit send intent, establish the exact phone and use `request_otp` with
one UUID `operation_id`. It spends OTP credit. Preserve that UUID and identical
arguments; reconcile an uncertain request with `get_operation_status` and
`tool_name="request_otp"`, never a replacement UUID or automatic resend.
Acceptance is not delivery; use `get_delivery_status` with `channel: otp` and
the recipient when necessary.

After an accepted request, call `open_otp_verification` with its returned
challenge `token`. Give the returned `verification_url` to the intended
recipient. They can open it without a ThaiBulkSMS account, enter the code on
that first-party page and complete verification there. Do not ask the owner to
collect another person's code. Creating a link does not send a new message.

Use `get_otp_verification_status` with `verification_id` for the result. Links
expire within ten minutes, remain bound to the original account grant and OTP
application, and allow at most five explicit browser attempts. Reopening a link
does not reset attempts. `outcome_unknown` requires reconciliation with the
originating business service; never resubmit or request a fresh link to retry.
The link grants no account access, new send or arbitrary-token verification.
Report rejection without guessing whether the cause is an incorrect or expired
code. Only a separate explicit request can authorize a new OTP send.
