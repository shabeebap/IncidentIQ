# Product requirements

## Who uses IncidentIQ?

An on-call engineer needs to see which service is failing, decide what to check first and record the outcome. Reliability engineers need a timeline for follow-up. Engineering managers need a history of significant incidents. All services, metrics and logs come from synthetic scenarios.

## Core MVP (P0)

Use the following as an end-to-end acceptance walkthrough. The numbers are a repeatable test fixture. Production thresholds are outside scope.

| ID | Action | Observable result |
| --- | --- | --- |
| FR-001 | Request protected incident data before and after sign-in | Anonymous access fails. An authorized engineer can read the data. |
| FR-002 | Load the healthy scenario | The service list includes payment, authentication and orders with distinct health indicators. |
| FR-003 | Inspect payment metrics | CPU and memory show percentages, response latency shows milliseconds and error rate shows a percentage with timestamps. |
| FR-004 | Replay three consecutive CPU samples of 96% against a rule of three samples above 90% | The third opens one SEV-2 incident. Further high samples during the same open incident create no duplicates. |
| FR-005 | Filter open incidents by severity and service | The payment incident appears. Its detail shows the triggering samples and related synthetic logs. |
| FR-006 | Acknowledge, investigate and resolve with a note | Each valid transition records actor and time. Invalid transitions leave the incident unchanged. Refresh preserves the resolution. |
| FR-007 | Observe a second signed-in web session during the replay | Metrics and state changes appear without manual refresh. Reconnecting retrieves current state. |
| FR-008 | Request analysis during investigation | The engineer sees a summary, possible causes and suggested checks. The incident state stays unchanged. |
| FR-009 | Repeat the analysis with no API key and external AI access blocked | The same input returns identical, clearly labeled mock analysis. A simulated timeout leaves manual resolution available. |

Run FR-007 alongside the scenario and FR-008/009 before resolution. Reset the fixture between independent runs. The core release requires all nine checks to pass in mock mode. Live AI availability is optional.

## Extended MVP (P1)

| ID | Capability | Acceptance check |
| --- | --- | --- |
| FR-010 | Expo companion | A mobile acknowledgement appears on the web for the same incident ID. |
| FR-011 | Incident notifications | An opted-in engineer receives an alert that opens the matching incident. |
| FR-012 | History | A reviewer can reconstruct state changes in time order, including reopening. |
| FR-013 | Similar incidents | A seeded related incident appears with its evidence. An empty history produces an explicit empty state. |

## Incident rules

Allowed transitions are Open → Acknowledged → Investigating → Resolved, Acknowledged → Resolved and Resolved → Open. Reopening preserves previous events. Resolution records a timestamp and note. Severity describes impact independently of workflow state.

| Severity | Impact | Example |
| --- | --- | --- |
| SEV-1 | Critical outage | All payments fail |
| SEV-2 | Major degradation | Payments slow down with elevated errors |
| SEV-3 | Limited degradation | Sustained CPU pressure with limited impact |
| SEV-4 | Warning | Disk usage approaches a threshold |

## Quality and scope

- Verify keyboard navigation, visible focus, text equivalents for color and readable layouts on narrow screens.
- Validate incoming data and permissions on the server. Keep credentials out of clients, logs, prompts and fixtures.
- Use deterministic seeds and controlled clocks in automated scenarios. Record timestamps in UTC.
- Keep the manual workflow available when analysis fails. Recommendations require human judgment.

Real infrastructure ingestion, automatic remediation, billing, custom model training, Kubernetes and multi-region deployment are outside the MVP. See the [architecture](ARCHITECTURE.md) for ownership and the [backlog](BACKLOG.md) for the smaller foundation milestone.
