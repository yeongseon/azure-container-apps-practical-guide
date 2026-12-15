---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/log-monitoring?tabs=bash
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/observability
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-ingestion-time
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/kusto/query/ingestion-time-function
  diagrams:
    - id: log-analytics-ingestion-gap-page-flow
      type: flowchart
      source: self-generated
      justification: Synthesized from the page structure and Microsoft Learn sources listed in this document.
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/log-monitoring?tabs=bash
        - https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-ingestion-time
    - id: log-analytics-ingestion-gap-lab
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/log-monitoring?tabs=bash
        - https://learn.microsoft.com/en-us/azure/container-apps/observability
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: inconclusive
    tested_date: 2026-05-01
    az_cli_version: 2.70.0
    notes: ContainerAppConsoleLogs_CL 117 rows confirmed in KQL
  core_claims:
    - claim: Azure Container Apps logs can be queried in Log Analytics after they are ingested into Azure Monitor Logs.
      source: https://learn.microsoft.com/en-us/azure/container-apps/log-monitoring?tabs=bash
      verified: false
    - claim: Observability for Azure Container Apps includes logs that can be reviewed for operational troubleshooting.
      source: https://learn.microsoft.com/en-us/azure/container-apps/observability
      verified: false
validation:
  az_cli:
    last_tested: '2026-05-01'
    cli_version: '2.70.0'
    result: pass
  bicep:
    last_tested:
    result: not_tested
---
# Log Analytics Ingestion Gap Lab

Examine a retained Azure Container Apps log-ingestion observation, identify what its timestamps do and do not measure, and use the documented timestamps for prospective latency measurement.

## Lab Metadata

| Field | Value |
|---|---|
| Difficulty | Beginner |
| Duration | 15-25 min |
| Tier | Inline guide only |
| Category | Observability |

!!! note "Evidence depth"
    This page retains CLI-only observations from a live Azure session, but it does not include dedicated `labs/log-analytics-ingestion-gap/` infrastructure, raw query output, `trigger.sh` / `verify.sh`, or reader-facing Azure Portal captures. The retained timestamps are insufficient to validate ingestion latency or causality, so treat the historical result as inconclusive rather than as a reproduced latency baseline.

## 1. Question

Do the retained traffic time, query time, and `TimeGenerated` value establish Log Analytics ingestion latency or its cause?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




If the retained query captured the documented record-created, endpoint-received, and query-ready timestamps, then it could approximate end-to-end latency and separate source-to-endpoint delay from Azure Monitor pipeline delay. If those timestamps were not captured, the historical latency and its cause remain **[Not Proven]**.

## 4. Prediction

For a prospective measurement, `ingestion_time() - TimeGenerated` should approximate end-to-end ingestion latency, `_TimeReceived - TimeGenerated` should show source-to-endpoint delay, and `ingestion_time() - _TimeReceived` should show Azure Monitor pipeline delay. The retained run should be classified as inconclusive if it lacks `_TimeReceived` and `ingestion_time()`.

## 5. Experiment




Review the preserved timestamps without changing them. For a future run, emit a uniquely identifiable record and query that record with `TimeGenerated`, `_TimeReceived`, and `ingestion_time()`; do not treat wall-clock query execution time as ingestion completion time.

## 6. Execution

The preserved run generated traffic at `2026-05-01T05:13:09Z`, executed a Log Analytics query at `2026-05-01T05:17:58Z`, and returned a record whose `TimeGenerated` value was `2026-05-01T05:13:23Z`. It did not preserve `_TimeReceived`, `ingestion_time()`, a first-successful-query timestamp from a bounded polling loop, or a before-and-after intervention.

## 7. Observation




- **[Observed]** At query execution time, the workspace returned at least one record with the preserved `TimeGenerated` value.
- **[Observed]** The retained page records row counts and confirms that the environment destination was `log-analytics`.
- **[Not Proven]** The retained evidence does not show when that record first became queryable, how long ingestion took, whether an earlier query returned no rows, or which component contributed delay.

## 8. Measurement

