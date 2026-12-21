# Pages reviewed

Read on docs.swan.io on 21 December 2026:

1. [Account memberships](https://docs.swan.io/topics/accounts/memberships) 
2. [Add a membership](https://docs.swan.io/topics/accounts/memberships/guide-add-one)
3. [Troubleshoot user binding errors](https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors)

# How I ranked problems

I ranked a problem higher when a reader who trusts the page would do the wrong thing, and when it affects more readers. 

## 1. The overview says two opposite things about transaction history

Sentences pulled from account memberships, [Membership permissions](https://docs.swan.io/topics/accounts/memberships#permissions) table (`canViewAccount` row) and [Managing cards](https://docs.swan.io/topics/accounts/memberships#permissions-cards).

> “Cardholders with the `canViewAccount` permission can view their own transaction history, even if they have no other permissions.”

> “Please note that cardholders without the `canViewAccount` permission can view their own transaction history, even if they have no other permissions.”

This is about access rights, and the page gives two contradictory, confusing answers. A partner who builds permissions into their product can show members data they shouldn’t see, or hide data they should see. Pages are usually read in parts, so a reader is likely to find only one of the two sentences.

I would check with the product manager for memberships or cards.

Can a cardholder who has no permissions see their own transactions, in Web Banking and through the API? Does “their own transaction history” mean only transactions made with their own cards?

**Exact change (if the product confirms my assumption above):**

- In the `canViewAccount` row in a table, remove completely: “Cardholders with the `canViewAccount` permission can view their own transaction history, even if they have no other permissions.”
- In Managing cards, replace the sentence with: “Cardholders without the `canViewAccount` permission can still view the transaction history of their own cards.”
  - “Of their own cards” is only right if the product confirms it. Otherwise, keep “their own transaction history”.

## 2. The ConsentPending status says the wrong person gives consent

Sentences pulled from [Account membership statuses](https://docs.swan.io/topics/accounts/memberships#statuses), the `ConsentPending` row:

> “An account membership request was sent using the `addAccountMembership` mutation and is waiting for the **inviter’s** consent.”

> “If the **invited account member** consents, the status moves to `InvitationSent`”

> “The account membership status moves to `Disabled` if the **inviter** opens the consent flow but doesn’t consent, or if the invitation expires before the invited member consents.”

The same row first says the inviter consents, then says the invited member does. In this case, I assume the inviter was actually meant, as [Step 2](https://docs.swan.io/topics/accounts/memberships/guide-add-one#get-consent) says: “Send the `consentUrl` to the account holder, the account’s legal representative, or the account member with `canManageAccountMembership` permissions.”

At this point, the invited person hasn’t been sent anything yet. The invitation only goes out at `InvitationSent`.

A partner reading this row can send the consent link to the person they’re inviting, who can’t give consent. A support agent can tell a user to “consent” when the user has nothing to do yet.

**Exact change:**

- “If the invited account member consents” → “If the inviter consents”
- “before the invited member consents” → “before the inviter consents”

## 3. The overview says members can be invited by phone number alone

Pulled from [Inviting members](https://docs.swan.io/topics/accounts/memberships#invite):

> “You can invite account members by phone number or by verified email.”

The table right below it has only two methods: “Inviter provides phone number and email” and “Inviter provides email only”. The [Country requirements](https://docs.swan.io/topics/accounts/memberships#country-req) table marks `email` as ● REQ in all six countries. An email address is always needed, so there’s no phone-only invitation.

A partner designing their invite form could make email optional and get rejected calls. I ranked it lower in this list because the table right below the sentence gives the correct answer.

**Exact change:** “You can invite account members with an email address and a phone number, or with an email address only.”

## 4. Two pages disagree on what a member with a binding error can see

Sentences from [Binding user errors](https://docs.swan.io/topics/accounts/memberships#binding-errors):

> “Account members whose membership status is `BindingUserError` can still access basic account and card information, but they can’t perform any sensitive operations, such as making a transfer or viewing their card numbers.”

and from [Understand binding errors](https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors#understand-binding-errors):

> “Until the error is resolved, the member can’t perform sensitive operations. What the member can see depends on your integration. They may still be able to view account or card information, or they may not be able to access anything.”

Both pages agree that sensitive operations are blocked. They disagree on what the member can still see: the overview says basic account and card information is always available, and the troubleshooting guide says the member may see nothing.

This is one of the first questions a blocked user asks support. An agent reading the overview could promise a user access they don’t have. A partner could also build their interface around information that isn’t there. I put it below items 2 and 3, which can make an invitation fail, because both pages agree on what matters most: the member can’t move money.

I would check with the product manager for memberships. Does the API itself let a `BindingUserError` member read account and card information, with only the partner’s interface deciding what to show? Or does Swan restrict it in some cases?

**Exact change (if the product confirms the troubleshooting guide is right):** in the overview, replace the sentence with:

> “Account members whose membership status is `BindingUserError` can’t perform any sensitive operations, such as making a transfer or viewing their card numbers. Whether they can still view account and card information depends on your integration.”

## 5. A “sign up” link opens the identification page

Sentence pulled from [Binding user errors](https://docs.swan.io/topics/accounts/memberships#binding-errors):

> “If you [invited the account member](https://docs.swan.io/topics/accounts/memberships/#invite) by verified email, the email you provided might not match the email they used to [sign up](https://docs.swan.io/topics/users/identifications/), or they might not have verified their email yet.”

The link on “sign up” goes to `/topics/users/identifications/`, the user identification page. Two bullets above, in the same list, “signing up for an account” links to `/topics/users/#signup`, the sign-up section.

Sign-up and identification are two different steps, and the same list gives them as two separate causes of a binding error. A reader who clicks to see where the sign-up email comes from instead lands on identification.

**Exact change:** point the “sign up” link to `/topics/users/#signup`.

# One thing to leave alone

I’d leave alone short facts that repeat across pages, when they’re one or two sentences and mean the same thing everywhere.

For example, the same fact appears on two pages.

[Binding user errors](https://docs.swan.io/topics/accounts/memberships#binding-errors):

> “After an account member’s status is `Enabled`, updating their personal details doesn’t cause a user binding error.”

[Understand binding errors](https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors#understand-binding-errors):

> “Binding errors only occur during initial binding. Updating personal details on an `Enabled` membership doesn’t cause a binding error.”

Readers usually land on one page, not the whole docs set. A developer reads the overview, and a support agent reads the troubleshooting guide. The repeat gives each of them the fact where they need it, without a link to follow. It’s only one sentence, so neither page gets harder to scan. Both versions also say the same thing, unlike items 1 and 4 in my list, where repeated information contradicts itself.

The risk is that one copy gets updated and the other doesn’t. Before publishing a rule change, I’d search the docs for its key terms, such as “personal details” and “Enabled”, and update every copy.

