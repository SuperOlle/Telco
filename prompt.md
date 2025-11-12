# Philles Telco NOC Automation Demo - Data Generation Prompt

## Project Overview
Create a complete, realistic demo environment for **Philles Telco**, a national and regional telecommunications carrier with a mixed B2B/B2C customer base. This showcase demonstrates NOC incident workflow automation using ITSM framework principles.

**Primary Goal**: Quality over quantity. Create interconnected, realistic data that showcases automation capabilities through process-driven troubleshooting scenarios.

---

## Company Profile: Philles Telco

### Basic Information
- **Company Name**: Philles Telco
- **Type**: National and regional telecommunications carrier
- **Coverage**: Sweden (national backbone + regional access)
- **Customer Base**: Mixed B2B (enterprise, wholesale) and B2C (residential, SMB)
- **Services**: Internet access, MPLS VPN, Dark Fiber, Mobile services, Cloud connectivity

### Network Environment
- **Mixed Infrastructure**: IP/transport (routers, switches) + Mobile (RAN, Core)
- **Primary Vendors**: Ericsson (mobile, transport), Cisco (IP core, edge)
- **Monitoring**: SNMP traps, performance monitoring, customer complaint correlation
- **Key Locations**: 3 main sites (Stockholm DC, Gothenburg POP, Malmö POP) + regional access points

---

## Data Generation Requirements

### 1. Equipment Inventory (`data/equipment/inventory.json`)

**Equipment Types to Include**:
- Core routers (Cisco ASR 9000 series)
- Edge routers (Cisco NCS 5500 series)
- Ericsson transport nodes (SPO 1400, MINI-LINK)
- Ericsson mobile core (EPC, IMS)
- Radio base stations (RBS 6000 series)
- Aggregation switches (Cisco Nexus 9000)
- Optical transport (DWDM systems)

**Naming Convention**: `{location}-{type}-{function}{number}.philles.net`
- Examples: `sthlm-rtr-core01.philles.net`, `gbg-rbs-site12.philles.net`, `malmo-epc-node01.philles.net`

**Required Fields per Device**:
```json
{
  "equipment_id": "unique-uuid",
  "hostname": "sthlm-rtr-core01.philles.net",
  "equipment_type": "router|rbs|epc|switch|transport",
  "vendor": "Cisco|Ericsson",
  "model": "ASR 9010|RBS 6201|EPC",
  "location_id": "reference to sites",
  "ip_address": "10.x.x.x or 172.16.x.x",
  "management_ip": "192.168.x.x",
  "serial_number": "vendor-specific format",
  "installation_date": "ISO date",
  "maintenance_window": "e.g., 'Saturday 02:00-06:00'",
  "criticality": "critical|high|medium|low",
  "status": "active|maintenance|decommissioned",
  "parent_devices": ["array of equipment_ids for dependencies"],
  "child_devices": ["array of equipment_ids"],
  "services_affected": ["array of service_ids"],
  "notes": "Any special considerations"
}
```

**Equipment Count Target**: 25-35 devices across all types

---

### 2. Network Topology (`data/equipment/topology.json`)

Define parent-child relationships and service dependencies:
```json
{
  "topology_version": "1.0",
  "last_updated": "ISO datetime",
  "relationships": [
    {
      "parent_device": "equipment_id",
      "child_devices": ["equipment_id array"],
      "relationship_type": "physical|logical|service",
      "link_type": "fiber|copper|radio|mpls"
    }
  ],
  "redundancy_groups": [
    {
      "group_id": "rg-001",
      "group_name": "Stockholm Core Redundancy",
      "primary": "equipment_id",
      "secondary": "equipment_id",
      "failover_mode": "automatic|manual"
    }
  ]
}
```

**Key Principle**: Create realistic cascading failure scenarios where one core device failure affects multiple downstream devices.

---

### 3. Customer Data (`data/customers/accounts.json`)

**Customer Tiers**:
- **Platinum**: Enterprise, 99.95% SLA, 15min response, financial penalties
- **Gold**: SMB/Small Enterprise, 99.9% SLA, 1hr response
- **Silver**: Business, 99.5% SLA, 4hr response
- **Bronze**: Residential/Best effort, no SLA

