# AFG reference implementation

**Public release status — planning.** This repository contains evaluation scenarios. There is currently no public package, executable implementation or conformance suite here.

## Synthetic evaluation scenarios

| Scenario | Starting conditions | Expected observation to evaluate |
| --- | --- | --- |
| Exclusive alternatives | One slot and two mutually exclusive destinations | At most one delivery consumes the slot |
| Independent requests | One slot and two requests that can both execute | The provider avoids promising two deliveries |
| Permission change | An agreement exists and execution permission is withdrawn | The agreement remains distinguishable from current permission to act |
| Combined disclosures | Two individually permitted answers together reveal a protected fact | Reviewers can identify where the combined exposure requires a policy decision |

These are proposed checks. They do not report test results or establish production readiness.

## Suggest a test

Use fictional actors and invented data. Include the relevant paper version, assumptions, input sequence, expected outcome and a case that should produce a different outcome. Explain what an independent observer could measure.

See [framework concepts](https://github.com/agentic-federation-global/afg-framework) and [protocol research](https://github.com/agentic-federation-global/afg-protocol).

## Research publications

Yohannes Getahun Gebre · Zenodo · 18 December 2026 · Version 1.0

- [Federated Agent Agreements with Conditional Resource Reservations](https://doi.org/10.5281/zenodo.25397832) examines how agents can reserve limited resources for mutually exclusive commitments and check authority again before execution.
- [Distributed Cumulative Information Exposure Control Across Independently Governed Autonomous Agent Federations](https://doi.org/10.5281/zenodo.25398478) examines how individually permitted disclosures can collectively reveal sensitive information across organizations.

Both reports describe proposed approaches with preliminary local validation. Independent replication and operational evaluation remain open research questions.

## Participation

[Research & Publications](https://agenticfederation.org/research) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md) · [Documentation conventions](docs/CONVENTIONS.md)

Use the proposal form for public feedback. Keep sensitive information out of issues and pull requests. Repository licensing remains pending founder approval.
