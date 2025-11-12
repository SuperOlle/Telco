# Router High Memory/CPU Utilization

## Metadata
- **Runbook ID**: RB-009
- **Category**: network
- **Equipment Types**: router
- **Vendors**: Cisco
- **Severity**: high to critical
- **Estimated Time**: 30-90 minutes

## Symptoms
- SNMP trap: High CPU/Memory threshold exceeded
- Customer reports: Slow performance, packet loss, intermittent connectivity
- Monitoring: Memory utilization >85% or CPU >75% sustained
- Router management: Slow CLI response, delayed SNMP responses

## Initial Assessment (5 minutes)
1. **Check current utilization**: Verify memory/CPU levels
2. **Identify affected customers**: Check service mappings
3. **Review incident history**: Is this a recurring issue?
4. **Assess severity**: Is service impacted or just trending toward failure?
5. **Check for events**: Recent config changes, traffic spikes, routing updates?

## Troubleshooting Steps

### Step 1: Verify Current State (3 minutes)
**Commands**:
```
show processes cpu sorted
show processes memory sorted
show memory summary
```

**Look For**:
- Which process is consuming resources
- Trend: increasing, stable, or decreasing
- Available free memory
- Memory fragmentation

**Thresholds**:
- Memory >85%: Investigate
- Memory >90%: High risk
- Memory >95%: Critical, imminent failure
- CPU >75% sustained: Performance impact
- CPU >90%: Severe degradation

### Step 2: Identify Root Cause (10 minutes)

#### Memory Leak Scenario
**Symptoms**: Steady increase over days/weeks, reboot temporarily fixes

**Commands**:
```
show processes memory sorted | include BGP|OSPF|ISIS
show memory debug leaks
show platform software status control-processor brief
```

**Common Causes**:
- Known software bug (check Cisco bug database)
- BGP route table growth
- Logging buffer overflow
- Memory leak in specific process

#### CPU Spike Scenario
**Symptoms**: Sudden increase, may be temporary

**Commands**:
```
show processes cpu history
show processes cpu platform sorted location all
```

**Common Causes**:
- BGP update storm (from upstream)
- Routing protocol reconvergence
- SNMP polling storm
- DoS attack or traffic flood

### Step 3: Historical Analysis (5 minutes)
**Check for Pattern**:
- Query incident management system for this equipment_id
- Look for similar previous incidents
- If 3+ occurrences: **CHRONIC ISSUE** - escalate to vendor

**Commands** (if historical data available):
```
show logging | include MEMORY|CPU
show tech-support | redirect bootflash:tech-support.txt
```

### Step 4: Customer Impact Assessment (3 minutes)
**Determine**:
- Which customers use this router (service-mapping.json)
- What is their SLA tier?
- Are they currently experiencing issues?
- What is the response time requirement?

**Action**: If platinum customer affected, escalate immediately

## Resolution Paths

### Path 1: Temporary Fix (Memory Leak - Chronic Issue)
- **Condition**: Known memory leak, 3+ previous occurrences, platinum customer affected
- **Actions**:
  1. **COORDINATE WITH CUSTOMER**: Reboot will cause brief outage
  2. Schedule during maintenance window if possible
  3. If immediate reboot required (>95% memory):
     - Notify affected customers
     - Check for redundant path
     - Execute: `reload in 2` (gives 2-minute abort window)
     - Monitor reload process
  4. **OPEN VENDOR TAC CASE**: This is NOT a permanent solution
  5. Coordinate emergency software upgrade to patch version
- **Verification**: Memory returns to normal baseline (<50%)
- **Time**: 15-30 minutes
- **⚠️ WARNING**: This is temporary! Permanent fix required!

### Path 2: BGP Update Storm
- **Condition**: CPU spike correlated with BGP activity, upstream provider issue
- **Actions**:
  1. Identify flapping BGP neighbor:
     ```
     show bgp summary
     show bgp neighbors | include Last
     ```
  2. Apply route dampening:
     ```
     config t
     router bgp [ASN]
     bgp dampening
     ```
  3. Contact upstream provider about instability
  4. If severe, consider temporarily disabling BGP session:
     ```
     router bgp [ASN]
     neighbor [IP] shutdown
     ```
  5. Monitor CPU: should decrease within 2-5 minutes
- **Verification**: CPU <30%, BGP stable
- **Time**: 15-30 minutes

### Path 3: Memory Fragmentation
- **Condition**: Free memory available but allocation failing
- **Actions**:
  1. Check fragmentation:
     ```
     show memory debug leaks
     show processes memory platform sorted location all
     ```
  2. Clear unnecessary processes:
     ```
     clear logging
     clear counters all
     clear arp-cache
     ```
  3. If still fragmented: Reboot required (plan maintenance window)
