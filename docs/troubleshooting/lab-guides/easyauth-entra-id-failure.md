---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/authentication
  diagrams:
    - id: easyauth-entra-id-failure-lab-diagram
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/authentication
        - https://learn.microsoft.com/en-us/azure/container-apps/authentication-entra
        - https://learn.microsoft.com/en-us/troubleshoot/azure/entra/entra-id/app-integration/error-code-AADSTS50011-redirect-uri-mismatch
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: inconclusive
    tested_date: 2026-04-29
    az_cli_version: 2.70.0
    notes: HTTP 401 and before/after redirect URI values were preserved; AADSTS50011, successful sign-in, and a reversal control were not captured
  core_claims:
    - claim: Azure Container Apps can use built-in auth with Microsoft Entra ID.
      source: https://learn.microsoft.com/en-us/azure/container-apps/authentication-entra
      verified: false
    - claim: AADSTS50011 indicates a redirect URI or reply URL mismatch.
      source: https://learn.microsoft.com/en-us/troubleshoot/azure/entra/entra-id/app-integration/error-code-AADSTS50011-redirect-uri-mismatch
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
# EasyAuth Entra ID Failure Lab

Trigger an Entra ID redirect URI mismatch for Container Apps built-in auth, then fix the callback alignment and validate successful sign-in.

## Lab Metadata

| Field | Value |
|---|---|
| Difficulty | Intermediate |
| Duration | 30-45 min |
| Tier | Inline guide only |
| Category | Platform Features |

<!-- diagram-id: easyauth-entra-id-failure-lab-diagram -->
```mermaid
flowchart TD
    accTitle: Trace an Entra redirect URI mismatch
    accDescr: Follow the browser from the protected app through Container Apps authentication to Microsoft Entra ID, then compare the requested callback with the registered URI before retrying sign-in.

    USER[Browser]
    AUTH[Container Apps authentication]
    ENTRA[Microsoft Entra ID]
    REGISTRATION[Entra app registration<br/>redirect URI list]
    ERROR[AADSTS50011<br/>redirect URI mismatch]
    FIX[Register the exact app URL plus<br/>/.auth/login/aad/callback]

    USER ==>|Request protected app| AUTH
    AUTH ==>|Authorization request<br/>with redirect URI| ENTRA
    REGISTRATION -.->|Allowed callback list| ENTRA
    ENTRA ==>|Mismatch response| ERROR
    ERROR --> FIX
    FIX -.-> REGISTRATION
    USER ==>|Retry protected app| AUTH
    ENTRA ==>|Authorization response<br/>to corrected callback| AUTH
    AUTH ==>|Authenticated app response| USER
```

*Figure: The redirect URI is compared by Microsoft Entra ID; the corrected authorization response returns to Container Apps authentication before the app response reaches the browser.*

!!! note "Evidence depth"
    This lab was reproduced with Azure CLI commands and live Azure observations, but it does not yet include dedicated `labs/easyauth-entra-id-failure/` infrastructure, `trigger.sh` / `verify.sh`, or reader-facing Azure Portal captures under `docs/assets/troubleshooting/easyauth-entra-id-failure/`. Treat this page as a CLI-validated troubleshooting exercise until a future evidence-pack PR adds IaC, verified Portal PNGs, and a capture brief.

## 1. Question

Does replacing the documented Container Apps authentication callback with the preserved wrong redirect URI produce `AADSTS50011`, and does restoring the callback produce a successful sign-in?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




Replacing the registered callback with `/wrong-callback` will cause Microsoft Entra ID to reject the Container Apps sign-in redirect with `AADSTS50011`; restoring `/.auth/login/aad/callback` will allow sign-in to complete.

## 4. Prediction

If redirect mismatch is the controlling variable, the same browser sign-in will show `AADSTS50011` with `/wrong-callback`, succeed with the documented callback, and fail again when only the wrong callback is restored.

## 5. Experiment




Run the trigger steps from the runbook, capture system logs and relevant `az containerapp` output, then apply only the stated remediation before taking a second measurement.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record before-and-after CLI output, ContainerAppSystemLogs or ConsoleLogs evidence, and any metrics that show the failure changing after the fix.

## 8. Measurement

- Screenshot or textual capture of the `AADSTS50011` error.
- `az containerapp auth show` output that identifies the provider configuration.
- Before-and-after redirect URI values in the Entra app registration.

## 9. Analysis

`[Observed]` The retained CLI output shows built-in authentication returning an unauthenticated `401` and shows the app registration changed from `/wrong-callback` to the documented callback. `[Documented]` Microsoft Learn identifies `/.auth/login/aad/callback` as the Container Apps redirect URI and `AADSTS50011` as a redirect mismatch. `[Not Proven]` The lab preserves neither the browser error nor a successful post-fix sign-in, so the documented mechanism was not observed in this run.

