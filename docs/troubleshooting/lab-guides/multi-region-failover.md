---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/reliability/reliability-azure-container-apps
  diagrams:
    - id: multi-region-failover-lab-diagram
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/reliability/reliability-azure-container-apps
        - https://learn.microsoft.com/en-us/azure/frontdoor/create-front-door-cli
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: partial
    tested_date: 2026-04-29
    az_cli_version: 2.70.0
    notes: direct primary HTTP changed to 404 after ingress disablement; direct secondary remained HTTP 200; direct primary returned HTTP 200 after ingress was re-enabled
  core_claims:
    - claim: Container Apps reliability guidance recommends planning for regional resilience when business requirements demand it.
      source: https://learn.microsoft.com/en-us/azure/reliability/reliability-azure-container-apps
      verified: false
    - claim: Azure Front Door origin groups use health probes to make traffic steering decisions.
      source: https://learn.microsoft.com/en-us/azure/frontdoor/create-front-door-cli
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
# Multi-Region Failover Lab

Validate that two regional Container Apps endpoints can serve independently, then disable and restore primary ingress. The retained run does not include Front Door probe or client-steering evidence, so automatic failover remains unproven.

## Lab Metadata

| Field | Value |
|---|---|
| Difficulty | Advanced |
| Duration | 45-60 min |
| Tier | Inline guide only |
| Category | Platform Features |

<!-- diagram-id: multi-region-failover-lab-diagram -->
```mermaid
flowchart TD
    DEPLOY["Deploy equivalent apps in two regions"] --> ORIGINS["Configure both apps as Front Door origins"]
    ORIGINS --> BASELINE["Record origin health and baseline responses"]
    BASELINE --> TRIGGER["Break only the primary origin health path"]
    TRIGGER --> OBSERVE["Observe probe state and client responses"]
    OBSERVE --> RESTORE["Restore the primary health path"]
    RESTORE --> VERIFY["Verify the configured routing behavior after recovery"]
```

This diagram is the intended drill sequence, not evidence from the retained run and not a guarantee of any detection, failover, or failback interval. Any future measured timings and routing results apply only to that specific run and Front Door configuration.

!!! note "Evidence depth"
    This page preserves CLI observations from a live Azure run, but the retained artifacts support only the evidence levels stated below and do not fully reproduce the titled causal scenario. It does not yet include dedicated `labs/multi-region-failover/` infrastructure, `trigger.sh` / `verify.sh`, or reader-facing Azure Portal captures under `docs/assets/troubleshooting/multi-region-failover/`.

## 1. Question

Do both regional endpoints serve independently, and does the retained primary-ingress simulation demonstrate automatic client failover or only regional endpoint readiness and primary recovery?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




Disabling primary ingress should make the primary endpoint unavailable while the independently deployed secondary remains healthy. Automatic client failover requires a configured traffic-steering layer and evidence that client requests moved to the secondary; direct backend checks alone cannot demonstrate that behavior.

## 4. Prediction

Direct checks should show the primary response change after ingress is disabled while the secondary continues to return HTTP 200. Re-enabling ingress should restore the primary endpoint. Automatic failover would require client-path and Front Door or Traffic Manager probe evidence that is not part of those direct checks.

## 5. Experiment




Check both regional endpoints directly, disable primary ingress, repeat both direct checks, and then restore primary ingress. To test automatic failover separately, preserve the traffic manager configuration, probe transitions, and repeated requests through its client-facing endpoint.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




The retained run records direct HTTP status checks for both regional endpoints, primary ingress disablement, continued secondary readiness, and primary recovery after ingress was re-enabled. It contains no Front Door origin-group configuration, probe transition, or client request routed through Front Door.

## 8. Measurement

- [Observed] Direct checks showed both regional endpoints at HTTP 200 before the simulation, primary HTTP 404 after ingress disablement, and secondary HTTP 200 throughout.
- [Observed] The primary direct endpoint returned to HTTP 200 after ingress was re-enabled.
- [Not Proven] No retained Front Door origin-group, health-probe, client-path, or traffic-shift evidence demonstrates automatic failover or failback.

## 9. Analysis

The direct checks establish that the secondary endpoint remained ready during a simulated primary ingress outage and that the primary endpoint recovered after ingress was restored. They do not test a regional outage, Front Door health detection, or traffic steering. Because clients were not observed through a configured failover layer, the run cannot support a causal claim about automatic failover or its timing.

