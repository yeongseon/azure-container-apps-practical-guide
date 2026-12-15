---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/containers#container-registries
    - type: self-generated
      url: https://docs.docker.com/docker-hub/usage/pulls/
      justification: Docker's official pull-usage documentation defines the anonymous Docker Hub quota interpreted from the retained response headers.
  diagrams:
    - id: docker-hub-rate-limit-lab-flow
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/containers#container-registries
        - https://learn.microsoft.com/en-us/azure/container-apps/troubleshoot-container-start-failures
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: inconclusive
    tested_date: 2026-05-01
    az_cli_version: 2.70.0
    notes: 'ratelimit-limit: 100;w=21600, ratelimit-remaining: 99;w=21600 from registry-1.docker.io'
  core_claims:
    - claim: Azure Container Apps supports registry credentials for container image pulls.
      source: https://learn.microsoft.com/en-us/azure/container-apps/containers#container-registries
      verified: false
    - claim: Image-pull configuration is a common factor in container start troubleshooting.
      source: https://learn.microsoft.com/en-us/azure/container-apps/troubleshoot-container-start-failures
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
# Docker Hub Rate Limit Lab

Inspect a public-registry rate-limit response and define the evidence needed to determine whether authenticated pulls or a controlled registry source remove an observed Container Apps image-pull failure.

## Lab Metadata

| Field | Value |
|---|---|
| Difficulty | Beginner |
| Duration | 15-25 minutes |
| Tier | Inline guide only |
| Category | Registry and Image |

<!-- diagram-id: docker-hub-rate-limit-lab-flow -->
```mermaid
flowchart TD
    accTitle: Test recovery from a Docker Hub rate-limit response
    accDescr: Capture the registry response for an anonymous Docker Hub image pull, change the pull path to authenticated Docker Hub or a controlled registry, and verify a new revision.

    DEPLOY[Deploy a revision from Docker Hub]
    PULLS[Generate controlled image-pull attempts]
    EVIDENCE[Capture the registry response<br/>and Container Apps system logs]
    REMEDIATE[Configure Docker Hub credentials<br/>or mirror the image to ACR]
    RETRY[Create a new revision<br/>with the corrected source]
    VERIFY[Verify image pull and startup]

    DEPLOY --> PULLS
    PULLS --> EVIDENCE
    EVIDENCE --> REMEDIATE
    REMEDIATE --> RETRY
    RETRY --> VERIFY
```

*Figure: A registry rate-limit response is the required evidence before the lab changes authentication or image source and retries the deployment.*

!!! note "Evidence depth"
    This page preserves CLI observations from a live Azure run, but the retained artifacts support only the evidence levels stated below and do not fully reproduce the titled causal scenario. It does not yet include dedicated `labs/docker-hub-rate-limit/` infrastructure, `trigger.sh` / `verify.sh`, or reader-facing Azure Portal captures under `docs/assets/troubleshooting/docker-hub-rate-limit/`.

## 1. Question

Does docker hub rate limit reproduce when the documented trigger condition is present, and does applying the documented resolution fully restore service?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




If an anonymous Docker Hub quota is exhausted, a Container Apps image pull should be blocked. A failing revision log plus a controlled authenticated retry would be required to attribute recovery to the registry change.

## 4. Prediction

The expected behavior is that the failure symptom appears when the trigger condition is present and that correcting the configuration resolves it within one revision deployment cycle. The retained run does not prove that complete sequence.

## 5. Experiment




Run the trigger steps from the runbook, capture system logs and relevant `az containerapp` output, then apply only the stated remediation before taking a second measurement.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record before-and-after CLI output, ContainerAppSystemLogs or ConsoleLogs evidence, and any metrics that show the failure changing after the fix.

## 8. Measurement

- [Measured] The 2026-05-01 HTTP response reported an anonymous quota window of 100 pulls per 21,600 seconds and 99 pulls remaining.
- [Observed] The retained run says `ca-dockerhub-rate` deployed successfully from `alpine:latest`; it contains no failing revision or Container Apps system-log entry.
- [Not Proven] No preserved before-and-after registry configuration shows that authentication was applied.
- [Not Proven] Because quota exhaustion and a corrected retry were not captured, this run does not determine whether a Container Apps failure was caused or fixed by Docker Hub rate limiting.

## 9. Analysis

The HTTP headers show that an anonymous Docker Hub quota applied to the request and still had quota remaining. The Container App then deployed successfully. No exhausted-quota response, image-pull failure log, registry-configuration comparison, or successful authenticated retry is preserved. The lab therefore documents the rate-limit mechanism, but its app-level causal outcome is **inconclusive**.

## 10. Conclusion

