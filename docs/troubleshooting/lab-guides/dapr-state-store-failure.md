---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/dapr-components
  diagrams:
    - id: dapr-state-store-failure-lab-diagram
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/dapr-components
        - https://learn.microsoft.com/en-us/azure/container-apps/dapr-component-connection
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: inconclusive
    tested_date: 2026-04-29
    az_cli_version: 2.70.0
    notes: state.redis component with nonexistent Redis host accepted by API and named in the sidecar initialization failure; post-removal recovery and a reversal control were not preserved
  core_claims:
    - claim: Dapr components are environment-scoped in Azure Container Apps.
      source: https://learn.microsoft.com/en-us/azure/container-apps/dapr-components
      verified: false
    - claim: Component scopes control which apps load a Dapr component.
      source: https://learn.microsoft.com/en-us/azure/container-apps/dapr-components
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
# Dapr State Store Failure Lab

Break state access by using a scopes mismatch or bad component metadata, then validate recovery by correcting the Dapr component definition.

## Lab Metadata

| Field | Value |
|---|---|
| Difficulty | Advanced |
| Duration | 35-50 min |
| Tier | Inline guide only |
| Category | Platform Features |

<!-- diagram-id: dapr-state-store-failure-lab-diagram -->
```mermaid
flowchart TD
    accTitle: Test Dapr state-store component recovery
    accDescr: Trace a state request from the app through its Dapr sidecar and environment component to the backing store, then correct the scoped component fault and repeat the same read and write.

    APP[Stateful app]
    SIDECAR[Dapr sidecar]
    COMPONENT[Environment-level<br/>state-store component]
    STORE[Backing state service]
    FAULT[Invalid metadata, secret,<br/>endpoint, or app-ID scope]
    EVIDENCE[Capture component YAML<br/>and sidecar initialization logs]
    FIX[Correct the verified component fault]
    RETEST[Repeat the same state read and write]

    APP ==>|State API request| SIDECAR
    COMPONENT -.->|Loaded for scoped app ID| SIDECAR
    SIDECAR ==>|Backend operation| STORE
    STORE ==>|Backend response| SIDECAR
    SIDECAR ==>|State API response| APP
    FAULT -.-> COMPONENT
    COMPONENT --> EVIDENCE
    EVIDENCE --> FIX
    FIX --> RETEST
    RETEST --> APP
```

*Figure: The controlled loop separates the app-to-sidecar API from component loading and backend connectivity before repeating the same state operation.*

!!! note "Evidence depth"
    This lab was reproduced with Azure CLI commands and live Azure observations, but it does not yet include dedicated `labs/dapr-state-store-failure/` infrastructure, `trigger.sh` / `verify.sh`, or reader-facing Azure Portal captures under `docs/assets/troubleshooting/dapr-state-store-failure/`. Treat this page as a CLI-validated troubleshooting exercise until a future evidence-pack PR adds IaC, verified Portal PNGs, and a capture brief.

## 1. Question

Does registering the preserved `state.redis` component with a nonexistent host produce the captured sidecar initialization failure, and does removing that component restore sidecar and application health?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




Registering the `state.redis` component with the preserved nonexistent Redis host will produce an `INIT_COMPONENT_FAILURE`, and removing that component will allow the sidecar and application to return to a healthy state.

## 4. Prediction

If the invalid host is the controlling variable, the sidecar log will name that host in an `INIT_COMPONENT_FAILURE`, the same health probe will recover after removal, and the failure will recur when the identical component is reintroduced without any other change.

## 5. Experiment




Run the trigger steps from the runbook, capture system logs and relevant `az containerapp` output, then apply only the stated remediation before taking a second measurement.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record before-and-after CLI output, ContainerAppSystemLogs or ConsoleLogs evidence, and any metrics that show the failure changing after the fix.

## 8. Measurement

- Before-and-after component YAML.
- App logs showing the failing and succeeding state operation.
- Scope evidence showing whether the app was allowed to load the component.

## 9. Analysis

`[Observed]` The sidecar log names `state-bad`, the nonexistent Redis host, the DNS lookup failure, and the resulting fatal exit. This directly supports the failure mechanism in that run. `[Not Proven]` The record contains no post-removal sidecar startup log, application health probe, state operation, or reversal control, so recovery and unique causality were not tested.

## 10. Conclusion

