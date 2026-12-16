# Write Acceptance Criteria for a Small Software Pilot

*Industry operations · GoviStudio knowledge library*

A pilot is easier to evaluate when the team agrees on observable results before implementation. Acceptance criteria should describe behavior someone can verify.

## Name the scenario
State the input, expected action and visible result. For example, a test enquiry should appear once in the assigned queue with its source reference.

## Include failure cases
Describe what happens when a required field is missing or a connected service is unavailable. Identify who receives the exception and how it can be retried.

## Review with users
Ask the process owner to run the scenarios using test data. Record evidence and unresolved issues. Decide whether to expand only after reviewing the results.

## Worked example

A pilot routes a test enquiry to a shared queue. Acceptance requires one item with the original reference and an assigned owner. Disconnect the destination in a test run and verify the request enters a visible retry or review state.

---

See [GoviStudio’s industry software and automation work](https://www.govistudio.com/what-we-build/).

*This article was prepared with AI assistance. Examples are illustrative.*
