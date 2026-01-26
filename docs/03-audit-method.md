# Audit Method (Repeatable)

## Recommended approach
Audit by **batch**:
- Batch 1: Location A
- Batch 2: Location B
- Batch 3: Storage / Event kits
- Batch 4: Off-site assets

## Verification levels
Choose one:
- Level 1 (Light): asset tag + location + custodian confirmation
- Level 2 (Standard): asset tag + device identification (sanitized) + photo evidence
- Level 3 (Strict): includes serial/IMEI (PRIVATE ONLY)

## Steps for each asset
1. Identify asset by Asset_ID
2. Confirm asset type and status (active/spare/repair/retired)
3. Confirm location + custodian
4. Record verification date + verified by
5. If discrepancy: log it in `trackers/discrepancy-log.csv`

## What counts as verified
An asset is verified only when:
- Inventory row updated
- Verification date recorded
- Auditor identified
- Evidence note included (per evidence standard)
