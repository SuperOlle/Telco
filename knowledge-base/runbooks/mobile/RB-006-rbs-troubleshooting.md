# RBS Site Troubleshooting

## Metadata
- **Runbook ID**: RB-006
- **Category**: mobile
- **Equipment Types**: rbs
- **Vendors**: Ericsson
- **Severity**: medium
- **Estimated Time**: 30-120 minutes

## Symptoms
- Customer complaints: No mobile signal, poor data speed
- Alarms: S1 interface down, cell unavailable
- Geographic pattern: Multiple complaints same area

## Initial Assessment
1. Identify RBS site ID and location
2. Check if multiple customer complaints from same area (correlation)
3. Verify S1 connection to EPC
4. Check power status at site
5. Review site access procedures

## Troubleshooting (via ENM)
```
alarm list node=<RBS-name>
cmedit get <RBS-name> EUtranCellFDD
show radio-interface status
```

## Common Issues

### Power Failure
- **Symptoms**: Complete site offline, no alarms (device unreachable)
- **Resolution**: Check UPS status, contact facility, dispatch if needed
- **Historical**: If 3+ power events, escalate for generator/UPS upgrade

### S1 Interface Down
- **Symptoms**: RBS online but EPC connection lost
- **Resolution**: Check backhaul (fiber/microwave), verify IP connectivity
- **Commands**: Ping EPC from RBS, check routing

### RF Performance
- **Symptoms**: Poor signal, interference
- **Resolution**: Remote optimization (tilt, power, frequency)
- **May require**: Site visit for physical antenna adjustment

### Site Access Required
1. Coordinate with site contact (see site-contacts.json)
2. Check access hours and requirements
3. For rooftop/tower: Ensure certified climber assigned
4. Weather restrictions apply for tower work

## Customer Communication
```
We are investigating mobile service issues in [area].
Affected site: [location]
Estimated resolution: [based on issue type]
```

## Escalation
- Multiple RBS failures: Possible EPC issue (check parent)
- Chronic site power issues: Escalate to planning for permanent fix
- RF optimization needed: L2 or RF planning team

## Related Runbooks
- RB-007: EPC Connectivity Issues
- RB-005: Cascading Failure (if EPC root cause)