**Required Fields**:
```json
{
  "customer_id": "CUST-xxxxx",
  "customer_name": "Company Name or 'Residential-Area'",
  "customer_type": "enterprise|smb|residential|wholesale",
  "sla_tier": "platinum|gold|silver|bronze",
  "sla_uptime": "99.95%",
  "response_time_minutes": 15,
  "penalty_per_hour": 50000, // SEK
  "contact_info": {
    "primary_contact": "Name",
    "phone": "+46-xxx-xxx",
    "email": "email@domain.com",
    "escalation_contact": "Name (if applicable)"
  },
  "services": ["array of service_ids"],
  "billing_id": "unique",
  "account_manager": "Philles Telco employee",
  "notes": "Special requirements"
}
```

**Customer Count**: 12-18 customers (mix of all tiers)

---

### 4. Service Mapping (`data/customers/service-mapping.json`)

Links customers to specific equipment and services:
```json
{
  "service_id": "SRV-xxxxx",
  "service_type": "internet|mpls|dark-fiber|mobile|cloud-connect",
  "customer_id": "CUST-xxxxx",
  "bandwidth": "1Gbps|10Gbps|100Mbps",
  "equipment_path": ["array of equipment_ids in path"],
  "primary_site": "location_id",
  "backup_site": "location_id (if redundant)",
  "activation_date": "ISO date",
  "contract_end_date": "ISO date",
  "monitoring_enabled": true,
  "thresholds": {
    "latency_ms": 10,
    "packet_loss_percent": 0.1,
    "bandwidth_utilization_percent": 80
  }
}
```

---

### 5. Site/Location Data (`data/sites/locations.json`)

**Site Types**: Data Center, POP (Point of Presence), RBS Site, Customer Premise

```json
{
  "location_id": "LOC-xxxxx",
  "site_name": "Stockholm Data Center",
  "site_type": "datacenter|pop|rbs-site|customer-premise",
  "address": {
    "street": "Street address",
    "city": "Stockholm|Gothenburg|Malmö",
    "postal_code": "xxx xx",
    "country": "Sweden"
  },
  "coordinates": {
    "latitude": 59.3293,
    "longitude": 18.0686
  },
  "access_info": {
    "requires_escort": true,
    "access_hours": "24/7 or specific hours",
    "key_holder": "Name/Company",
    "special_instructions": "Gate code, etc."
  },
  "on_site_contact": {
    "name": "Contact name",
    "phone": "+46-xxx-xxx",
    "available_hours": "09:00-17:00"
  },
  "equipment_hosted": ["array of equipment_ids"],
  "power_backup": "Generator + UPS|UPS only|None",
  "remote_hands": "vendor|internal|none"
}
```

**Site Count**: 8-12 locations

---

### 6. Site Contacts (`data/sites/site-contacts.json`)

```json
{
  "contact_id": "CONT-xxxxx",
  "name": "Person Name",
  "role": "Site Manager|Technician|Security|Vendor",
  "company": "Philles Telco|Vendor|Property Owner",
  "locations": ["array of location_ids"],
  "phone": "+46-xxx-xxx",
  "email": "email@domain.com",
  "available_hours": "24/7|09:00-17:00|On-call",
  "specialties": ["fiber splicing", "radio", "power systems"],
  "languages": ["Swedish", "English"]
}
```

---

### 7. Historical Incidents (`data/incidents/historical/`)

**Purpose**: Create correlation opportunities. Some equipment should have recurring issues.

**Incident Scenarios to Include**:
1. **Chronic Issue Pattern** (same equipment, similar fault, 3-5 occurrences over 6 months)
   - Example: Router memory leak requiring reboot every 45-60 days
   
2. **Escalating Severity** (minor → major over time)
   - Example: Fiber degradation starting as packet loss, ending in complete failure
   
3. **Resolved with Workaround** (problem returns after fix)
   - Example: Power system issue requiring generator replacement
   
4. **Different Root Cause, Same Symptom** (correlation challenge)
   - Example: Customer complaints about slow internet - sometimes congestion, sometimes equipment

**Historical Incident Structure**:
```json
{
  "incident_id": "INC-2024-xxxxx",
  "created_at": "ISO datetime",
  "resolved_at": "ISO datetime",
  "incident_type": "outage|degradation|alarm|customer-complaint",
  "severity": "critical|high|medium|low",
  "equipment_id": "affected device",
  "location_id": "site",
  "customer_impact": {
    "customers_affected": ["array of customer_ids"],
    "services_down": ["array of service_ids"],
    "estimated_users": 500
  },
  "fault_description": "Brief description",
  "root_cause": "Detailed RCA",
  "resolution": "What was done to fix",
  "resolution_time_minutes": 120,
  "assigned_team": "NOC|Field|Vendor",
  "escalated": false,
  "related_incidents": ["array of related INC-ids"],
  "lessons_learned": "Optional notes"
}
```