## 10. Conclusion

**Inconclusive.** The configuration changes were observed, but the claimed `AADSTS50011` failure and successful recovery were not preserved. The current record cannot establish that the redirect mismatch caused a sign-in failure in this run or that restoring the callback fixed it.

## 11. Falsification

A discriminating control would run the same browser sign-in with `/wrong-callback`, with the documented callback, after restoring `/wrong-callback`, and after a second correction while holding the app and authentication configuration constant. A successful sign-in with the wrong callback, or `AADSTS50011` with the exact registered callback, would falsify the proposed explanation. No such browser control was preserved.

## 12. Evidence

- Screenshot or textual capture of the `AADSTS50011` error.
- `az containerapp auth show` output that identifies the provider configuration.
- Before-and-after redirect URI values in the Entra app registration.

### Observed Evidence (Live Azure Test — CLI-only reproduction; no Portal captures yet)

```text
# EasyAuth enabled — unauthenticated access returns 401
curl -si https://<container-app-fqdn>/
→ HTTP/2 401
→ www-authenticate: Bearer realm="<container-app-fqdn>"
     authorization_uri="https://login.windows.net/<tenant-id>/oauth2/authorize"
     resource_id="<app-id>"
→ x-ms-middleware-request-id: 42966e8e-22db-420d-8d30-a67080ab6548

# Trigger: set wrong redirect URI in Entra app registration
az ad app update --id <app-id> \
  --web-redirect-uris "https://<container-app-fqdn>/wrong-callback"

az ad app show --id <app-id> --query "web.redirectUris"
→ ["https://<container-app-fqdn>/wrong-callback"]

# AADSTS50011 occurs in browser OAuth flow when redirect_uri does not match
# (Cannot be captured via CLI — requires browser-based OAuth code flow)

# Fix: restore correct redirect URI
az ad app update --id <app-id> \
  --web-redirect-uris "https://<container-app-fqdn>/.auth/login/aad/callback"

az ad app show --id <app-id> --query "web.redirectUris"
→ ["https://<container-app-fqdn>/.auth/login/aad/callback"]
```

| Command | Why it is used |
|---|---|
| `az ad app update ...` | Creates or inspects Microsoft Entra application registration settings. |

- `[Observed]` HTTP **401** + `www-authenticate: Bearer realm="..."` — EasyAuth blocks unauthenticated access.
- `[Observed]` Wrong redirect URI set: `.../wrong-callback` in app registration.
- `[Not Proven via CLI]` AADSTS50011 error — only observable in a browser OAuth flow when Entra rejects the wrong `redirect_uri`.
- `[Observed]` After fix: redirect URI updated to `/.auth/login/aad/callback`.
- `[Documented]` The Container Apps Microsoft Entra configuration uses `<APP_URL>/.auth/login/aad/callback`; Microsoft Learn documents `AADSTS50011` for a redirect URI mismatch.
- `[Not Proven]` The retained run does not show the browser error or a successful sign-in after the callback was restored.

Environment: `koreacentral`, rg-aca-lab-test5, App ID `<app-id>`.

## 13. Solution

Apply the remediation in the Runbook section for this lab, then verify the corrected Container Apps resource reaches a healthy state and the original symptom no longer appears in logs or metrics.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

The repository preserves the redirect URI changes, not a reproduced authentication failure or recovery. Compare the requested and registered callbacks, but require browser evidence from the same sign-in flow before attributing the incident to redirect mismatch.

## 16. Support Takeaway

When escalating or handing off, preserve the browser error including the requested redirect URI, the registered callback list, and a successful retry after correction. Without both browser outcomes, report redirect mismatch as documented and plausible, not proven for the incident.

## Clean Up

- Remove any temporary test redirect URIs that should not remain registered.
- Reconfirm the final callback list matches only valid production or lab hosts.

## Related Playbook

- [EasyAuth Entra ID Failure](../playbooks/platform-features/easyauth-entra-id-failure.md)

## See Also

- [Bad Revision Rollout and Rollback](../playbooks/platform-features/bad-revision-rollout-and-rollback.md)
- [Multi-Region Failover Lab](./multi-region-failover.md)

## Sources

- [Authentication and authorization in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/authentication)
- [Enable Microsoft Entra authentication in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/authentication-entra)
- [Troubleshoot AADSTS50011 redirect URI mismatch](https://learn.microsoft.com/en-us/troubleshoot/azure/entra/entra-id/app-integration/error-code-AADSTS50011-redirect-uri-mismatch)
