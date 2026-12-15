---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/storage-mounts-azure-files
  diagrams:
    - id: volume-permission-denied-page-flow
      type: flowchart
      source: self-generated
      justification: Synthesized from the page structure and Microsoft Learn sources listed in this document.
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/storage-mounts-azure-files
    - id: volume-permission-denied-flow
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/storage-mounts-azure-files
        - https://learn.microsoft.com/en-us/troubleshoot/azure/azure-kubernetes/storage/mountoptions-settings-azure-files
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: reproduced
    tested_date: 2026-05-01
    az_cli_version: 2.70.0
    notes: emptyDir readOnly API behavior documented; Azure Files permission scenario corroborated
  core_claims:
    - claim: Azure Container Apps Azure Files volumes accept `mountOptions` values in the revision template.
      source: https://learn.microsoft.com/en-us/azure/container-apps/storage-mounts-azure-files
      verified: false
    - claim: Azure Files SMB permission behavior can be influenced by Linux mount options such as `uid`, `gid`, `dir_mode`, and `file_mode`.
      source: https://learn.microsoft.com/en-us/troubleshoot/azure/azure-kubernetes/storage/mountoptions-settings-azure-files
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
# Volume Permission Denied Lab



## Lab Metadata

| Field | Value |
|---| --- |
| Difficulty | Advanced |
| Duration | 35-45 min |
| Tier | Inline guide only |
| Category | Storage and Volumes |

!!! note "Evidence depth"
    This page preserves CLI observations from a live Azure run, but the retained artifacts support only the evidence levels stated below and do not fully reproduce the titled causal scenario.

## 1. Question

Does volume permission denied reproduce when the documented trigger condition is present, and does applying the documented resolution fully restore service?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




The documented trigger condition is sufficient to reproduce the symptom, and removing only that condition should restore normal Azure Container Apps behavior.

## 4. Prediction

If the trigger condition is present, the failure symptom will appear. Correcting the configuration will resolve the failure within one revision deployment cycle.

## 5. Experiment




Run the trigger steps from the runbook, capture system logs and relevant `az containerapp` output, then apply only the stated remediation before taking a second measurement.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record before-and-after CLI output, ContainerAppSystemLogs or ConsoleLogs evidence, and any metrics that show the failure changing after the fix.

## 8. Measurement

- [Observed] The first revision shows Azure Files mount failure behavior with `mount error(13): Permission denied`.
- [Observed] The failing storage definition uses `access-mode: ReadOnly`.
- [Observed] After switching the storage definition to `access-mode: ReadWrite`, the app reaches `Succeeded` and `Running`.
- [Correlated] The access-mode change and recovery occur in sequence in the retained run.
- [Inferred] The failure may involve access-mode or CIFS permission handling, but the evidence does not exclude credentials or other storage-definition differences.

## 9. Analysis

[Observed] In the retained 2026-05-01 run, the ReadOnly storage definition accompanied repeated `VolumeMountFailure` events, and the later ReadWrite definition accompanied a running revision.

[Inferred] The sequence supports an access-mode-related explanation for this run, but it does not isolate that setting as the unique cause. The repository preserves no configuration diff showing every other input was unchanged and no revert-and-retry control.

## 10. Conclusion

[Inconclusive] The retained evidence shows failure with the ReadOnly definition and recovery after switching to ReadWrite. It does not prove that ReadOnly itself caused the denial or that Linux mount-permission semantics, rather than credentials or another storage-definition difference, was the root cause.

## 11. Falsification

[Not Proven] The repository does not preserve a revert-and-retry control. A discriminating control would hold the share, credentials, revision, and mount options constant while changing only `accessMode`, then reverse only that setting. If the failure did not track those transitions, the access-mode-specific claim would be falsified.

## 12. Evidence

- [Observed] The first revision shows Azure Files mount failure behavior with `mount error(13): Permission denied`.
- [Observed] The failing storage definition used `access-mode: ReadOnly`.
- [Observed] A later storage definition used `access-mode: ReadWrite`, after which the app reached `Succeeded` and `Running`.
- [Correlated] The access-mode transition and recovery occurred in sequence in the retained run.
- [Not Proven] The retained evidence does not include a complete configuration diff or prove an access-mode conflict, credential behavior, or CIFS permission semantics.

### Observed Evidence (Live Azure Test — CLI-only reproduction; no Portal captures yet)

**Environment:** `rg-aca-lab-test7` / `cae-lab7`, `koreacentral`, Consumption plan.
**App:** `ca-vol-perm`, Storage Account: `stlabtest7`, Share: `labshare7`.

