---
name: invoice-approval
description: Check a contractor invoice against Jira, Revolut People and Jira Service Management records, then approve the hours or raise a discrepancy.
---

# Invoice Approval

Check one contractor invoice against work records and either record the approver's approval on the Jira invoicing ticket or raise a discrepancy for a person. The approval is for the approver's own tier only. This skill never approves payment, and it never approves for a higher tier.

## Integrations

- **Jira MCP:** read logged hours and work type, find the invoicing ticket, and update it.
- **Jira Service Management MCP:** read the days the contractor was on the on-call rota.
- **Revolut People:** read the contractor's days worked and days off. Revolut People has no MCP server, so the agent uses a browser tool that can read the page's network requests (for example Chrome DevTools). See "Reading Revolut People" below.

Use the actual tool names exposed by the connected servers; do not assume names.

## Inputs

- The labelled invoice email: contractor, invoice period, hourly rate, claimed hours (regular and on-call), claimed work days and on-call days, and the invoice total
- Jira invoicing project and the approver's name
- The status that means approval is needed, and the status the ticket moves to next
- Regular working hours, and the pay multipliers for on-call work (example defaults: 1.5 outside working hours, 2 for the whole of a weekend day)
- Approver access to Revolut People, and the path to the time-off extraction script (Python). The script takes a session token, a contractor and a period, and returns one record per day: worked or off, and the reason if off

If any value is missing, stop and report it. Do not infer rates, multipliers or statuses.

## Reading Revolut People

The approver's own account is the only account used. The browser should already be signed in. When the session has expired, the agent signs back in through the browser's own saved sign-in (for example the browser or password manager filling the form), so the credentials never pass through the agent's instructions, messages or output. If no saved sign-in is available, or a one-time code is required, stop and ask the approver to sign in.

The agent does not call Revolut People itself. It authenticates, then a Python script makes the requests and returns the data.

1. Open the Revolut People site in the browser tool and go to the team's time-off view. If the session has expired and the site shows its sign-in page, sign back in as described above. The session then stays valid until inactivity signs it out.
2. Open the browser's network tools and find the request the page makes to load the team's time off. Its `Authorization` header carries a bearer token (a JWT) for the signed-in session. Read the token.
3. Run the time-off extraction script, passing it the token, the contractor and the invoice period. The script makes read-only requests for that contractor and that period only, and returns the days worked and days off (with the reason for each day off) as data.
4. Use the script's output in the checks below. If the script reports an unauthorised response, the session has expired: sign in again, read a fresh token and run the script once more. If it still fails, stop and report it.
5. Hold the token in memory for the run only. Pass it to the script as an argument or environment variable for that call, and never write it to a ticket, a comment, a message, a file or this repository, and never include it in the output.
6. Never change anything in Revolut People.

## Steps

1. Read the email and extract the inputs above.
2. Find the invoicing ticket for that contractor and period that is assigned to the approver in the approval-needed status. If there is no match or more than one, stop and report it.
3. From Jira, read the hours logged by the contractor in the period, and whether each entry is regular work or on-call.
4. From Revolut People, read the contractor's days worked and days off for the period, as described above. Days off include holidays.
5. From Jira Service Management, read the days the contractor was on the on-call rota.
6. Calculate the expected amount:
   - regular hours at the hourly rate;
   - on-call hours outside working hours at the rate times the out-of-hours multiplier;
   - on-call hours on a weekend day at the rate times the weekend multiplier.
7. Compare the invoice with the records. Each check passes or fails; there is no tolerance:
   - claimed hours equal the logged hours;
   - claimed work days equal the days worked, with no work claimed on days off;
   - claimed on-call days equal the days on the rota;
   - the invoice total equals the expected amount.
8. If any check fails, raise a discrepancy: list each failed check with the claimed figure and the recorded figure. Leave the ticket in its current status and do not contact the contractor. The approver resolves it manually.
9. If every check passes, record the approval for the approver's tier on the ticket (write "approved"), move it to the next status, and read the ticket back to confirm. Line management approves at the next tier; this skill does not.

## Stop Conditions

Stop and report instead of approving if:

- an input is missing or ambiguous;
- more than one ticket matches;
- Revolut People, Jira or Jira Service Management cannot be read;
- a record is missing for any day in the period.

## Output

Return:

- contractor and invoice period;
- the result of each check;
- the expected amount and the invoice total;
- status: `approved` or `discrepancy`;
- the ticket and its new status, if approved.

Never include a token, password or any credential in the output.
