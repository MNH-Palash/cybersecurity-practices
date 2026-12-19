# Business Continuity and Disaster Recovery (BC/DR) Framework

## 1. Purpose

This framework outlines planning considerations for maintaining essential business services during disruption and restoring technology services after an incident. It is a portfolio reference and does not represent an approved plan for a particular organization.

## 2. Key terms

- **Business continuity:** the ability to continue delivering prioritized products or services during disruption.
- **Disaster recovery:** the processes for restoring technology, systems, and data after a disruptive event.
- **Recovery Time Objective (RTO):** target time within which a service should be restored.
- **Recovery Point Objective (RPO):** target maximum tolerable data loss measured in time.

RTO and RPO values must be established by business impact analysis and approved by service owners.

## 3. Planning process

1. Identify critical business services and their owners.
2. Conduct a business impact analysis.
3. Identify people, technology, facilities, suppliers, data, and dependencies.
4. Set recovery priorities, RTOs, and RPOs.
5. Select continuity and recovery strategies.
6. Document activation criteria, roles, communication, and procedures.
7. Exercise the plan and track improvement actions.

## 4. Example disruption scenarios

- Loss of a critical server or application.
- Network or internet service outage.
- Ransomware or other destructive malware.
- Data corruption or accidental deletion.
- Power, facility, or environmental disruption.
- Failure of a critical supplier or cloud service.

## 5. Backup and recovery considerations

- Define backup scope, frequency, retention, and ownership.
- Protect backup credentials and separate backup administration where possible.
- Maintain offline or otherwise resilient copies for critical data.
- Encrypt backups where appropriate.
- Monitor backup jobs and investigate failures.
- Perform restoration tests and record actual results.
- Document dependencies and restoration order.

## 6. Roles and communications

Define a plan owner, incident/continuity lead, IT recovery leads, business service owners, communications contact, and supplier contacts. Maintain current contact information in an appropriately restricted location, not in a public repository.

## 7. Exercise and review

Use tabletop exercises, technical restoration tests, and service continuity simulations. Record objectives, participants, observed gaps, corrective actions, owners, and due dates. Review after significant system changes or actual disruptions.

## 8. Recovery test record template

| Field | Details |
|---|---|
| Exercise / test reference | To be assigned |
| Service tested | To be recorded |
| Test date | To be recorded |
| Scenario | To be recorded |
| Approved RTO / RPO | To be supplied by service owner |
| Actual recovery time / data point | Record only after test |
| Outcome | Pass / partial / fail after evaluation |
| Issues and corrective actions | Owners and due dates |
