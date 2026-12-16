---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/billing
  diagrams:
    - id: min-replicas-cost-surprise-page-flow
      type: flowchart
      source: self-generated
      justification: Synthesized from the page structure and Microsoft Learn sources listed in this document.
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/billing
    - id: min-replicas-cost-surprise-lab-flow
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/billing
        - https://learn.microsoft.com/en-us/azure/container-apps/scale-app
        - https://learn.microsoft.com/en-us/azure/container-apps/workload-profiles-overview
content_validation:
  status: verified
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: reproduced
    tested_date: 2026-05-01
    az_cli_version: 2.70.0
    notes: "minReplicas=5→0 confirmed, scale-to-zero enabled"
  core_claims:
    - claim: The minimum replica setting determines whether a revision can scale to zero.
      source: https://learn.microsoft.com/en-us/azure/container-apps/scale-app
      verified: true
    - claim: Azure Container Apps billing changes depending on whether workloads run in scale-to-zero capable consumption behavior or reserved dedicated capacity.
      source: https://learn.microsoft.com/en-us/azure/container-apps/billing
      verified: true
validation:
  az_cli:
    last_tested: '2026-05-01'
    cli_version: '2.70.0'
    result: pass
  bicep:
    last_tested:
    result: not_tested
---
# Min Replicas Cost Surprise Lab



## Lab Metadata

| Field | Value |
|---| --- |
| Difficulty | Beginner |
| Duration | 20-30 min |
| Tier | Inline guide only |
| Category | Cost and Quota |

!!! note "Evidence depth"
    This page preserves CLI observations from a live Azure run, but the retained artifacts support only the replica-floor transition evidence levels stated below and do not fully reproduce the titled causal scenario.

## 1. Question

What replica floor is observed with `minReplicas=5` and after lowering it, and what cost conclusion can the preserved CLI evidence support without billing-meter data?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




[Inferred] A configured minimum of five keeps at least five replicas running during a no-client-traffic observation period; lowering the minimum permits fewer replicas. Microsoft Learn documents that running replicas can incur consumption charges, but this lab did not capture billed usage.

## 4. Prediction

If the minimum is the controlling setting in this run, the replica count during the no-client-traffic observation period will match the configured floor and will fall after the floor is lowered. A billing export or cost-analysis record would be required to measure the resulting charge.

## 5. Experiment




Preserve the recorded minimum-replica settings and replica-list outputs, then compare them without treating the configuration change as proof of billed-cost remediation.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record scale settings, replica-list output, workload activity, and any available billing-meter data; distinguish replica-floor observations from cost evidence.

## 8. Measurement

| Evidence | What confirms the hypothesis |
|---| --- |
| `az containerapp show --query "properties.template.scale"` | [Observed] Preserved output records `minReplicas` values of 5, 0, and later 1 across the documented runs. |
| `az containerapp replica list` | [Observed] The retained observations record five running replicas during the no-client-traffic observation period at a minimum of 5 and zero after a minimum of 0. |
| Billing meters or invoice | [Not Proven] No billed-usage record was preserved, so an actual cost difference was not measured. |

## 9. Analysis

[Observed] The preserved CLI observations show five running replicas with `minReplicas=5`, then zero replicas after `minReplicas=0` and a no-client-traffic observation period. [Inferred] The minimum-replica setting explains the replica-floor change in this before-and-after run and is consistent with the documented scaling behavior. [Not Proven] No billing meter, invoice, or controlled repeat was preserved, so the lab does not measure an actual cost increase or isolate the setting from every time-varying factor.

## 10. Conclusion

The replica-floor portion of the hypothesis is supported for this run: the configured values and observed replica counts during the no-client-traffic periods changed together as documented. The cost-surprise claim remains **inconclusive** because the preserved evidence contains a price calculation, not measured billing data. Microsoft Learn documents that Consumption replicas can incur active or reduced idle charges depending on replica state; it does not establish the lab's calculated monthly amount as an observed charge.

## 11. Falsification

A discriminating control would repeat equal-length no-client-traffic observation windows on the same revision with `minReplicas=5` and `minReplicas=0`, record replica metrics and the applicable billing meters for both windows, and repeat the sequence. The cost claim would be falsified if comparable billing data showed no attributable usage difference after accounting for free grants, replica state, and other resources. The existing one-way before-and-after observations do not perform that control.

## 12. Evidence

| Evidence | What confirms the hypothesis |
|---| --- |
| `az containerapp show --query "properties.template.scale"` | [Observed] Preserved output records `minReplicas` values of 5, 0, and later 1 across the documented runs. |
| `az containerapp replica list` | [Observed] The retained observations record five running replicas during the no-client-traffic observation period at a minimum of 5 and zero after a minimum of 0. |
| Billing meters or invoice | [Not Proven] No billed-usage record was preserved, so an actual cost difference was not measured. |

### Observed Evidence (Live Azure Test — 2026-04-29 — CLI-only reproduction; no Portal captures yet)

[Observed] `az containerapp update --min-replicas 5` succeeded; subsequent
`az containerapp show --query "properties.template.scale.minReplicas"` returned `5`.

[Observed] `az containerapp update --min-replicas 0` succeeded; subsequent query returned `0`.

