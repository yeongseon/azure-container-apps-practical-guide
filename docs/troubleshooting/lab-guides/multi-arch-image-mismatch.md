---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-registry/push-multi-architecture-images
  diagrams:
    - id: multi-arch-image-mismatch-lab-flow
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-registry/push-multi-architecture-images
        - https://learn.microsoft.com/en-us/azure/container-apps/containers#container-registries
        - https://learn.microsoft.com/en-us/azure/container-apps/troubleshoot-container-start-failures
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: inconclusive
    tested_date: 2026-04-29
    az_cli_version: 2.70.0
    notes: 'ARM64 digest → ContainerAppContainersInvalidCpu: image OS/Arc must be linux/amd64 but found linux/arm64'
  core_claims:
    - claim: Azure Container Registry supports publishing multi-architecture images.
      source: https://learn.microsoft.com/en-us/azure/container-registry/push-multi-architecture-images
      verified: false
    - claim: Azure Container Apps revisions use the container image reference configured for the app.
      source: https://learn.microsoft.com/en-us/azure/container-apps/containers#container-registries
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
# Multi-Arch Image Mismatch Lab

Deploy an architecture-incompatible image, then compare the API result with a separate deployment that uses a compatible AMD64 image.

## Lab Metadata

| Field | Value |
|---|---|
| Difficulty | Intermediate |
| Duration | 20-30 minutes |
| Tier | Inline guide only |
| Category | Registry and Image |

<!-- diagram-id: multi-arch-image-mismatch-lab-flow -->
```mermaid
flowchart TD
    INSPECT[Inspect the candidate image manifest] --> DEPLOY_BAD[Deploy the architecture-incompatible image]
    DEPLOY_BAD --> CAPTURE_BAD[Capture API or startup failure evidence]
    CAPTURE_BAD --> SELECT[Select a different compatible AMD64 image]
    SELECT --> DEPLOY_GOOD[Submit the comparison create request]
    DEPLOY_GOOD --> CAPTURE_GOOD[Capture the HTTP 200 create result]
```

The `multi-arch-image-mismatch-lab-flow` diagram summarizes the preserved comparison: the incompatible image was rejected, while a different AMD64 image and configuration returned HTTP 200. It does not represent a same-image manifest correction or retained revision-health proof.

!!! note "Evidence depth"
    This page preserves CLI observations from a live Azure run, but the retained artifacts support only the evidence levels stated below and do not fully reproduce the titled causal scenario. It does not yet include dedicated `labs/multi-arch-image-mismatch/` infrastructure, `trigger.sh` / `verify.sh`, or reader-facing Azure Portal captures under `docs/assets/troubleshooting/multi-arch-image-mismatch/`.

## 1. Question

Does multi arch image mismatch reproduce when the documented trigger condition is present, and does applying the documented resolution fully restore service?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




An ARM64-only image should be rejected because Azure Container Apps requires a Linux AMD64 image. A same-image manifest correction and revert-and-retest cycle would be needed to isolate manifest architecture as the controlling variable for recovery.

## 4. Prediction

The expected behavior is that the failure symptom appears when the trigger condition is present and that correcting the configuration resolves it within one revision deployment cycle. The retained run does not prove that complete sequence.

## 5. Experiment




Run the trigger steps from the runbook, capture system logs and relevant `az containerapp` output, then apply only the stated remediation before taking a second measurement.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record before-and-after CLI output, ContainerAppSystemLogs or ConsoleLogs evidence, and any metrics that show the failure changing after the fix.

## 8. Measurement

- [Observed] On 2026-04-29, creating `ca-arch-lab` with `arm64v8/alpine` was rejected with `no child with platform linux/amd64 found in manifest list`.
- [Observed] A later create request using a different AMD64 image returned HTTP 200.
- [Inferred] The rejection message identifies the missing Linux AMD64 image variant as the reason the first request failed.
- [Not Proven] Because the image repository and application content also changed, the successful request is not a controlled test of a corrected manifest for the same image.

## 9. Analysis

The API rejection explicitly identifies the absence of a Linux AMD64 child manifest, and Microsoft Learn documents Linux AMD64 as the supported Container Apps image architecture. This supports the failure reason for the ARM64 image. The successful request used a different image repository and omitted the first command override, so the recovery comparison contains confounding changes and does not isolate a manifest-only correction.

