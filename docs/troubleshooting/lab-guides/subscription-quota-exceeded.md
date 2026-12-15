---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/quotas
  diagrams:
    - id: subscription-quota-exceeded-page-flow
      type: flowchart
      source: self-generated
      justification: Synthesized from the page structure and Microsoft Learn sources listed in this document.
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/quotas
    - id: subscription-quota-lab-flow
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/quotas
        - https://learn.microsoft.com/en-us/azure/quotas/quickstart-increase-quota-portal
content_validation:
  status: verified
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: reproduced
    tested_date: 2026-04-29
    az_cli_version: 2.70.0
    notes: list-usages returns quota dimensions; 3.25/500 vCPU measured
  core_claims:
    - claim: Azure Container Apps exposes environment usage through Azure CLI.
      source: https://learn.microsoft.com/en-us/azure/container-apps/quotas
      verified: true
    - claim: Quota increases can be requested through Azure portal Usage + quotas.
      source: https://learn.microsoft.com/en-us/azure/quotas/quickstart-increase-quota-portal
      verified: true
validation:
  az_cli:
    last_tested: '2026-04-29'
    cli_version: '2.70.0'
    result: pass
  bicep:
    last_tested:
    result: not_tested
---
# Subscription Quota Exceeded Lab



## Lab Metadata

| Field | Value |
|---| --- |
| Difficulty | Intermediate |
| Duration | 25-35 min |
| Tier | Inline guide only |
| Category | Cost and Quota |

!!! note "Evidence depth"
    This lab was reproduced with Azure CLI commands and live Azure observations, but it does not yet include dedicated `labs/subscription-quota-exceeded/` infrastructure, `trigger.sh` / `verify.sh`, or reader-facing Azure Portal captures under `docs/assets/troubleshooting/subscription-quota-exceeded/`. Treat this page as a CLI-validated troubleshooting exercise until a future evidence-pack PR adds IaC, verified Portal PNGs, and a capture brief.

## 1. Question

Does the retained environment-usage output reproduce a quota-exceeded condition, or only verify the documented quota-inspection path?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




[Not Proven] A request that exceeds the applicable quota should produce a quota-related control-plane failure, but this lab retained only an environment with 3.25 of 500 Consumption cores in use. It did not reach a quota or preserve a failed request.

## 4. Prediction

If a request is blocked by the measured quota, the failed control-plane response should identify the constrained quota and the same request should remain blocked until demand is reduced or approved capacity is available. This prediction was not executed in the retained run.

## 5. Experiment




Run the trigger steps from the runbook, capture system logs and relevant `az containerapp` output, then apply only the stated remediation before taking a second measurement.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record before-and-after CLI output, ContainerAppSystemLogs or ConsoleLogs evidence, and any metrics that show the failure changing after the fix.

## 8. Measurement

| Evidence | What confirms the hypothesis |
|---| --- |
| CLI output | [Not Proven] No quota failure string is retained. |
| `az containerapp env list-usages` output | [Measured] Environment Consumption-core usage was 3.25 of 500, far below the displayed limit. |
| Subscription quota evidence | [Not Proven] No subscription-and-region quota record is retained. |
| Lower-demand retry | [Not Proven] No failed oversized request or controlled lower-demand retry is retained. |

## 9. Analysis

[Measured] The retained `list-usages` output shows 3.25 of 500 Consumption cores in use for one environment. [Observed] No quota error or blocked operation is preserved. The evidence validates the documented environment-usage inspection path but neither reproduces the named symptom nor tests a remediation.

## 10. Conclusion

The quota-exceeded hypothesis is **not proven** and the causal outcome is **inconclusive**. The measured environment was well within its displayed limit, and the run contains no failed request, subscription quota evidence, quota increase, demand reduction, or successful retry. It must not be presented as a reproduced quota failure.

## 11. Falsification

A discriminating test would preserve a real quota-related failure response, identify the matching scope and quota dimension, then repeat the same request after changing only available quota or requested demand. The quota-causation claim would be falsified if the unchanged request still failed for a different reason despite verified headroom. No such test should be attempted solely for this documentation correction, and none exists in the retained evidence.

## 12. Evidence

