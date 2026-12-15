---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect
  diagrams:
    - id: github-actions-oidc-failure-page-flow
      type: flowchart
      source: self-generated
      justification: Synthesized from the page structure and Microsoft Learn sources listed in this document.
      based_on:
        - https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect
    - id: github-actions-oidc-failure-lab
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect
        - https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: inconclusive
    tested_date: 2026-05-01
    az_cli_version: 2.70.0
    notes: before/after federated credential subjects were preserved; AADSTS70021, successful Azure sign-in, and a reversal control were not captured
  core_claims:
    - claim: GitHub Actions OIDC to Azure depends on a matching federated identity credential.
      source: https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect
      verified: false
    - claim: Workload identity federation compares incoming token claims with the configured federated identity credential.
      source: https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation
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
# GitHub Actions OIDC Failure Lab



## Lab Metadata

| Field | Value |
|---|---|
| Difficulty | Intermediate |
| Duration | 25-35 min |
| Tier | Inline guide only |
| Category | Deployment and CI/CD |

!!! note "Evidence depth"
    This page preserves CLI observations from a live Azure run, but the retained artifacts support only the evidence levels stated below and do not fully reproduce the titled causal scenario.

## 1. Question

Does a federated credential subject for `wrong-branch` cause the `main` workflow's token exchange to be rejected, and does replacing it with the matching subject restore sign-in?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




A federated credential subject that does not match the `main` workflow token should cause the token exchange to be rejected; the exact error code was not preserved in this run. Replacing only that credential with the exact matching subject is the proposed remediation, but restored sign-in was not preserved.

## 4. Prediction

If subject mismatch is the controlling variable, the same workflow should have its token exchange rejected with the `wrong-branch` credential, succeed with the matching `main` credential, and be rejected again when only the mismatched credential is restored. The exact rejection code must be captured rather than predicted.

## 5. Experiment




Run the trigger steps from the runbook, capture system logs and relevant `az containerapp` output, then apply only the stated remediation before taking a second measurement.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record before-and-after CLI output, ContainerAppSystemLogs or ConsoleLogs evidence, and any metrics that show the failure changing after the fix.

## 8. Measurement

- `[Not Proven]` No retained workflow log shows the first token exchange being rejected or preserves its exact error code.
- `[Observed]` The retained Entra credential listing contains a `wrong-branch` subject and later a `main` subject.
- `[Not Proven]` No retained workflow log shows Azure sign-in succeeding or reaching the Container Apps step after the change.
- `[Inferred]` The subject change is consistent with correcting a claim mismatch, but the lab does not isolate that explanation from other workflow or identity changes.

## 9. Analysis

`[Observed]` The preserved record shows the mismatched and replacement federated credential subjects. `[Documented]` Microsoft Learn requires the federated credential issuer, subject, and audience to match the external token. `[Not Proven]` The repository contains no token claims, workflow failure log, successful rerun, or reversal control for this lab, so it does not demonstrate that subject mismatch caused or corrected the claimed run outcome.

## 10. Conclusion

**Inconclusive.** The credential subject change was observed, but the claimed token-exchange rejection, its exact error code, and successful Azure sign-in were not preserved. The current evidence does not prove that subject mismatch caused the workflow failure or that replacing the credential restored the workflow.

## 11. Falsification

A discriminating control would preserve the token issuer, subject, and audience plus the Azure login result for four otherwise identical runs: mismatched credential, matching credential, mismatch restored, and matching credential restored. A successful exchange with nonmatching claims, or a rejected exchange after all three values match and propagation has completed, would falsify the proposed subject-mismatch explanation. This control was not preserved.

## 12. Evidence

- `[Not Proven]` The repository does not preserve the first workflow run, the rejected token exchange, or its exact error code.
- `[Observed]` The retained credential state records a subject for `wrong-branch` and a later subject for `main`.
- `[Not Proven]` The repository does not preserve the post-change workflow run or successful Azure sign-in.
- `[Inferred]` The subject correction is consistent with resolving a claim mismatch, but it does not exclude other identity, audience, issuer, workflow, or RBAC changes.

## 13. Solution

**Proposed remediation:** recreate the federated credential with issuer, subject, and audience values that exactly match the workflow token, allow for credential propagation, and rerun the same Azure login step. The retained run records the subject correction but not a successful exchange.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

