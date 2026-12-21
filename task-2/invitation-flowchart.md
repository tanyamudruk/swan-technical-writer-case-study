# Account membership statuses at a glance

A visual companion to the [support guide](support-guide.md). GitHub draws this diagram automatically.

```mermaid
flowchart TD
    A[Member with canManageAccountMembership<br/>adds the person] --> B([ConsentPending])
    B -->|Consent given| C([InvitationSent])
    B -->|No consent, or<br/>invitation expired| X([Disabled])
    C -->|Person accepts and<br/>information matches| E([Enabled])
    C -->|Person accepts but<br/>information doesn't match| F([BindingUserError])
    C -->|Person declines| X
    F -->|Mismatch resolved| E
    E -->|Suspended by the partner, the<br/>legal representative, or Swan| S([Suspended])
    S -->|Previous status restored| E
    S -->|Cancelled| X

    classDef ok fill:#e6f4ea,stroke:#1e7e34,color:#000;
    classDef wait fill:#fff8e1,stroke:#b8860b,color:#000;
    classDef bad fill:#fdecea,stroke:#b02a37,color:#000;
    class E ok;
    class B,C,S wait;
    class F,X bad;
```

**Colours:** green means the member can use the account, amber means someone needs to act, and red means the membership is blocked or closed.

**Source:** statuses and transitions from the statuses table in [Account memberships](https://docs.swan.io/topics/accounts/memberships). The diagram shows `Suspended` returning to `Enabled`. The docs say "restore the previous status", which is usually `Enabled`.
