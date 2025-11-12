# Router Interface Down

## Metadata
- **Runbook ID**: RB-001
- **Category**: network
- **Equipment Types**: router
- **Vendors**: Cisco
- **Severity**: medium to high
- **Estimated Time**: 15-30 minutes

## Symptoms
- SNMP trap: `linkDown` (ifOperStatus changed to down)
- Customer reports: No connectivity or service unavailable
- Related alarms: BGP neighbor down, OSPF adjacency down
- Monitoring: Interface showing operationally down

## Initial Assessment (5 minutes)
1. **Verify alarm**: Confirm which interface and which device
2. **Check admin status**: Is interface administratively shut down?
3. **Identify affected customers**: Query service mappings for this device
4. **Assess SLA impact**: Check customer SLA tiers and response requirements
5. **Check for related incidents**: Is there a parent device issue?

## Troubleshooting Steps

### Step 1: Remote Diagnostics (5 minutes)
**Command**: `show interface <interface> detail`

**Expected Output**: Interface status, error counters, physical layer info

**Look For**:
- Admin status: up/down
- Line protocol: up/down
- Input errors, CRC errors, collisions
- Last state change timestamp
- Carrier status

**Common Causes**:
- Admin shutdown (human error)
- Physical layer failure (fiber, transceiver)
- Configuration error
- Hardware failure

### Step 2: Physical Layer Check (5 minutes)
**Commands**:
```
show controllers <interface>
show interface <interface> transceiver
```

**Look For**:
- Optical power levels (should be between -18dBm and -3dBm typically)
- Tx/Rx light levels
- Transceiver type and compatibility
- Laser bias current (abnormal indicates failing transceiver)

**Common Issues**:
- No light detected (fiber disconnected or cut)
- Low Rx power (fiber attenuation, dirty connector)
- Transceiver not recognized (compatibility issue)

### Step 3: Error Analysis (3 minutes)
**Command**: `show interface <interface> | include error`

**Look For**:
- Input errors >0.1%: Physical layer problem
- CRC errors: Bad cable or transceiver
- Runts/giants: MTU mismatch or fragmentation issue
- Ignored packets: Buffer overrun (traffic spike)

### Step 4: Configuration Verification (3 minutes)
**Command**: `show running-config interface <interface>`

**Verify**:
- No `shutdown` command present
- Correct IP address and subnet mask
- VLAN configuration correct (if subinterface)
- Speed/duplex settings appropriate

### Step 5: Neighbor Device Check (5 minutes)
**Commands**:
```
show cdp neighbors <interface>
show lldp neighbors <interface>
ping <neighbor-ip>
```

**Purpose**: Verify downstream device is reachable and responding

**If No CDP/LLDP**: Downstream device may be offline (check topology for cascading failure)

## Resolution Paths

### Path 1: Admin Shutdown
- **Condition**: Interface shows `administratively down`
- **Actions**:
  1. Verify this is correct interface (not typo)
  2. Check change management system for authorized shutdown
  3. If error: `configure terminal` → `interface <name>` → `no shutdown`
  4. Verify interface comes up: `show interface <interface> brief`
- **Verification**: Customer confirms connectivity restored
- **Time**: 5 minutes

### Path 2: Physical Layer Issue
- **Condition**: Low optical power, no light detected, or excessive errors
- **Actions**:
  1. If on-site: Check fiber connections, reseat cables
  2. Clean fiber connectors (if accessible)
  3. Swap transceiver with known-good spare
  4. Test with optical power meter (if available)
  5. If fiber cut: Escalate to fiber repair team
- **Verification**: Optical levels within spec, interface up, no errors
- **Time**: 30-60 minutes (depending on access)

### Path 3: Transceiver Failure
- **Condition**: Transceiver not recognized, abnormal laser bias, or intermittent connectivity
- **Actions**:
  1. Document current transceiver serial number
  2. Remove and reseat transceiver
  3. If still failing, replace with spare
  4. Verify compatibility (Cisco approved optics)
  5. Initiate RMA for failed transceiver
- **Verification**: Interface stable for 10 minutes, no errors
- **Time**: 15-30 minutes

### Path 4: Configuration Error
- **Condition**: Recent config change, wrong VLAN, incorrect IP
- **Actions**:
  1. Review recent configuration changes
  2. Compare to working backup configuration
  3. Correct configuration errors
  4. `commit` or `write memory` to save
- **Verification**: Ping test successful, customer confirms service
- **Time**: 10-20 minutes

### Path 5: Hardware Failure
- **Condition**: Line card failure, backplane issue, cannot recover with above steps
- **Actions**:
  1. Check hardware diagnostics: `show diagnostic result module <slot>`
  2. Attempt line card reset: `hw-module slot <n> reload`
  3. If no spare path: Coordinate emergency replacement
  4. Open Cisco TAC case (Severity 1 if no redundancy)
  5. Implement workaround if possible (failover to backup path)
- **Verification**: Requires hardware replacement or failover verification
- **Time**: 2-6 hours (depending on spare availability)

## Customer Communication

### Initial Update (within SLA response time)
```
We have detected an interface failure on [equipment] affecting your [service type].
Our engineers are investigating. Current status: [brief description].
Estimated time for next update: [30 minutes].
Ticket reference: [INC-number]
```

### Progress Update (every 30-60 minutes)
```
Update on incident [INC-number]:
Investigation shows [finding - e.g., "fiber transceiver failure"].
Resolution in progress: [action - e.g., "Replacing transceiver with spare"].
Estimated resolution: [time].
```

### Resolution Notification
```
Incident [INC-number] resolved.
Issue: [brief description - e.g., "Failed optical transceiver"]
Resolution: [what was done - e.g., "Replaced transceiver, service restored"]
Service verified operational at [timestamp].
Please confirm connectivity on your end.
```

## Escalation Criteria

**Immediate Escalation** (within 15 minutes):
- Platinum SLA customer affected
- No clear resolution path identified
- Multiple interfaces down (indicates larger issue)
- Hardware failure confirmed with no spare

**1-Hour Escalation**:
- Gold SLA customer affected without resolution
- Requires site visit but field engineer not available
- Spare parts needed but not in stock

**Vendor Escalation** (Cisco TAC):
- Hardware failure requiring RMA
- Software bug suspected
- Complex troubleshooting beyond L2 NOC capabilities
- Use Cisco TAC portal or call: +46-8-587-05800

## Related Runbooks
- **RB-002**: Optical Transceiver Replacement Procedure
- **RB-005**: Aggregation Switch Troubleshooting
- **RB-009**: Router High Memory/CPU Issues
- **RB-015**: Emergency Failover Procedures

## Post-Resolution Actions
1. Document root cause in incident ticket
2. Update equipment notes if chronic issue identified
3. If customer-impacting >30 min: Fill out incident report
4. If SLA breach: Notify account manager
5. If hardware failure: Track RMA completion
6. If configuration error: Review change control procedures

## Notes
- Always check for parent device failures first (saves time)
- Document all commands executed and their output
- Take screenshots of error messages for TAC cases
- If platinum customer: Update every 15 minutes even if no progress
- Check weather conditions for outdoor equipment (RBS sites)
