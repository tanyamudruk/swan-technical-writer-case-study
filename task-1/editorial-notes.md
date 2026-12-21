## How I wrote and checked the audit

I used Claude to read the three pages and list possible problems (more than 5). I then checked every quote against the live pages on 21 December 2026. I dropped findings that were vague or relied on guesses, and rewrote the rest.

## Questions before publishing

- **Product (memberships and cards):** Can a cardholder with no permissions see their own transactions? This decides item 1.
- **Product (memberships):** Can a member in `BindingUserError` still see account and card information, or does it depend on the partner’s interface? This decides item 4.
- **Product (memberships):** Is “inviter” the right word for whoever gives consent? Step 2 of Add a membership also names the account holder and the legal representative. This affects the wording of item 2.

Items 3 and 5 need no check, because the pages themselves show the right answer.

## Time spent

45 min–1 hour.
