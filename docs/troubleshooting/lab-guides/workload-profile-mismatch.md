---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/workload-profiles-overview
  diagrams:
    - id: workload-profile-mismatch-page-flow
      type: flowchart
      source: self-generated
      justification: Synthesized from the page structure and Microsoft Learn sources listed in this document.
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/workload-profiles-overview
    - id: workload-profile-mismatch-lab-flow
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/workload-profiles-overview
        - https://learn.microsoft.com/en-us/azure/container-apps/workload-profiles-manage-cli
content_validation:
  status: verified
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: inconclusive
    tested_date: 2026-05-01
    az_cli_version: 2.70.0
    notes: 'ContainerAppContainersInvalidCpu: 8 vCPU rejected, 2 vCPU accepted on D4 profile'
  core_claims:
    - claim: Azure Container Apps environments can contain workload profiles that are managed through Azure CLI.
      source: https://learn.microsoft.com/en-us/azure/container-apps/workload-profiles-manage-cli
      verified: true
    - claim: Workload profile sizing determines where dedicated replicas can be placed.
      source: https://learn.microsoft.com/en-us/azure/container-apps/workload-profiles-overview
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
# Workload Profile Mismatch Lab



## Lab Metadata

| Field | Value |
|---| --- |
| Difficulty | Intermediate |
| Duration | 30-40 min |
| Tier | Inline guide only |
| Category | Cost and Quota |

!!! note "Evidence depth"
    This page preserves CLI observations from a live Azure run, but the retained artifacts support only the evidence levels stated below and do not fully reproduce the titled causal scenario. It does not yet include dedicated `labs/workload-profile-mismatch/` infrastructure, `trigger.sh` / `verify.sh`, or reader-facing Azure Portal captures under `docs/assets/troubleshooting/workload-profile-mismatch/`.

## 1. Question

Does workload profile mismatch reproduce when the documented trigger condition is present, and does applying the documented resolution fully restore service?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




A container request above the selected D4 profile's accepted CPU envelope should be rejected. A controlled retry changing only the resource request or only the workload profile would be needed to isolate which compatibility dimension controls recovery.

## 4. Prediction

The expected behavior is that the failure symptom appears when the trigger condition is present and that correcting the configuration resolves it within one revision deployment cycle. The retained run does not prove that complete sequence.

## 5. Experiment




Run the trigger steps from the runbook, capture system logs and relevant `az containerapp` output, then apply only the stated remediation before taking a second measurement.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record before-and-after CLI output, ContainerAppSystemLogs or ConsoleLogs evidence, and any metrics that show the failure changing after the fix.

## 8. Measurement

| Evidence | What confirms the hypothesis |
|---| --- |
| Profile and app create output | [Observed] The 8-vCPU request returned `ContainerAppContainersInvalidCpu`; the retained run did not observe `WorkloadProfileMaximumCoresConstraint` or a provisioning stall. |
| App configuration | [Measured] The rejected request specified 8 vCPU and 16 GiB; the accepted request specified 2 vCPU and 4 GiB on a D4 profile. |
| Control profile expansion | [Not Proven] No `max-nodes` expansion or same-request retry is preserved. |

## 9. Analysis

The synchronous API error states that 8 vCPU is invalid for workload profile type D4 and requests fewer than 4 cores. A 2-vCPU request on D4 later succeeded. Because both CPU and memory changed, and the guide also combines captures from two differently named environments and profiles, the evidence supports a profile-resource compatibility explanation but does not isolate one controlling change.

## 10. Conclusion

[Observed] The D4 request for 8 vCPU was rejected with a CPU constraint and a 2-vCPU request was accepted. [Inferred] Resource compatibility with the selected D4 profile explains those results. [Not Proven] The run does not establish that changing only CPU, memory, profile selection, or profile capacity caused recovery.

## 11. Falsification

[Not Proven] No revert-and-retest control is preserved. A discriminating control would keep the same app, image, memory, replicas, environment, and D4 profile while alternating only between the rejected and accepted CPU requests. If the 8-vCPU request succeeds or the supported request fails with the same CPU constraint, the CPU-envelope explanation would be falsified.

## 12. Evidence

| Evidence | What confirms the hypothesis |
|---| --- |
| Profile and app create output | [Observed] `ContainerAppContainersInvalidCpu` rejected the 8-vCPU D4 request; no provisioning stall was captured. |
| App configuration | [Measured] The rejected and accepted requests used 8 vCPU/16 GiB and 2 vCPU/4 GiB respectively. |
| Control profile expansion | [Not Proven] The capture does not include a profile expansion or an unchanged-resource retry. |

### Observed Evidence (Live Azure Test — 2026-05-01 — CLI-only observations; no Portal captures yet)

[Observed] `az containerapp create --cpu 8 --memory 16Gi --workload-profile-name d4-profile`
against a Dedicated environment with a D4 profile returned:

```text
ERROR: (ContainerAppContainersInvalidCpu) Invalid 8.0 cores for workloadprofile type D4.
Please keep total CPU cores below 4.
```

