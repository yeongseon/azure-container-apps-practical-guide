---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview
  diagrams:
    - id: replica-load-imbalance-lab-flow
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview
        - https://learn.microsoft.com/en-us/azure/container-apps/scale-app
        - https://learn.microsoft.com/en-us/azure/container-apps/traffic-splitting
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: reproduced
    tested_date: 2026-04-29
    az_cli_version: 2.70.0
    notes: 3 replicas and the acaAffinity cookie transition were observed; per-replica distribution and load imbalance were not measured
  core_claims:
    - claim: Azure Container Apps supports ingress session affinity and scale rules.
      source: https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview
      verified: false
    - claim: Azure Container Apps supports configurable replica scaling behavior.
      source: https://learn.microsoft.com/en-us/azure/container-apps/scale-app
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
# Replica Load Imbalance Lab

Examine session-affinity configuration and cookie behavior, and identify the additional measurements required to test replica load imbalance.

## Lab Metadata

| Field | Value |
|---| --- |
| Difficulty | Advanced |
| Duration | 30-40 minutes |
| Tier | Inline guide only |
| Category | Performance and Resource |

<!-- diagram-id: replica-load-imbalance-lab-flow -->
```mermaid
flowchart TD
    STICKY["Observe affinity set to sticky"] --> COOKIE["Observe the acaAffinity response cookie"]
    COOKIE --> NONE["Set affinity to none"]
    NONE --> NOCOOKIE["Observe no acaAffinity cookie in the later sample"]
```

The diagram shows only the retained affinity and cookie transition. Testing load imbalance would additionally require repeated replica identifiers, request counts, and per-replica utilization measurements under a controlled traffic pattern.

!!! note "Evidence depth"
    This page preserves CLI observations from a live Azure run, but the retained artifacts support only the affinity and cookie transition evidence levels stated below and do not fully reproduce the titled causal scenario.

## 1. Question

Does the preserved run demonstrate per-replica load imbalance, or only the documented session-affinity configuration and cookie behavior?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




[Documented] Session affinity uses a cookie to route requests from a client to the same replica. [Inferred] Enabling it can concentrate one client's sustained traffic. The preserved run must include per-replica request or utilization measurements to demonstrate actual load imbalance.

## 4. Prediction

With affinity enabled, responses should set an `acaAffinity` cookie; with affinity disabled, that cookie should disappear. If affinity causes the claimed imbalance, identical multi-request samples should also show a more concentrated per-replica distribution while it is enabled.

## 5. Experiment




Run the trigger steps from the runbook, capture system logs and relevant `az containerapp` output, then apply only the stated remediation before taking a second measurement.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record before-and-after CLI output, ContainerAppSystemLogs or ConsoleLogs evidence, and any metrics that show the failure changing after the fix.

## 8. Measurement

- [Not Proven] No retained console sequence or session-marker sample shows repeated routing to the same replica.
- [Not Proven] No retained latency or per-replica utilization measurements show that variance narrowed after affinity was disabled.
- [Not Proven] The retained evidence confirms three replicas existed but does not measure whether each absorbed equivalent traffic.
- [Inferred] A fairer distribution in a controlled repeat would support affinity as a contributor, but would not by itself exclude every platform or client-side factor.

## 9. Analysis

[Observed] The retained output shows three replicas, `affinity: sticky`, an `acaAffinity` response cookie, and no cookie after affinity was set to `none`. [Not Proven] It preserves no sequence of replica identifiers, request counts, latency distribution, or per-replica resource measurements. Therefore it verifies the configuration transition but does not demonstrate load imbalance or isolate affinity as its cause.

## 10. Conclusion

The causal outcome is **inconclusive**. The session-affinity mechanism and cookie transition are observed and align with Microsoft Learn, but the original load-imbalance claim is not measured in the preserved evidence. Disabling affinity cannot be described as restoring balanced traffic from this run alone.

## 11. Falsification

A discriminating control would send the same request sequence from the same client population to a stable three-replica revision with affinity alternately enabled and disabled, recording a replica identifier and per-replica request/utilization counts over repeated trials. The affinity-causation claim would be falsified if concentration did not materially track the affinity state. The retained cookie-only comparison does not perform this test.

## 12. Evidence

- [Not Proven] No retained console sequence or session-marker sample shows repeated routing to the same replica.
- [Not Proven] No retained latency or hot-replica measurement shows improvement after affinity was disabled.
- [Not Proven] The retained evidence confirms three replicas existed but does not measure whether each absorbed equivalent traffic.
- [Inferred] A controlled distribution change could identify affinity as a contributor; this run did not capture that distribution.

### Observed Evidence (Live Azure Test — CLI-only reproduction; no Portal captures yet)

