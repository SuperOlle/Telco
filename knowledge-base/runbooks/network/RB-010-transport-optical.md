# Transport Network Optical Issues

## Metadata
- **Runbook ID**: RB-010
- **Category**: network
- **Equipment Types**: transport (DWDM, SPO, MINI-LINK)
- **Vendors**: Cisco, Ericsson
- **Severity**: high to critical
- **Estimated Time**: 30-120 minutes

## Symptoms
- Optical power level alarms (too low or too high)
- Pre-FEC error rate increasing
- Fiber degradation warnings
- Complete transport link failure

## Initial Assessment
1. Check optical power levels (Tx/Rx)
2. Identify which ring/path affected
3. Calculate customer impact via topology
4. Verify backup path status
5. Review historical incidents on this link

## Troubleshooting
**Commands (Cisco NCS)**:
```
show controllers coherentDSP 0/0/0/0
show optical-power
show alarms
```

**Commands (Ericsson SPO/MINI-LINK)**:
```
Via ENM CLI:
alarm list node=<node-name>
show optical-interface all
```

## Resolution Paths
- **Low Rx Power**: Fiber degradation, dirty connectors, bend in fiber
  - Action: Clean connectors, check fiber path, test with OTDR
- **High Errors**: Marginal link, environmental (temperature, vibration)
  - Action: Monitor trends, schedule maintenance
- **Complete Failure**: Fiber cut, equipment failure
  - Action: Activate backup, dispatch fiber repair team

## Weather Sensitivity (Microwave Links)
Microwave links degrade in rain/snow. Check weather:
- Light rain: <5% loss acceptable
- Heavy rain: 10-30% loss expected
- If fiber available: Automatically fails to fiber (verify)

## Escalation
- Fiber cut: Immediately engage fiber repair vendor
- Equipment failure: Vendor TAC (Cisco/Ericsson)
- Multiple customers affected: NOC Manager notification

## Related Runbooks
- RB-005: Cascading Failure Correlation
- RB-001: Interface Troubleshooting
