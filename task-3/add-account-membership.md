# Add an account membership with the API

The [`addAccountMembership`](https://api-reference.swan.io/mutations/add-account-membership/) mutation invites one person to an account and sets what they can see and do there.

Called with a [user access token](https://docs.swan.io/developers/using-api/authentication/#tokens-user) that belongs to a member of that account with the `canManageAccountMembership` permission. That member can only grant permissions they already have.

A successful call doesn’t give the new member access yet. If you grant any permission, the membership starts at `ConsentPending` status, and you need to send the returned `consentUrl` to the account holder, the legal representative, or a member with `canManageAccountMembership`.

After they consent, the status moves to `InvitationSent`. Call [`sendAccountMembershipInviteNotification`](https://docs.swan.io/topics/accounts/memberships/guide-resend-invitation) next. Required fields depend on the account’s country and the permissions you grant, so check the [country requirements](https://docs.swan.io/topics/accounts/memberships#country-req) first.

## Example: how to invite an accountant with view-only access

This example adds an accountant to a French account. They can view the account and nothing else.

### Mutation

```graphql
mutation AddAccountMembership($input: AddAccountMembershipInput!) {
  addAccountMembership(input: $input) {
    __typename
    ... on AddAccountMembershipSuccessPayload {
      accountMembership {
        id
        statusInfo {
          status
          ... on AccountMembershipConsentPendingStatusInfo {
            consent {
              consentUrl
            }
          }
        }
      }
    }
    ... on Rejection {
      message
    }
  }
}
```

`... on Rejection` returns the message for all six rejection types, and `__typename` tells you which one you got.

### Variables

```json
{
  "input": {
    "accountId": "7d3c1f0a-52b4-4e7e-9a86-0c1be2f4d915",
    "email": "claire.moreau@example.com",
    "restrictedTo": {
      "firstName": "Claire",
      "lastName": "Moreau",
      "phoneNumber": "+33639980142"
    },
    "canViewAccount": true,
    "canManageBeneficiaries": false,
    "canInitiatePayments": false,
    "canManageAccountMembership": false,
    "canManageCards": false,
    "consentRedirectUrl": "https://app.example.com/members/consent"
  }
}
```

- **`canManageCards`** is optional. If you leave it out, it takes the value of `canManageAccountMembership`, so it’s safer to set it.
- **`birthDate`** isn’t needed here. It’s required as soon as you grant any permission other than `canViewAccount`.
- **`consentRedirectUrl`** must be one of the redirect URLs registered in your Dashboard.

### Example response

> **Note:** This is an example with made-up values, not a real API response.

```json
{
  "data": {
    "addAccountMembership": {
      "__typename": "AddAccountMembershipSuccessPayload",
      "accountMembership": {
        "id": "b1e6a4d2-3f9c-4c58-8d27-6a5f90c7e314",
        "statusInfo": {
          "status": "ConsentPending",
          "consent": {
            "consentUrl": "https://identity.swan.io/consent?consentId=e94f7b08-1c6d-4a35-b2f1-83d05c9ae762&env=Sandbox"
          }
        }
      }
    }
  }
}
```

Store the membership `id`. You need it to send the invitation and to bind the new member to the account.

## Possible rejections

*For product managers*

A rejection comes back instead of a new membership. The person inviting can correct the request and try again.

### The inviter tried to give a permission they don’t have

`PermissionCannotBeGrantedRejection`

**What it means for the user:** members can only pass on permissions they hold themselves. For example, a team lead who can’t manage cards can’t invite a colleague who can.

**Next step:** the inviter removes that permission and sends the request again. If the colleague does need it, someone who has both that permission and the right to manage members can [invite them](https://docs.swan.io/topics/accounts/memberships#permissions) or [add the permission later](https://docs.swan.io/topics/accounts/memberships/guide-update).

### The phone number is missing

`MissingPhoneNumberRestrictionRejection`

**What it means for the user:** the inviter left out the phone number but chose permissions that require one: managing beneficiaries, sending payments, or managing members.

**Next step:** the inviter adds the colleague’s mobile number, with `+` and the country code. If they don’t have the number, the docs describe [email-only invitations](https://docs.swan.io/topics/accounts/memberships#invite), limited to viewing the account and managing cards. Check that this option is available to you first (see the question below).

## Question for engineering before publishing

**Can every project invite a member without a phone number today, or is it still behind a feature toggle?**

The docs give two answers:

- [Account memberships](https://docs.swan.io/topics/accounts/memberships#invite) presents email-only invitations as available and only requires a phone number for three permissions.
- The [`RestrictedToInput`](https://api-reference.swan.io/inputs/restricted-to-input) reference says the phone number “will remain mandatory at the invitation (despite being optional in the Graph) until the new flow is delivered. It is hidden behind a feature toggle”.

The answer decides whether a partner can make the phone field optional in their invite form, and whether the email-only step above is safe to recommend. Until it’s confirmed, the example includes a phone number, which is valid in both cases.
