# Lab M7.04 - Workload Optimization Analysis

## Overview

This lab demonstrates how to identify and reduce waste in a non-production AWS environment. The implementation covered:

- Launching and tagging development EC2 instances
- Reviewing EC2 CPU utilization through CloudWatch
- Estimating savings from business-hours scheduling
- Building an EC2 start/stop scheduler with AWS Lambda
- Connecting the scheduler to Amazon EventBridge
- Auditing unattached EBS volumes and old snapshots
- Calculating storage waste
- Cleaning up all lab resources

The lab was completed in the `us-east-1` AWS Region.

---

## Step 1: Set Up the Sample Development Environment

Two Amazon Linux 2023 `t3.micro` EC2 instances were launched:

| Workload | Instance Type | Instance ID | Environment |
|---|---|---|---|
| dev-frontend | t3.micro | `i-037cedfede8044b7a` | development |
| dev-backend | t3.micro | `i-041c3c4c535a8cf60` | development |

The instances were tagged with:

- `Environment=development`
- `Schedule=business-hours`
- `Lab=m7-04`

An 8 GB `gp3` EBS volume was also deliberately created without attaching it to an EC2 instance. This simulates orphaned storage that continues to incur charges even though no workload uses it.

Created orphaned volume:

`vol-0e4082eb6cb10b478`

### Evidence

![Development environment and orphaned EBS volume](01-set-up-the-sample-development-environment%281%29.png)

---

## Step 2: Analyze Usage Patterns

CloudWatch `CPUUtilization` metrics were queried for the development instances using one-hour periods.

Observed samples were approximately:

| Instance | Average CPU Utilization |
|---|---:|
| dev-frontend | 0.1705% |
| dev-backend | 0.1720% |

These measurements show that the sample workloads were effectively idle during the observed period.

### Usage Pattern Assessment

For the optimization scenario, the intended operating window is:

- **Business hours:** Monday-Friday, 08:00-19:00
- **Scheduled runtime:** 11 hours/day × 22 business days = **242 hours/month**
- **24/7 runtime:** approximately **730 hours/month**
- **Avoidable runtime:** 730 - 242 = **488 hours/month**

Therefore, only about 33% of the monthly hours need compute capacity, while approximately 67% can be eliminated through scheduling.

> In a production FinOps assessment, this conclusion should be based on several weeks of CPU, network, memory/application, and business-demand data. The short CloudWatch sample in this lab demonstrates the analysis method rather than proving a long-term workload pattern.

### Evidence

![CloudWatch utilization analysis](02-analyze-usage-patterns%281%29.png)

![CloudWatch usage pattern](cloudwatch-usage-pattern%281%29.png)

---

## Step 3: Calculate Potential Scheduling Savings

Standard on-demand pricing from the lab was used to demonstrate the savings calculation.

### Per-Instance Calculation

`t3.micro` rate used:

`$0.0104/hour`

Always-on monthly cost:

`730 × $0.0104 = $7.59`

Scheduled monthly cost:

`242 × $0.0104 = $2.52`

Monthly saving per instance:

`$7.59 - $2.52 = $5.07`

### Combined Savings

| Instance | Always On | Scheduled | Monthly Saving |
|---|---:|---:|---:|
| dev-frontend | $7.59 | $2.52 | $5.07 |
| dev-backend | $7.59 | $2.52 | $5.07 |
| **Total** | **$15.18** | **$5.04** | **$10.14** |

The scheduler therefore reduces modeled EC2 compute cost by approximately **67%**.

- **Monthly compute savings:** $10.14
- **Annual compute savings:** $121.68

These figures demonstrate standard on-demand economics. If the instances are covered by AWS Free Tier or promotional credits, the immediate billed saving may differ, but the workload consumes approximately 67% fewer billable compute hours.

### Evidence

![Scheduling savings calculation](03-calculate-potential-savings-from-scheduling-stop-dev-instance-during-idle-hours%281%29.png)

---

## Step 4: Create the Instance Scheduler with Lambda

An IAM role named `InstanceSchedulerRole` was created for the Lambda function.

The policy permits the function to:

- Describe EC2 instances
- Start instances
- Stop instances
- Write Lambda execution logs to CloudWatch Logs

