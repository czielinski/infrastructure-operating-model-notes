# Infrastructure operating models: who runs the shared service?

Moving several teams onto one platform can leave them with several ways to request access, escalate an incident or introduce a change. I use two checks: can people find the standard route, and does someone have the authority and capacity to act when it fails?

## Working templates

- **[Ownership map](templates/ownership-map.md)**. Use the example of a shared collaboration service to separate who decides, who does the work and who provides cover. A blank worksheet follows the example.
- **[Service readiness review](templates/service-readiness.md)**. Walk through support, monitoring, recovery, security, cost and exit with the team that will take the service into operation.

## Three recurring decisions

| Situation | What to settle |
| --- | --- |
| [Introducing a platform](platform-ownership.md) | Which decisions belong to the platform team and which stay with the teams using it? |
| [Moving from project to operations](build-to-run.md) | Who accepts the service and has time to test, change and support it after the project ends? |
| [Using an external provider](sourcing-guardrails.md) | What can the provider do independently, and which responsibilities must stay in the organisation? |

For a related architecture decision, see [when to consolidate monitoring platforms](https://github.com/czielinski/architecture-governance-notes/blob/main/platform-consolidation.md). Two tools may still need only one incident process.

[Christian Zielinski](https://czielinski.de/) · Personal notes and templates, not an employer's policy · [CC BY 4.0](LICENSE)
