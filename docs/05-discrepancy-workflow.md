# Discrepancy Workflow

## Discrepancy types
- Missing asset
- Untracked asset (exists but not in register)
- Mismatch (wrong location/custodian/status)
- Damaged asset
- Retired asset still listed as active

## Workflow
1) Log discrepancy in `trackers/discrepancy-log.csv`
2) Assign an owner and due date
3) Decide remediation path:
   - Recover
   - Repair
   - Retire/Dispose
   - Replace
4) Track remediation in `trackers/remediation-log.csv`
5) Close discrepancy only when:
   - Inventory updated AND
   - Evidence recorded AND
   - Discrepancy status set to Closed
