# Reconcile Data Before Switching Systems

*Engineering · GoviStudio knowledge library*

A migration is complete when the destination supports the intended work and the records reconcile. File transfer alone is insufficient.

## Map the fields
Document source and destination fields, required values and transformations. Identify records with missing identifiers or ambiguous matches.

## Run a trial
Import a representative sample into a test destination. Compare counts, key fields and relationships. Review rejected records with the data owner.

## Plan the cutover
Agree when edits stop or how changes are captured during migration. Keep a rollback plan and verify a final reconciliation before redirecting users.

## Worked example

A trial import moves 500 customer records and rejects 12 with missing references. Account for all 500, correct the source records and retry the rejects. Check relationships to orders before switching users to the new system.

---

For more on the publisher’s software work, visit [GoviStudio](https://www.govistudio.com/).

*This article was prepared with AI assistance. Examples are illustrative.*
