# Philles Telco NOC Automation Demo

## Overview

This is a **comprehensive demonstration environment** showcasing NOC (Network Operations Center) incident workflow automation for **Philles Telco**, a national Swedish telecommunications carrier with mixed B2B and B2C customers.

**Key Principle**: Quality over quantity. Every piece of data demonstrates how automation improves incident management through:
- Intelligent alarm correlation
- Historical pattern detection
- Automatic impact assessment
- SLA-driven prioritization
- Runbook-guided troubleshooting

---

## Company Profile

- **Company**: Philles Telco
- **Type**: National and regional Swedish telecommunications carrier
- **Coverage**: Sweden (Stockholm, Gothenburg, Malmö + regional access)
- **Network**: Mixed IP/transport + Mobile (LTE)
- **Vendors**: Cisco (routing/switching), Ericsson (mobile, transport)
- **Customer Base**: 15 customers across 4 SLA tiers (Platinum, Gold, Silver, Bronze)

---

## Project Structure

```
philles-telco-noc-demo/
├── data/                      # Operational data
│   ├── incidents/
│   │   ├── historical/       # 25 past incidents (pattern detection)
│   │   └── active/           # 6 current incidents (workflow demos)
│   ├── equipment/
│   │   ├── inventory.json    # 28 network devices
│   │   └── topology.json     # Parent-child relationships, redundancy
│   ├── customers/
│   │   ├── accounts.json     # 15 customers with SLA tiers
│   │   └── service-mapping.json  # 19 services mapped to equipment
│   ├── sites/
│   │   ├── locations.json    # 10 physical sites
│   │   └── site-contacts.json    # 17 contacts (staff, vendors, customers)
│   └── services/
│       ├── service-catalog.json  # 8 service types
│       └── impact-matrix.json    # Failure impact rules
│
├── knowledge-base/
│   ├── runbooks/
│   │   ├── network/          # Router, switch, transport procedures
│   │   ├── mobile/           # RBS, EPC troubleshooting
│   │   └── common/           # Alarm correlation, escalation
│   ├── vendor-docs/          # Cisco and Ericsson quick references
│   └── escalation/
│       └── escalation-matrix.md  # Internal teams, vendor TAC, SLA procedures
│
├── workflows/
│   ├── correlation-rules.json    # 10 automation rules
│   └── templates/            # Communication templates
│
└── docs/                     # This documentation
```

---

## Demo Scenarios

The active incidents demonstrate six key automation workflows:

### Scenario 1: Simple Interface Down (INC-2024-00115)
**Equipment**: ore-rtr-edge01 (Örebro edge router)
**Workflow Demonstrates**:
- Alarm reception and initial triage
- Customer identification via service mapping
- SLA requirement detection (Gold customer → 1hr response)
- Runbook suggestion (RB-001: Interface Down)

### Scenario 2: Chronic Issue Returns (INC-2024-00116) ⭐
**Equipment**: malmo-rtr-edge01 (Malmö edge router)
**Workflow Demonstrates**:
- **Pattern detection**: 5th occurrence of memory leak
- Historical incident linking (INC-2024-00001, 00034, 00067, 00102)
- Chronic issue flagging
- Automatic vendor escalation (Cisco TAC)
- Platinum SLA breach handling (Västhamnen customer)

**Key Point**: Temporary fixes (reboots) documented over 6 months. Automation detects this needs permanent solution.

### Scenario 3: Cascading Failure (INC-2024-00117) ⭐
**Equipment**: sthlm-swt-agg01 (Stockholm aggregation switch)
**Workflow Demonstrates**:
- **Alarm suppression**: 47 child alarms automatically suppressed
- Parent device identification via topology
- Multi-customer impact calculation (6 customers affected)
- Redundancy verification (traffic failed to agg02)
- Immediate escalation (multiple platinum customers)

**Key Point**: Prevents alarm storm. NOC focuses on single root cause instead of 47+ alarms.

