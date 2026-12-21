# Help users with account memberships

Use this guide when a user asks who can do what on an account, how to add someone, or why an invitation failed. A **member** is a person with access to a Swan account.

> [!TIP]
> Before answering, find the membership in **Dashboard** > **Data** > **Account memberships**. Its status tells you what to do next. You can't edit memberships there.

## Who can do what

Each member has their own permissions. Swan doesn't use roles such as "admin".

| Permission | The member can… |
|---|---|
| View account | See balances, IBANs, beneficiaries, and transactions |
| Manage beneficiaries | Add, remove, and trust beneficiaries |
| Initiate payments | Send transfers to trusted beneficiaries |
| Manage members | Invite, update, suspend, and remove members |
| Manage cards | View, add, and update their own cards and cards of members they manage |

- The person who opened the account is the first member and the **legal representative**.
- Only members who can **manage members** can invite or change other members.
- A member can only give permissions they already have.
- A member invited with an email address only, without a phone number, can only **view the account** and **manage cards**.

## How someone joins an account

1. A member who can manage members adds the person, with their name, birth date, email address, and phone number (with country code, such as +33), and chooses their permissions.
2. That member confirms the invitation on their phone.
3. The person receives an email from do-not-reply@swan.io.
4. They follow the link, sign in to Swan or create an account, and set a passcode. They might also need to verify their identity.
5. If their details match the invitation, they become an active member.

## What to do when an invitation fails

| Status | What it means | What to do |
|---|---|---|
| `ConsentPending` | The inviter hasn't confirmed the invitation. | Ask the inviter to confirm it on their phone. If the details are wrong, they cancel and invite again. |
| `InvitationSent` | The person hasn't accepted yet. | See [The email didn't arrive](#the-email-didnt-arrive). |
| `BindingUserError` | The person's details don't match the invitation. | See [The details don't match](#the-details-dont-match). |
| `Suspended` | Access is paused. | Ask the legal representative to resume or remove it. |
| `Disabled` | Access is permanently closed. | It can't be restored. The inviter sends a new invitation. |

### The email didn't arrive

1. Ask the person to check their spam folder.
2. Confirm the email address on the invitation is the one they use.
3. Ask the inviter to resend the invitation. It can be resent up to five times a day.

### The details don't match

The Dashboard shows which detail doesn't match. Web Banking shows this status as **Conflict**.

| Mismatch | Who fixes it |
|---|---|
| Name or birth date | The legal representative corrects the invitation to match the ID document, using the birth name. |
| Email not verified | The person clicks the verification link in their Swan email. |
| Identity not verified | The person completes identification from the link sent by email or text. |
| Phone number | Confirm which number is correct first. If the invitation is wrong, the inviter corrects it. If the person's number changed, they update it in Swan. |
| Different email | Contact Swan Support. |

If your product doesn't let users fix this, share [Resolve a user binding error](https://support.swan.io/hc/en-150/articles/20431032028829-Resolve-a-user-binding-error) with the legal representative.

> [!WARNING]
> If either phone number belongs to someone else, don't ask the user to change it. Contact Swan Support.

## Contact Swan Support

Raise a request in your Dashboard when:

- the error remains after the details were corrected and confirmed
- the status stays `BindingUserError` after the person verified their identity and email
- the error is on the legal representative's own membership

Include the account ID, membership ID, error type, and the steps you already tried.
