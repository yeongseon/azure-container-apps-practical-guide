---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/custom-domains-managed-certificates
  diagrams:
    - id: custom-domain-tls-renewal-page-flow
      type: flowchart
      source: self-generated
      justification: Synthesized from the page structure and Microsoft Learn sources listed in this document.
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/custom-domains-managed-certificates
    - id: custom-domain-tls-renewal-flow
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/custom-domains-managed-certificates
        - https://learn.microsoft.com/en-us/azure/container-apps/custom-domains-certificates
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: reproduced
    tested_date: 2026-04-29
    az_cli_version: 2.70.0
    notes: 'InvalidCustomHostNameValidation: asuid TXT record required with domain verification ID'
  core_claims:
    - claim: Managed certificates continue to renew automatically only while the app keeps meeting the documented requirements.
      source: https://learn.microsoft.com/en-us/azure/container-apps/custom-domains-managed-certificates
      verified: false
    - claim: Customer-managed certificates are the fallback when managed certificate requirements are not met or supported.
      source: https://learn.microsoft.com/en-us/azure/container-apps/custom-domains-certificates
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
# Custom Domain TLS Renewal Lab

Inspect a preserved hostname-validation failure associated with a missing managed-certificate DNS prerequisite, and distinguish that observation from an untested certificate-renewal claim.

## Lab Metadata

| Field | Value |
|---|---|
| Difficulty | Intermediate |
| Duration | 20-30 min |
| Tier | Inline guide only |
| Category | Networking Advanced |

!!! note "Evidence depth"
    This lab was reproduced with Azure CLI commands and live Azure observations, but it does not yet include dedicated `labs/custom-domain-tls-renewal/` infrastructure, `trigger.sh` / `verify.sh`, or reader-facing Azure Portal captures under `docs/assets/troubleshooting/custom-domain-tls-renewal/`. Treat this page as a CLI-validated troubleshooting exercise until a future evidence-pack PR adds IaC, verified Portal PNGs, and a capture brief.

## 1. Question

Does the preserved hostname-validation failure establish that a missing `asuid` TXT record caused a managed-certificate renewal failure, or only that the record was required when adding the hostname?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




If the missing `asuid` TXT record is the cause of the captured validation failure, adding the matching record and repeating the same hostname operation should change that operation from `InvalidCustomHostNameValidation` to success. A separate renewal-state capture would be required to test renewal itself.

## 4. Prediction

The hostname-add operation should reject the domain while its required TXT record is absent and should pass after that record is restored. The retained evidence does not predict or measure a certificate-renewal cycle.

## 5. Experiment




Run the hostname-add attempt with the TXT prerequisite absent, capture the validation response and domain verification ID, then add only the matching record and repeat the same operation. The preserved run contains only the failed attempt and ID query.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record the hostname-add response, domain verification ID, DNS answer, binding state, and certificate state before and after the single DNS change. The preserved evidence records only the failed response and verification ID.

## 8. Measurement

- [Observed] On 2026-04-29, `hostname add` returned `InvalidCustomHostNameValidation` and named the missing `asuid` TXT record and expected verification ID.
- [Observed] The app's domain verification ID was retrieved separately and matched the value named by the error.
- [Not Proven] The retained evidence contains no successful post-change hostname binding, certificate state, renewal attempt, or repeated control run.

## 9. Analysis

The captured error is consistent with the documented requirement for an `asuid` TXT record during custom-domain validation. It directly supports the narrower finding that the attempted hostname addition failed because Azure could not find that record. It does not show a certificate renewal failure, a corrected run, or controls that exclude concurrent DNS or platform changes.

## 10. Conclusion

**Inconclusive for TLS renewal.** The preserved run observed a hostname-validation rejection associated with a missing TXT record, but did not observe renewal or recovery. The narrower hostname-add prerequisite is **Observed** and agrees with Microsoft Learn; renewal causality and full service restoration are **Not Proven** by this run.

## 11. Falsification

No falsification run is preserved. A discriminating control would keep the app, hostname, certificate state, and other DNS records fixed; capture the failed hostname operation with the TXT record absent; add only the matching TXT record; repeat the identical operation; then remove only that record and repeat once more. Even that control would test hostname validation, not renewal; renewal requires dated certificate-state evidence before and after an actual renewal attempt.