**Partially observed.** The preserved log directly attributes the recorded sidecar initialization failure to DNS resolution of the configured nonexistent Redis host. Component removal was observed, but restored sidecar, application, and state-operation health are **Not Proven** by the retained evidence; the full remediation conclusion remains inconclusive.

## 11. Falsification

A discriminating control would preserve the same sidecar-health and state-operation probes before removal, after removal, after reintroducing the identical invalid component, and after a second removal while holding all other configuration constant. Healthy startup with the invalid host still configured, or continued initialization failure after removal, would falsify the proposed explanation. This control was not preserved in the recorded run.

## 12. Evidence

- Before-and-after component YAML.
- App logs showing the failing and succeeding state operation.
- Scope evidence showing whether the app was allowed to load the component.

### Observed Evidence (Live Azure Test — CLI-only reproduction; no Portal captures yet)

```text
# Bad component: state.redis with nonexistent redisHost accepted by API
az containerapp env dapr-component set \
  --name cae-lab5 --resource-group rg-aca-lab-test5 \
  --dapr-component-name state-bad --yaml state-bad.yaml
→ Component accepted (no immediate error)

# Dapr sidecar fatal error log (from Log Analytics — ContainerAppConsoleLogs_CL)
time="2026-05-01T04:08:36Z" level=error
  msg="Failed to init component state-bad (state.redis/v1):
  [INIT_COMPONENT_FAILURE]: initialization error occurred for state-bad (state.redis/v1):
  redis store: error connecting to redis at
  nonexistent-redis-lab5.redis.cache.windows.net:6380:
  dial tcp: lookup nonexistent-redis-lab5.redis.cache.windows.net on 127.0.0.11:53: no such host"

time="2026-05-01T04:08:36Z" level=error
  msg="Error processing component, daprd will exit gracefully: process component state-bad error:
  [INIT_COMPONENT_FAILURE]: ... no such host"

time="2026-05-01T04:08:36Z" level=fatal
  msg="Fatal error from runtime: process component state-bad error: [INIT_COMPONENT_FAILURE]:
  ... no such host"

# Fix: remove bad component
az containerapp env dapr-component remove \
  --name cae-lab5 --resource-group rg-aca-lab-test5 \
  --dapr-component-name state-bad

az containerapp env dapr-component list \
  --name cae-lab5 --resource-group rg-aca-lab-test5 \
  --query "length(@)"
→ 0
```

| Command | Why it is used |
|---|---|
| `az containerapp env dapr-component ...` | Runs the Azure CLI operation required by the documented step. |

- `[Observed]` `state.redis` component with nonexistent `redisHost` accepted by API — no registration error.
- `[Observed]` daprd log: `INIT_COMPONENT_FAILURE` + `no such host` — DNS lookup fails for fake Redis hostname.
- `[Observed]` daprd exits with `level=fatal` after the component initialization error.
- `[Observed]` After `az containerapp env dapr-component remove`: the component list is empty.
- `[Not Proven]` No retained post-removal log, health probe, or state operation shows that daprd started cleanly or the revision recovered.
- `[Inferred]` In this run, Dapr attempted the state-store connection during component initialization; the evidence does not establish a general contrast with pub/sub validation timing.

Environment: `koreacentral`, rg-aca-lab-test5, cae-lab5, Dapr 1.16.4-msft.6.

## 13. Solution

Apply the remediation in the Runbook section for this lab, then verify the corrected Container Apps resource reaches a healthy state and the original symptom no longer appears in logs or metrics.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

The retained log strongly identifies the nonexistent Redis host as the reason for this run's sidecar initialization failure. Treat component removal as a candidate remediation until the same health and state-operation probes demonstrate recovery and a controlled reversal reproduces the failure.

## 16. Support Takeaway

When escalating or handing off, preserve the component definition, the fatal initialization log, and matching sidecar-health and state-operation results before and after remediation. Separate the observed initialization cause from the still-unproven recovery claim.

## Clean Up

- Restore the original working component if you made a deliberate lab-only break.
- Remove any temporary test keys created in the backend state service.

## Related Playbook

- [Dapr State Store Failure](../playbooks/platform-features/dapr-state-store-failure.md)

## See Also

- [Dapr Pub/Sub Failure Lab](./dapr-pubsub-failure.md)
- [Dapr Sidecar or Component Failure](../playbooks/platform-features/dapr-sidecar-or-component-failure.md)

## Sources

- [Dapr components in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/dapr-components)
- [Connect Dapr components to Azure services](https://learn.microsoft.com/en-us/azure/container-apps/dapr-component-connection)