- **Verification**: Memory allocation successful
- **Time**: 10-20 minutes (or schedule MW)

### Path 4: Software Upgrade Required
- **Condition**: Known bug, chronic issue, vendor recommends upgrade
- **Actions**:
  1. **OPEN CISCO TAC CASE** with incident history
  2. Identify target software version (bug-free)
  3. Download IOS image to bootflash
  4. Schedule maintenance window (requires reload)
  5. Backup current configuration
  6. Follow software upgrade procedure
  7. Verify after upgrade
- **Verification**: Issue does not recur after upgrade
- **Time**: 2-4 hours (planned maintenance)

### Path 5: Traffic-Based CPU Load
- **Condition**: CPU high due to legitimate traffic load
- **Actions**:
  1. Identify traffic type:
     ```
     show interfaces stats
     show policy-map interface
     ```
  2. Check for:
     - DDoS attack (abnormal traffic patterns)
     - Legitimate growth (capacity planning needed)
  3. Implement traffic shaping/policing if attack
  4. If capacity issue: Escalate to planning for upgrade/additional capacity
- **Verification**: Traffic normalized or mitigated
- **Time**: 30-60 minutes

## Customer Communication

### Initial Update (Platinum: 15min, Gold: 1hr)
```
We have detected high resource utilization on network equipment affecting your service.
Current impact: [None/Minor performance degradation/Service affected]
Our engineers are investigating the root cause.
Next update: [timeframe]
Ticket: [INC-number]
```

### Chronic Issue Communication (After 3+ occurrences)
```
Update on recurring performance issue [INC-number]:

This is the [Nth] occurrence of this issue affecting [equipment].
Root cause: [Known software bug / Hardware capacity / Other]

Immediate action: [Reboot performed / Temporary mitigation]
Permanent solution: [Software upgrade / Hardware replacement / Capacity increase]
Timeline: [Scheduled for next maintenance window: date/time]

We apologize for the recurring nature of this issue. A permanent fix is being implemented.
```

### Pre-Reboot Notification
```
PLANNED SERVICE INTERRUPTION

Service: [service type]
Equipment: [hostname]
Scheduled: [date/time]
Duration: 5-10 minutes
Reason: Emergency router reboot to resolve memory issue

Impact: Brief connectivity loss during reboot. Redundant paths will handle traffic where available.

Ticket: [INC-number]
```

## Escalation Criteria

**Immediate Escalation**:
- Memory >95% on router serving platinum customer
- 3rd occurrence of same issue (chronic problem)
- CPU >90% with customer complaints
- No clear root cause after 30 minutes
- Reboot required during business hours for platinum customer

**Vendor Escalation (Cisco TAC)**:
- Chronic memory leak (3+ occurrences)
- Suspected software bug
- Need to identify bug fix release
- Hardware capacity planning guidance needed

**TAC Case Opening**:
- Severity 1: Service down or platinum customer critically affected
- Severity 2: Service degraded, chronic issue, gold customer affected
- Include: show tech-support, incident history, memory/cpu output

## Related Runbooks
- **RB-001**: Interface Down Troubleshooting
- **RB-005**: Aggregation Switch Issues
- **RB-015**: Emergency Failover Procedures

## Chronic Issue Management

**If This Is 3rd+ Occurrence**:
1. Document ALL previous incidents (INC numbers)
2. Open Cisco TAC case with complete history
3. Request permanent solution (software patch or hardware replacement)
4. Escalate to NOC Manager and customer Account Manager
5. Consider temporary workaround:
   - Traffic offload to redundant device
   - Shorter maintenance windows for more frequent reboots
   - Accelerated hardware replacement

**Pattern Detection Queries**:
```
Query incidents where:
  equipment_id = [this router]
  fault_description contains "memory" OR "CPU"
  created_at within last 180 days
```

If count >= 3: **CHRONIC ISSUE** flag

## Post-Resolution Actions
1. Document exact memory/CPU levels before and after
2. Link all related incidents in ticket
3. If chronic issue: Escalate to vendor with full history
4. If SLA breach: Notify account manager immediately
5. If reboot was required: Document customer impact duration
6. Update equipment notes with:
   - Current software version
   - Known issues
   - Workarounds applied
   - Permanent fix timeline

## Notes
- **Never reboot without customer notification** (except platinum >95% emergency)
- Memory leaks get worse over time - they will recur
- Save `show tech-support` before reboot (helps TAC diagnosis)
- Check Cisco bug toolkit for known issues in your IOS version
- Trending data is valuable - capture memory/CPU graphs if available
- Multiple routers with same issue = software bug likely