[Observed] `az containerapp create --cpu 2 --memory 4Gi --workload-profile-name d4-profile`
succeeded immediately with HTTP 200 from the deployed app's FQDN.

[Observed] `az containerapp env workload-profile list` showed the D4 profile:

```text
Name         ResourceGroup
d4-profile   rg-aca-lab-test
```

[Inferred] The error text indicates that the container CPU request was incompatible with D4 and was rejected synchronously. [Not Proven] The retained output does not show revision inventory or establish a general per-container-versus-per-node contract.

Environment: `koreacentral`, Dedicated environment `cae-dedicated-lab`, D4 workload profile.

## 13. Solution

The proposed remediation is to apply the Runbook change, then verify whether the corrected Container Apps resource reaches a healthy state and the original symptom no longer appears in logs or metrics.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

The retained run demonstrates a D4 CPU constraint, but changes CPU and memory together and does not retest an unchanged request on another profile. Treat profile-resource mismatch as an evidence-backed hypothesis, then isolate the incompatible dimension before changing capacity.

## 16. Support Takeaway

When escalating or handing off, preserve the environment and profile names, supported-profile inventory, exact CPU and memory request, API error, and revision inventory. Do not infer a scheduler timeout or profile-capacity fix from this CPU-constraint capture.

## Expected Evidence

### Observed Evidence (Live Azure Test — 2026-05-01 — CLI-only observations; no Portal captures yet)

**Environment:** `rg-aca-lab-test6` / `cae-lab6`, `koreacentral`.
**Workload Profiles:** `Consumption` (default), `dedicated-d4` (D4 type, min=1 node, max=2 nodes).

[Observed] `az containerapp env workload-profile list --name "cae-lab6"` returned:
`Consumption` (type: Consumption) and `dedicated-d4` (type: D4, min=1, max=2).

[Observed] App `ca-on-dedicated` created with `--workload-profile-name "dedicated-d4" --cpu 2 --memory 4Gi` returned `state: Running` and `profile: dedicated-d4`; this confirms the reported profile assignment, not the identity of an underlying node.

[Not Proven] The retained run did not submit the 8-vCPU request to the Consumption profile and did not test a non-existent profile name. It therefore does not establish either the proposed `ProvisioningFailed` result or a scheduler timeout.

Microsoft Learn documents that workload profiles available to an environment can be listed and managed with Azure CLI. [Inferred] Selecting a profile compatible with the requested CPU and memory is the appropriate remediation, but an unchanged-resource profile-switch control was not captured here.

**Observed compatible request:** `az containerapp create --workload-profile-name "dedicated-d4" --cpu 2 --memory 4Gi` returned a running app on the named profile. Because the resource request also changed, this is not proof that profile selection alone fixed the rejected request.

## Clean Up

Return the profile and app to their original settings after the test.

```bash
az containerapp show \
    --name "$APP_NAME" \
    --resource-group "$RG" \
    --query "{workloadProfile:properties.workloadProfileName,scale:properties.template.scale,resources:properties.template.containers[0].resources}" \
    --output json
```

| Command/Parameter | Purpose |
|---| --- |
| `az containerapp show` | Reads workload profile, scale, and container resources together to prove cleanup restored a compatible placement request. |
| `--name` | Reads `"$APP_NAME"` to prove its profile and resource request are compatible again. |
| `--resource-group` | Resolves the placement-test app within `"$RG"` for final inspection. |
| `--query` | Projects `"{workloadProfile:properties.workloadProfileName,scale:properties.template.scale,resources:properties.template.containers[0].resources}"` for the placement compatibility check. |
| `--output` | Preserves the projected profile and nested resources as `json` for cleanup evidence. |

## Related Playbook

- [Workload Profile Mismatch](../playbooks/cost-and-quota/workload-profile-mismatch.md)

## Page Flow

<!-- diagram-id: workload-profile-mismatch-page-flow -->
```mermaid
flowchart TD
    BASELINE["Inventory environment workload profiles"] --> TRIGGER["Deploy with the lab's unavailable or unsuitable profile selection"]
    TRIGGER --> OBSERVE["Capture revision and profile-assignment evidence"]
    OBSERVE --> FIX["Select an available profile with suitable resources"]
    FIX --> VERIFY["Repeat the deployment"]
    VERIFY --> FALSIFY["Restore only the mismatched selection and retest"]
```

This flow shows the proposed control for profile selection, not the identity of an underlying node. The preserved run did not execute its final restore-and-retest step.

## See Also

- [Plans and Workload Profiles](../../platform/environments/plans-and-workload-profiles.md)
- [Workload Profiles](../../platform/environments/workload-profiles.md)
- [Cost-Aware Best Practices](../../best-practices/cost.md)

## Sources

- [Microsoft Learn: Workload profiles in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/workload-profiles-overview)
- [Microsoft Learn: Manage workload profiles with Azure CLI](https://learn.microsoft.com/en-us/azure/container-apps/workload-profiles-manage-cli)