[Observed] Azure Files mount with `access-mode: ReadOnly` (`readonlymount` storage definition) caused repeated container terminations. Log Analytics `ContainerAppSystemLogs_CL` returned 10 events:
```text
Container 'ca-vol-perm' was terminated with exit code '1' and reason 'VolumeMountFailure'.
StdErr = mount error(13): Permission denied
Refer to the mount.cifs(8) manual page (e.g. man mount.cifs) and kernel log messages (dmesg)
```

[Observed] `StatusCode = 32` — CIFS exit code 32 is an authentication/permission error at the OS kernel CIFS layer. The container could not complete the `mount.cifs` call due to access mode conflict.

[Observed] After switching to `access-mode: ReadWrite` (`readwritemount` storage definition), the app returned `provisioningState: Succeeded` and `runningStatus: Running`.

[Inferred] The permission denial occurs at CIFS mount time when the storage definition's `accessMode` does not match what the CIFS server allows for the given credentials. `ReadOnly` access combined with certain share configurations triggers `EACCES (13)` from the kernel's CIFS implementation.

[Inferred] The fix is to use `ReadWrite` access mode, or if ReadOnly is required, ensure the Azure Files share-level permissions explicitly allow the storage account identity to mount read-only via CIFS.

Environment: `rg-aca-lab-test7`, `koreacentral`, Consumption plan, Standard LRS (`stlabtest7`).

!!! note "Editorial correction"
    The historical observations above are preserved as recorded. Neither exit code 32 nor the forward ReadOnly-to-ReadWrite recovery proves an access-mode conflict, credential behavior, or CIFS permission semantics. The retained run lacks a complete configuration diff and a single-variable revert control.

## 13. Solution

As a proposed operational response, compare the complete storage definitions, credentials, access mode, and mount options before changing one input at a time and checking whether the mount error disappears. The retained forward recovery did not verify ReadWrite as the uniquely effective remediation.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

[Inferred] For this run, the permission-denied mount failure accompanied a ReadOnly storage definition and recovery accompanied ReadWrite. Treat access mode as a hypothesis to test, not a deterministic diagnosis, until credentials and other mount inputs are controlled.

## 16. Support Takeaway

When escalating or handing off, report the observed access modes, mount error, and revision states separately from the inferred cause. Collect a complete before-and-after storage-definition diff, and state that no single-variable revert control is preserved for this run.

## Clean Up

Keep the working `mountOptions` if they are required, or restore the original known-good volume definition after the experiment.

```bash
az containerapp update \
    --name "$APP_NAME" \
    --resource-group "$RG" \
    --yaml app.yaml \
    --output table
```

| Command/Parameter | Purpose |
|---| --- |
| `az containerapp update` | Applies the operator-supplied `app.yaml` to `"$APP_NAME"`, restoring the known-good volume definition saved before the permission test. |
| `--name` | Applies the permission-restoring configuration to `"$APP_NAME"` after evidence collection. |
| `--resource-group` | Locates the volume test workload inside `"$RG"` for cleanup. |
| `--yaml` | Supplies `app.yaml`, which the operator must prepare from the known-good volume definition saved before the experiment; this lab does not include that manifest. |
| `--output` | Renders the **Clean Up** result as `table`, a human-readable table for the operator's side-by-side check. |

## Related Playbook

- [Volume Permission Denied](../playbooks/storage-and-volumes/volume-permission-denied.md)

## Page Flow

<!-- diagram-id: volume-permission-denied-page-flow -->
```mermaid
flowchart TD
    TRIGGER["Apply incompatible Azure Files access or mount options"] --> MOUNT["Revision attempts to mount the share"]
    MOUNT --> FAILURE["VolumeMountFailure and mount error(13): Permission denied"]
    FAILURE --> BLOCKED["Container cannot reach the application write step"]
    BLOCKED --> FIX["Correct the tested access mode or mount options"]
    FIX --> RECOVER["Next revision mounts the same share successfully"]
    RECOVER --> WRITE["Application can proceed to its write operation"]
```

The failing run stops at the mount operation, before any application write occurs. The recovery separates successful mounting from later write authorization and does not generalize this access-mode failure to every Azure Files write problem.

## See Also

- [Azure Files Mount Failure Lab](azure-files-mount-failure.md)
- [EmptyDir Disk Full Lab](emptydir-disk-full.md)
- [Azure Files Mount Failure](../playbooks/storage-and-volumes/azure-files-mount-failure.md)

## Sources

- [Mount Azure Files in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/storage-mounts-azure-files)
- [Use mountOptions settings in Azure Files](https://learn.microsoft.com/en-us/troubleshoot/azure/azure-kubernetes/storage/mountoptions-settings-azure-files)
- [Troubleshoot storage mount failures in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/troubleshoot-storage-mount-failures)
