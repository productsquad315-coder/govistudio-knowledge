# Build Test Fixtures That Can Be Repeated

*Engineering · GoviStudio knowledge library*

Integration tests become hard to trust when they depend on yesterday's records. Create a small, controlled fixture with a clear lifecycle.

## Own the data
Use a dedicated test environment and a unique run reference. Create only the records the scenario requires. Prefer synthetic identities and avoid copying production records.

## Clean up carefully
Track every created resource. Remove or reset only resources owned by the run. If cleanup fails, report the references for an authorized operator.

## Check repeatability
Run the same scenario twice and compare outcomes. A second run should not depend on a leftover record or overwrite another team's data.

## Worked example

Create a synthetic customer and two orders with a run-specific reference. Record the created identifiers. After the test, remove only those records. If cleanup fails, report the identifiers to the environment owner.

---

For more on the publisher’s software work, visit [GoviStudio](https://www.govistudio.com/).

*This article was prepared with AI assistance. Examples are illustrative.*
