# Task 3: Editorial notes

## How I wrote and checked it

I used Claude to read the API reference and the memberships docs, write the first draft, and check the example. The mutation and variables were validated with the `graphql` JavaScript library against a partial schema copied from the reference pages on 21 December 2026. The response was compared with the same types. Nothing was run against the API.

**Checked against the API reference:** field names, types, and required fields in the mutation, variables, and response.

**Still needs testing in Sandbox:**

- The call succeeds with these permissions and returns `ConsentPending`.
- The IDs and the consent URL have the format shown. The URL follows the example in [Add a membership](https://docs.swan.io/topics/accounts/memberships/guide-add-one#get-consent).

## If I had more time

- Run the example in Sandbox, trigger both rejections, and add their real messages.
- Write one entry for each of the other four rejections.

## Time spent

Less than an hour.