## 12. Evidence

- [Observed] The failed hostname-add response identified a missing `asuid` TXT record and supplied the expected verification ID.
- [Observed] A separate CLI query returned that same verification ID.
- [Not Proven] No retained artifact shows a healthy binding, DNS restoration, certificate issuance or renewal, or symptom recurrence after a controlled reversal.

### Observed Evidence (Live Azure Test — CLI-only reproduction; no Portal captures yet)

```text
# Attempt to add custom hostname without DNS TXT record
az containerapp hostname add \
  --name ca-easyauth --resource-group rg-aca-lab-test2 \
  --hostname "test.example-lab.invalid"
→ ERROR: (InvalidCustomHostNameValidation)
  A TXT record pointing from asuid.test.example-lab.invalid to
  AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
  was not found.

# Domain verification ID
az containerapp show --name ca-easyauth --resource-group rg-aca-lab-test2 \
  --query "properties.customDomainVerificationId"
→ "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"
```

| Command | Why it is used |
|---|---|
| `az containerapp hostname add ...` | Manages custom hostname bindings for ingress. |

- `[Observed]` `InvalidCustomHostNameValidation`: platform requires `asuid.<hostname>` TXT record pointing to the domain verification ID.
- `[Observed]` Domain verification ID confirmed via `az containerapp show --query "properties.customDomainVerificationId"`.
- `[Inferred]` Fix: add `asuid.<hostname>` TXT record in DNS provider, then re-run `hostname add` and bind managed certificate.

## 13. Solution

Add the documented DNS record, then repeat hostname validation and separately inspect certificate state. Do not report renewal recovery unless an actual renewal attempt and resulting certificate state are captured.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

The retained run validates the missing-TXT hostname error, not a TLS renewal failure. Check every documented managed-certificate requirement when investigating renewal, and preserve certificate state plus before-and-after DNS answers before assigning a unique cause.

## 16. Support Takeaway

When escalating or handing off, report the captured `InvalidCustomHostNameValidation` as **Observed**, the missing TXT record as the documented hostname-validation prerequisite, and renewal causality as **Not Proven** unless certificate-state and controlled recovery evidence are also available.

## Clean Up

Use a dedicated lab resource group before running this guide. Delete the resource group only if it contains lab-only resources.

```bash
az group delete \
  --name "$RG" \
  --yes \
  --no-wait
```

| Command | Why it is used |
|---|---|
| `az group delete ...` | Removes the lab app and related environment resources after testing. |

## Related Playbook

- [Custom Domain TLS Renewal](../playbooks/networking-advanced/custom-domain-tls-renewal.md)

## Page Flow

<!-- diagram-id: custom-domain-tls-renewal-page-flow -->
```mermaid
flowchart TD
    accTitle: Test managed-certificate renewal eligibility
    accDescr: Break a managed-certificate DNS prerequisite, capture the failed validation, restore the required record, and repeat validation to test recovery.

    BASELINE[Record the bound hostname,<br/>certificate state, and DNS answers]
    BREAK[Remove or alter one required<br/>DNS validation record]
    OBSERVE[Capture hostname validation<br/>and certificate evidence]
    RESTORE[Restore the documented<br/>A, CNAME, TXT, or CAA requirement]
    RETEST[Resubmit the managed-certificate<br/>configuration and recheck status]

    BASELINE --> BREAK
    BREAK --> OBSERVE
    OBSERVE --> RESTORE
    RESTORE --> RETEST
```

*Figure: The experiment changes one managed-certificate prerequisite, records the run-specific failure, and restores that same prerequisite before retesting.*

## See Also

- [Custom Domains and Certificates](../../language-guides/python/recipes/custom-domains.md)
- [Managed Certificates](../../operations/custom-domains/managed-certificates.md)
- [Bring Your Own Certificates](../../operations/custom-domains/byo-certificates.md)

## Sources

- [Custom domains and managed certificates in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/custom-domains-managed-certificates)
- [Bring your own certificates to Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/custom-domains-certificates)
