# How to Use This Template

## Step 1 — Decide what you’re auditing
- Locations (e.g., office, storage, event kits)
- Asset types (laptops, monitors, tablets, phones, printers, network gear)
- Time window (this audit cycle)

## Step 2 — Assign roles
Update `docs/02-roles-and-responsibilities.md`.

## Step 3 — Prepare your inventory register
Use `templates/asset-inventory-master.csv` as the source of truth.
If you already have inventory, import it into this schema.

## Step 4 — Execute the audit
Follow `docs/03-audit-method.md` and use `templates/audit-checklist.csv`.

## Step 5 — Handle discrepancies
Log each discrepancy:
- `trackers/discrepancy-log.csv`
Track fixes:
- `trackers/remediation-log.csv`

## Step 6 — Report results
Use `templates/audit-summary-report.md` and publish metrics.
