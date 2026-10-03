# Platform ownership

Platform ownership becomes useful when it explains who makes specific decisions and who performs the resulting work. The number of roles depends on the service, its consumers and the organisation's authority model.

## Distinguish platform and workload responsibilities

The platform team may provide shared identity integration, networking, logging and deployment capabilities. A workload team may still own application behaviour, data, releases and recovery within that platform. Security, finance and suppliers can hold additional responsibilities.

For a cloud landing zone, agreeing who builds the foundation does not by itself establish who will operate it or support the applications using it. Those assignments need an explicit mandate, capacity and funding.

## Questions to settle together

| Decision or activity | Responsibility to clarify |
|---|---|
| Service scope and roadmap | Who decides what the platform provides and how requests are prioritised? |
| Platform operation | Who maintains the shared components and responds when they fail? |
| Workload operation | Who supports the application, its data and its dependencies? |
| Access and configuration | Which changes may consumers make, within which boundaries? |
| Security and exceptions | Who sets requirements, implements controls, verifies them and accepts residual risk? |
| Cost and capacity | Who funds shared capacity and workload-specific consumption? |
| Cross-team incidents | Who coordinates the response when the cause or ownership is unclear? |

Name the responsible parties and the decision or escalation path. Test the arrangement against an incident, a release and a request for an exception; gaps are easier to see in those scenarios than in a role diagram alone.

## Delegate access deliberately

Self-service can include administrative permissions within a workload boundary. Agree the scope, supported configuration, logging and recovery arrangements. The relevant question is whether a consumer can affect a shared service beyond its mandate.

Capture the agreed responsibilities in the [service readiness review](templates/service-readiness.md) and revisit them when the platform's scope changes.
