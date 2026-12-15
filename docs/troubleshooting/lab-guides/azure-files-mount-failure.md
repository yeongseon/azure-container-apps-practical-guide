---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/troubleshoot-storage-mount-failures
  diagrams:
    - id: azure-files-mount-failure-page-flow
      type: flowchart
      source: self-generated
      justification: Synthesized from the page structure and Microsoft Learn sources listed in this document.
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/troubleshoot-storage-mount-failures
    - id: azure-files-mount-failure-flow
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/troubleshoot-storage-mount-failures
        - https://learn.microsoft.com/en-us/azure/container-apps/storage-mounts-azure-files
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: reproduced
    tested_date: 2026-05-01
    az_cli_version: 2.70.0
    notes: wrong key accompanied mount failure; correct key accompanied later recovery; unique causation was not proven
  core_claims:
    - claim: Azure Container Apps uses environment-level storage definitions to mount Azure Files shares into revisions.
      source: https://learn.microsoft.com/en-us/azure/container-apps/storage-mounts-azure-files
      verified: false
    - claim: The Azure portal includes a Storage Mount Failures detector for Azure Container Apps troubleshooting.
      source: https://learn.microsoft.com/en-us/azure/container-apps/troubleshoot-storage-mount-failures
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
# Azure Files Mount Failure Lab



## Lab Metadata

| Field | Value |
|---|---|
| Difficulty | Intermediate |
| Duration | 35-45 min |
| Tier | Inline guide only |
| Category | Storage and Volumes |

!!! note "Evidence depth"
    This page preserves CLI observations from a live Azure run, but the retained artifacts support only the evidence levels stated below and do not fully reproduce the titled causal scenario.

## 1. Question

Did the retained run observe an Azure Files mount failure while using the wrong storage account key, and did a later revision recover after the key was corrected?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




If the storage account key mismatch explains this run, a revision using the wrong key should fail at mount time while a later revision using the correct key should mount successfully when other relevant inputs remain unchanged.

## 4. Prediction

The wrong-key revision is expected to report a mount failure, and the later correct-key revision is expected to reach a healthy state. This forward comparison alone cannot establish that the key change uniquely caused either outcome.

## 5. Experiment




Run the trigger steps from the runbook, capture system logs and relevant `az containerapp` output, then apply only the stated remediation before taking a second measurement.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record before-and-after CLI output, ContainerAppSystemLogs or ConsoleLogs evidence, and any metrics that show the failure changing after the fix.

## 8. Measurement

- [Observed] A failed revision appears immediately after the broken storage definition is applied.
- [Observed] System logs contain `Error mounting volume <VOLUME_NAME>.`
- [Observed] The wrong storage account key accompanied the failed revision and mount error in the retained run.
- [Observed] After correcting the environment storage definition and redeploying, the new revision starts successfully.
- [Correlated] The correct key accompanied recovery in the later revision.
- [Not Proven] The retained sequence does not prove that the key was the unique cause or exclude image, ingress, probe, platform-recovery, or other changed state.

## 9. Analysis

[Observed] In the retained 2026-05-01 run, the revision failed with `VolumeMountFailure` and `mount error(13)` while the environment storage definition used the wrong key; a later revision reached `Succeeded` and `Running` after the key was corrected.

[Inferred] This before-and-after sequence supports a storage-key mismatch as the explanation for this run. It does not isolate the key as the unique cause because the repository preserves one forward comparison, not a control or a revert-and-retry result.

## 10. Conclusion

[Inferred] The retained evidence supports, but does not prove, that the wrong storage account key caused this run's mount failure. Recovery after correcting the key is consistent with the hypothesis; platform recovery and other changed state were not independently controlled.

## 11. Falsification

[Not Proven] The repository does not preserve a revert-and-retry control for this run. A discriminating control would restore only the wrong key and test whether the same mount failure returns, then restore only the correct key and test whether recovery repeats. Failure to reproduce either transition would falsify the claimed key-specific causal chain.

## 12. Evidence

- [Observed] A failed revision appears immediately after the broken storage definition is applied.
- [Observed] System logs contain `Error mounting volume <VOLUME_NAME>.`
- [Observed] The wrong storage account key accompanied the failed revision and mount error in the retained run.
- [Observed] After correcting the environment storage definition and redeploying, the new revision starts successfully.
- [Correlated] The correct key accompanied recovery in the later revision.
- [Not Proven] The retained sequence does not prove that the key was the unique cause or exclude image, ingress, probe, platform-recovery, or other changed state.