### Scenario 4: Customer Complaint Correlation (INC-2024-00118) ⭐
**Equipment**: gbg-rbs-site31 (Gothenburg RBS)
**Workflow Demonstrates**:
- **Geographic correlation**: 3 complaints from same area within 15 minutes
- Serving equipment identification (RBS site 31)
- Historical pattern reference (3 previous power issues)
- Field dispatch with site access information
- Proactive investigation (no equipment alarm yet)

**Key Point**: Automation correlates customer complaints before equipment generates alarms.

### Scenario 5: Complex Multi-Site (INC-2024-00119)
**Equipment**: malmo-spo-tran01 (Malmö transport node)
**Workflow Demonstrates**:
- Topology dependency analysis (feeds Malmö region)
- Backup path reliability assessment (microwave has weather issues)
- Risk-based escalation (platinum customer at risk)
- Preventive parts coordination
- Maintenance planning before failure

**Key Point**: Proactive monitoring catches degradation before customer impact.

### Scenario 6: Preventive Maintenance (INC-2024-00120)
**Equipment**: sthlm-dwdm-core01 (Stockholm DWDM)
**Workflow Demonstrates**:
- Trend analysis (optical power degrading slowly)
- Historical comparison (similar issue on channel 3)
- Impact assessment if failure occurs
- Scheduled preventive maintenance
- Value of proactive monitoring (no customer impact)

---

## Key Automation Capabilities

### 1. Alarm Correlation (CORR-001)
**Problem**: Alarm storms overwhelm NOC when parent device fails.
**Solution**: Automatically suppress child device alarms, focus on root cause.
**Example**: Agg switch down → 47 downstream alarms suppressed → 1 incident to resolve.

### 2. Chronic Issue Detection (CORR-002)
**Problem**: Same issue keeps recurring, temporary fixes applied repeatedly.
**Solution**: Detect patterns (3+ occurrences within 180 days), flag for permanent fix.
**Example**: Malmö router memory leak × 5 occurrences → Escalate to vendor for software upgrade.

### 3. Geographic Correlation (CORR-003)
**Problem**: Multiple customer complaints, unclear which equipment failed.
**Solution**: Correlate by location, identify serving equipment, proactive investigation.
**Example**: 3 complaints Hisingen area → RBS site 31 identified → Field dispatch.

### 4. SLA-Based Escalation (CORR-004)
**Problem**: SLA breaches due to missed escalation timing.
**Solution**: Automatic timers based on customer tier, escalate before breach.
**Example**: Platinum customer affected >15 min → Auto-escalate to NOC Manager + Account Manager.

### 5. Multi-Customer Impact (CORR-007)
**Problem**: Single equipment failure affects many customers, unclear priority.
**Solution**: Calculate total impact, prioritize by highest SLA, coordinate communications.
**Example**: Core router down → 6 customers affected → Prioritize platinum customers.

### 6. Topology-Aware Routing (Impact Matrix)
**Problem**: Unclear which customers affected by equipment failure.
**Solution**: Query topology and service mappings, calculate downstream impact.
**Example**: Transport node down → All edge routers in that region identified → Customer list generated.

---

## Data Relationships

All data is fully cross-referenced:

```
Incident → Equipment → Location → Site Contacts
         ↓
         → Customers (via service-mapping) → SLA Requirements
         ↓
         → Related Historical Incidents → Pattern Detection
         ↓
         → Suggested Runbook → Troubleshooting Steps
```

### Example Data Flow
1. **Alarm received**: malmo-rtr-edge01 high memory
2. **Equipment lookup**: Cisco NCS 5501, location LOC-MLM01
3. **Service mapping**: Services SRV-20001 (Västhamnen), SRV-20011 (Malmö University)
4. **Customer lookup**: CUST-10001 (Platinum, 15min SLA), CUST-10007 (Gold, 1hr SLA)
5. **Historical search**: 4 previous incidents on same equipment (INC-2024-00001, 00034, 00067, 00102)
6. **Pattern detection**: **CHRONIC ISSUE** - 5th occurrence
7. **Runbook**: RB-009 (Router High Memory/CPU)
8. **Escalation**: Immediate (Platinum SLA + Chronic Issue)
9. **Vendor**: Open Cisco TAC case Severity 1
10. **Resolution**: Emergency software upgrade required

