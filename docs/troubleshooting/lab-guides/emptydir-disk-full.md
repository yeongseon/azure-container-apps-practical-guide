---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/storage-mounts
  diagrams:
    - id: emptydir-disk-full-page-flow
      type: flowchart
      source: self-generated
      justification: Synthesized from the page structure and Microsoft Learn sources listed in this document.
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/storage-mounts
    - id: emptydir-disk-full-flow
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/storage-mounts
        - https://learn.microsoft.com/en-us/azure/container-apps/troubleshoot-storage-mount-failures
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: reproduced
    tested_date: 2026-05-01
    az_cli_version: 2.70.0
    notes: ENOSPC observed after the process reported 14,500 MB written; filesystem capacity and recovery were not measured
  core_claims:
    - claim: Azure Container Apps supports `EmptyDir` volumes for temporary storage.
      source: https://learn.microsoft.com/en-us/azure/container-apps/storage-mounts
      verified: false
    - claim: Ephemeral storage settings can be defined in the container resources section of a Container Apps revision template.
      source: https://learn.microsoft.com/en-us/azure/container-apps/storage-mounts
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
# EmptyDir Disk Full Lab



## Lab Metadata

| Field | Value |
|---| --- |
| Difficulty | Intermediate |
| Duration | 30-40 min |
| Tier | Inline guide only |
| Category | Storage and Volumes |

!!! note "Evidence depth"
    This page preserves CLI observations from a live Azure run, but the retained artifacts support only the evidence levels stated below and do not fully reproduce the titled causal scenario.

## 1. Question

What does the retained `ENOSPC` observation establish about this workload's temporary-storage use, and what additional measurement would be required to test the proposed exhaustion explanation?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




If unbounded scratch output exhausts the replica's available temporary storage, filesystem usage should approach the measured capacity before `ENOSPC`, and bounding that output should prevent the same failure when other inputs remain unchanged.

## 4. Prediction

The retained workload is expected to report `ENOSPC` after sustained writes. A controlled repeat that measures capacity and changes only scratch-output behavior would be required to test whether bounded writes prevent recurrence.

## 5. Experiment




Run the trigger steps from the runbook, capture system logs and relevant `az containerapp` output, then apply only the stated remediation before taking a second measurement.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record before-and-after CLI output, ContainerAppSystemLogs or ConsoleLogs evidence, and any metrics that show the failure changing after the fix.

## 8. Measurement

- [Observed] The active revision contains `storageType: EmptyDir` and a mounted scratch path.
- [Observed] The workload fails only after enough temporary data is generated.
- [Not Proven] The retained evidence does not include a recovery run after changing storage allocation, cleanup, or scratch-output behavior.
- [Inferred] The issue is temporary-storage exhaustion, not Azure Files connectivity or credential failure.

## 9. Analysis

[Observed] In the retained 2026-05-01 run, the workload wrote 14,500 MB to `/tmp` before logging `ENOSPC`.

[Inferred] The measured sequence is consistent with temporary-storage exhaustion in this workload. It does not establish a Container Apps capacity limit or isolate unbounded writes as the unique cause because no storage-usage baseline, control, or corrected run is preserved. Microsoft Learn documents that total ephemeral storage depends on replica vCPU allocation; for a 0.5-vCPU replica it currently lists 2 GiB.

## 10. Conclusion

[Inconclusive] The retained run proves that this process encountered `ENOSPC` after reporting 14,500 MB written. It does not prove why the measured amount differs from the documented allocation, that the `EmptyDir` alone reached its limit, or that any proposed remediation restores service.

## 11. Falsification

[Not Proven] No corrective or revert run is preserved. A discriminating test would first measure filesystem capacity and usage, then repeat the same workload with only one control changed, such as bounded scratch output. If `ENOSPC` persisted at the same usage despite that control, the proposed explanation would be falsified.

## 12. Evidence

- [Observed] The active revision contains `storageType: EmptyDir` and a mounted scratch path.
- [Observed] The process reported 14,500 MB written before logging `ENOSPC`.
- [Not Proven] Filesystem capacity and usage were not measured, so the retained run does not establish which storage scope or allocation was exhausted.
- [Not Proven] No recovery run tested reduced scratch output, cleanup, or any storage-related configuration change.
- [Inconclusive] The retained evidence does not establish a unique cause or a verified remedy.

## 13. Solution

