# Escalation Matrix - Philles Telco NOC

## Internal Teams

| Team | Contact | Phone | Email | Escalation Time | Responsibility |
|------|---------|-------|-------|----------------|----------------|
| NOC L1 | Duty Engineer | +46-8-555-0100 | noc@philles.net | Immediate | Alarm monitoring, initial triage, basic troubleshooting |
| NOC L2 | Senior Engineer | +46-8-555-0101 | noc-senior@philles.net | 30 min | Advanced troubleshooting, complex incidents |
| Field Engineering | Dispatch Coordinator | +46-8-555-0200 | field@philles.net | 1 hour | On-site interventions, hardware replacement |
| Network Planning | Planning Team | +46-8-555-0300 | planning@philles.net | 4 hours | Topology changes, capacity planning, major upgrades |
| NOC Manager | Petra Johansson | +46-70-100-0001 | petra.johansson@philles.net | As needed | Escalation point, SLA breaches, major incidents |

## Vendor Contacts

### Cisco TAC (Technical Assistance Center)
- **Phone**: +46-8-587-05800 (Sweden local)
- **International**: +1-408-526-7209
- **Portal**: https://mycase.cloudapps.cisco.com
- **Contract**: SNTC-12345
- **Coverage**: 24/7/365

**Severity Definitions**:
- **Severity 1**: Production network down or platinum customer critically affected - 15 minute response
- **Severity 2**: Network severely degraded, major functionality impaired - 2 hour response
- **Severity 3**: Minor performance degradation - 4 business hour response
- **Severity 4**: Information request, how-to questions - next business day

**When to Escalate**:
- Hardware failure requiring RMA
- Software bug suspected or confirmed
- Chronic issues (3+ occurrences) requiring permanent fix
- Complex routing/configuration issues beyond L2 capability
- Performance issues not resolved with standard procedures

### Ericsson Support
- **Phone**: +46-10-719-0000
- **Email**: support.sweden@ericsson.com
- **Portal**: https://support.ericsson.com
- **Contract**: ESA-67890
- **Coverage**: 24/7/365

**Severity Definitions**:
- **Severity 1**: Service-affecting, multiple customers - 30 minute response
- **Severity 2**: Service degraded, limited customer impact - 4 hour response
- **Severity 3**: Non-service affecting - 1 business day
- **Severity 4**: Information only - 3 business days

**When to Escalate**:
- EPC/IMS node issues
- RBS failures not resolved remotely
- Software bugs in Ericsson equipment
- ENM management system issues
- Mobile core capacity planning

## Escalation Triggers

### Immediate Escalation (Within 15 Minutes)

1. **Platinum SLA Customer Affected >15 Minutes**
   - Customers: Västhamnen, TechCorp, Svenska Financial
   - Action: Escalate to NOC Manager + Account Manager
   - SLA penalty: 50,000 SEK/hour

2. **Core Router Failure Without Automatic Failover**
   - Equipment: sthlm-rtr-core01, sthlm-rtr-core02
   - Impact: Potential national backbone down
   - Action: NOC Manager + Field dispatch + Vendor TAC (Sev 1)

3. **EPC Failure (All Mobile Services Affected)**
   - Equipment: sthlm-epc-node01
   - Impact: All mobile data services
   - Action: Ericsson Sev 1 case + NOC Manager

4. **Security Incident Detected**
   - Examples: DDoS attack, unauthorized access, data breach
   - Action: Security team + NOC Manager + Management
   - External: May require law enforcement notification

5. **Multiple Customers Affected by Single Incident (>10 Customers)**
   - Action: NOC Manager notification
   - Communication: Mass customer notification coordinated

### 30-Minute Escalation

1. **Gold SLA Customer Affected Without Clear Resolution Path**
   - Customers: Nordisk Logistik, MedTech, Snabbköp, Malmö University
   - SLA penalty: 10,000 SEK/hour
   - Action: Escalate to L2 if L1 cannot resolve

2. **Issue Unresolved and Cause Unknown After 30 Minutes**
   - Action: Engage L2 engineer
   - Consider: Vendor TAC engagement

3. **Transport Failure Without Backup Path**
   - Example: Fiber cut on Ring 2 with microwave also down
   - Impact: Regional isolation
   - Action: Emergency fiber repair + Field dispatch + NOC Manager

4. **Chronic Issue Recurrence (3rd Occurrence)**
   - Action: Vendor TAC case + Permanent fix coordination
   - Flag: "CHRONIC ISSUE" in incident system

### 1-Hour Escalation

1. **Gold Customer Affected >1 Hour**
   - SLA breach occurring
   - Action: Account Manager notification + Escalation to L2/Field

2. **Multiple Customers Affected, Single Incident**
   - Even if not platinum, significant business impact
   - Action: NOC Manager awareness