---

## Chronic Issue Patterns

The demo includes three chronic issue patterns demonstrating escalation:

### Pattern 1: Malmö Edge Router Memory Leak
- **Equipment**: malmo-rtr-edge01.philles.net
- **Occurrences**: 5 times over 6 months
- **Progression**: 87% → 89% → 91% → 94% → 93% (current)
- **Temporary Fix**: Reboot (resolves temporarily)
- **Root Cause**: IOS-XR software bug
- **Permanent Fix**: Software upgrade required
- **Incidents**: INC-2024-00001, 00034, 00067, 00102, **00116 (active)**

### Pattern 2: Malmö Microwave Weather Degradation
- **Equipment**: malmo-minilink-01.philles.net
- **Occurrences**: 3 times during rain events
- **Progression**: 15% loss → 22% loss → 35% loss (escalating)
- **Root Cause**: Antenna misalignment + weather sensitivity
- **Permanent Fix**: Antenna realignment required
- **Incidents**: INC-2024-00015, 00048, 00089

### Pattern 3: Hisingen RBS Power Issues
- **Equipment**: gbg-rbs-site31.philles.net
- **Occurrences**: 3 times over 4 months
- **Root Cause**: Unreliable power grid in industrial area
- **Permanent Fix**: Generator or UPS upgrade needed
- **Incidents**: INC-2024-00025, 00059, 00098, **00118 (active)**

---

## SLA Tiers and Response Requirements

| Tier | Uptime | Response | Resolution Priority | Penalty/Hour (SEK) | Customers |
|------|--------|----------|--------------------|--------------------|-----------|
| **Platinum** | 99.95% | 15 min | P1 | 50,000 | 3 enterprise |
| **Gold** | 99.9% | 1 hour | P2 | 10,000 | 4 SMB |
| **Silver** | 99.5% | 4 hours | P3 | 2,000 | 4 business |
| **Bronze** | 99.0% | 8 hours | P4 | 0 | 4 residential |

### Platinum Customers (Mission-Critical)
1. **Västhamnen Företagspark AB** - Business park (50+ tenant companies)
2. **TechCorp Sweden AB** - Software development company
3. **Svenska Financial Group** - Financial services (regulatory requirements)

---

## Equipment Inventory Highlights

### Core Infrastructure (Stockholm DC)
- 2× Core routers (Cisco ASR 9010) - Active-active VRRP
- 2× Aggregation switches (Cisco Nexus 9504) - vPC pair
- 1× EPC node (Ericsson) - Mobile core
- 1× DWDM system (Cisco NCS 2006) - Optical transport

### Regional POPs
- Gothenburg: 2× Edge routers + SPO transport
- Malmö: 2× Edge routers + SPO transport
- Västerås, Örebro: Single edge routers

### Mobile Access
- 3× RBS sites (Uppsala, Stockholm, Gothenburg)
- Connected to central EPC via S1 interface

### Customer Premise Equipment
- 2× CPE routers for platinum customers

---

## Runbooks Available

### Network Runbooks
- **RB-001**: Router Interface Down (comprehensive diagnostics)
- **RB-005**: Cascading Failure and Alarm Correlation
- **RB-009**: Router High Memory/CPU (chronic issue handling)
- **RB-010**: Transport Optical Issues

### Mobile Runbooks
- **RB-006**: RBS Site Troubleshooting (power, RF, connectivity)

### Common Procedures
- Escalation matrix with vendor TAC procedures
- SLA breach handling
- Customer communication templates

---

## Using This Demo

### Exploring Incidents
```bash
# View active incidents
cat data/incidents/active/active-incidents.json

# View historical patterns
cat data/incidents/historical/incidents-2024.json | grep "malmo-rtr-edge01"
```

### Tracing Customer Impact
```bash
# Find customer's services
cat data/customers/service-mapping.json | grep "CUST-10001"

# Find equipment in service path
cat data/equipment/inventory.json | grep "malmo-rtr-edge01"

# Check topology dependencies
cat data/equipment/topology.json | grep "malmo-rtr-edge01"
```

