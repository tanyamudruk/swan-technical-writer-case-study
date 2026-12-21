---
title: Answer account membership questions
---

# Answer account membership questions

Use this guide when a user asks who can do what on an account, how to invite someone, or why an invitation failed.
It's written for your support team and doesn't require API knowledge.

For technical details, see [Account memberships](https://docs.swan.io/topics/accounts/memberships).

> [!TIP]
> **Before you start**
> 
> Find the membership in your **Dashboard** > **Data** > **Account memberships**. <!-- verified in https://docs.swan.io/topics/accounts/memberships/#permissions -->
> Check the account membership status to find out where the invitation is in the process. <!-- based on invitation flow https://docs.swan.io/topics/accounts/memberships/#invite -->
> You can view memberships in the Dashboard, but you can't edit them. <!-- this is an informed assumption based on the paragraph here https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors/#spot-a-binding-error -->

## Permissions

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

## Invitation process

1. An account member with `canManageAccountMembership` adds the person's details, usually their name, birth date, email address, and phone number with the country code (for example, +33).
1. The account holder, the legal representative, or a member who can manage members consents to the invitation. <!-- verified in https://docs.swan.io/topics/accounts/memberships/guide-add-one/ -->
1. The invited person receives an email from do-not-reply@swan.io. <!-- verified in invitation flow https://docs.swan.io/topics/accounts/memberships/#invite and https://docs.swan.io/topics/accounts/memberships/#notifications -->
1. They follow the link, log in to Swan, and create a passcode. They might also need to verify their identity. <!-- verified in https://docs.swan.io/topics/accounts/memberships/guide-add-one and https://docs.swan.io/topics/operations/guide-user-identification/ -->
1. If their details match the invitation, the membership is enabled. <!-- verified here https://docs.swan.io/topics/accounts/memberships/guide-add-one/#bind-member -->

## Troubleshoot a failed invitation

### Quick triage

Find the status in Dashboard > Data > Account memberships. You can filter the list by status. <!-- verified in https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors/#spot-a-binding-error -->

| Status | Meaning | Next action |
|---|---|---|
| `ConsentPending` | The inviter hasn't consented yet. | Ask the inviter to consent on their phone. If the details are wrong, they cancel and invite again. |
| `InvitationSent` | The person hasn't accepted yet. | Follow the steps in [Invitation email not received](#invitation-email-not-received). |
| `BindingUserError` | The person's details don't match the invitation. | Follow the steps in [Details don't match](#details-dont-match). |
| `Suspended` | Access is paused. | Ask the legal representative to resume or remove the membership. |
| `Disabled` | Access is permanently closed. | The membership can't be restored. The inviter sends a new invitation. |
<!-- verified in https://docs.swan.io/topics/accounts/memberships/#statuses -->

### Invitation email not received

1. Check that the status is `InvitationSent`. Invitations can only be resent with this status. <!-- verified in https://docs.swan.io/topics/accounts/memberships/guide-resend-invitation/#prerequisites -->
1. Ask the person to check their spam folder. <!-- basic support advice -->
1. Confirm the email address on the invitation is the one they use. <!-- basic support advice -->
1. Ask the inviter to resend the invitation. It can be resent up to **five times per day** per membership. <!-- verified in https://docs.swan.io/topics/accounts/memberships/guide-resend-invitation/#prerequisites -->
1. If it still doesn't arrive, contact [Swan Support](https://support.swan.io/hc/en-150). <!-- verified in https://docs.swan.io/topics/accounts/memberships/guide-resend-invitation/ which suggests contacting Swan Support if there are any issues with email delivery-->

### Details don't match

The Dashboard shows which detail doesn't match. <!-- verified in https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors/ -->
In Web Banking, this status appears as **Conflict**. <!-- informed assumption based on https://support.swan.io/hc/en-150/articles/20431032028829-Resolve-a-user-binding-error that Conflict status for user means BindingUserError on the partner's side -->

| Mismatch | Next action |
|---|---|
| Name or birth date | The legal representative corrects the membership so it matches the person's ID document. Use the birth name, not a married name. |
| Email not verified | The person verifies their email address using the link in Swan's verification email. They must use the email address they signed up with. |
| Identity not verified | The person completes identification using the link sent by email or SMS. If the link expired, send a new one from the Dashboard. |
| Phone number | Confirm which number is correct. If the membership's number is correct, the person updates their sign-in number in Swan. If the sign-up number is correct, an account member with `canManageAccountMembership` updates the membership. |
| Different email | Contact [Swan Support](https://support.swan.io/hc/en-150) with the correct email address and phone number. |
<!-- verified in https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors/#understand-binding-errors -->

If your product doesn't provide a correction flow, ask an account member with `canManageAccountMembership`, usually the legal representative, to resolve the error in Web Banking.
Share [Resolve a user binding error](https://support.swan.io/hc/en-150/articles/20431032028829-Resolve-a-user-binding-error) with them. <!-- verified in https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors/#fix-a-binding-error-through-your-partner-interface -->

> [!WARNING]
> If the phone number on the membership or the one the person signed up with belongs to someone else, don't ask anyone to change it. Contact [Swan Support](https://support.swan.io/hc/en-150) directly. <!-- verified in https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors/#phone-number-mismatch-phonenumbermatcherror -->

## Contact Swan Support

Raise a Swan Support request when:

- The error persists after the details were corrected and consented to.
- The status stays `BindingUserError` after the person verified their identity and email.
- The error is on the legal representative's own membership.

Make sure to include the account ID, account membership ID, error type, and the steps you already tried. 
<!-- verified in https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors/#contact-swan-support -->
