# Network Security Baseline

## 1. Objective

This baseline lists practical controls for improving the security and resilience of network infrastructure. It is a reference checklist, not a record of a completed assessment or a production configuration.

## 2. Network architecture and segmentation

- Maintain an up-to-date, access-controlled network inventory and diagram.
- Separate user, server, management, guest, and sensitive operational networks where appropriate.
- Restrict traffic between network segments to approved business requirements.
- Avoid exposing administrative interfaces directly to the public internet.
- Review remote-access pathways and third-party connectivity.

## 3. Firewall management

- Apply a default-deny approach where operationally feasible.
- Document the business owner and purpose of each rule.
- Remove obsolete, duplicate, and overly permissive rules through change control.
- Restrict management access to approved administrator networks.
- Review rules periodically and after material network changes.
- Back up configurations securely and test restoration procedures.

## 4. IDS/IPS and monitoring

- Define monitored network zones and alert ownership.
- Tune detection rules to reduce false positives without suppressing meaningful alerts.
- Escalate suspicious activity according to the incident response process.
- Protect logs and maintain appropriate retention.
- Periodically review detection coverage and monitoring gaps.

## 5. Router, switch, and wireless security

- Change default credentials and disable unused services.
- Use secure management protocols and restrict administrative access.
- Keep firmware supported and apply approved updates.
- Use strong wireless encryption and separate guest access from internal resources.
- Disable unused ports and services where appropriate.
- Back up configurations and document approved changes.

## 6. Endpoint and server controls

- Maintain asset ownership and supported operating-system versions.
- Apply security updates through a controlled process.
- Use endpoint protection and centralized alerting where available.
- Restrict local administrator privileges.
- Enable host firewalls and secure remote administration.
- Review service accounts and scheduled tasks.

## 7. Validation checklist

| Control | Evidence to review | Status |
|---|---|---|
| Network inventory current | Approved asset inventory | Not assessed |
| Segmentation documented | Network diagram and rule review | Not assessed |
| Firewall rules reviewed | Change and review records | Not assessed |
| Admin access restricted | Access configuration and review | Not assessed |
| IDS/IPS alerts monitored | Alert and escalation records | Not assessed |
| Firmware and patches managed | Patch/change records | Not assessed |
| Backups protected | Backup configuration and restore test | Not assessed |

No status should be changed to compliant until evidence has been examined and the responsible owner has confirmed the result.