### Understanding Correlations
```bash
# View correlation rules
cat workflows/correlation-rules.json

# Check impact matrix
cat data/services/impact-matrix.json
```

---

## Key Insights Demonstrated

### 1. Pattern Detection Saves Time and Money
- **Without automation**: Each memory leak incident treated as new, temporary fix applied, issue recurs
- **With automation**: 5th occurrence flagged as chronic, vendor escalation automatic, permanent fix mandated
- **Business value**: Prevents repeated SLA breaches, reduces customer frustration

### 2. Alarm Correlation Prevents NOC Overload
- **Without automation**: 47 alarms to investigate individually, 47 tickets created
- **With automation**: 1 root cause identified, 46 alarms suppressed, single focused response
- **Business value**: Faster resolution, reduced mean time to repair (MTTR)

### 3. SLA-Driven Prioritization
- **Without automation**: All incidents treated equally, platinum customers may wait
- **With automation**: Platinum auto-escalates at 15 min, account manager notified, resources prioritized
- **Business value**: Protects revenue, maintains customer relationships

### 4. Proactive Maintenance
- **Without automation**: Wait for failure, emergency response, customer impact
- **With automation**: Trend detection, scheduled maintenance, zero customer downtime
- **Business value**: Higher uptime, lower costs, improved customer satisfaction

### 5. Geographic Correlation
- **Without automation**: 3 separate customer tickets, unclear if related
- **With automation**: Complaints correlated by location, serving equipment identified, single investigation
- **Business value**: Faster resolution, proactive vs reactive

---

## Data Quality Features

✅ All equipment IDs reference valid devices
✅ All location IDs reference valid sites
✅ All customer service mappings reference valid equipment paths
✅ Topology relationships are bidirectional and validated
✅ Historical incidents create patterns for active incidents
✅ SLA requirements drive escalation rules
✅ Runbooks match actual equipment types and scenarios
✅ Site contacts aligned with location requirements
✅ Incident timestamps logical and consistent
✅ Chronic issues span realistic timeframes (6+ months)

---

## Extending This Demo

### Adding New Scenarios
1. Create equipment entry in `inventory.json`
2. Add to `topology.json` with parent-child relationships
3. Map customer services through this equipment in `service-mapping.json`
4. Create historical incidents showing pattern
5. Create active incident referencing historical pattern
6. Ensure runbook exists for equipment type

### Adding Automation Rules
1. Define correlation logic in `correlation-rules.json`
2. Specify data sources (topology, service-mapping, etc.)
3. Define actions (suppress, escalate, notify)
4. Provide examples for documentation

---

## Files Summary

| File | Count | Purpose |
|------|-------|---------|
| Locations | 10 | Physical sites across Sweden |
| Equipment | 28 | Routers, switches, RBS, EPC, transport |
| Customers | 15 | Platinum (3), Gold (4), Silver (4), Bronze (4) |
| Services | 19 | Mapped to equipment paths |
| Historical Incidents | 25 | Pattern detection data |
| Active Incidents | 6 | Workflow demonstrations |
| Runbooks | 5+ | Troubleshooting procedures |
| Correlation Rules | 10 | Automation logic |
| Site Contacts | 17 | Field, vendor, customer contacts |

---

## Contact

**Project**: Philles Telco NOC Automation Demo
**Purpose**: Demonstrate ITSM-aligned NOC workflow automation
**Focus**: Quality, consistency, realistic data relationships

---

## Next Steps

1. **Explore Active Incidents**: Review the 6 active incidents to understand each workflow
2. **Trace Data Flow**: Pick an incident and trace through all data relationships
3. **Review Chronic Patterns**: Study how historical data enables pattern detection
4. **Understand Correlation**: Read correlation-rules.json to see automation logic
5. **Check Runbooks**: See how procedures guide troubleshooting
6. **Validate Cross-References**: Verify all IDs resolve correctly

This demo proves that intelligent automation transforms NOC operations from reactive firefighting to proactive, efficient incident management. 🚀
