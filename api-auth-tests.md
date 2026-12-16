# Verify API Authorization With Test Accounts

*Engineering · GoviStudio knowledge library*

Authentication establishes identity while authorization determines what that identity may do. Test both using approved accounts and isolated data.

## Create a role matrix
List the operations each test role may perform. Include a case with no credentials, an expired test credential and a valid account lacking the required role.

## Verify resource boundaries
Create separate test records for two tenants. Confirm that one tenant cannot read or modify the other's records. Check responses for unintended data disclosure.

## Preserve evidence
Record the role, operation and result without storing tokens in reports. Ask the service owner to review unexpected access before broadening the test run.

## Worked example

In a test environment, create one record for tenant A and another for tenant B. Use A's approved test account to request B's record. Confirm access is denied without exposing B's data, then verify A can still read its own record.

---

For more on the publisher’s software work, visit [GoviStudio](https://www.govistudio.com/).

*This article was prepared with AI assistance. Examples are illustrative.*
