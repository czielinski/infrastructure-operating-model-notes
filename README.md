# Running shared infrastructure

A database administrator finishes a restore. The application still can’t read the data. Who can say that the service is back?

I use examples like this to work out where the job of the infrastructure team ends and where an application team or supplier needs to take over. The distinction matters just as much for a service in a sovereign cloud as it does for a database on a server in the data centre.

## Two worksheets

The [ownership map](templates/ownership-map.md) starts with a database restore. A second example covers access to a shared workspace. There’s a blank copy for your own service.

The [service readiness review](templates/service-readiness.md) is for the team that will take over a new service. Try it during the pilot, when there’s still time to change the design.

## Notes

- [Platform ownership](platform-ownership.md): which decisions stay with the teams using the service.
- [Build to run](build-to-run.md): how to agree on a handover with the receiving team.
- [Working with an external provider](sourcing-guardrails.md): what a supplier can decide independently.

There’s a related [monitoring example](https://github.com/czielinski/architecture-governance-notes/blob/main/platform-consolidation.md) in my architecture notes. Two tools remain in use, but both follow the same incident process.

[Christian Zielinski](https://czielinski.de/) · Personal notes and examples · [CC BY 4.0](LICENSE)
