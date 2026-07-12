# Platform ownership

Three roles are enough to make ownership of a platform service unambiguous. More than three usually means someone is avoiding a decision.

**Owner.** Accountable for the service as a whole: scope, standards, roadmap, cost, risk. There is exactly one owner per platform service. The owner decides what the service is and is not.

**Operator.** Responsible for running the service inside the standards the owner sets: availability, changes, incidents, capacity. Owner and operator can be the same team, but the accountability stays distinct.

**Consumer.** Uses the service through its defined interface: the service catalog entry, the request path, the documented configuration options. Consumers get reliability and speed in exchange for staying on the paved road.

## A minimal responsibility split

| Activity | Owner | Operator | Consumer |
|---|---|---|---|
| Define the service and its standards | A | C | C |
| Operate, patch, monitor | A | R | I |
| Request and consume | C | I | R |
| Approve exceptions | A | C | I |

A: accountable · R: responsible · C: consulted · I: informed

## Two rules that carry most of the weight

**One owner per service.** Where two units share ownership, escalations replace decisions.

**No consumer admin rights.** The moment consumers can change the platform underneath its interface, the interface stops meaning anything, and with it the operating model.
