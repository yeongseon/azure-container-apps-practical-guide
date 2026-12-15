---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/application-lifecycle-management
  diagrams:
    - id: bicep-deployment-timeout-page-flow
      type: flowchart
      source: self-generated
      justification: Synthesized from the page structure and Microsoft Learn sources listed in this document.
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/application-lifecycle-management
    - id: bicep-deployment-timeout-lab
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/application-lifecycle-management
        - https://learn.microsoft.com/en-us/azure/container-apps/revisions
        - https://learn.microsoft.com/en-us/azure/container-apps/troubleshooting
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: inconclusive
    tested_date: 2026-05-01
    az_cli_version: 2.70.0
    notes: "ca-bicep-timeout with startup probe port 9999 → Unhealthy/Failed in 45s; separate ca-bicep-fixed app → Healthy/Provisioned; same-app fix not tested"
  core_claims:
    - claim: A revision-scope update creates a new revision and that revision must become healthy for a successful rollout.
      source: https://learn.microsoft.com/en-us/azure/container-apps/revisions
      verified: false
    - claim: Application lifecycle management behavior affects how deployment cutover and revision readiness interact.
      source: https://learn.microsoft.com/en-us/azure/container-apps/application-lifecycle-management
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
# Bicep Deployment Timeout Lab



## Lab Metadata

| Field | Value |
|---|---|
| Difficulty | Intermediate |
| Duration | 35-45 min |
| Tier | Inline guide only |
| Category | Deployment and CI/CD |

!!! note "Evidence depth"
    This page preserves CLI observations from a live Azure run, but the retained artifacts support only the evidence levels stated below and do not fully reproduce the titled causal scenario. It does not yet include dedicated `labs/bicep-deployment-timeout/` infrastructure, `trigger.sh` / `verify.sh`, or reader-facing Azure Portal captures under `docs/assets/troubleshooting/bicep-deployment-timeout/`.

## 1. Question

Does bicep deployment timeout reproduce when the documented trigger condition is present, and does applying the documented resolution fully restore service?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




If the startup probe targets a port where the app is not listening, the resulting revision should remain unhealthy. A controlled retest on the same app, changing only the probe, would be needed to establish that condition as the unique cause of recovery.

## 4. Prediction

The expected behavior is that the failure symptom appears when the trigger condition is present and that correcting the configuration resolves it within one revision deployment cycle. The retained run does not prove that complete sequence.

## 5. Experiment




Run the trigger steps from the runbook, capture system logs and relevant `az containerapp` output, then apply only the stated remediation before taking a second measurement.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record before-and-after CLI output, ContainerAppSystemLogs or ConsoleLogs evidence, and any metrics that show the failure changing after the fix.

## 8. Measurement

- [Observed] In the 2026-05-01 CLI capture, `ca-bicep-timeout` reached `Unhealthy` within about 45 seconds while probe-failure messages were reported.
- [Observed] A separate app, `ca-bicep-fixed`, reported `provisioningState: Succeeded`; the retained command output does not show a same-app before-and-after revision sequence.
- [Inferred] The wrong startup-probe port is consistent with the unhealthy revision and the reported probe failures.
- [Not Proven] The retained evidence does not show that a Bicep operation timed out or that changing only the probe caused recovery.

## 9. Analysis

The preserved run records an unhealthy app configured with startup probe port 9999 while the app listened on port 80, plus repeated probe-failure messages. It also records successful provisioning for a differently named fixed app. This supports the probe mismatch as an explanation, but the app identity changed and no deployment-operation timeline or controlled same-app retest was preserved. The causal outcome is therefore **inconclusive**, not a demonstrated Bicep timeout or an isolated probe-only comparison.

## 10. Conclusion

[Inferred] The observed probe failures and unhealthy state are consistent with a startup-probe port mismatch. [Not Proven] The retained evidence does not establish that Bicep timed out, that the probe was the only changed variable, or that platform recovery and other app differences were excluded.

## 11. Falsification

[Not Proven] No revert-and-retest cycle is preserved for the 2026-05-01 run. A discriminating control would use the same app and image, restore only startup probe port 9999, record the deployment operation and unhealthy revision, then correct only that port and record recovery. Failure to reproduce the unhealthy state after restoring the bad probe would falsify the probe-only explanation.