**Historical Count**: 20-30 incidents (create patterns)

---

### 8. Active Incidents (`data/incidents/active/`)

**Showcase Scenarios** (4-6 incidents):

#### Scenario 1: Simple Alarm
- Single device down (e.g., edge router)
- Limited customer impact (1-2 customers)
- Clear fault (interface down, SNMP trap received)
- No historical correlation
- Quick resolution path

#### Scenario 2: Chronic Issue Returns
- Equipment with 3+ similar historical incidents
- Performance degradation (not complete outage)
- Multiple customers affected
- Workflow should find historical pattern
- Requires escalation to vendor

#### Scenario 3: Cascading Failure
- Core router failure affecting downstream devices
- Multiple alarms generated
- Correlation needed to identify root cause
- High customer impact (Platinum SLA customer)
- Requires immediate site dispatch

#### Scenario 4: Customer Complaint Correlation
- Customer reports slow connectivity
- No active alarms initially
- Location-based: multiple customers same area
- Investigation reveals RBS performance issue
- Requires site visit for radio troubleshooting

#### Scenario 5: Complex Multi-Site Issue
- Transport network problem affecting MPLS services
- Multiple sites involved
- Requires coordination between teams
- Topology analysis needed
- Potential vendor bug (existing knowledge base article)

#### Scenario 6: Preventive Maintenance Discovered Issue
- Found during scheduled maintenance window
- Not customer-impacting yet
- Shows proactive monitoring value
- Replacement needed before failure

**Active Incident Structure**: Same as historical, but:
- `resolved_at` is null
- `status`: "open|investigating|waiting-parts|scheduled|escalated"
- `assigned_engineer`: "Engineer name or null"
- `updates`: Array of status updates with timestamps

---

### 9. Knowledge Base Structure

#### Runbooks (`knowledge-base/runbooks/`)

**Categories**:
- `network/`: IP troubleshooting, routing issues, interface problems
- `mobile/`: RBS troubleshooting, EPC issues, radio optimization
- `common/`: Alarm correlation, customer communication, escalation procedures

**Runbook Format** (JSON + Markdown):

`metadata.json`:
```json
{
  "runbook_id": "RB-xxx",
  "title": "Core Router Interface Down",
  "category": "network",
  "equipment_types": ["router"],
  "vendors": ["Cisco"],
  "severity": "high",
  "estimated_time": "15-30 minutes",
  "tags": ["interface", "outage", "urgent"]
}
```

`procedure.md`:
```markdown
# Core Router Interface Down

## Symptoms
- SNMP trap: ifOperStatus changed to down
- Customer impact: Services through this interface unavailable
- Alarms: Multiple downstream devices unreachable

## Initial Assessment (5 min)
1. Verify interface status via CLI
2. Check physical layer (light levels, errors)
3. Identify affected customers and services
4. Assess SLA impact

## Troubleshooting Steps
### Step 1: Physical Layer
- Command: `show interface {interface} detail`
- Look for: CRC errors, input/output errors, carrier status
- Common causes: Fiber issue, transceiver failure

### Step 2: Configuration Verification
- Command: `show running-config interface {interface}`
- Verify: No admin shutdown, correct IP/VLAN config

### Step 3: Neighbor Device Check
- Command: `show cdp neighbors {interface}` or `show lldp neighbors`
- Action: Verify downstream device is reachable

## Resolution Paths
1. **If admin down**: Re-enable interface
2. **If physical issue**: Check fiber, swap transceiver
3. **If config error**: Apply correct configuration
4. **If hardware failure**: Schedule RMA, failover to redundant path

## Customer Communication Template
"We have detected an interface failure on {equipment}. {X} customers affected. 
ETA for resolution: {time}. Updates every 30 minutes."

## Escalation Criteria
- Issue persists >1 hour
- Platinum SLA customer affected
- No redundant path available
- Hardware failure confirmed

## Related Runbooks
- RB-002: Transceiver Replacement
- RB-015: Emergency Failover Procedures
```