```text
# 3 replicas confirmed
az containerapp replica list --name ca-replica-lab5 --resource-group rg-aca-lab-test5 \
  --query "length(@)"
→ 3

# Enable sticky sessions (trigger condition)
az containerapp ingress sticky-sessions set \
  --name ca-replica-lab5 --resource-group rg-aca-lab-test5 --affinity sticky

az containerapp ingress show --name ca-replica-lab5 --resource-group rg-aca-lab-test5 \
  --query "stickySessions"
→ { "affinity": "sticky" }

# acaAffinity cookie present in response
curl -D - https://<container-app-fqdn>/
→ set-cookie: acaAffinity="b516773606a5761b"; Path=/; HttpOnly; SameSite=None; Secure;

# Fix: disable sticky sessions
az containerapp ingress sticky-sessions set \
  --name ca-replica-lab5 --resource-group rg-aca-lab-test5 --affinity none

# No set-cookie header after fix
curl -D - https://<container-app-fqdn>/
→ (no set-cookie header — traffic distributes across all 3 replicas)
```

!!! note "Editorial correction"
    The historical line above is preserved as recorded. Absence of the `acaAffinity` cookie does not prove that the sampled traffic reached all three replicas; this run retained no per-replica distribution measurement.

| Command | Why it is used |
|---| --- |
| `az containerapp replica list ...` | Counts the active replicas returned for `ca-replica-lab5`; the expected evidence is `3` before sticky-session behavior is evaluated. |

- `[Observed]` 3 replicas confirmed: `az containerapp replica list | length(@)` → 3.
- `[Observed]` `stickySessions.affinity: sticky`: `acaAffinity="b516773606a5761b"` cookie set in response headers.
- `[Observed]` After `affinity: none`: no `acaAffinity` cookie was retained in the response sample.
- `[Documented]` Session affinity routes requests from a client to the same available replica; with affinity disabled, ingress distributes requests more evenly.
- `[Not Proven]` This evidence does not record which replica served each request, so it does not show that all three replicas received traffic or that affinity caused measurable imbalance in this run.

Environment: `koreacentral`, rg-aca-lab-test5, cae-lab5, 3 replicas.

## 13. Solution

Set session affinity according to the application's client-state requirements, then repeat a controlled traffic sample with replica identifiers and per-replica request or utilization counts. The retained run verifies only the affinity and cookie transition, so it does not demonstrate that disabling affinity corrected load imbalance.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

This run reproduces session-affinity cookie behavior, not replica load imbalance. Diagnose imbalance with per-replica request and utilization evidence before changing affinity or concurrency, and compare the same traffic pattern afterward.

## 16. Support Takeaway

When escalating or handing off, preserve affinity state, client/cookie behavior, replica identifiers, per-replica request counts, latency, and utilization for the same interval. Do not infer balanced routing from the absence of the cookie alone.

## Clean Up

Return the test app to a conservative baseline.

```bash
rm -f cookies.txt

az containerapp update \
    --name "$APP_NAME" \
    --resource-group "$RG" \
    --min-replicas 1 \
    --max-replicas 3 \
    --scale-rule-name "http-rule" \
    --scale-rule-type "http" \
    --scale-rule-http-concurrency 20
```

| Command/Parameter | Purpose |
|---| --- |
| `az containerapp update` | Restores `"$APP_NAME"` to HTTP autoscaling with 1-3 replicas and a concurrency threshold of 20 by using the flags shown below. |
| `--name` | Restores scaling on `"$APP_NAME"` after the replica and affinity inspection is complete. |
| `--resource-group` | Updates the tested app within `"$RG"`, leaving unrelated Container Apps untouched. |
| `--min-replicas` | In `az containerapp update`, sets the lower replica bound used by this scaling experiment as `1` for **Clean Up** in the `replica-load-imbalance` lab. |
| `--max-replicas` | In `az containerapp update`, sets the upper replica bound used by this scaling experiment as `3` for **Clean Up** in the `replica-load-imbalance` lab. |
| `--scale-rule-name` | In `az containerapp update`, identifies the scaling rule whose behavior the lab changes as `"http-rule"` for **Clean Up** in the `replica-load-imbalance` lab. |
| `--scale-rule-type` | In `az containerapp update`, selects the scaler type exercised by this lab as `"http"` for **Clean Up** in the `replica-load-imbalance` lab. |
| `--scale-rule-http-concurrency` | In `az containerapp update`, sets the HTTP concurrency threshold evaluated in this run as `20` for **Clean Up** in the `replica-load-imbalance` lab. |

## Related Playbook

- [Replica Load Imbalance](../playbooks/scaling-and-runtime/replica-load-imbalance.md)

## See Also

- [Session Affinity Failure](../playbooks/networking-advanced/session-affinity-failure.md)
- [WebSocket and gRPC Ingress](../playbooks/networking-advanced/websocket-grpc-ingress.md)
- [CPU Throttling](./cpu-throttling.md)

## Sources

- [Ingress in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview)
- [Session affinity in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/sticky-sessions)
- [Scaling in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/scale-app)
- [Traffic splitting in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/traffic-splitting)