| Evidence | What confirms the hypothesis |
|---| --- |
| CLI output | [Not Proven] No quota failure string is retained. |
| `az containerapp env list-usages` output | [Measured] Environment Consumption-core usage was 3.25 of 500, far below the displayed limit. |
| Subscription quota evidence | [Not Proven] No subscription-and-region quota record is retained. |
| Lower-demand retry | [Not Proven] No failed oversized request or controlled retry is retained. |

### Observed Evidence (Live Azure Test — CLI-only reproduction; no Portal captures yet)

[Measured] `az containerapp env list-usages --name cae-lab --resource-group rg-aca-lab-test` returned:

```text
Name                                               Usage    Limit
ManagedEnvironmentGeneralPurposeCores              0        500
ManagedEnvironmentMemoryOptimizedCores             0        500
ManagedEnvironmentConfidentialGeneralPurposeCores  0        50
ManagedEnvironmentConsumptionCores                 3.25     500
```

[Observed] `ManagedEnvironmentConsumptionCores` shows 3.25 of 500 vCPU used — well within limit
at test time. This confirms the quota visibility path works and is the primary diagnostic step.

[Not Proven] This run did not reproduce a `QuotaExceeded` error. Microsoft Learn distinguishes subscription-and-region quotas from managed-environment quotas and notes that capacity errors are not quota errors. The retained command is useful for inspecting environment-scoped usage, but it does not identify a constrained dimension in this run.

Environment: `koreacentral`, Consumption plan, `az containerapp env list-usages`.

## 13. Solution

For a real incident, first match the failure response to the documented quota scope. Reduce the requested demand or request an increase through the documented path, then repeat the same operation and preserve the response. No remediation was applied or verified in this retained run.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

This run validates environment quota visibility only; it does not reproduce a quota-exceeded failure. Diagnose the exact quota scope and failure response before attributing a provisioning or scaling problem to quota.

## 16. Support Takeaway

When escalating or handing off, preserve the failed operation and error, subscription, region, environment, quota dimension, current usage, limit, and request size. Do not use a below-limit `list-usages` result as evidence that quota caused the incident.

## Clean Up

Return the app to its intended scale setting after the experiment.

```bash
az containerapp show \
    --name "$APP_NAME" \
    --resource-group "$RG" \
    --query "properties.template.scale" \
    --output json
```

| Command/Parameter | Purpose |
|---| --- |
| `az containerapp show` | Reads the post-cleanup scale limits to verify the quota-pressure configuration was removed. |
| `--name` | Inspects `"$APP_NAME"` after cleanup to confirm the quota-driving scale ceiling has been reduced. |
| `--resource-group` | Finds the quota-test app in `"$RG"` for final scale verification. |
| `--query` | Selects `"properties.template.scale"`, excluding unrelated app properties from the quota cleanup check. |
| `--output` | Returns nested scale limits as `json` so the restored ceiling remains explicit. |

## Related Playbook

- [Subscription Quota Exceeded](../playbooks/cost-and-quota/subscription-quota-exceeded.md)

## Page Flow

<!-- diagram-id: subscription-quota-exceeded-page-flow -->
```mermaid
flowchart TD
    BASELINE["Record regional quota and current usage"] --> REQUEST["Submit the controlled deployment or scale request"]
    REQUEST --> OBSERVE["Capture the quota-related control-plane response"]
    OBSERVE --> FIX["Reduce demand or use approved quota capacity"]
    FIX --> VERIFY["Repeat the same request"]
    VERIFY --> FALSIFY["Recreate only the constrained condition and retest"]
```

The observed quota name and available capacity are run-specific. Confirm current subscription and regional quota rather than treating this lab's values as platform constants.

## See Also

- [Azure Container Apps Limits and Quotas](../../platform/environments/limits-and-quotas.md)
- [Azure Container Apps Platform Limits and Quotas](../../reference/platform-limits.md)
- [Cost-Aware Best Practices](../../best-practices/cost.md)

## Sources

- [Microsoft Learn: Azure Container Apps quotas](https://learn.microsoft.com/en-us/azure/container-apps/quotas)
- [Microsoft Learn: Quickstart to request a quota increase in the Azure portal](https://learn.microsoft.com/en-us/azure/quotas/quickstart-increase-quota-portal)
