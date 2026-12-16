# Test Duplicate Requests Without Duplicate Outcomes

*Engineering · GoviStudio knowledge library*

A client may repeat a request after a timeout. For operations that support idempotency, repeated attempts should lead to one intended business action.

## Establish the contract
Ask the API owner how keys are scoped and how long they remain valid. Identify the expected response when the same key is sent with a different payload.

## Simulate a retry
In a test environment, send the same request twice with the same key. Compare resource references and inspect the resulting record count.

## Test uncertainty
Simulate a lost response after acceptance where the test setup allows it. Confirm that a retry does not create a second record. Document behavior outside the key's validity window.

## Worked example

Submit an approved test order twice with the same idempotency key. Check that both responses refer to the same order and that only one order exists. Repeat with a changed payload only if the contract specifies the expected conflict behavior.

---

For more on the publisher’s software work, visit [GoviStudio](https://www.govistudio.com/).

*This article was prepared with AI assistance. Examples are illustrative.*