**Runbook Count**: 10-15 runbooks covering common scenarios

---

#### Vendor Documentation (`knowledge-base/vendor-docs/`)

**Ericsson**:
- ENM CLI quick reference
- RBS common alarms and actions
- EPC troubleshooting guide

**Cisco**:
- IOS-XR common commands
- Interface troubleshooting
- MPLS VPN verification steps

**Format**: Markdown with command examples and expected outputs

---

#### Escalation Matrix (`knowledge-base/escalation/escalation-matrix.md`)

```markdown
# Escalation Matrix

## Internal Teams
| Team | Contact | Escalation Time | Responsibility |
|------|---------|----------------|----------------|
| NOC L1 | noc@philles.net | Immediate | Alarm monitoring, initial triage |
| NOC L2 | noc-senior@philles.net | 30 min | Advanced troubleshooting |
| Field Engineering | field@philles.net | 1 hour | On-site interventions |
| Network Planning | planning@philles.net | 4 hours | Complex routing, topology changes |

## Vendor Contacts
### Cisco TAC
- Phone: +46-8-XXX-XXXX
- Portal: cisco.com/tac
- Contract: SNTC-12345
- Severity 1: 15 min response

### Ericsson Support
- Phone: +46-10-XXX-XXXX
- Portal: support.ericsson.com
- Contract: ESA-67890
- Severity 1: 30 min response

## Escalation Triggers
1. **Immediate**: Platinum SLA customer down >15 min
2. **30 minutes**: Issue unresolved, cause unknown
3. **1 hour**: Multiple customers affected, root cause identified but complex
4. **Vendor**: Hardware failure, software bug, or requires specialized knowledge
```

---

### 10. Workflow Configuration (`workflows/`)

#### Correlation Rules (`workflows/correlation-rules.json`)

```json
{
  "rules": [
    {
      "rule_id": "CORR-001",
      "rule_name": "Parent Device Failure",
      "description": "Suppress child alarms when parent device is down",
      "conditions": {
        "parent_down": true,
        "time_window_seconds": 300
      },
      "actions": {
        "suppress_child_alarms": true,
        "create_parent_incident_only": true,
        "add_note": "Child devices affected by parent outage"
      }
    },
    {
      "rule_id": "CORR-002",
      "rule_name": "Historical Pattern Match",
      "description": "Flag incidents with similar historical occurrences",
      "conditions": {
        "same_equipment": true,
        "same_fault_type": true,
        "occurrences_threshold": 2,
        "time_window_days": 180
      },
      "actions": {
        "add_tag": "chronic-issue",
        "link_historical_incidents": true,
        "suggest_runbook": "escalation-to-vendor"
      }
    },
    {
      "rule_id": "CORR-003",
      "rule_name": "Location-Based Customer Complaints",
      "description": "Correlate multiple customer complaints from same area",
      "conditions": {
        "complaint_count": 3,
        "same_location": true,
        "time_window_minutes": 60
      },
      "actions": {
        "create_investigation_incident": true,
        "check_nearby_equipment": true,
        "notify_field_team": true
      }
    }
  ]
}
```

---

### 11. Service Catalog (`data/services/service-catalog.json`)

```json
{
  "services": [
    {
      "service_type": "internet",
      "name": "Business Internet",
      "description": "Dedicated internet access with static IPs",
      "available_bandwidths": ["100Mbps", "1Gbps", "10Gbps"],
      "sla_options": ["bronze", "silver", "gold", "platinum"],
      "typical_equipment": ["edge-router", "aggregation-switch"]
    },
    {
      "service_type": "mpls",
      "name": "MPLS VPN",
      "description": "Private network connectivity between sites",
      "available_bandwidths": ["10Mbps", "100Mbps", "1Gbps"],
      "sla_options": ["gold", "platinum"],
      "typical_equipment": ["core-router", "pe-router"]
    }
    // Add more service types
  ]
}
```

---

### 12. Impact Matrix (`data/services/impact-matrix.json`)

Define cascading impact when equipment fails:
```json
{
  "impact_rules": [
    {
      "equipment_type": "core-router",
      "failure_impact": {
        "immediate": {
          "services_affected": "all services through this router",
          "customer_count": "calculated from topology",
          "estimated_downtime": "depends on redundancy"
        },
        "cascade": {
          "downstream_equipment": "calculated from topology",
          "secondary_alarms": "interface down on connected devices"
        }
      }
    }
  ]
}
```

