---
name: verify-otp
description: Use when a user asks to send a ThaiBulkSMS one-time password to a customer, needs the link where the customer enters it, or asks whether it was verified. Requesting an OTP sends a real message to one phone number and spends credit.
---

1. `request_otp` with one `phone` and a new UUID `operation_id` sends the code.
   The account's OTP application decides the sender, template, code length and
   expiry; `get_otp_options` shows them.
2. `open_otp_verification` with the returned `token` creates a
   `verification_url`. The recipient opens it, without a ThaiBulkSMS login, and
   enters the code there. The link lasts ten minutes and sends no message.
3. `get_otp_verification_status` with the `verification_id` shows whether the
   recipient has completed it.

The code belongs to the recipient. It is entered on that page, not in the chat,
and no tool here takes or returns it. If someone pastes a code, point them to the
link instead of repeating it.

Repeating `request_otp` with the same `operation_id` returns the first result and
sends no second code. `get_delivery_status` with `channel` `otp` shows whether the
message arrived. The sign-in codes for a ThaiBulkSMS account are unrelated to this
and are entered only on the sign-in page.
