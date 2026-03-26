# Workload Optimization Report

## 1. Instance Scheduling
- **Savings:** ~$10.14/month for 2x t3.micro instances.
- **Implementation:** Lambda + EventBridge (Cron: 0 23 and 0 12 UTC).

## 2. Storage Cleanup
- **Orphaned Volume Found:** vol-0febd9cbac21c647c (50GB gp3).
- **Monthly Waste:** $4.00.

## Total Annual Savings: $169.68
