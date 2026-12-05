# Invoicing approval agent

## Workflow

![Contractor invoice approval workflow](invoicing-flow.svg)

1. Gmail labels incoming emails that request approval of a contractor invoice.
   The email hook sends the labeled request to Claude, which starts a session.
2. Claude retrieves supporting information through MCP:
   - **Jira:** hours worked and whether the work was regular work or on-call.
   - **Revolut People:** number of days worked.
   - **Jira Service Management:** number of days spent on the on-call rota.
3. Claude calculates the invoice amount using the hourly rate on the invoice
   and the contractor's claimed work and on-call days, then compares it with
   the retrieved work records.
4. If there is a discrepancy, Claude raises it for manual intervention.
5. If there is no discrepancy, Claude uses MCP to update the Jira invoicing
   ticket to approve the hours, move it to the next workflow stage, and
   escalate it to engineering leadership for payment approval.
