# Lab M7.04 - Workload Optimization Analysis
 
## What I Did
- Set up a development environment with tagged EC2 instances
- Analyzed utilization patterns — confirmed near-zero off-hours usage
- Built a Lambda + EventBridge scheduler for automatic start/stop
- Audited EBS volumes and snapshots for orphaned resources
- Created a prioritized optimization report
 
## Key Findings
- Scheduling dev instances saves ~$10.14/month at standard on-demand rates (67% reduction) — $0 actual cost in this lab since both instances are Free Tier eligible
- Found X unattached EBS volumes wasting $X.XX/month
- Total annual savings opportunity: $XXX.XX
 
## Screenshots
- cloudwatch-usage-pattern.png
- eventbridge-rules.png
- ebs-audit-results.png