## 12. Evidence

- [Observed] Run date: 2026-05-01; environment: `rg-aca-lab-test6` / `cae-lab6`; failing app: `ca-bicep-timeout`; fixed app: `ca-bicep-fixed`.
- [Observed] The failing app was reported `Unhealthy` with repeated `[ProbeFailed]` messages; the separate fixed app reported successful provisioning and a healthy revision.
- [Inferred] The wrong probe port plausibly explains the failing app's state.
- [Not Proven] A Bicep timeout, a same-app recovery, and a probe-only causal control are not present in the retained capture.

### Observed Evidence (Live Azure Test — CLI-only observations; no Portal captures yet)

**Environment:** `rg-aca-lab-test6` / `cae-lab6`, `koreacentral`, Consumption plan.
**App:** `ca-bicep-timeout` (startup probe port 9999, app listens on 80).

```text
# Broken Bicep: startup probe port 9999 (app listens on 80)
az containerapp revision show --name "ca-bicep-timeout" \
  --resource-group "rg-aca-lab-test6" \
  --query "properties.healthState"
→ "Unhealthy"   (failed ~45s after deploy)

# Fixed Bicep: startup probe removed
az containerapp show --name "ca-bicep-fixed" \
  --resource-group "rg-aca-lab-test6" \
  --query "properties.provisioningState"
→ "Succeeded"
```

| Command | Why it is used |
|---|---|
| `az containerapp revision show ...` | Reads one revision so its provisioning and running state can be inspected. |

[Observed] System logs emitted `[ProbeFailed] Probe of Liveness failed with status code:` repeatedly before container termination.

[Observed] Startup probe on port 9999 (wrong port): revision reached `Unhealthy` within 45s.

[Observed] The separate comparison app, `ca-bicep-fixed`, reported `provisioningState: Succeeded` and revision `healthState: Healthy`; no same-app probe-only correction was retained.

[Inferred] The misconfigured startup probe port is consistent with the unhealthy revision. [Not Proven] The capture does not include the Bicep deployment operation needed to determine whether it timed out, completed, or was merely delayed.

## 13. Solution

The proposed remediation is to apply the Runbook change, then verify whether the corrected Container Apps resource reaches a healthy state and the original symptom no longer appears in logs or metrics.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

The retained run demonstrates an unhealthy revision with probe-failure symptoms, not a proven Bicep timeout. Treat a probe mismatch as a hypothesis to verify against deployment-operation state and a same-app revision comparison.

## 16. Support Takeaway

When escalating or handing off, preserve the deployment operation, failing revision logs, app identity, and exact probe configuration. Do not label the incident a Bicep timeout or a probe-caused failure until a same-app comparison excludes other changed variables.

## Clean Up

```bash
az group delete \
    --name "$RG" \
    --yes \
    --no-wait
```

| Command | Why it is used |
|---|---|
| `az group delete --name "$RG" --yes --no-wait` | Removes the lab resources after collecting deployment and revision evidence. |

## Related Playbook

- [Bicep Deployment Timeout](../playbooks/deployment-and-cicd/bicep-deployment-timeout.md)

## Page Flow

<!-- diagram-id: bicep-deployment-timeout-page-flow -->
```mermaid
flowchart TD
    BASE[Deploy baseline app] --> TRIGGER[Create revision with the lab bad startup probe]
    TRIGGER --> CAPTURE[Capture revision state and system logs]
    CAPTURE --> FIX[Correct only the startup-probe configuration]
    FIX --> VERIFY[Deploy and capture the recovery revision]
    VERIFY --> COMPARE[Compare this run before and after evidence]
```

The `bicep-deployment-timeout-page-flow` diagram shows the control needed to isolate startup-probe configuration. The preserved 2026-05-01 capture used different app names, so it did not complete that control.

## See Also

- [Revision Provisioning Failure Lab](revision-failover.md)
- [Probe and Port Mismatch Lab](probe-and-port-mismatch.md)

## Sources

- [Application lifecycle management in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/application-lifecycle-management)
- [Revisions in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/revisions)
- [Troubleshoot Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/troubleshooting)
