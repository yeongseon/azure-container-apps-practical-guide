---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/jobs
  diagrams:
    - id: scheduled-job-missed-lab-diagram
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/jobs
        - https://learn.microsoft.com/en-us/azure/container-apps/jobs-get-started-cli
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: reproduced
    tested_date: 2026-04-29
    az_cli_version: 2.70.0
    notes: Two failed executions were retained one minute apart; no new execution appeared during the three-minute impossible-date window, and one new execution appeared within 75 seconds after restoration; execution success was not demonstrated
  core_claims:
    - claim: Scheduled Container Apps jobs evaluate cron schedules in UTC.
      source: https://learn.microsoft.com/en-us/azure/container-apps/jobs
      verified: false
    - claim: Container Apps jobs can be started manually for troubleshooting.
      source: https://learn.microsoft.com/en-us/azure/container-apps/jobs
      verified: false
validation:
  az_cli:
    last_tested: '2026-04-29'
    cli_version: '2.70.0'
    result: pass
  bicep:
    last_tested:
    result: not_tested
---
# Scheduled Job Missed Lab

Examine a missed scheduled execution by comparing an impossible cron date with a one-minute schedule, while separating the observed execution history from the inferred cause.

## Lab Metadata

| Field | Value |
|---|---|
| Difficulty | Intermediate |
| Duration | 30-45 min |
| Tier | Inline guide only |
| Category | Platform Features |

<!-- diagram-id: scheduled-job-missed-lab-diagram -->
```mermaid
flowchart TD
    accTitle: Distinguish a missed schedule from an execution failure
    accDescr: Compare the five-field UTC cron expression and execution history, use a manual run to test the job template, then correct the schedule and observe the next trigger.

    EXPECT[Record the expected UTC window]
    CONFIG[Read the five-field<br/>UTC cron expression]
    HISTORY[Inspect recent job executions]
    TRIGGERED[Check whether an execution exists<br/>for the expected window]
    FAILURE[Investigate execution status,<br/>logs, retries, and timeout]
    MANUAL[Start one manual execution<br/>to test the job template]
    FIX[Correct the cron expression<br/>or UTC conversion]
    VERIFY[Observe the next scheduled execution]

    EXPECT --> CONFIG
    CONFIG --> HISTORY
    HISTORY --> TRIGGERED
    TRIGGERED -->|Execution exists| FAILURE
    TRIGGERED -->|No execution| MANUAL
    MANUAL --> FIX
    FIX --> VERIFY
```

*Figure: A missing execution points to schedule or trigger configuration; an execution that exists but fails belongs on the execution-diagnostics path.*

!!! note "Evidence depth"
    This page preserves CLI observations from a live Azure run, but the retained artifacts support only the scheduled-trigger timing evidence levels stated below and do not fully reproduce the titled causal scenario.

## 1. Question

What does the retained execution history show after an impossible cron date is configured and then replaced with a one-minute UTC schedule?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




[Inferred] The impossible `0 0 31 2 *` expression produces no scheduled execution during the observed window, while the documented five-field `* * * * *` schedule produces a new execution after restoration. The retained single run does not exclude other transient trigger conditions.

## 4. Prediction

No execution should be added during the three-minute observation of the impossible date. After restoring `* * * * *`, which Microsoft Learn documents as a five-field UTC schedule, a new scheduled execution should appear around the next minute boundary.

## 5. Experiment




Run the trigger steps from the runbook, capture system logs and relevant `az containerapp` output, then apply only the stated remediation before taking a second measurement.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record before-and-after CLI output, ContainerAppSystemLogs or ConsoleLogs evidence, and any metrics that show the failure changing after the fix.

## 8. Measurement

- [Observed] A before-and-after record of the cron expression.
- [Measured] Execution count stayed at 2 during the three-minute impossible-schedule window and reached 3 after restoration.
- [Not Proven] No Portal validation or independent repeat is retained for the impossible schedule.

## 9. Analysis

[Observed] The execution count remained 2 during the three-minute impossible-schedule window and increased to 3 within 75 seconds after `* * * * *` was restored. [Inferred] This sequence is consistent with the cron expression suppressing a scheduled trigger. [Not Proven] The run did not repeat the sequence, hold a separate control job, or capture platform health, so it does not establish the cron expression as the unique cause of the missed execution.

## 10. Conclusion

