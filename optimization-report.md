# Workload Optimization Report
 
## Executive Summary
Total identified monthly savings: $XX.XX across scheduling and storage cleanup.
 
## 1. Instance Scheduling (Priority: HIGH)
 
| Instance | Type | Current Cost/mo | Scheduled Cost/mo | Savings/mo |
|----------|------|-----------------|-------------------|------------|
| dev-frontend | t3.micro | $7.59 | $2.52 | $5.07 |
| dev-backend | t3.micro | $7.59 | $2.52 | $5.07 |
| **Subtotal** | | **$15.18** | **$5.04** | **$10.14** |
 
**Implementation:** EventBridge + Lambda scheduler (deployed in this lab)
 
> Note: both instances are Free Tier eligible, so actual out-of-pocket cost is $0 in this lab environment. Figures above use standard on-demand pricing to demonstrate the savings-calculation method for a real (non-Free-Tier) fleet.
 
## 2. Orphaned EBS Volumes (Priority: MEDIUM)
 
| Volume ID | Size (GB) | Monthly Cost | Action |
|-----------|-----------|-------------|--------|
| vol-0abc123 | 8 | $0.64 | Delete after backup verification |
| **Subtotal** | | **$0.64** | |
 
## 3. Old Snapshots (Priority: LOW)
 
| Count | Total Size (GB) | Monthly Cost | Action |
|-------|-----------------|-------------|--------|
| X snapshots > 90 days | XX GB | $X.XX | Delete after review |
 
## Prioritized Recommendations
1. **Enable instance scheduling** — $10.14/mo savings, zero performance impact
2. **Delete orphaned volumes** — $0.64/mo, verify no dependencies first
3. **Purge old snapshots** — $X.XX/mo, implement lifecycle policy going forward
 
## Annual Projected Savings: $XXX.XX