The EC2 start/stop logic targets instances carrying the `Schedule=business-hours` tag. The Lambda code additionally filters for `Environment=development` or `Environment=staging`.

The Lambda deployment package was created as `scheduler.zip`, and the function was deployed with:

- **Function:** `InstanceScheduler`
- **Runtime:** Python 3.12
- **Handler:** `scheduler.lambda_handler`
- **Timeout:** 60 seconds
- **Region:** `us-east-1`

The function ARN was:

`arn:aws:lambda:us-east-1:203637464233:function:InstanceScheduler`

### Scheduler Logic

The function accepts an EventBridge payload containing either:

```json
{"action":"stop"}
```

or:

```json
{"action":"start"}
```

For a stop request, it discovers matching instances in the `running` state. For a start request, it discovers matching instances in the `stopped` state.

### Evidence

![Lambda InstanceScheduler deployment](04-create-the-instance-scheduler-with-lambda-and-eventbridge%281%29.png)

---

## Step 5: Configure EventBridge Start/Stop Scheduling

Two EventBridge rules were created.

### Stop Rule

- **Rule:** `StopDevInstances`
- **Schedule:** `cron(0 0 ? * TUE-SAT *)`
- **Purpose:** Stop development instances after weekday business hours
- **Lambda input:** `{"action":"stop"}`

### Start Rule

- **Rule:** `StartDevInstances`
- **Schedule:** `cron(0 13 ? * MON-FRI *)`
- **Purpose:** Start development instances before the weekday working period
- **Lambda input:** `{"action":"start"}`

Lambda resource-based permissions were added so that `events.amazonaws.com` could invoke `InstanceScheduler`.

The Lambda targets were verified successfully:

- `StopTarget` -> `InstanceScheduler`
- `StartTarget` -> `InstanceScheduler`

### Manual Lambda Validation

A manual stop invocation successfully processed the scheduled instances during testing. After the lab instances were later terminated during cleanup, another stop test correctly returned:

```json
{"message":"No instances to stop"}
```

This is expected behavior because no matching running development/staging instances remained.

> EventBridge scheduled rules use UTC. The supplied lab expressions represent fixed UTC schedules corresponding to EST examples. They do not automatically preserve 08:00/19:00 Eastern local time across daylight-saving transitions. For a production scheduler requiring timezone-aware wall-clock scheduling, that distinction should be addressed explicitly.

### Evidence

![EventBridge scheduler configuration](05-Create-eventbridge-rules-for-start-stop-schedule%281%29.png)

![EventBridge and Lambda validation](eventbridge-rules%281%29.png)

---

## Step 6: Audit EBS Volumes and Snapshots

### Unattached EBS Volumes

The EBS audit searched for volumes with:

`status=available`

One unattached volume was identified:

| Volume ID | Name | Type | Size |
|---|---|---|---:|
| `vol-0e4082eb6cb10b478` | orphaned-data-volume | gp3 | 8 GB |

Because the volume was not attached to an EC2 instance, it represented unused provisioned storage.

### Storage Waste Calculation

Unattached storage:

`8 GB`

Using the lab's assumed gp3 price of `$0.08/GB-month`:

`8 × $0.08 = $0.64/month`

Therefore:

- **Monthly orphaned EBS waste:** $0.64
- **Annual orphaned EBS waste:** $7.68

### Snapshot Audit

The account's self-owned snapshots were queried for snapshots older than 90 days. The command returned no snapshot records, so there was **no identified old-snapshot waste** in this lab environment.

### Evidence

![Unattached EBS volume audit](06-audit-ebs-volumes-find-unattached-orphaned-data-volume%281%29.png)

![EBS audit results and storage waste](ebs-audit-results%281%29.png)

---

## Step 7: Workload Optimization Report

### Executive Summary

The lab identified two optimization opportunities:

1. Stop non-production EC2 instances outside business hours.
2. Remove unattached EBS storage after confirming it is no longer required.

No snapshots older than 90 days were identified.

### 1. Instance Scheduling - Priority: HIGH

| Instance | Type | Current Cost/mo | Scheduled Cost/mo | Savings/mo |
|---|---|---:|---:|---:|
| dev-frontend | t3.micro | $7.59 | $2.52 | $5.07 |
| dev-backend | t3.micro | $7.59 | $2.52 | $5.07 |
| **Subtotal** | | **$15.18** | **$5.04** | **$10.14** |