The retained evidence supports the expected schedule behavior for this run, but the causal outcome is **inconclusive**: no execution appeared during the impossible schedule and one appeared after restoration, yet recovery after a configuration change alone does not exclude a transient scheduling or observation-window factor. The baseline executions were `Failed`, so the evidence demonstrates trigger timing, not successful job completion.

## 11. Falsification

A discriminating control would run an otherwise identical job on `* * * * *` beside the impossible-schedule job, observe both across repeated minute boundaries, swap their schedules, and compare new execution records. The cron-causation claim would be falsified if missing triggers did not follow the impossible expression. The preserved single before-and-after run does not perform this control.

## 12. Evidence

- [Observed] A before-and-after record of the cron expression.
- [Measured] Execution count stayed at 2 during the three-minute impossible-schedule window and reached 3 after restoration.
- [Not Proven] No Portal evidence, control job, or repeated schedule swap is retained.

### Observed Evidence (Live Azure Test — CLI-only reproduction; no Portal captures yet)

```text
# Baseline: * * * * * — executions run every minute
az containerapp job execution list --name job-cron-lab5 --resource-group rg-aca-lab-test5 \
  --query "[].{status:properties.status, start:properties.startTime}"
→ Status=Failed  StartTime=2026-05-01T03:50:00+00:00
→ Status=Failed  StartTime=2026-05-01T03:49:00+00:00

# Execution count before impossible schedule: 2

# Trigger: switch to 0 0 31 2 * (Feb 31 — impossible date)
az containerapp job update --name job-cron-lab5 --resource-group rg-aca-lab-test5 \
  --cron-expression "0 0 31 2 *"

# Wait 3 minutes
Execution count after 3 min: 2   ← unchanged
New executions during impossible schedule: 0

# Fix: restore * * * * *
az containerapp job update --name job-cron-lab5 --resource-group rg-aca-lab-test5 \
  --cron-expression "* * * * *"

# 75 seconds later
Execution count: 3   ← 1 new execution
```

!!! note "Editorial correction"
    The historical baseline line above is preserved as recorded. The retained evidence contains only two failed executions one minute apart and does not establish continuing successful execution every minute.

| Command | Why it is used |
|---|---|
| `az containerapp job execution ...` | Creates, updates, starts, or inspects a Container Apps job. |

- `[Observed]` `* * * * *`: two retained execution records are one minute apart; both have `Failed` status.
- `[Measured]` `0 0 31 2 *` (Feb 31): **0 new executions in 3 minutes** (count: 2 → 2). No error or alert surfaced.
- `[Observed]` After restoring `* * * * *`: new execution within 75 seconds.
- `[Inferred]` In this three-minute window, the accepted impossible cron date was associated with no new execution. [Not Proven] A single short observation cannot establish that the schedule never fires or that no other factor suppressed a trigger.

Environment: `koreacentral`, rg-aca-lab-test5, cae-lab5.

## 13. Solution

Configure the intended five-field UTC cron expression, then observe whether a new execution record appears in the expected window. Diagnose that execution's status separately: this retained run observed a new record after restoration but did not demonstrate successful job completion or uniquely prove why the earlier trigger was absent.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

The preserved run shows a missed trigger interval associated with an impossible cron date and a new trigger after restoring a documented one-minute UTC schedule. Treat the expression as a likely contributor, then distinguish trigger creation from execution success and repeat the comparison before declaring a unique cause.

## 16. Support Takeaway

When escalating or handing off, preserve the exact cron expression, expected UTC window, execution-history timestamps, job execution status, and platform events. A manual or restored-schedule execution tests the job template but does not prove why the earlier scheduled trigger was absent.

## Clean Up

- Keep the corrected UTC schedule if the job is real.
- If this was a disposable lab job, remove it through your normal IaC or platform teardown process.

## Related Playbook

- [Scheduled Job Missed](../playbooks/platform-features/scheduled-job-missed.md)

## See Also

- [Event Job Storm Lab](./event-job-storm.md)
- [Container App Job Execution Failure](../playbooks/platform-features/container-app-job-execution-failure.md)

## Sources

- [Azure Container Apps jobs](https://learn.microsoft.com/en-us/azure/container-apps/jobs)
- [Create a job with the Azure CLI](https://learn.microsoft.com/en-us/azure/container-apps/jobs-get-started-cli)
