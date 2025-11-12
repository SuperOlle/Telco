# Cascading Failure and Alarm Correlation

## Metadata
- **Runbook ID**: RB-005
- **Category**: network
- **Equipment Types**: all
- **Vendors**: Cisco, Ericsson
- **Severity**: critical
- **Estimated Time**: 20-60 minutes

## Symptoms
- Multiple alarms from different devices within short timeframe (< 5 minutes)
- Parent device unreachable followed by child device alarms
- Network-wide connectivity issues
- Multiple customer complaints simultaneously

## Initial Assessment (5 minutes)
**CRITICAL: Do NOT troubleshoot all alarms individually!**

1. **Identify alarm timeline**: Sort alarms by timestamp
2. **Look for parent-child relationships**: Check topology.json
3. **Identify root cause device**: Which device failed first?
4. **Suppress child alarms**: Focus on parent device only
5. **Assess redundancy**: Is there a backup path?

## Alarm Correlation Rules

### Rule 1: Parent Device Down
**Pattern**: Parent device alarm at T+0, child devices at T+1 to T+5 minutes

**Actions**:
1. Identify parent device from topology
2. Suppress all child device alarms automatically
3. Focus troubleshooting on parent only
4. Document: "Child alarms suppressed - parent device root cause"

**Example**:
```
11:05:00 - sthlm-swt-agg01 unreachable (ROOT CAUSE)
11:06:15 - gbg-rtr-edge01 interface down (CHILD - suppressed)
11:06:20 - malmo-rtr-edge01 interface down (CHILD - suppressed)
11:06:45 - vas-rtr-edge01 BGP down (CHILD - suppressed)
```

**Resolution**: Fix parent device, children will recover automatically

### Rule 2: Transport Link Failure
**Pattern**: Complete site isolation, all devices at location unreachable

**Actions**:
1. Check transport layer (fiber, microwave)
2. Verify backup path status
3. Calculate total customer impact
4. If backup exists: Monitor failover
5. If no backup: Emergency escalation

### Rule 3: Site-Wide Issue
**Pattern**: Multiple devices same location, different types affected

**Possible Causes**:
- Power failure at site
- Physical access cut (fiber vault flooding, HVAC failure)
- Building-wide issue

**Actions**:
1. Contact site facility manager
2. Check UPS/generator status if applicable
3. Field dispatch may be required

## Resolution Paths

### Path 1: Core/Aggregation Device Failure
- Verify redundancy group status
- Check if automatic failover occurred
- If redundant device active: Monitor and schedule hardware replacement
- If no redundancy: Emergency field dispatch
- Customer notifications based on SLA
- Expected recovery: 0 seconds (redundant) to 4 hours (hardware replacement)

### Path 2: Transport Link Failure
- Identify affected Ring/path
- Check backup transport status (microwave, alternate fiber)
- Calculate reduced capacity if backup is active
- Coordinate fiber repair if cut
- Expected recovery: 0 seconds (backup) to 48 hours (fiber repair)

### Path 3: Multiple Independent Failures
- If no parent-child relationship found: Treat as separate incidents
- Assign different engineers to each
- Look for common cause (software bug, upstream provider issue)

## Customer Communication

### Multi-Customer Impact Notification
```
NETWORK INCIDENT NOTIFICATION

Incident: [INC-number]
Affected Services: [List or "Multiple services"]
Root Cause: [Brief - e.g., "Core network equipment failure"]
Current Status: [Investigating/Backup path active/Restoring service]

Customers Affected: [Count if many, or list if few]
Estimated Resolution: [Time or "Updates every 30 minutes"]

We apologize for the service disruption and are working to restore service as quickly as possible.
```

### Status Updates (Every 30 minutes for major outages)
```
Update [time] on [INC-number]:
- Issue: [Root cause identified]
- Progress: [What's been done]
- Next steps: [What's happening now]
- ETA: [Realistic estimate]
```

## Escalation Criteria
- **Immediate**: Multiple platinum customers affected
- **Immediate**: No redundant path and service down
- **15 minutes**: Root cause not identified
- **30 minutes**: No progress toward resolution
- **Vendor**: Hardware failure or software bug affecting multiple devices

## Related Runbooks
- RB-001: Interface Down
- RB-010: Transport Optical Issues
- RB-015: Emergency Failover

## Post-Incident
1. Document complete alarm timeline
2. Create incident report for multi-customer impact
3. Review why redundancy didn't prevent outage (if applicable)
4. Update topology documentation if incorrect
5. Lessons learned meeting for critical incidents