## 10. Conclusion

[Observed] The ARM64-only image request was rejected for lacking a Linux AMD64 manifest. [Inferred] Architecture incompatibility explains that rejection. [Not Proven] The retained run does not prove that correcting only the original image's manifest restores the app, because the successful request used a different image and configuration.

## 11. Falsification

[Not Proven] No same-image revert-and-retest cycle is preserved. A discriminating control would publish ARM64-only and Linux AMD64 variants of the same application under controlled tags, keep every Container Apps setting fixed, and alternate only the image manifest. Acceptance of the ARM64-only tag or rejection of the Linux AMD64 tag for the same architecture reason would falsify the architecture-only explanation.

## 12. Evidence

- [Observed] Run date: 2026-04-29; environment: `rg-aca-lab-test4` / `cae-lab4`; app: `ca-arch-lab`.
- [Observed] `arm64v8/alpine` was rejected because no Linux AMD64 child was found in its manifest list.
- [Observed] `mcr.microsoft.com/azuredocs/containerapps-helloworld:latest` was accepted with HTTP 200.
- [Not Proven] The run did not inspect and repair one image's manifest while holding the command and application content constant.

### Observed Evidence (Live Azure Test — CLI-only observations; no Portal captures yet)

```text
# ARM64 image (arm64v8/alpine) → rejected with platform error
az containerapp create --name ca-arch-lab --resource-group rg-aca-lab-test4 \
  --environment cae-lab4 --image arm64v8/alpine \
  --command '["sleep","3600"]' --cpu 0.25 --memory 0.5Gi
→ ERROR: (ContainerAppContainersInvalidCpu)
  no child with platform linux/amd64 found in manifest list for arm64v8/alpine

# AMD64 image → accepted
az containerapp create --name ca-arch-lab --resource-group rg-aca-lab-test4 \
  --environment cae-lab4 \
  --image mcr.microsoft.com/azuredocs/containerapps-helloworld:latest \
  --cpu 0.25 --memory 0.5Gi
→ Container app created. HTTP 200.
```

| Command | Why it is used |
|---|---|
| `az containerapp create --name ...` | Creates the Container App with the documented image, ingress, scale, and environment settings. |

- `[Observed]` `arm64v8/alpine` rejected: `no child with platform linux/amd64 found in manifest list`.
- [Observed] The separate AMD64 image and configuration create request returned HTTP 200; no revision-health result was retained.
- Microsoft Learn documents that Azure Container Apps requires Linux AMD64 container images. [Observed] This ARM64-only image was rejected by the create request; the capture does not establish the internal processing stage at which validation occurred.

## 13. Solution

The proposed remediation is to apply the Runbook change, then verify whether the corrected Container Apps resource reaches a healthy state and the original symptom no longer appears in logs or metrics.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

The retained run directly demonstrates rejection of an image without a Linux AMD64 manifest. It does not validate a deterministic manifest-only fix, so verify the candidate image manifest and retest the same application before assigning architecture as the sole incident cause.

## 16. Support Takeaway

When escalating or handing off, preserve the exact image digest, manifest platforms, API error, command override, and app configuration. A successful deployment of an unrelated AMD64 image confirms platform compatibility, not recovery of the original application.

## Clean Up

Leave the app on the verified Linux AMD64 image reference.

```bash
az containerapp update \
    --name "$APP_NAME" \
    --resource-group "$RG" \
    --image "$ACR_NAME.azurecr.io/myapp:multiarch"
```

| Command | Why it is used |
|---|---|
| `az containerapp update ...` | Updates the existing Container App configuration without recreating the app. |

## Related Playbook

- [Multi-Arch Image Mismatch](../playbooks/startup-and-provisioning/multi-arch-image-mismatch.md)

## See Also

- [Image Pull Failure](../playbooks/startup-and-provisioning/image-pull-failure.md)
- [Docker Hub Rate Limit](./docker-hub-rate-limit.md)
- [Image Size Startup Delay](./image-size-startup-delay.md)

## Sources

- [Push multi-architecture images to Azure Container Registry](https://learn.microsoft.com/en-us/azure/container-registry/push-multi-architecture-images)
- [Container registries in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/containers#container-registries)
- [Troubleshoot container start failures in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/troubleshoot-container-start-failures)