**Recommendation:** Keep EventBridge/Lambda scheduling for development and staging workloads whose demand is limited to business hours.

**Estimated reduction:** approximately **67% of modeled EC2 compute cost**.

### 2. Orphaned EBS Volume - Priority: MEDIUM

| Volume ID | Size | Monthly Waste | Recommended Action |
|---|---:|---:|---|
| `vol-0e4082eb6cb10b478` | 8 GB | $0.64 | Delete after ownership, dependency, and backup verification |

Deleting an unattached volume should never be automatic solely because its state is `available`. Ownership, recovery requirements, snapshots/backups, and retention policies should be checked first.

### 3. Old Snapshots - Priority: LOW

| Finding | Result |
|---|---|
| Snapshots older than 90 days | None identified |
| Current projected saving | $0.00/month |

**Recommendation:** Introduce snapshot retention/lifecycle controls so obsolete snapshots do not accumulate over time.

### Prioritized Recommendations

1. **Maintain EC2 business-hours scheduling**  
   Highest impact in this environment. Projected saving: **$10.14/month** using the lab's on-demand pricing model.

2. **Delete verified orphaned EBS volumes**  
   Remove the identified 8 GB volume after confirming that its data is no longer required. Projected saving: **$0.64/month**.

3. **Implement snapshot lifecycle governance**  
   No immediate saving was identified, but retention automation prevents future storage waste.

4. **Monitor before expanding automation**  
   Use several weeks of CloudWatch and application/business metrics before applying schedules to additional workloads. CPU alone is not sufficient evidence that every workload can safely be stopped.

### Projected Savings

| Optimization | Monthly | Annual |
|---|---:|---:|
| EC2 scheduling | $10.14 | $121.68 |
| Orphaned EBS cleanup | $0.64 | $7.68 |
| Old snapshot cleanup | $0.00 | $0.00 |
| **Total** | **$10.78** | **$129.36** |

### Overall Result

The lab demonstrates a modeled **67% reduction in EC2 compute hours/cost for the scheduled development instances**, plus removal of unnecessary EBS storage.

The principal FinOps lesson is that optimization should combine:

- **Usage analysis** to identify when capacity is actually required
- **Automation** to enforce the optimized operating model
- **Storage hygiene** to detect resources that remain billable after workloads stop using them
- **Governance and monitoring** to ensure savings do not introduce availability or recovery risks

---

## Step 8: Clean Up Lab Resources

After validation, the lab resources were removed.

The cleanup process:

1. Identified EC2 instances tagged `Lab=m7-04`.
2. Terminated the development instances.
3. Removed EventBridge targets.
4. Deleted the EventBridge rules.
5. Deleted the `InstanceScheduler` Lambda function.
6. Removed the lab's orphaned EBS volume as part of the cleanup workflow.

The terminal confirmed:

`Lab resources cleaned up`

The EC2 termination output also showed the lab instances transitioning to the `terminated` state.

### Evidence

![Lab resource cleanup](07-clean-up-lab-resources%281%29.png)

---

## Success Criteria

| Requirement | Status |
|---|---|
| Dev instances tagged and launched | Completed |
| CloudWatch usage analysis | Completed |
| Business-hours pattern assessed | Completed |
| Scheduling savings calculated | Completed |
| Lambda scheduler deployed | Completed |
| EventBridge start/stop rules configured | Completed |
| Lambda invocation validated | Completed |
| Unattached EBS volumes audited | Completed |
| Old snapshots audited | Completed |
| Optimization recommendations prioritized | Completed |
| Lab resources cleaned up | Completed |

## Conclusion

The lab successfully implemented an automated workload optimization workflow for a development environment. The strongest optimization opportunity was EC2 scheduling, with a modeled saving of **$10.14 per month** across two `t3.micro` instances. An additional **$0.64 per month** was identified from an orphaned 8 GB EBS volume.

Together, the demonstrated optimizations represent approximately **$10.78 per month or $129.36 per year** under the pricing assumptions used in the lab. More importantly, the implementation provides a repeatable pattern that can be applied to larger development and staging fleets, where the absolute financial impact would be substantially greater.
