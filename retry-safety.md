# Make Repeated Workflow Runs Safe

*Business workflows · GoviStudio knowledge library*

A network timeout can leave a workflow unsure whether an action succeeded. Retrying blindly can create duplicate invoices, messages or records.

## Identify the operation
Give the business action a stable reference that survives retries. Where the receiving system supports an idempotency key, reuse the same key for the same action. A new request for a different action needs a new reference.

## Check before repeating
After a timeout, query the receiving system for the reference if possible. If the result remains uncertain, send it for review. Avoid retrying a write indefinitely.

## Test the failure window
Simulate a response lost after the receiver accepted the request. Verify that a retry produces one business outcome. Log the attempt count and final state without storing unnecessary customer data.

## Worked example

An invoice creation succeeds, but the response never reaches the caller. Look up the original action reference before retrying. If the invoice exists, record its identifier. If the lookup is inconclusive, request review rather than issuing another invoice.

---

See [how GoviStudio approaches custom workflow automation](https://www.govistudio.com/what-we-build/).

*This article was prepared with AI assistance. Examples are illustrative.*
