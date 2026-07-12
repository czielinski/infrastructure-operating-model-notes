# Build to run

Regular operations is the default state of any technology; the build phase is the exception. Most organizations invert this and treat go-live as the finish line. That is how services end up in production with no owner, no runbook, and one person who knows how they work.

## The shape of a clean transition

Foundation, pilot, scale, run. Between each stage sits a checkpoint, and between scale and run sits the one that matters: the handover into regular operations. It is an acceptance by the service owner, not a handover by the project. The receiving side decides whether the service is operable.

## Ten handover criteria

1. A named service owner exists and has accepted the service.
2. The operating team is trained and the knowledge sits with at least two people.
3. A runbook exists, including standard changes and known failure modes.
4. Monitoring and alerting are live, with agreed thresholds.
5. Backup and restore have been tested, not just configured.
6. The security review is done and access follows standard roles with least privilege.
7. The support path and service levels are defined and published.
8. Capacity and cost are modeled and budgeted.
9. A lifecycle plan exists: patching, upgrades, end of life.
10. The exception list is empty, or every exception has an owner and a date.

If a criterion cannot be met, that is useful information. It means the service is not done, however the project plan feels about it.