- **[Observed]** `properties.appLogsConfiguration.destination` returned `log-analytics`.
- **[Observed]** The query at `05:17:58Z` returned a record with `TimeGenerated` `05:13:23Z`; therefore, that record was queryable no later than the query time.
- **[Not Proven]** The 14-second difference between traffic generation and `TimeGenerated` is not ingestion latency. `TimeGenerated` represents record creation time, not the time the record became queryable.
- **[Not Proven]** The retained evidence does not establish a lower bound for availability, a repeatable latency range, an eight-minute SLA, or absence of data loss.

## 9. Analysis

Microsoft Learn defines `TimeGenerated` as record creation time, `_TimeReceived` as receipt at the Azure Monitor ingestion point, and `ingestion_time()` as the approximate time the record was stored and ready for query. **[Inferred]** The retained query proves eventual visibility by `05:17:58Z`, but it cannot calculate ingestion latency because it did not preserve `ingestion_time()` or `_TimeReceived`. Query execution time is only an observation time and does not identify when ingestion completed.

## 10. Conclusion

**Inconclusive.** The retained evidence confirms that Log Analytics was configured and that records were queryable at the recorded query time. **[Not Proven]** It does not establish the ingestion duration, an ingestion-delay range, data-loss status, a controlling configuration variable, or a root cause. No causal conclusion follows from records becoming visible after traffic generation.

## 11. Falsification

The retained run did not perform a controlled trigger/fix/re-trigger sequence and therefore did not falsify a causal hypothesis. A future test would need a unique source timestamp, repeated queries that identify the first query-ready observation, all three documented timestamps, and a controlled intervention with repeated cohorts. Even recovery after an intervention would show correlation unless competing causes and timing effects were excluded. **[Not Proven]** No such falsification is preserved here.

## 12. Evidence

- **[Observed]** `properties.appLogsConfiguration.destination` returned `log-analytics`.
- **[Observed]** The retained query returned 117 console-log rows and 824 system-log rows after traffic generation.
- **[Observed]** The preserved traffic, query, and `TimeGenerated` timestamps bound only this observation: the cited record was queryable by `05:17:58Z`.
- **[Not Proven]** The evidence does not include the timestamps required to calculate ingestion latency or establish causality.

### Observed Evidence (Live Azure Test — 2026-04-29 — retained CLI-only observation; latency reproduction not established)

[Observed] `az containerapp env show --query "properties.appLogsConfiguration"` confirmed:

```json
{
  "destination": "log-analytics",
  "logAnalyticsConfiguration": {
    "customerId": "<workspace-id>",
    "dynamicJsonColumns": false
  }
}
```

[Observed] A KQL query executed approximately 3-5 minutes after traffic generation returned **117 rows** from `ContainerAppConsoleLogs_CL` and **824 rows** from `ContainerAppSystemLogs_CL`. This records when the query ran, not when those rows became queryable.

[Observed] Log entries from deleted apps from an earlier test session were still queryable in the workspace. **[Not Proven]** This does not establish ingestion timing or pipeline continuity during the recorded run.

Environment: `koreacentral`, Log Analytics workspace `law-aca-lab`.

## 13. Solution

Use the following query prospectively for a uniquely identifiable record. Microsoft Learn describes `ingestion_time()` as approximate; the query separates source-to-endpoint delay, Azure Monitor pipeline delay, and end-to-end latency rather than substituting query execution time for ingestion completion.

```kusto
let AppName = "ca-myapp";
let Marker = "unique-source-marker";
ContainerAppConsoleLogs_CL
| where ContainerAppName_s == AppName
| where TimeGenerated > ago(30m)
| where Log_s contains Marker
| extend IngestionTime = ingestion_time()
| extend SourceToEndpointLatency = _TimeReceived - TimeGenerated
| extend AzureMonitorPipelineLatency = IngestionTime - _TimeReceived
| extend EndToEndIngestionLatency = IngestionTime - TimeGenerated
| project TimeGenerated, _TimeReceived, IngestionTime,
    SourceToEndpointLatency, AzureMonitorPipelineLatency,
    EndToEndIngestionLatency, RevisionName_s, Log_s
| order by TimeGenerated desc
```

