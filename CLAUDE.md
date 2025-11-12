# Philles Telco NOC Automation Demo

## Project Context

This is a **demonstration environment** for showcasing NOC (Network Operations Center) incident workflow automation. You are building a complete, realistic telecom company called **Philles Telco** with interconnected data that demonstrates how automation can improve incident management.

**Key Principle**: Quality over quantity. Every piece of data should serve a purpose in demonstrating automation capabilities.

---

## Claude Code Configuration

### Continuous Thinking
Enable continuous thinking mode to:
- Maintain context across all data generation
- Ensure consistency in naming, IDs, and relationships
- Track dependencies between files
- Validate cross-references automatically

### Autocompaction
Enable autocompaction to:
- Manage long data generation sessions efficiently
- Preserve important context about data relationships
- Keep track of patterns and decisions made

---

## Company Profile: Philles Telco

**Type**: National and regional Swedish telecommunications carrier  
**Customer Base**: Mixed B2B (enterprise, wholesale) and B2C (residential, SMB)  
**Network**: Mixed environment (IP/transport + Mobile)  
**Vendors**: Ericsson (mobile, transport), Cisco (IP core, edge)  
**Monitoring**: SNMP traps, performance monitoring, customer complaint correlation  

**Key Locations**:
- Stockholm Data Center (primary)
- Gothenburg POP
- Malmö POP
- Regional access points

---

## Project Structure

```
philles-telco-noc-demo/
├── data/                      # All operational data
│   ├── incidents/            # Active and historical incidents
│   ├── equipment/            # Device inventory and topology
│   ├── customers/            # Customer accounts and services
│   ├── sites/                # Physical locations and contacts
│   └── services/             # Service catalog and impact matrix
├── knowledge-base/           # Runbooks and documentation
│   ├── runbooks/            # Troubleshooting procedures
│   ├── vendor-docs/         # Vendor-specific documentation
│   └── escalation/          # Escalation procedures and contacts
├── workflows/                # Automation configuration
├── schemas/                  # JSON validation schemas
└── docs/                     # Project documentation
```

---

## Critical Consistency Requirements

### Naming Conventions

**Equipment Hostnames**:
```
{location}-{type}-{function}{number}.philles.net

Examples:
- sthlm-rtr-core01.philles.net (Stockholm core router)
- gbg-rbs-site12.philles.net (Gothenburg radio base station)
- malmo-epc-node01.philles.net (Malmö EPC node)
```

**ID Formats**:
- Equipment: UUID v4 (e.g., `550e8400-e29b-41d4-a716-446655440000`)
- Customers: `CUST-{5 digits}` (e.g., `CUST-10001`)
- Incidents: `INC-{year}-{5 digits}` (e.g., `INC-2024-00123`)
- Services: `SRV-{5 digits}` (e.g., `SRV-20001`)
- Locations: `LOC-{3 letters}{2 digits}` (e.g., `LOC-STH01`)
- Runbooks: `RB-{3 digits}` (e.g., `RB-001`)

### Data Relationships

**Critical**: All references must be valid and resolvable.

When creating data, maintain a mental model (or actual tracking) of:
1. **Equipment → Location**: Every device must reference a valid location
2. **Equipment → Parent/Child**: Topology must be bidirectional
3. **Customer → Services**: Services must reference valid equipment paths
4. **Incidents → Equipment/Customers**: Must reference existing entities
5. **Runbooks → Equipment Types**: Should match actual equipment in inventory

**Before creating references, verify the referenced entity exists.**

### Timestamps

Always use ISO 8601 format: `YYYY-MM-DDTHH:MM:SSZ`

For historical incidents, spread them over the past 6-12 months to show patterns.  
For active incidents, use dates within the past week.

### Swedish Context

- **Cities**: Stockholm, Gothenburg (Göteborg), Malmö, Uppsala, Västerås, Örebro
- **Addresses**: Use realistic Swedish street names and postal codes (XXX XX format)
- **Phone Numbers**: +46-X-XXX-XXXX format
- **Currency**: SEK (Swedish Krona)
- **Language**: Mix Swedish and English naturally (equipment/technical = English, locations/contacts = Swedish)

---

## Data Generation Strategy

### Order of Operations

Generate data in this sequence to ensure consistency:

1. **Foundation Layer**:
   - Sites/locations first (equipment needs locations)
   - Equipment inventory (defines what exists)
   - Network topology (relationships between equipment)