Bound temporary writes, rotate or remove scratch files, and verify filesystem usage before and after the change. The repository does not preserve a run proving that an `ephemeralStorage` change resolved this scenario.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

[Observed] This workload logged `ENOSPC` after reporting 14,500 MB written. Treat the cause and remediation as inconclusive until filesystem capacity, competing storage use, and a controlled recovery run are captured.

## 16. Support Takeaway

When escalating or handing off, report the measured write total and `ENOSPC` separately from any capacity-limit inference. Collect filesystem usage, replica resources, and logs from the failing revision, and state that this retained evidence has no corrected or revert run.

## Expected Evidence

### Observed Evidence (Live Azure Test — CLI-only reproduction; no Portal captures yet)

**Environment:** `rg-aca-lab-test6` / `cae-lab6`, `koreacentral`, Consumption plan.
**App:** `ca-emptydir-full` (python:3.11-slim, 0.5 vCPU / 1 Gi), writing 100 MB files to `/tmp`.

[Measured] Disk full triggered at **14,500 MB** written (145 × 100 MB files).

[Observed] Log Analytics query returned:
```
Log_s: "Written 14500MB"
Log_s: "DISK_FULL at 14500MB: [Errno 28] No space left on device"
```

[Observed] Container continued writing until `OSError: [Errno 28] No space left on device` — process caught the exception and logged the exact failure point.

[Inferred] Consumption plan ephemeral storage limit is ~14–15 GB per replica. Writing unbounded temp files exhausts this silently until `ENOSPC`. The process does not crash immediately — it depends on error handling in application code.

**Fix:** Add ephemeral storage limits to the container spec (`--ephemeral-storage`) and implement log rotation / temp file cleanup in application code.

!!! note "Editorial correction"
    The historical block above is preserved as recorded, but its capacity and remedy statements are not verified. The retained run observed `ENOSPC` after the process reported 14,500 MB written; it did not measure filesystem capacity or a recovery. Current Microsoft Learn documentation lists 2 GiB of total ephemeral storage for a replica allocated 0.5 vCPU, so the retained `~14-15 GB per replica` interpretation is unsupported, and neither the claimed `--ephemeral-storage` remedy nor cleanup was tested in this run.

## Clean Up

Remove the lab-only `EmptyDir` mount or restore the original scratch configuration after the experiment.

```bash
az containerapp update \
    --name "$APP_NAME" \
    --resource-group "$RG" \
    --yaml app.yaml \
    --output table
```

| Command/Parameter | Purpose |
|---| --- |
| `az containerapp update` | Applies the operator-supplied `app.yaml` to `"$APP_NAME"`, restoring the known-good Container App definition selected before the disk-filling experiment. |
| `--name` | Selects `"$APP_NAME"` so cleanup removes the temporary-volume pressure from the tested workload. |
| `--resource-group` | Applies the storage cleanup to the app instance hosted in `"$RG"`. |
| `--yaml` | Supplies `app.yaml`, which the operator must prepare from the known-good Container App definition saved before the experiment; this lab does not include that manifest. |
| `--output` | Renders the **Clean Up** result as `table`, a human-readable table for the operator's side-by-side check. |

## Related Playbook

- [EmptyDir Disk Full](../playbooks/storage-and-volumes/emptydir-disk-full.md)

## Page Flow

<!-- diagram-id: emptydir-disk-full-page-flow -->
```mermaid
flowchart TD
    BASELINE["Record the healthy baseline"] --> TRIGGER["Fill the ephemeral EmptyDir volume"]
    TRIGGER --> OBSERVE["Collect write errors and storage evidence"]
    OBSERVE --> FIX["Remove stale files and bound temporary writes"]
    FIX --> VERIFY["Repeat the write test"]
    VERIFY --> FALSIFY["Reapply only the trigger to test the hypothesis"]
```

This flow is the lab procedure, not a claim that every storage write failure is caused by a full EmptyDir volume. The evidence and falsification steps determine whether that explanation fits this run.

## See Also

- [Azure Files Mount Failure Lab](azure-files-mount-failure.md)
- [Volume Permission Denied Lab](volume-permission-denied.md)
- [CrashLoop OOM and Resource Pressure](../playbooks/scaling-and-runtime/crashloop-oom-and-resource-pressure.md)

## Sources

- [Use storage mounts in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/storage-mounts)
- [Troubleshoot storage mount failures in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/troubleshoot-storage-mount-failures)
