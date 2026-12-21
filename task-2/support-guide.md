# Answer account membership questions

This guide helps partner support teams answer questions about account memberships: who can do what on an account, how someone is invited, and what to do when an invitation fails.

For technical reference, see [Account memberships](https://docs.swan.io/topics/accounts/memberships) on docs.swan.io.

**Key takeaways**

- Start with the account membership status in your Dashboard. It tells you where the invitation is in the process. <!-- based on invitation flow https://docs.swan.io/topics/accounts/memberships/#invite -->
- Swan doesn't use roles. Each account member has their own permissions.  <!-- verified in https://docs.swan.io/topics/accounts/memberships/#permissions -->
- Account members can only grant permissions they already have. <!-- verified in https://docs.swan.io/topics/accounts/memberships/#permissions-grant -->
- A binding error means the details on the invitation don't match the user's ID document or sign-up details. <!-- verified in https://docs.swan.io/topics/accounts/memberships/#binding-errors -->

---

## Understand permissions

Each account member has their own permissions.
Swan doesn't use roles like "user" or "admin". You choose what each account member can see and do. <!-- verified in https://docs.swan.io/topics/accounts/memberships/#permissions -->

| Permission | The account member can… |
|---|---|
| `canViewAccount` | View balances, IBANs, beneficiaries, and transactions. |
| `canManageBeneficiaries` | Add, remove, and trust beneficiaries. |
| `canInitiatePayments` | Send transfers to trusted beneficiaries. |
| `canManageAccountMembership` | Invite, update, suspend, and remove account members. |
| `canManageCards` | View, add, and update their own cards and cards of members they manage. | <!-- verified in https://docs.swan.io/topics/accounts/memberships/#permissions -->

- The person who opened the account is the first account member and the **legal representative**. <!-- verified in https://docs.swan.io/topics/accounts/memberships/#overview -->
- Only account members with `canManageAccountMembership` can invite or change other members. <!-- verified in https://docs.swan.io/topics/accounts/memberships/guide-add-one/ -->
- Account members can only grant permissions they already have. <!-- verified in https://docs.swan.io/topics/accounts/memberships/#permissions-grant -->
- Account members invited with an email address only can have `canViewAccount` and `canManageCards`. <!-- verified in invitation flow https://docs.swan.io/topics/accounts/memberships/#invite -->

## Understand the invitation process

1. An account member with `canManageAccountMembership` adds your user's details, usually their name, birth date, email address, and phone number with the country code (for example, +33).
1. The account holder, the legal representative, or a member who can manage members consents to the invitation. <!-- verified in https://docs.swan.io/topics/accounts/memberships/guide-add-one/ -->
1. The invited user receives an email from do-not-reply@swan.io. <!-- verified in invitation flow https://docs.swan.io/topics/accounts/memberships/#invite and https://docs.swan.io/topics/accounts/memberships/#notifications -->
1. They follow the link, log in to Swan, and create a passcode. They might also need to verify their identity. <!-- verified in https://docs.swan.io/topics/accounts/memberships/guide-add-one and https://docs.swan.io/topics/operations/guide-user-identification/ -->
1. If their details match the invitation, the membership is enabled. <!-- verified here https://docs.swan.io/topics/accounts/memberships/guide-add-one/#bind-member -->

## Troubleshoot a failed invitation

### Quick triage

Find the status in Dashboard > Data > Account memberships. You can filter the list by status. <!-- verified in https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors/#spot-a-binding-error -->

| Status | Meaning | Next action |
|---|---|---|
| `ConsentPending` | The inviter hasn't consented yet. | Ask the inviter to consent on their phone. If the details are wrong, they cancel and invite again. |
| `InvitationSent` | Your user hasn't accepted yet. | Follow the steps in [Invitation email not received](#invitation-email-not-received). |
| `BindingUserError` | Your user's details don't match the invitation. | Follow the steps in [Details don't match](#details-dont-match). |
| `Suspended` | Access is paused. | Ask the legal representative to resume or remove the membership. |
| `Disabled` | Access is permanently closed. | The membership can't be restored. The inviter sends a new invitation. |
<!-- verified in https://docs.swan.io/topics/accounts/memberships/#statuses -->

### Invitation email not received

1. Check that the status is `InvitationSent`. Invitations can only be resent with this status. <!-- verified in https://docs.swan.io/topics/accounts/memberships/guide-resend-invitation/#prerequisites -->
1. Ask your user to check their spam folder. <!-- basic support advice -->
1. Confirm the email address on the invitation is the one they use. <!-- basic support advice -->
1. Ask the inviter to resend the invitation. It can be resent up to **five times per day** per membership. <!-- verified in https://docs.swan.io/topics/accounts/memberships/guide-resend-invitation/#prerequisites -->
1. If it still doesn't arrive, contact [Swan Support](https://support.swan.io/hc/en-150). <!-- verified in https://docs.swan.io/topics/accounts/memberships/guide-resend-invitation/ which suggests contacting Swan Support if there are any issues with email delivery-->

### Details don't match

The Dashboard shows which detail doesn't match. <!-- verified in https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors/ -->
In Web Banking, this status appears as **Conflict**. <!-- informed assumption based on https://support.swan.io/hc/en-150/articles/20431032028829-Resolve-a-user-binding-error that Conflict status for user means BindingUserError on the partner's side -->

| Mismatch | Next action |
|---|---|
| Name or birth date | The legal representative corrects the membership so it matches your user's ID document. Use the birth name, not a married name. |
| Email not verified | Your user verifies their email address using the link in Swan's verification email. They must use the email address they signed up with. |
| Identity not verified | Your user completes identification using the link sent by email or SMS. If the link expired, send a new one from the Dashboard. |
| Phone number | Confirm which number is correct. If the membership's number is correct, your user updates their sign-in number in Swan. If the sign-up number is correct, an account member with `canManageAccountMembership` updates the membership. |
| Different email | Contact [Swan Support](https://support.swan.io/hc/en-150) with the correct email address and phone number. |
<!-- verified in https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors/#understand-binding-errors -->

If your product doesn't provide a correction flow, ask an account member with `canManageAccountMembership`, usually the legal representative, to resolve the error in Web Banking.
Share [Resolve a user binding error](https://support.swan.io/hc/en-150/articles/20431032028829-Resolve-a-user-binding-error) with them. <!-- verified in https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors/#fix-a-binding-error-through-your-partner-interface -->

> [!WARNING]
> If the phone number on the membership or the one your user signed up with belongs to someone else, don't ask anyone to change it. Contact [Swan Support](https://support.swan.io/hc/en-150) directly. <!-- verified in https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors/#phone-number-mismatch-phonenumbermatcherror -->


## Share these articles with your users

These Swan Help Center articles are written for your users. You can share them directly.

- [Add a member to your account](https://support.swan.io/hc/en-150/articles/17648698750877-Add-a-member-to-your-account)
- [Resolve a user binding error](https://support.swan.io/hc/en-150/articles/20431032028829-Resolve-a-user-binding-error)

## Contact Swan Support

Raise a [Swan Support request](https://partner-support.swan.io/hc/en-gb/requests/new) if:

- The error persists after the legal representative corrected the details and gave consent.
- The membership stays in `BindingUserError` after your user completed identification and email verification.
- You need to resolve a binding error for the legal representative's own membership.

Include in your request:

- Account ID and account membership ID
- The error types
- The steps you already tried
<!-- verified in https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors/#contact-swan-support -->