2. **Business Layer**:
   - Service catalog (defines what's available)
   - Customer accounts (who buys services)
   - Service mappings (connects customers to equipment)

3. **Operational Layer**:
   - Historical incidents (creates patterns)
   - Active incidents (references historical patterns)
   - Site contacts (operational support)

4. **Knowledge Layer**:
   - Runbooks (references equipment types and scenarios)
   - Vendor documentation
   - Escalation procedures
   - Correlation rules (references incident patterns)

### Validation Checklist

After generating each file, verify:
- [ ] All IDs follow the correct format
- [ ] All references point to existing entities
- [ ] Timestamps are logical (historical < current)
- [ ] No orphaned references (e.g., equipment without location)
- [ ] Bidirectional relationships are consistent (parent knows child, child knows parent)

---

## Incident Correlation Strategy

### Historical Pattern Types

Create these patterns across historical incidents:

1. **Chronic Issues** (same equipment, similar fault, 3-5 occurrences):
   ```
   Example: Router memory leak
   - Incident 1 (6 months ago): Memory 85%, reboot resolved
   - Incident 2 (4 months ago): Memory 88%, reboot resolved
   - Incident 3 (2 months ago): Memory 90%, reboot resolved
   - Active incident: Memory 92%, pattern detected → escalate to vendor
   ```

2. **Escalating Severity** (minor → major over time):
   ```
   Example: Fiber degradation
   - Incident 1 (5 months ago): 0.5% packet loss
   - Incident 2 (3 months ago): 2% packet loss, light levels dropping
   - Incident 3 (1 month ago): 5% packet loss, critical light levels
   - Active incident: Complete fiber failure
   ```

3. **Resolved with Workaround** (problem returns):
   ```
   Example: Power system issue
   - Incident 1 (8 months ago): Backup generator failed, temporary fix
   - Incident 2 (4 months ago): Generator failed again, temporary fix
   - Active incident: Generator failed, replacement needed
   ```

4. **Location-Based Patterns**:
   ```
   Example: Multiple customers, same area
   - 3+ customer complaints from same location within 60 minutes
   - All customers served by same RBS
   - Correlation → investigate RBS equipment
   ```

### Incident Severity Guidelines

**Critical**:
- Platinum SLA customer down
- Core network equipment failure
- Multiple customers affected (>100 users)
- Complete service outage

**High**:
- Gold SLA customer impacted
- Service degradation affecting multiple customers
- Redundancy lost (single point of failure)

**Medium**:
- Silver SLA customer affected
- Single customer impacted (non-critical service)
- Performance degradation within SLA

**Low**:
- Bronze/residential customer
- Proactive alerts (not yet impacting service)
- Information-only alarms

---

## ITSM Process Steps

Every incident workflow should demonstrate these steps:

### 1. Detection & Alert
- SNMP trap received OR customer complaint logged
- Alarm correlation (is this part of larger issue?)
- Duplicate detection (is there already an incident?)

### 2. Initial Triage (NOC L1)
- Severity assessment
- Customer impact evaluation
- SLA requirement check
- Equipment identification
- Location identification

### 3. Investigation (NOC L1/L2)
- Historical incident search (same equipment/location/fault)
- Topology analysis (parent/child relationships)
- Service mapping check (which customers affected)
- Log analysis (SNMP traps, syslogs)
- Performance data review

### 4. Correlation & Pattern Detection
- Find related active incidents
- Link to historical occurrences
- Identify chronic issues (3+ occurrences)
- Check for cascading failures

### 5. Runbook Selection
- Match incident type to available runbooks
- Consider equipment vendor and type
- Adjust for customer SLA requirements

### 6. Resolution Planning
- Determine required resources (remote vs on-site)
- Check site access requirements
- Estimate resolution time
- Plan customer communication

### 7. Execution
- Follow runbook steps
- Document actions taken
- Update incident status
- Communicate with stakeholders

### 8. Verification
- Confirm service restoration
- Verify affected customers can connect
- Check for secondary issues
- Monitor for recurrence

### 9. Escalation (if needed)
- Internal escalation (L1 → L2 → Field)
- Vendor escalation (TAC case)
- Management notification (SLA breach)

### 10. Documentation & Closure
- Root cause analysis
- Resolution summary
- Lessons learned
- Link related incidents
- Update runbooks if needed

---

## Runbook Structure Guidelines

Each runbook should follow this structure:

```markdown
# [Runbook Title]

## Metadata
- Runbook ID: RB-XXX
- Category: network|mobile|common
- Equipment Types: [list]
- Vendors: [list]
- Severity: critical|high|medium|low
- Estimated Time: X-Y minutes

## Symptoms
- What the NOC sees (alarms, monitoring)
- Customer reports (if applicable)
- Related indicators

## Initial Assessment (time estimate)
1. Quick checks to confirm issue
2. Identify scope of impact
3. Determine severity
4. Check for related incidents

## Troubleshooting Steps

### Step 1: [Category]
**Command**: `specific command to run`
**Expected Output**: What you should see
**Look For**: Key indicators
**Common Causes**: Why this might be happening

### Step 2: [Next Category]
[Continue pattern]

## Resolution Paths

### Path 1: [Scenario]
- Condition: When to use this path
- Actions: Specific steps
- Verification: How to confirm fix

### Path 2: [Alternative Scenario]
[Continue pattern]

## Customer Communication

**Initial Update**: "We have detected [issue] affecting [X] customers. 
Investigating. ETA for update: [time]."

**Progress Update**: "Investigation shows [finding]. Resolution in progress. 
ETA: [time]."

**Resolution Notification**: "Issue resolved. Root cause: [brief]. 
Services restored."

## Escalation Criteria
- When to escalate internally
- When to involve vendor
- SLA breach thresholds
- Management notification triggers

## Related Runbooks
- RB-XXX: [Related procedure]
- RB-YYY: [Alternative approach]

## Notes
- Special considerations
- Known issues
- Vendor-specific quirks
```

---

## Equipment Vendor Specifics

### Cisco (Routers, Switches)

**Common Commands**:
```
show interface brief
show running-config
show logging
show ip route
show cdp neighbors
show version
```

**Typical Issues**:
- Interface errors/down
- BGP session failures
- Memory/CPU high
- Configuration drift

### Ericsson (Mobile, Transport)

**ENM CLI Commands**:
```
cmedit get * NetworkElement
alarm list
alarm get --alarmid=<id>
cmedit set <MO> <attribute>=<value>
```

**Typical Issues**:
- RBS not connecting to EPC
- Transport link degradation
- Cell outages
- Software upgrade issues

---

## Workflow Automation Concepts

The automation engine should be able to:

1. **Receive Incident**: Parse SNMP trap or customer complaint
2. **Correlate**: Search historical incidents by equipment/location/fault type
3. **Assess Impact**: 
   - Query topology for affected downstream equipment
   - Query service mappings for customer impact
   - Calculate SLA breach risk
4. **Select Runbook**: Match incident characteristics to available runbooks
5. **Execute Steps**: Follow runbook procedures (semi-automated)
6. **Check Existing Jobs**: Search for open incidents on same equipment
7. **Site Visit Planning**: 
   - Retrieve site access information
   - Identify on-site contacts
   - Check spare parts availability
8. **Customer Updates**: Use communication templates
9. **Escalation**: Auto-escalate based on time/severity/SLA
10. **Documentation**: Auto-populate incident records

---

## Quality Standards

### Data Realism

**Good Examples**:
- Equipment: "Router experiencing high CPU (85%) due to BGP route churn"
- Customer: "Enterprise customer with 1Gbps internet + MPLS to 5 sites"
- Incident: "Fiber cut on Ring 2 affecting 3 customers, redundancy switched automatically"

**Bad Examples**:
- Equipment: "Device broke"
- Customer: "Important client"
- Incident: "Network down"

### Cross-References

**Always verify**:
```
Incident references equipment_id → Check equipment exists
Equipment references location_id → Check location exists
Service references equipment_path → Check all devices in path exist
Customer references service_ids → Check services exist
```

### Logical Consistency

**Timelines must make sense**:
- Installation date < First incident date
- Historical incidents in the past
- Active incidents recent
- Resolution time = resolved_at - created_at

**Relationships must be valid**:
- Parent device can't be its own child
- Customer can't have services they haven't purchased
- Equipment can't be in multiple physical locations

---

## Common Pitfalls to Avoid

1. **Orphaned References**: Creating incidents for equipment that doesn't exist
2. **Inconsistent IDs**: Mixing ID formats (e.g., some UUIDs, some sequential)
3. **Illogical Topology**: Creating circular dependencies or impossible relationships
4. **Unrealistic Timelines**: Resolution in 5 minutes for complex issues
5. **Missing Required Fields**: Skipping critical data like customer_id or location_id
6. **Generic Descriptions**: "Router down" instead of specific fault details
7. **Inconsistent Naming**: Mixing hostname patterns mid-generation
8. **SLA Mismatches**: Platinum customer with 24-hour response time
9. **Impossible Scenarios**: RBS failure affecting internet-only customer
10. **Disconnected Data**: Creating beautiful runbooks that don't match any actual incident

---

## Testing Your Work

After generating data, verify these scenarios work:

### Scenario 1: Simple Incident
```
Given: Active incident on edge router
Check: 
- Equipment exists in inventory
- Location is valid
- Customers affected have services through this router
- Appropriate runbook exists for router interface issues
- Historical incidents show this is not a chronic issue
```

### Scenario 2: Chronic Issue Detection
```
Given: Active incident with 3+ similar historical occurrences
Check:
- All incidents reference same equipment_id
- Timestamps show pattern over time
- Fault descriptions are similar
- Resolutions were temporary (same issue returned)
- Correlation rule should flag as chronic
```

### Scenario 3: Cascading Failure
```
Given: Core router failure
Check:
- Topology shows child devices
- Child devices have alarms/incidents shortly after
- Customer impact calculated from topology
- Runbook addresses parent device troubleshooting
- Secondary incidents can be correlated to root cause
```

### Scenario 4: Customer Complaint Correlation
```
Given: 3 customer complaints from same location
Check:
- All customers have same location_id or nearby coordinates
- All customers' services use equipment at that location
- Complaints within short time window (60 min)
- Correlation rule triggers investigation
- Site access information available for dispatch
```

---

## File Generation Tips

### When Creating Equipment
1. Choose location first
2. Generate UUID
3. Create hostname following pattern
4. Select realistic vendor/model
5. Add to topology (parent/child if applicable)
6. Note which services will use this equipment

### When Creating Incidents
1. Decide on scenario (simple/chronic/cascading)
2. Select equipment (check it exists!)
3. Determine customer impact (check service mappings!)
4. Set appropriate severity
5. Write realistic fault description
6. If historical: add resolution details
7. If active: leave resolved_at as null
8. Link related incidents if applicable

### When Creating Runbooks
1. Choose equipment type and common issue
2. Write from NOC engineer perspective
3. Include actual commands (vendor-specific)
4. Add realistic time estimates
5. Reference actual equipment types in inventory
6. Link to related runbooks
7. Include escalation criteria

---

## Success Metrics

Your data generation is successful if:

✅ You can trace any incident back through complete path:
   Incident → Equipment → Location → Customers → Services → SLA

✅ Historical patterns are detectable:
   3+ similar incidents = chronic issue flagged

✅ Topology drives correlation:
   Parent device down = child alarms suppressed

✅ Runbooks are actionable:
   Clear steps, specific commands, realistic outcomes

✅ Customer SLAs drive behavior:
   Platinum incidents escalate faster, get more resources

✅ Location-based correlation works:
   Multiple complaints same area = investigation triggered

✅ All cross-references resolve:
   No broken links, no orphaned data

✅ Data tells a story:
   Each piece demonstrates automation value

---

## Final Reminders

- **Think like a NOC engineer**: What would be useful in a real incident?
- **Maintain consistency**: Double-check all IDs and references
- **Show patterns**: Make correlations obvious but realistic
- **Quality over quantity**: 5 great scenarios > 20 mediocre ones
- **Document as you go**: Track decisions and relationships
- **Test cross-references**: Verify before moving to next file
- **Stay in character**: This is Philles Telco, Swedish telecom, mixed network

---

## Questions to Ask Yourself

Before creating each file:
- What other files does this depend on? (Are they created yet?)
- What will reference this file? (Am I providing what they need?)
- Is this data realistic? (Would a real NOC have this?)
- Does this demonstrate automation value? (What workflow benefits?)
- Are all IDs/references valid? (Can I trace them?)

**If you're unsure about anything, ask the user before proceeding.**

---

## Getting Started

Recommended generation order:

1. `data/sites/locations.json` - Foundation for everything
2. `data/equipment/inventory.json` - Requires locations
3. `data/equipment/topology.json` - Requires equipment
4. `data/services/service-catalog.json` - Independent
5. `data/customers/accounts.json` - Independent
6. `data/customers/service-mapping.json` - Requires equipment, customers, services
7. `data/incidents/historical/` - Requires equipment, customers
8. `data/incidents/active/` - Requires historical for correlation
9. `knowledge-base/runbooks/` - Requires equipment types defined
10. `workflows/correlation-rules.json` - Requires incident patterns established

**Now you're ready to build Philles Telco! Start with the foundation and work your way up. 🏗️**
