# Cybersecurity Incident Response Playbook

## 1. Purpose and scope

This playbook describes a structured response to suspected or confirmed cybersecurity incidents. It is a generic portfolio example and must be adapted to the organization's systems, legal obligations, escalation contacts, and operational procedures.

## 2. Response principles

- Protect people and essential services.
- Act within delegated authority and approved procedures.
- Preserve evidence and maintain a record of decisions.
- Share information only with authorized parties.
- Coordinate technical, management, legal, communications, and service owners as required.

## 3. Incident lifecycle

### Phase 1 – Preparation
- Maintain an incident response team roster and escalation contacts.
- Define severity levels, reporting channels, and decision authority.
- Maintain approved tools, logging, backups, and response procedures.
- Conduct tabletop exercises and awareness activities.

### Phase 2 – Identification and triage
- Record who reported the event, when it was observed, affected services, and symptoms.
- Validate available alerts and logs.
- Determine whether the event is a security incident or a routine service issue.
- Assign an incident lead and provisional severity.
- Record uncertainties; do not present unverified indicators as facts.

### Phase 3 – Containment
- Select containment actions appropriate to the threat and business impact.
- Obtain required approvals before isolating systems, disabling accounts, or blocking traffic.
- Preserve relevant logs and evidence.
- Record the action, time, authorizer, and expected operational impact.

### Phase 4 – Eradication
- Identify and remove the cause where confirmed.
- Address exploited weaknesses and affected credentials.
- Rebuild or clean systems using trusted procedures where necessary.
- Validate that the threat has been removed before restoration.

### Phase 5 – Recovery
- Restore services from trusted sources and verified backups.
- Increase monitoring during the recovery period.
- Confirm service integrity with system and business owners.
- Record restoration decisions and any residual risks.

### Phase 6 – Lessons learned
- Conduct a post-incident review.
- Document timeline, impact, root cause (if established), response effectiveness, and gaps.
- Assign corrective actions with owners and target dates.
- Update policies, controls, training, and playbooks.

## 4. Example severity guide

| Level | General description | Typical handling |
|---|---|---|
| Critical | Significant impact to critical services, sensitive information, or multiple systems | Immediate escalation to senior management and incident leadership |
| High | Confirmed compromise or major disruption with material business impact | Urgent coordinated response |
| Medium | Limited scope or contained event requiring investigation | Managed response with defined owner |
| Low | Suspicious activity with no confirmed material impact | Record, assess, and monitor |

Severity must be determined using the organization's approved criteria, not this table alone.

## 5. Incident record template

| Field | Details |
|---|---|
| Incident reference | To be assigned |
| Date/time detected and time zone | To be recorded |
| Reporter / reporting channel | To be recorded |
| Affected asset or service | To be recorded |
| Description and observed indicators | Facts only |
| Initial severity | Pending assessment |
| Incident lead | To be assigned |
| Containment decisions and approvals | To be recorded |
| Evidence locations and handling log | Restricted record |
| Recovery validation | To be recorded |
| Lessons learned / actions | Owners and due dates |

## 6. Evidence handling

Preserve original logs and relevant records, restrict access, record collection details, and maintain a chain-of-custody record where required. Do not alter, delete, or publicly disclose evidence. Follow applicable legal, regulatory, and organizational requirements.

## 7. Communications

Use approved internal and external communication channels. Coordinate notifications with authorized management, legal/privacy teams, regulators, customers, and service providers where applicable. Do not speculate about cause, scope, or impact before facts are established.
