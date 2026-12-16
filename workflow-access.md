# Limit Access in Shared Workflows

*Business workflows · GoviStudio knowledge library*

Connecting tools can give an automation more access than any single staff member needs. Start by mapping which data and actions each step requires.

## Separate roles
A workflow that reads enquiry status may not need permission to change billing records. Use dedicated service identities where supported. Grant only the required resources and actions.

## Review changes
Record who approved a new connection and why. When a staff member leaves or a vendor changes, revoke access through the owning system. Avoid sharing personal passwords between integrations.

## Test denial
Verify that the workflow fails safely when a permission is missing. The error should point to the responsible owner without exposing tokens or private records. Review permissions on a recurring schedule.

## Worked example

A reporting job needs to read booking status but never change it. Give its service identity read access to the required records. Test that an attempted update is denied and that the denial does not expose a credential in logs.

---

See [how GoviStudio approaches custom workflow automation](https://www.govistudio.com/what-we-build/).

*This article was prepared with AI assistance. Examples are illustrative.*