[Correlated] `az containerapp replica list` after a no-client-traffic observation period with `minReplicas=5` showed 5
running replicas; the same command after `minReplicas=0` and a no-client-traffic observation period showed 0 replicas.

[Inferred] The additional running replicas can contribute resource-consumption charges under the documented Consumption billing rules. [Not Proven] The preserved evidence does not show that the difference was purely idle compute or that any charge accumulated in this subscription.

Environment: `koreacentral`, Consumption plan.

## 13. Solution

Choose a minimum replica count that matches the workload's availability, latency, and cost requirements, then verify the resulting replica floor. Use billing-meter or cost-analysis data to evaluate cost; this retained run does not demonstrate that changing the minimum resolved a billed-cost symptom.

## 14. Prevention

Define and review the intended minimum replica count in infrastructure as code, then monitor replica state and billed usage against the workload's availability and cost requirements.

## 15. Takeaway

The preserved run reproduces the configured replica floor, not a billed cost surprise. Treat `minReplicas` as one documented input to cost, then verify actual replica state and billing data before attributing a charge or estimating savings.

## 16. Support Takeaway

When escalating or handing off, preserve the minimum-replica configuration, time-bounded replica metrics, workload activity, plan type, and billing-meter data. Describe the minimum as a plausible contributor until those records correlate it with the charge.

## Expected Evidence

### Observed Evidence (Live Azure Test — 2026-05-01 — CLI-only reproduction; no Portal captures yet)

**Environment:** `rg-aca-lab-test6` / `cae-lab6`, `koreacentral`, Consumption plan.
**App:** `ca-min-replicas` (0.5 vCPU / 1 Gi, minReplicas=5, maxReplicas=10).

[Observed] With zero client traffic generated by this exercise, `az containerapp replica list` returned **5 running replicas**, each configured with 0.5 vCPU / 1 Gi. [Not Proven] The retained evidence does not establish that each replica met the documented idle-billing conditions.

[Inferred] A simple active-rate calculation in the original exercise estimated 5 × 0.5 vCPU × $0.000024/vCPU-s × 2,592,000 s/month ≈ **$155.52/month** (vCPU alone, pre-free-tier). This is not a measured bill and does not account for the documented reduced idle rate, free grants, memory, or the replica's actual billed state.

[Observed] After the configuration change, `az containerapp show --query "properties.template.scale.minReplicas"` returned `1`.

[Observed] The post-change scale query returned `{"minReplicas": 1, "maxReplicas": 10}`.

[Documented] Consumption billing uses allocated vCPU-seconds and GiB-seconds, with reduced idle rates only when all documented idle conditions are met; a revision at zero replicas incurs no resource-consumption charge. [Inferred] Lowering this app's minimum can reduce running-replica usage. [Not Proven] This run did not establish the exact savings, that four replicas were continuously billable for a month, or the cold-start impact.

**Configuration choice:** Select the minimum replica count from the workload's availability, latency, and cost requirements. Verify the resulting behavior and billed usage rather than treating `1` as a universal user-facing default or `0` as appropriate only for background jobs.

## Clean Up

Choose the final state that matches the intended production behavior.

```bash
az containerapp show \
    --name "$APP_NAME" \
    --resource-group "$RG" \
    --query "properties.template.scale" \
    --output json
```

| Command/Parameter | Purpose |
|---| --- |
| `az containerapp show` | Reads the app's scale object after the intended minimum and maximum replica settings are restored. |
| `--name` | Reads `"$APP_NAME"` after cleanup to verify its final scale settings. |
| `--resource-group` | Resolves the cleaned app inside the experiment group `"$RG"`. |
| `--query` | Isolates `"properties.template.scale"` so cleanup verification centers on the restored replica bounds. |
| `--output` | Keeps the entire cleaned scale object in `json`, including its minimum and maximum replica values. |

## Related Playbook

- [Min Replicas Cost Surprise](../playbooks/cost-and-quota/min-replicas-cost-surprise.md)

## Page Flow

<!-- diagram-id: min-replicas-cost-surprise-page-flow -->
```mermaid
flowchart TD
    BASELINE["Record minimum replicas and workload activity"] --> OBSERVE["Collect replica and billing-meter evidence"]
    OBSERVE --> FIX["Set the intended minimum replica count"]
    FIX --> VERIFY["Confirm the resulting replica floor"]
    VERIFY --> COMPARE["Compare no-client-traffic observation intervals"]
    COMPARE --> FALSIFY["Restore only the original minimum and repeat"]
```

The diagram distinguishes the replica floor from the measured charge. Exact cost depends on the plan, resource allocation, activity, and billing interval; this lab does not establish a universal amount.

## See Also

- [Cold Start and Scale-to-Zero Lab](cold-start-scale-to-zero.md)
- [Cost-Aware Best Practices](../../best-practices/cost.md)
- [Workload Profiles](../../platform/environments/workload-profiles.md)

## Sources

- [Microsoft Learn: Azure Container Apps billing](https://learn.microsoft.com/en-us/azure/container-apps/billing)
- [Microsoft Learn: Set scaling rules in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/scale-app)
- [Microsoft Learn: Workload profiles in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/workload-profiles-overview)