Microsoft Learn states that `ingestion_time()` is the approximate query-ready time and should not be used to order overlapping ingestion operations. **[Not Proven]** This prospective query was not run for the preserved 2026-05-01 observation and supplies no replacement historical result.

## 14. Prevention

When measuring freshness, preserve the source marker, `TimeGenerated`, `_TimeReceived`, `ingestion_time()`, query execution times, and the first no-result/result transition. Describe alert lookback windows as operational choices based on measured distributions, not as service guarantees.

## 15. Takeaway

The preserved observation shows eventual record visibility, not a reproducible configuration-driven failure. The operational lesson is to use the documented timestamps and retain the polling history before classifying a missing row as delayed ingestion or data loss.

## 16. Support Takeaway

When escalating or handing off, include the unique source marker, all three timestamps, workspace and table identity, query text, and every query attempt. State **[Not Proven]** when those artifacts cannot separate source delay, Azure Monitor pipeline delay, query scope, and loss.

## Expected Evidence

### Observed Evidence (Live Azure Test — 2026-05-01 — retained CLI-only observation; latency reproduction not established)

**Environment:** `rg-aca-lab-test6` / `cae-lab6`, `koreacentral`, Log Analytics Workspace: `law-lab6` (`<workspace-id>`).
**App:** `ca-coldstart`.

[Measured] Traffic generated at: `2026-05-01T05:13:09Z` (20 concurrent requests sent).

[Measured] Log Analytics query executed at: `2026-05-01T05:17:58Z` (4m 49s after traffic).

[Observed] KQL query returned logs with `TimeGenerated: 2026-05-01T05:13:23Z` — logs appeared approximately **14 seconds** after the event occurred (within the 5-minute query window).

!!! warning "Correction to the preserved interpretation"
    The three lines above are retained as the original observation. The final line's interpretation is invalid: the 14 seconds compare traffic time with record creation time (`TimeGenerated`), not with query-ready time. The query proves only that the record was available by `05:17:58Z`; it does not show when within that window ingestion completed.

[Observed] Earliest log entry in workspace: `2026-05-01T04:51:38Z` — first container start log, confirming ingestion is active.

**[Not Proven]** The retained observation does not establish a typical latency range, an eight-minute SLA, an immediate-query miss, or a guarantee that no data was lost. A wider alert lookback can tolerate late-arriving records, but this run does not justify a universal ten-minute window.

**Prospective measurement:** Use the query in **Solution** to compare `ingestion_time()` with `TimeGenerated` and `_TimeReceived`. Treat the result as an approximate measurement for the selected records, not as a fabricated result for this historical run or a service-level guarantee.

## Clean Up

No infrastructure cleanup is required. The lab only restarts an existing revision.

## Related Playbook

- [Log Analytics Ingestion Gap](../playbooks/observability/log-analytics-ingestion-gap.md)

## Page Flow

<!-- diagram-id: log-analytics-ingestion-gap-page-flow -->
```mermaid
flowchart TD
    EMIT["Emit a timestamped application log"] --> STREAM["Confirm the live log stream receives it"]
    STREAM --> QUERY["Query Log Analytics with the same time marker"]
    QUERY --> WAIT["Repeat the query across the lab observation window"]
    WAIT --> COMPARE["Compare TimeGenerated, _TimeReceived,<br/>and ingestion_time()"]
    COMPARE --> CLASSIFY["Classify measured components<br/>or mark evidence inconclusive"]
    CLASSIFY --> FALSIFY["Repeat controlled cohorts<br/>to test the classification"]
```

The timing measured by this flow belongs to the documented lab run. It is not a universal ingestion-delay bound or service-level guarantee.

## See Also

- [Diagnostic Settings Missing Lab](diagnostic-settings-missing.md)
- [Observability Tracing Lab](observability-tracing.md)
- [Cold Start and Scale-to-Zero Lab](cold-start-scale-to-zero.md)

## Sources

- [Monitor logs in Azure Container Apps with Log Analytics](https://learn.microsoft.com/en-us/azure/container-apps/log-monitoring?tabs=bash)
- [Observability in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/observability)
- [Log data ingestion time in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-ingestion-time)
- [ingestion_time()](https://learn.microsoft.com/en-us/kusto/query/ingestion-time-function)