The repository preserves a credential subject correction, not the claimed failing and succeeding workflow runs. Compare issuer, subject, and audience exactly, but require token and Azure login evidence from the same workflow before assigning cause.

## 16. Support Takeaway

When escalating or handing off, preserve the workflow trigger context, non-secret token claims, federated credential values, Azure login error, and successful rerun. Without those paired results, report subject mismatch as an inference rather than a proven root cause.

## Expected Evidence

### Observed Evidence (Live Azure Test — CLI-only observations; no Portal captures yet)

**Environment:** `rg-aca-lab-test6`, `koreacentral`.
**App Registration:** `aca-ghactions-lab6` (appId: `<app-id>`).

[Observed] Trigger state: Federated credential created with `subject: "repo:yeongseon/azure-container-apps-practical-guide:ref:refs/heads/wrong-branch"`.

[Observed] `az ad app federated-credential list --id "<app-id>"` showed `{"name": "gh-oidc-wrong", "subject": "repo:yeongseon/azure-container-apps-practical-guide:ref:refs/heads/wrong-branch"}`.

[Inferred] A `main` workflow token using `sub: repo:yeongseon/azure-container-apps-practical-guide:ref:refs/heads/main` would not match the preserved `wrong-branch` credential, so the token exchange should be rejected. The exact error code was not preserved in this run; Microsoft Learn documents that `AADSTS70021` can also occur while a federated credential is propagating, newer subject-specific failures may use `AADSTS700213`, and error codes can change as diagnostics become more granular.

[Observed] Fix applied: Deleted `gh-oidc-wrong` credential, created `gh-oidc-main` with `subject: "repo:yeongseon/azure-container-apps-practical-guide:ref:refs/heads/main"`.

[Observed] After fix: `az ad app federated-credential list` returned `{"name": "gh-oidc-main", "subject": "repo:...refs/heads/main"}` — subject now matches the GitHub Actions OIDC token for `main` branch deployments.

[Documented] A GitHub federated credential must match the token's issuer, subject, and audience. `[Not Proven]` The retained evidence does not include the workflow token, exchange result, or exact rejection code, and OIDC failures are not limited to subject mismatch.

**Proposed remediation:** Delete the incorrect federated credential and recreate it with the exact subject matching the GitHub Actions workflow context; the retained run does not demonstrate restored sign-in.

## Clean Up

```bash
az ad app federated-credential list \
    --id "$APP_REGISTRATION_ID"
```

| Command/Parameter | Purpose |
|---|---|
| `az ad app federated-credential list` | Lists federated credentials for Entra application `"$APP_REGISTRATION_ID"` to compare its subject with the failing GitHub token. |
| `--id` | In `az ad app federated-credential list`, selects the Entra application whose federated credentials are under review as `"$APP_REGISTRATION_ID"` for **Clean Up** in the `github-actions-oidc-failure` lab. |

## Related Playbook

- [GitHub Actions OIDC Failure](../playbooks/deployment-and-cicd/github-actions-oidc-failure.md)

## Page Flow

<!-- diagram-id: github-actions-oidc-failure-page-flow -->
```mermaid
flowchart TD
    BASELINE["Record the working federated credential"] --> TRIGGER["Introduce the subject mismatch"]
    TRIGGER --> RUN["Run the GitHub Actions login step"]
    RUN --> OBSERVE["Compare the token context with the credential subject"]
    OBSERVE --> FIX["Restore the matching federated credential"]
    FIX --> VERIFY["Rerun the same workflow"]
    VERIFY --> FALSIFY["Reintroduce only the mismatch to test causality"]
```

The flow tests one credential-subject mismatch. It does not classify every GitHub Actions authentication failure as an OIDC subject mismatch.

## See Also

- [Managed Identity Key Vault Failure Lab](managed-identity-key-vault-failure.md)
- [Managed Identity Authentication Failure](../playbooks/identity-and-configuration/managed-identity-auth-failure.md)

## Sources

- [Use GitHub Actions to connect to Azure](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect)
- [Workload identity federation](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation)
- [Workload identity federation considerations](https://learn.microsoft.com/en-us/entra/workload-id/workload-identity-federation-considerations)
- [Microsoft Entra authentication and authorization error codes](https://learn.microsoft.com/en-us/entra/identity-platform/reference-error-codes)
- [Authentication with GitHub](https://learn.microsoft.com/en-us/azure/container-apps/authentication-github)
