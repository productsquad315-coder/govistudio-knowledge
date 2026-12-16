# Make Integration Failures Visible

*Engineering · GoviStudio knowledge library*

A green job status can hide a failed downstream update. Track the business outcome at each important boundary.

## Correlate the path
Assign a reference to the incoming request and carry it through connected systems. Record timestamps and status transitions without including unnecessary payload data.

## Alert on action
Define which failures require immediate attention and which can enter a retry queue. Send alerts to the team able to resolve them.

## Investigate a sample
Trace one failed request from start to finish. Check whether the final system received the update. Use findings to improve the runbook and alert thresholds.

## Worked example

A booking appears in the intake system but not the scheduling tool. Trace its reference through validation, queue and destination. If the destination rejected it, show the reason and owner in the exception queue.

---

For more on the publisher’s software work, visit [GoviStudio](https://www.govistudio.com/).

*This article was prepared with AI assistance. Examples are illustrative.*