[Observed] Anonymous quota headers were present and the app deployment succeeded. [Not Proven] This run did not reproduce quota exhaustion, a Container Apps image-pull failure, or recovery after authentication; it cannot assign a root cause to an app failure.

## 11. Falsification

[Not Proven] No falsification cycle is preserved. A discriminating control would first capture an exhausted-quota response and the matching failing revision log, then retry the same image and app with only registry authentication changed. Continued failure after authentication, or success while the anonymous quota remains exhausted without that change, would falsify the authentication-only explanation.

## 12. Evidence

- [Observed] Run date: 2026-05-01; environment: `rg-aca-lab-test6` / `cae-lab6`; app: `ca-dockerhub-rate`.
- [Measured] Docker Hub returned `ratelimit-limit: 100;w=21600` and `ratelimit-remaining: 99;w=21600` for the anonymous request.
- [Observed] The app deployed successfully from Docker Hub in the retained run.
- [Not Proven] The capture contains no exhausted quota, Container Apps pull failure, authenticated configuration, or post-change recovery.

### Observed Evidence (Live Azure Test — 2026-05-01 — CLI-only observations; no Portal captures yet)

```text
# Rate limit headers from Docker Hub (anonymous pull)
curl -s -I https://registry-1.docker.io/v2/
→ ratelimit-limit: 100;w=21600
   ratelimit-remaining: 99;w=21600
   docker-ratelimit-source: 121.190.225.37
```

- `[Measured]` Docker Hub rate limit: **100 pulls per 6 hours** per source IP.
- `[Observed]` `ratelimit-remaining: 99` confirms anonymous pull quota is active and depleting.
- `[Observed]` Docker Hub reported source IP `121.190.225.37`; the retained evidence does not independently map it to the Container Apps environment.
- `[Not Proven]` This run does not show multiple apps sharing that source IP or exhausting its quota.
- Microsoft Learn documents that Azure Container Apps supports registry credentials for image pulls. [Not Proven] The retained run does not show `az containerapp registry set` being applied or resolving a failure.

## 13. Solution

The proposed remediation is to apply the Runbook change, then verify whether the corrected Container Apps resource reaches a healthy state and the original symptom no longer appears in logs or metrics.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

This run observed an active anonymous Docker Hub quota, but not a Container Apps failure caused by exhaustion. Diagnose an incident from the failing revision's pull logs and quota response before changing registry authentication or image source.

## 16. Support Takeaway

When escalating or handing off, preserve the exhausted-quota response, failing revision logs, image reference, source IP evidence, and before-and-after registry configuration. Quota headers with remaining pulls do not prove that rate limiting caused the incident.

## Expected Evidence

### Observed Evidence (Live Azure Test — 2026-05-01 — CLI-only observations; no Portal captures yet)

**Environment:** `rg-aca-lab-test6` / `cae-lab6`, `koreacentral`, Consumption plan.
**App:** `ca-dockerhub-rate`, image: `alpine:latest` from Docker Hub.

[Observed] Docker Hub rate limit headers (anonymous pull from shared egress IP `121.190.225.37`):
`ratelimit-limit: 100;w=21600` / `ratelimit-remaining: 100;w=21600` — 100 pulls per 6-hour window for anonymous egress IP.

[Observed] App deployed successfully using `alpine:latest` from Docker Hub (anonymous pull).

[Not Proven] This run did not observe multiple environments sharing the reported source IP, quota exhaustion, or `ImagePullBackOff` / `ErrImagePull` in Container Apps.

**Proposed fix:** `az containerapp registry set --server index.docker.io --username <user> --password <token>` configures authenticated registry access. Its effect was not captured in this run.

**Proposed alternative:** Mirror the image to ACR with `az acr import --source docker.io/library/alpine:latest --image alpine:latest`. This path was not captured in this run.

## Clean Up

If this app should not continue using Docker Hub directly, repoint it to the standard registry source.

```bash
az containerapp update \
    --name "$APP_NAME" \
    --resource-group "$RG" \
    --image "$ACR_NAME.azurecr.io/myapp:stable"
```

| Command | Why it is used |
|---|---|
| `az containerapp update ...` | Updates the existing Container App configuration without recreating the app. |

## Related Playbook

- [Docker Hub Rate Limit](../playbooks/startup-and-provisioning/docker-hub-rate-limit.md)

## See Also

- [Image Pull Failure](../playbooks/startup-and-provisioning/image-pull-failure.md)
- [Image Size Startup Delay](./image-size-startup-delay.md)
- [Multi-Arch Image Mismatch](./multi-arch-image-mismatch.md)

## Sources

- [Docker Hub pull usage and limits](https://docs.docker.com/docker-hub/usage/pulls/)
- [Container registries in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/containers#container-registries)
- [Troubleshoot container start failures in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/troubleshoot-container-start-failures)