---

## Data Generation Guidelines

### Consistency Rules
1. **Timestamps**: Use ISO 8601 format (e.g., `2024-11-12T14:30:00Z`)
2. **IDs**: 
   - Equipment: UUID v4
   - Customers: `CUST-{5 digits}`
   - Incidents: `INC-{year}-{5 digits}`
   - Services: `SRV-{5 digits}`
   - Locations: `LOC-{3 letters}{2 digits}`
3. **Swedish Context**: Use Swedish cities, realistic addresses, +46 phone numbers
4. **Currency**: SEK (Swedish Krona) for all financial values

### Realistic Details
- Equipment serial numbers should follow vendor patterns
- IP addressing: Use RFC 1918 private ranges (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16)
- MAC addresses: Follow IEEE format (XX:XX:XX:XX:XX:XX)
- Maintenance windows: Realistic (Saturday nights, not business hours)
- Response times: Align with industry standards

### Process-Driven Focus
Every incident scenario should demonstrate:
1. **Initial triage**: Severity assessment, customer impact
2. **Investigation**: Checking logs, running commands, topology analysis
3. **Correlation**: Finding related incidents, historical patterns
4. **Resolution planning**: Runbook selection, resource allocation
5. **Execution**: Step-by-step actions
6. **Verification**: Service restoration confirmation
7. **Documentation**: Root cause, lessons learned

### Quality Checks
- All references must resolve (equipment_id → actual equipment exists)
- Topology relationships must be bidirectional
- Customer service mappings must reference real equipment paths
- Historical incidents should show realistic resolution times
- Chronic issues should have plausible root causes

---

## Deliverables Checklist

### Core Data Files
- [ ] `data/equipment/inventory.json` - 25-35 devices
- [ ] `data/equipment/topology.json` - Relationships defined
- [ ] `data/customers/accounts.json` - 12-18 customers
- [ ] `data/customers/service-mapping.json` - All services mapped
- [ ] `data/sites/locations.json` - 8-12 sites
- [ ] `data/sites/site-contacts.json` - Contacts per site
- [ ] `data/services/service-catalog.json`
- [ ] `data/services/impact-matrix.json`

### Incident Data
- [ ] `data/incidents/historical/*.json` - 20-30 historical incidents
- [ ] `data/incidents/active/*.json` - 4-6 active showcase scenarios

### Knowledge Base
- [ ] `knowledge-base/runbooks/network/*.md` - 5+ runbooks
- [ ] `knowledge-base/runbooks/mobile/*.md` - 3+ runbooks
- [ ] `knowledge-base/runbooks/common/*.md` - 3+ runbooks
- [ ] `knowledge-base/vendor-docs/ericsson/*.md`
- [ ] `knowledge-base/vendor-docs/cisco/*.md`
- [ ] `knowledge-base/escalation/escalation-matrix.md`
- [ ] `knowledge-base/escalation/vendor-contacts.json`

### Workflows
- [ ] `workflows/incident-processing.json`
- [ ] `workflows/correlation-rules.json`
- [ ] `workflows/templates/*.md` - Communication templates

### Schemas & Documentation
- [ ] `schemas/incident-schema.json`
- [ ] `schemas/equipment-schema.json`
- [ ] `schemas/customer-schema.json`
- [ ] `docs/README.md` - Project overview
- [ ] `docs/data-generation.md` - How data was created
- [ ] `docs/workflow-guide.md` - Automation usage guide

---

## Success Criteria

The demo is successful if:
1. ✅ An active incident can be correlated to historical patterns automatically
2. ✅ Equipment failures show realistic cascading impacts through topology
3. ✅ Customer SLA requirements drive incident prioritization
4. ✅ Runbooks provide clear, actionable troubleshooting steps
5. ✅ Location-based customer complaints trigger proactive investigations
6. ✅ Chronic issues are flagged for vendor escalation
7. ✅ All data is internally consistent and cross-referenced
8. ✅ Scenarios showcase automation value (speed, accuracy, consistency)

---

## Notes for Implementation

- Start with equipment and topology (foundation)
- Build customers and services on top
- Create historical incidents with patterns
- Design active incidents to trigger interesting workflows
- Write runbooks that reference real equipment/scenarios
- Test all data cross-references before finalizing

**This is a showcase project - every piece should tell a story about how automation improves NOC operations.**
