# Who owns what on a shared platform?

A service can involve several teams. For each decision I want to know which one person can make it, which colleagues can act on it and who covers an absence. The two examples below are fictional.

## Example: restoring a production database

A database restore finishes at 09:20. The application team can sign in but cannot save a transaction. The database administrator’s work is complete for now. The incident is still open.

| Decision or outcome | Accountable role | Who does the work | What the next person needs |
| --- | --- | --- | --- |
| Agree how much data the service can afford to lose | Business service owner | Business and application teams | Agreed recovery point and dependencies |
| Select the recovery point for this incident | Designated recovery lead | Application and database teams check the available copies | Time selected, likely impact and any required approval |
| Restore the database | Database operations lead | Database administrators or the contracted provider | Copy used, completion time and result of the restore checks |
| Check that the application works again | Application owner | Application support and a business representative | Result of an agreed functional test, including a write where appropriate |
| Confirm service recovery and tell affected users | Incident lead | Incident team and service desk | Confirmation from the service owner, outstanding issues and next update |

If the database runs in a sovereign cloud, check where the provider’s restore service ends. A successful provider ticket can establish that a database was restored. The application team still needs to test the business workflow.

For a service subject to audit, try reconstructing the decision from the retained records a few months later. An engineer who wasn’t on the call should be able to tell why that copy was selected and who accepted the result.

## Example: a shared collaboration service

| Decision or outcome | One accountable role | Who does the work | Evidence that the boundary works |
| --- | --- | --- | --- |
| Define the standard workspace and its supported features | Collaboration service owner | Platform engineers with security and support | One published service description and request route |
| Decide who needs access to a particular workspace | Workspace owner | A delegated administrator | A recorded decision and a tested removal process |
| Restore the platform after a service-wide failure | Platform operations lead | Duty team and supplier | An exercise reaches the right duty team outside office hours |
| Coordinate an incident that affects several services | Incident manager | Responders for the affected services | One incident record with the next update time and the name of the person taking over |
| Retire the previous tool | Migration lead | Application teams, procurement and operations | Remaining dependencies resolved, required records retained and contract closed |

The workspace owner decides who can read the team’s documents. The operations lead handles a failure of the collaboration service. Those are different decisions even when the requests arrive in the same queue.

## Reusable worksheet

**Service and scope:**  
**Standard route for a request:**  
**Where to report a failure:**  
**Who can approve a departure from the standard, and when is it reviewed?**

| Decision or outcome | Accountable role | Delivery team and cover | Required consultation or approval | Evidence / next action |
| --- | --- | --- | --- | --- |
| | | | | |
| | | | | |
| | | | | |

Use a role with the authority to make the decision. Keep a current rota or deputy arrangement separately. One accountable role can have several qualified people covering it. Preserve any required independent approvals.

## Walk it through

1. A new team requests the service. Can it find one route without knowing the organisation chart?
2. The service fails outside office hours. Can the first responder reach someone with authority and access?
3. A department requests a second tool. Who checks the unmet requirement, decides on the exception and owns the additional work?
4. The old service is no longer needed. Who can confirm that charges, integrations and support arrangements have ended?

If two people give different answers, record the unresolved decision against a named role and agree a date to resolve it.

[Service readiness review](service-readiness.md) · [Back to infrastructure operating models](../README.md)
