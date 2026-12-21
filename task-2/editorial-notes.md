# Task 2: Editorial notes

## How I wrote and checked the guide

I made the first draft with Claude, based on my own description of the reader and the brief's requirements.
I then went through it point by point, correcting each line and checking it against Swan's docs.
After each point, I left an HTML comment in the guide's source saying how I verified it. Open the file in raw view to see them.

## What I included and left out

- **Included:** the brief's three questions (who can do what, how someone is invited, what to do when an invitation fails), plus when and how to contact Swan Support.
- **Left out:** changing the account administrator, identification steps in detail, and what happens to a member's cards when their membership is disabled. They're outside the brief's three questions and would push the guide past the word limit. Two of them already have partner-facing guides I'd link to: [Change an account administrator](https://docs.swan.io/topics/operations/guide-change-account-admin-legal-representative/) and [Manage user identification](https://docs.swan.io/topics/operations/guide-user-identification/).
## Assumptions

- **The Dashboard is read-only for memberships.** Based on "The Dashboard doesn't let you correct membership data directly" in [Troubleshoot user binding errors](https://docs.swan.io/topics/operations/guide-troubleshoot-binding-errors#spot-a-binding-error).
- **Web Banking's Conflict status means `BindingUserError`.** Based on [Resolve a user binding error](https://support.swan.io/hc/en-150/articles/20431032028829-Resolve-a-user-binding-error), which uses "Conflict" for binding errors. No page says the two are the same.

## Questions before publishing

- **Product:** Is Conflict in Web Banking always the same as `BindingUserError` in the Dashboard?
- **Legal (data protection):** What can an agent tell a user about which detail didn't match, for example the birth date the inviter entered?

## Extras

- [Status diagram](invitation-flowchart.md): how a membership moves between statuses, so agents can see where a user is stuck.
- [Support message suggestions](reply-templates.md): messages agents can adapt and send to users for each case in the guide.

## If I had more time

- **More failure cases.** Cover other mistakes and how to fix them, such as an invitation that expires before consent, an invitee who declines, or a user who already belongs to another account.
- **A test with real tickets.** Ask Support for the most common membership tickets, check the guide answers them, and have an agent try it on a live case.

## Time spent

About 2 hours.