3. **Hardware Failure Requiring Replacement, No Spare Available**
   - Action: Emergency procurement + Vendor RMA + Management approval

### 4-Hour Escalation

1. **Silver Customer Affected Without Progress**
   - Action: L2 review, consider field dispatch

2. **Chronic Issue Recurrence (3rd Occurrence)**
   - If not already escalated
   - Action: Vendor engagement for permanent solution

3. **Equipment Replacement Required, No Spare Available**
   - Action: Spare parts coordinator + Emergency procurement

## Vendor Escalation Procedures

### Opening a Cisco TAC Case

**Via Phone** (Severity 1-2):
1. Call +46-8-587-05800
2. Provide contract number: SNTC-12345
3. State severity and brief description
4. Have ready: Device hostname, IP, serial number, IOS version
5. Collect case number and engineer name

**Via Portal** (Severity 3-4):
1. Log in to https://mycase.cloudapps.cisco.com
2. Create new case
3. Attach: show tech-support, show logging, configuration
4. Select appropriate severity
5. Monitor for engineer assignment

**Required Information**:
- Equipment hostname and IP address
- Serial number
- IOS-XR version
- Incident description
- Output: show tech-support, show logging
- Customer impact statement
- Link to previous TAC cases if chronic issue

### Opening an Ericsson Support Case

**Via Phone** (Severity 1-2):
1. Call +46-10-719-0000
2. Provide contract: ESA-67890
3. State severity and affected node
4. Customer impact description

**Via Portal** (All severities):
1. Log in to https://support.ericsson.com
2. Create trouble ticket
3. Select node type (EPC, RBS, etc.)
4. Attach ENM alarm logs
5. Provide ENM access if needed (screenshare)

## SLA Breach Procedures

### When SLA Breach Occurs
1. **Immediate**: Notify Account Manager
2. **Document**: Exact downtime duration
3. **Calculate**: Financial penalty (per SLA contract)
4. **Report**: Create incident report within 24 hours
5. **Review**: Conduct post-incident review

### Financial Penalties (Per Hour)
- **Platinum**: 50,000 SEK
- **Gold**: 10,000 SEK
- **Silver**: 2,000 SEK
- **Bronze**: None (best effort)

### Breach Documentation Required
- Incident ticket number
- Customer ID and service IDs
- Exact downtime (start/end timestamps)
- Root cause
- Actions taken
- Prevention measures for future

## Communication Escalation

### Customer Communication
- **Platinum**: Update every 15 minutes (even if no progress)
- **Gold**: Update every 30 minutes
- **Silver**: Update every hour
- **Bronze**: Initial notification + resolution notification

### Management Communication
- **Critical Incidents**: Immediate NOC Manager notification
- **SLA Breaches**: Account Manager + NOC Manager within 15 minutes
- **Multi-Customer Impact**: NOC Manager awareness
- **Vendor Escalation**: Document in incident notes

## After-Hours Escalation

### NOC L1 (24/7 Coverage)
- Always staffed
- On-call rotation for extra capacity

### NOC Manager (On-Call)
- Mobile: +46-70-100-0001
- Escalate for: Platinum SLA breach, major outages, security incidents

### Field Engineers (On-Call Rotation)
- Stockholm: Lars Andersson +46-70-123-4567
- Gothenburg: Karin Svensson +46-70-234-5678
- Malmö: Anders Nilsson +46-70-345-6789

### Vendor TAC (24/7)
- Both Cisco and Ericsson provide 24/7 support
- Use phone for Severity 1-2 after hours
- Portal for less urgent issues

## Escalation Best Practices

1. **Don't Delay**: If in doubt, escalate
2. **Provide Context**: Include incident history, customer impact, troubleshooting done
3. **Document Everything**: All escalations recorded in incident ticket
4. **Set Expectations**: Give realistic ETAs to customers
5. **Follow Up**: Ensure escalation was received and acted upon
6. **Close Loop**: Update ticket when escalation responds

## Special Escalation Scenarios

### Fiber Cut
- Vendor: Contact fiber repair service immediately
- Internal: Field team for site assessment
- Customers: Immediate notification if no backup path

### Power Outage (Site-Wide)
- Contact: Facility manager for affected site
- Check: UPS/generator status
- If extended: Consider temporary generator rental

### DDoS Attack
- Security team immediate notification
- Upstream provider for mitigation
- May require law enforcement contact

### Vendor Equipment Bug
- Document all affected devices
- Open TAC case with complete history
- Request emergency software patch
- Consider workaround implementation

## Escalation Tracking

All escalations must be logged in incident ticket:
```
Escalated to: [Team/Vendor/Person]
Escalation time: [Timestamp]
Reason: [Brief description]
Contact method: [Phone/Email/Portal]
Case/Ticket number: [If applicable]
Expected response time: [Per SLA]
```
