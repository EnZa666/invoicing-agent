# Invoicing approval agent

An agent that checks contractor invoices against work records and records the approver's approval, ready for line management to approve at the next tier.

## Status

This describes an automation I built and ran in production for a former employer. This repository is a generic recreation of it:

- It contains no code, data, ticket fields, rates or contractor information from that employer.
- Names of statuses, rates and multipliers are configuration, not the original values.

## What it replaces

Each month, for every contractor, a person had to:

1. collect the contractor's days worked and holidays;
2. collect their on-call rota days;
3. calculate the amount from the hourly rate on the invoice;
4. match that amount to the invoice, and chase any discrepancy.

That took about 15 minutes per contractor when the figures agreed, and longer when they did not. The agent does all four steps. A person only sees the invoices that do not match, and a person still approves the payment.

## What made it hard

- **No API for Revolut People.** There was no MCP server for it, so the agent read the approver's signed-in browser session. It took the bearer token (a JWT) from the site's network requests in DevTools and used it to read the team's time off. The token was short-lived, so the agent had to sign in again whenever the session had expired. Once signed in, the session stayed valid until inactivity signed it out. A Python script made the requests with the token the agent passed it, and returned the data. The script is not included in this repository. The skill documents what it takes (a token, a contractor and a period) and what it returns (one record per day: worked or off, with the reason if off).
- **Pay depends on the day and the time.** On-call hours outside working hours paid 1.5 times the rate, and weekend on-call days paid 2 times. The agent had to classify every logged hour before it could calculate the amount.
- **Three systems had to agree.** Hours came from Jira, days worked and holidays from Revolut People, and on-call days from the Jira Service Management rota. A claim passed only when all of them matched the invoice.
- **No tolerance.** Hours matched or they did not. Any difference went to a person.
- **Event-driven, not polled.** A Gmail rule labelled approval requests and a hook started a Claude session for each one. Polling the inbox with a model would have cost far more.
- **Tiered approval.** The agent wrote "approved" for the approver's tier only. Line management approved at the next tier, and the agent never approved payment.

## Workflow

```mermaid
flowchart TD
    A["Contractor emails an invoice<br/>approval request"] --> B["Gmail rule labels the message"]
    B --> C["Email hook sends the labelled request<br/>and starts a Claude session"]
    C --> D["<b>Jira (MCP)</b><br/>hours worked, regular or on-call"]
    C --> E["<b>Revolut People (browser token + Python script)</b><br/>days worked and days off"]
    C --> F["<b>Jira Service Management (MCP)</b><br/>days on the on-call rota"]
    D --> G
    E --> G
    F --> G
    G["Calculate the amount from the invoice<br/>hourly rate and on-call multipliers,<br/>then check hours, days and total<br/>against the retrieved records"]
    G --> H{"Discrepancy?"}
    H -->|yes| I["Raise for manual intervention<br/>and pause automated approval"]
    H -->|no| J["<b>Jira (MCP)</b><br/>write #quot;approved#quot; for the approver's tier<br/>on the invoicing ticket and move it on"]
    J --> K["Line management approves<br/>at the next tier"]

    classDef human fill:#fff4d6,stroke:#b8860b,color:#000
    classDef fail fill:#fde8e8,stroke:#c0392b,color:#000
    class K human
    class I fail
```

1. Gmail labels incoming emails that request approval of a contractor invoice.
   The email hook sends the labelled request to Claude, which starts a session.
   Claude only runs when a labelled email arrives. Polling the inbox with a
   model would cost far more.
2. Claude retrieves supporting information:
   - **Jira (MCP):** hours worked and whether the work was regular work or on-call.
   - **Revolut People:** days worked and days off, including holidays. It has
     no MCP server. Claude signs in through the browser when the session has
     expired, reads the session's authentication token (a JWT) from the site's
     network requests in DevTools, and passes it to a Python script. The
     script makes read-only requests for the team's time off and returns the
     data to Claude. The token is held in memory only and never stored.
   - **Jira Service Management (MCP):** number of days spent on the on-call rota.
3. Claude calculates the invoice amount from the hourly rate on the invoice.
   Regular hours are paid at the rate, on-call hours outside working hours at
   1.5 times, and weekend on-call days at 2 times. It then checks the claimed
   hours, days and total against the retrieved records.
4. Hours either match or they do not; there is no tolerance. If any check
   fails, Claude raises it for manual intervention.
5. If there is no discrepancy, Claude uses MCP to update the Jira invoicing
   ticket, which is assigned to the approver in an approval-needed status. It
   writes "approved" for the approver's tier and moves the ticket to the next
   workflow stage, where line management approves at the next tier.

## Skill

[Invoice approval](skills/invoice-approval/SKILL.md) holds the instructions for the agent. Copy the folder into your project's `.claude/skills/` and connect the Jira and Jira Service Management MCP servers.

Automated hours approval is not payment authorisation. A person approves the payment.