## 10. Conclusion

Independent secondary readiness and primary ingress recovery are **Observed** for this simulated run. Automatic multi-region client failover and failback are **Not Proven**; the causal outcome for traffic steering is therefore inconclusive.

## 11. Falsification

A discriminating failover run would send repeated requests only through the configured Front Door or Traffic Manager endpoint while preserving origin configuration and probe transitions. Requests continuing to reach the failed primary after its origin is marked unhealthy, or no requests reaching the healthy secondary, would falsify the configured automatic-failover claim. The retained direct-origin checks cannot perform that falsification.

## 12. Evidence

- [Observed] Direct primary and secondary endpoint status values before, during, and after the simulated primary ingress outage.
- [Observed] Secondary readiness during the simulation and primary recovery after ingress restoration.
- [Not Proven] Front Door configuration, probe state, client traffic shift, failover interval, and failback behavior were not captured.

### Observed Evidence (Live Azure Test — CLI observations; no Portal captures yet)

```text
# Baseline: both regions healthy
Primary   (koreacentral): <container-app-fqdn> → HTTP 200
Secondary (eastus):       ca-secondary-lab5.redmushroom-a594e807.eastus.azurecontainerapps.io      → HTTP 200

# Simulate primary failure: disable ingress
az containerapp ingress disable --name ca-primary-lab5 --resource-group rg-aca-lab-test5
→ Ingress disabled

# During failure
Primary   HTTP: 404   ← ingress disabled, no route to container
Secondary HTTP: 200   ← continues serving traffic independently

# Restore primary
az containerapp ingress enable --name ca-primary-lab5 --resource-group rg-aca-lab-test5 \
  --type external --target-port 80

Primary HTTP (restored): 200
```

| Command | Why it is used |
|---|---|
| `az containerapp ingress disable ...` | Disables inbound access for workloads that should not expose an endpoint. |

- `[Observed]` Both koreacentral and eastus serving HTTP **200** at baseline.
- `[Observed]` Primary ingress disabled → HTTP **404**; secondary (eastus) → HTTP **200** (unaffected).
- `[Observed]` Primary ingress re-enabled → HTTP **200** restored within 15 seconds.
- `[Not Proven]` Automatic client failover — this test simulates the failure condition only. Real automatic failover requires Azure Front Door or Traffic Manager to detect the 404/timeout and route clients to the secondary endpoint.
- `[Inferred]` Without AFD/Traffic Manager, clients targeting the primary FQDN directly experience a 404 outage; they must be manually pointed to the secondary.

Environment: `koreacentral` (primary) + `eastus` (secondary), rg-aca-lab-test5 / rg-aca-lab-test5-east.

## 13. Solution

Send repeated requests through the configured Front Door or Traffic Manager endpoint while recording origin health and probe transitions. Verify that the client-facing path moves to the healthy secondary when the primary is unhealthy and follows the configured behavior after primary recovery; direct regional endpoint checks are only supporting controls.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

This run reproduces a simulated primary ingress outage while confirming secondary readiness; it does not reproduce automatic multi-region failover. Validate the client-facing steering layer and its probes before describing the design as failover-tested.

## 16. Support Takeaway

When escalating or handing off, distinguish direct-origin availability from client-path failover. Preserve origin-group configuration, probe transitions, request destinations, timestamps, and recovery behavior before making a traffic-steering conclusion.

## Clean Up

- Remove the injected fault from the primary region.
- Rebaseline both regions to confirm symmetric health.

## Related Playbook

- [Multi-Region Failover](../playbooks/platform-features/multi-region-failover.md)

## See Also

- [EasyAuth Entra ID Failure Lab](./easyauth-entra-id-failure.md)
- [Bad Revision Rollout and Rollback](../playbooks/platform-features/bad-revision-rollout-and-rollback.md)

## Sources

- [Reliability in Azure Container Apps](https://learn.microsoft.com/en-us/azure/reliability/reliability-azure-container-apps)
- [Create an Azure Front Door with the Azure CLI](https://learn.microsoft.com/en-us/azure/frontdoor/create-front-door-cli)
- [Azure Front Door CLI reference](https://learn.microsoft.com/en-us/cli/azure/afd)