### Observed Evidence (Live Azure Test — CLI-only reproduction; no Portal captures yet)

**Environment:** `rg-aca-lab-test7` / `cae-lab7`, `koreacentral`, Consumption plan.
**App:** `ca-azfiles-bad`, Storage Account: `stlabtest7`, Share: `labshare7`.

[Observed] `az containerapp env storage set` with a wrong base64-encoded key accepted the storage definition at the API layer without error — failure only surfaces at container start (mount time).

[Observed] System logs returned (repeated on each restart):
```text
Container 'ca-azfiles-bad' was terminated with exit code '1' and reason 'VolumeMountFailure'.
StdErr = mount error(13): Permission denied
Refer to the mount.cifs(8) manual page (e.g. man mount.cifs)
```

[Observed] `StatusCode = 32` — CIFS mount exit code 32 indicates authentication failure (wrong storage account key → SMB negotiation rejected).

[Observed] After `az containerapp env storage set` with the correct key (`goodmount`), the app revision updated with `provisioningState: Succeeded` and `runningStatus: Running`.

[Inferred] The storage key is validated only at CIFS mount time inside the container, not at the ARM API layer. This means misconfigured storage definitions pass `az containerapp env storage set` silently and only fail when the container starts.

Environment: `koreacentral`, Consumption plan, Standard LRS storage account (`stlabtest7`).

!!! note "Editorial correction"
    The historical observations above are preserved as recorded. `StatusCode = 32` alone does not establish authentication failure or prove that a wrong key caused the failure and the corrected key caused recovery. The retained run supports only the sequence documented in Sections 8-11; it does not preserve a single-variable control.

## 13. Solution

As a proposed operational response, verify the environment storage definition and key, redeploy, and check whether the new revision becomes healthy and the mount error disappears. This run observed recovery after a key correction, but did not execute a revert-and-retry control that would verify the remediation as uniquely causal.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

[Inferred] For this run, a wrong Azure Files storage account key accompanied the mount failure and correcting it accompanied recovery. Validate the environment storage definition early, but do not treat recovery after one change as proof of a unique or deterministic cause.

## 16. Support Takeaway

When escalating or handing off, report the observed mount error and the before-and-after storage definitions separately from the inferred cause. Collect logs from the failing revision before deletion, and state that a revert control was not preserved for this run.

## Clean Up

Remove the test mount from `app.yaml`, redeploy the app, and then delete the temporary environment storage definition if it is no longer required.

```bash
az containerapp update \
    --name "$APP_NAME" \
    --resource-group "$RG" \
    --yaml app.yaml \
    --output table

az containerapp env storage remove \
    --name "$ACA_ENV_NAME" \
    --resource-group "$RG" \
    --storage-name "azurefilesdocs"
```

| Command | Why it is used |
|---|---|
| `az containerapp update --name "$APP_NAME" --resource-group "$RG" --yaml app.yaml --output table` | Restores the app to its non-lab volume configuration. |
| `az containerapp env storage remove --name "$ACA_ENV_NAME" --resource-group "$RG" --storage-name "azurefilesdocs"` | Removes the temporary environment storage object created for the lab scenario. |

## Related Playbook

- [Azure Files Mount Failure](../playbooks/storage-and-volumes/azure-files-mount-failure.md)

## Page Flow

<!-- diagram-id: azure-files-mount-failure-page-flow -->
```mermaid
flowchart TD
    BASE[Capture working environment storage and app configuration] --> BREAK[Apply the lab invalid Azure Files mount condition]
    BREAK --> REVISION[Create the experiment revision]
    REVISION --> EVIDENCE[Capture mount and revision system-log evidence]
    EVIDENCE --> FIX[Correct only the storage or mount configuration]
    FIX --> VERIFY[Create and verify the recovery revision]
    VERIFY --> COMPARE[Compare this run failure and recovery evidence]
```

The `azure-files-mount-failure-page-flow` diagram pairs each mount configuration state with its observed revision and system-log outcome, enabling a before-and-after comparison of the targeted fix.

## See Also

- [Volume Permission Denied Lab](volume-permission-denied.md)
- [EmptyDir Disk Full Lab](emptydir-disk-full.md)
- [Revision Provisioning Failure](../playbooks/startup-and-provisioning/revision-provisioning-failure.md)

## Sources

- [Troubleshoot storage mount failures in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/troubleshoot-storage-mount-failures)
- [Mount Azure Files in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/storage-mounts-azure-files)
- [Use storage mounts in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/storage-mounts)
