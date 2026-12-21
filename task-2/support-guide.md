---
title: Answer account membership questions
---

# Answer account membership questions

Use this guide when a user asks who can do what on an account, how to invite someone, or why an invitation failed.
It's written for your support team and doesn't require API knowledge.

For technical details, see [Account memberships](https://docs.swan.io/topics/accounts/memberships).

> [!TIP]
> **Start with the status**
>
> Find the membership in your **Dashboard** > **Data** > **Account memberships**.
> Its status tells you what to do next.
> You can view memberships in the Dashboard, but you can't edit them.

## Permissions

Each account member has their own permissions.
Swan doesn't use roles such as "admin" or "viewer".

| Permission | The account member can… |
|---|---|
| `canViewAccount` | View balances, IBANs, beneficiaries, and transactions. |
| `canManageBeneficiaries` | Add, remove, and trust beneficiaries. |
| `canInitiatePayments` | Send transfers to trusted beneficiaries. |
| `canManageAccountMembership` | Invite, update, suspend, and remove account members. |
| `canManageCards` | View, add, and update their own cards and cards of members they manage. |

- The person who opened the account is the first account member and the **legal representative**.
- Only account members with `canManageAccountMembership` can invite or change other members.
- Account members can only grant permissions they already have.
- Account members invited with an email address only can only have `canViewAccount` and `canManageCards`.

## Invitation process

1. An account member with `canManageAccountMembership` adds the person with their name, birth date, email address, and phone number, including the country code (for example, +33).
1. That account member consents to the invitation on their phone.
1. The invited person receives an email from do-not-reply@swan.io.
1. They follow the link, log in to Swan or sign up, and create a passcode. They might also need to verify their identity.
1. If their details match the invitation, the membership is enabled.

## Troubleshoot a failed invitation

### Quick triage

Find the status in **Dashboard** > **Data** > **Account memberships**.
You can filter the list by status.

In **Web Banking** > **Members**, two statuses have different names: **Conflict** means `BindingUserError`, and **Active** means `Enabled`.

| Status | Meaning | Next action |
|---|---|---|
| `ConsentPending` | The inviter hasn't consented yet. | Ask the inviter to consent on their phone. If the details are wrong, they cancel and invite again. |
| `InvitationSent` | The person hasn't accepted yet. | Follow the steps in [Invitation email not received](#invitation-email-not-received). |
| `BindingUserError` | The person's details don't match the invitation. | Follow the steps in [Details don't match](#details-dont-match). |
| `Suspended` | Access is paused. | Ask the legal representative to resume or remove the membership. |
| `Disabled` | Access is permanently closed. | The membership can't be restored. The inviter sends a new invitation. |

### Invitation email not received

Swan sends the invitation from do-not-reply@swan.io to the email address entered when the membership was created.

1. Check that the status is `InvitationSent`. An invitation can only be resent with this status.
1. Ask the inviter to resend the invitation. It can be resent up to **five times per day** per membership.
1. If the email still doesn't arrive, contact Swan Support.

> [!IMPORTANT]
> Web Banking sends invitations automatically.
> If your product uses the Swan API, your product must send them instead.

> [!NOTE]
> **To check before publishing**
>
> - Can inviters resend an invitation in Web Banking, or only through the API? *Product*
> - Can agents see the invited person's email address in the Dashboard, to confirm it's correct? *Product*
> - Should agents suggest checking the spam folder? Is this a common cause? *Support*

### Details don't match

The Dashboard shows which detail doesn't match.

| Mismatch | Next action |
|---|---|
| Name or birth date | The legal representative corrects the membership to match the ID document, using the birth name. |
| Email not verified | The person clicks the verification link in their Swan email. |
| Identity not verified | The person completes identification from the link sent by email or SMS. |
| Phone number | Confirm which number is correct. If the invitation is wrong, the inviter corrects it. If the person's number changed, they update it in Swan. |
| Different email | Contact Swan Support. |

If your product doesn't support correcting memberships, share [Resolve a user binding error](https://support.swan.io/hc/en-150/articles/20431032028829-Resolve-a-user-binding-error) with the legal representative.

> [!WARNING]
> **Phone numbers**
>
> If either phone number belongs to someone else, don't ask the user to change it.
> Contact Swan Support.

## Contact Swan Support

Raise a Swan Support request in your **Dashboard** when:

- The error persists after the details were corrected and consented to.
- The status stays `BindingUserError` after the person verified their identity and email.
- The error is on the legal representative's own membership.

Make sure to include the account ID, account membership ID, error type, and the steps you already tried.
