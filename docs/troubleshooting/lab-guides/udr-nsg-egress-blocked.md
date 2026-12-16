---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/user-defined-routes
  diagrams:
    - id: udr-nsg-egress-blocked-page-flow
      type: flowchart
      source: self-generated
      justification: Synthesized from the page structure and Microsoft Learn sources listed in this document.
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/user-defined-routes
    - id: udr-nsg-egress-blocked-flow
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/user-defined-routes
        - https://learn.microsoft.com/en-us/azure/container-apps/firewall-integration
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: partial
    tested_date: 2026-05-01
    az_cli_version: 2.70.0
    notes: outbound deny-443 sequence observed as HTTP 200→404→200; unique NSG causality and UDR behavior not proven
  core_claims:
    - claim: Workload profiles environments support user-defined routes.
      source: https://learn.microsoft.com/en-us/azure/container-apps/user-defined-routes
      verified: false
    - claim: Restrictive egress must preserve required Container Apps dependencies such as registry and identity endpoints.
      source: https://learn.microsoft.com/en-us/azure/container-apps/firewall-integration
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
# UDR and NSG Egress Blocked Lab

Apply an outbound NSG deny for TCP 443, observe the application response change, and remove the rule. The retained run strongly suggests an NSG-controlled application dependency failure; it does not preserve UDR evidence or isolate individual Container Apps platform dependencies.

## Lab Metadata

| Field | Value |
|---|---|
| Difficulty | Advanced |
| Duration | 30-45 min |
| Tier | Inline guide only |
| Category | Networking Advanced |

!!! note "Evidence depth"
    This page preserves CLI observations from a live Azure run, but the retained artifacts support only the evidence levels stated below and do not fully reproduce the titled causal scenario. It does not yet include dedicated `labs/udr-nsg-egress-blocked/` infrastructure, `trigger.sh` / `verify.sh`, or reader-facing Azure Portal captures under `docs/assets/troubleshooting/udr-nsg-egress-blocked/`.

## 1. Question

Does the retained HTTP `200 → 404 → 200` sequence track the outbound NSG deny rule closely enough to support an egress-policy explanation, and what remains unproven about UDRs and platform dependencies?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




The outbound NSG deny on TCP 443 is expected to interrupt the test application's HTTPS dependency path, while removing that rule should restore the response without an image or revision change. This single sequence cannot by itself identify which downstream or platform dependency produced the application-level response.

## 4. Prediction

If the NSG rule controls the observed dependency path, the same request should change after the deny is applied and recover after it is removed, with the image and app configuration held constant.

## 5. Experiment




Capture the same HTTP request before the rule change, while the outbound TCP 443 deny is active, and after rule removal. Preserve the NSG rule state and confirm that no image, revision, or application configuration changed during the sequence.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




The retained run records acceptance of the outbound deny rule and an HTTP `200 → 404 → 200` sequence without a container restart or revision change. It contains no UDR capture, dependency-specific trace, or repeated control run.

## 8. Measurement

- [Observed] The outbound TCP 443 deny rule was applied, the application response changed from HTTP 200 to 404, and HTTP 200 returned after rule removal without a revision change.
- [Strongly Suggested] The timing and unchanged revision support the NSG rule as the controlling variable for this application's dependency path in this run.
- [Not Proven] The evidence does not exercise a UDR, identify a specific blocked endpoint, or prove that image pull, identity, and other platform operations failed.

## 9. Analysis

The rule state and response sequence are correlated tightly, and the absence of a revision change reduces an important confounder. However, this is a single apply/remove sequence without a repeated reintroduction control or dependency trace. It strongly suggests that the NSG deny controlled the observed application behavior, but it does not isolate UDR behavior or establish which HTTPS dependency returned or led to the 404.

## 10. Conclusion

For this run, an NSG-controlled application dependency failure is **Strongly Suggested**, not proven uniquely. UDR blockage and failure of specific Container Apps platform dependencies are **Not Proven** by the retained evidence.

## 11. Falsification

A stronger control would repeat the same request while alternating only the deny rule on, off, and on again, and capture the destination or application trace for each response. A 200 response while the deny applies, or a persistent 404 after removal with the same dependency healthy, would falsify the NSG rule as a sufficient explanation. A separate route-table experiment is required for any UDR conclusion; neither control is preserved here.

## 12. Evidence

- [Observed] An outbound TCP 443 deny was accepted, HTTP changed from 200 to 404 while it was active, and 200 returned after deletion without a revision change.
- [Strongly Suggested] The NSG rule controlled the test application's HTTPS dependency path during this sequence.
- [Not Proven] No retained artifact shows replica degradation, a UDR effect, an image-pull failure, or the identity of the blocked endpoint.

### Observed Evidence (Live Azure Test — CLI observations; no Portal captures yet)

[Observed] `az network nsg rule create` with `--access Deny --destination-port-ranges 443 --direction Outbound`
was accepted and applied to the subnet hosting the Container Apps environment.

[Observed] `curl https://${FQDN}` returned HTTP 404 while the outbound deny rule was active, compared with HTTP 200 before and after.

[Observed] Removing the deny rule (`az network nsg rule delete`) restored HTTP 200 without any
container restart or revision change.

[Inferred] The behavior is consistent with the running application losing an HTTPS dependency path
while ingress remained reachable. It does not identify the dependency or prove an image-pull or
other Container Apps platform-operation failure.

Environment: `rg-aca-lab-test4` / `cae-lab-test4`, `koreacentral`, Consumption plan. NSG applied at subnet level with outbound Deny rule on port 443.

## 13. Solution

Repeat the same request while alternating only the outbound NSG deny rule on, off, and on again, and capture the destination or application trace for each response. Test UDR behavior in a separate workload-profiles route experiment with effective-route evidence rather than treating the NSG sequence as proof of UDR behavior.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

The retained sequence strongly suggests an outbound NSG rule can control this application's HTTPS dependency behavior. Treat UDR and platform-dependency conclusions separately until route and endpoint-specific evidence is collected.

## 16. Support Takeaway

When escalating or handing off, preserve the effective NSG rules, effective routes, destination trace, revision identity, and timestamped responses. Report an NSG inference separately from any untested UDR hypothesis.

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
| `az group delete ...` | Removes the lab environment and attached network policy objects. |

## Related Playbook

- [UDR and NSG Egress Blocked](../playbooks/networking-advanced/udr-nsg-egress-blocked.md)

## Page Flow

<!-- diagram-id: udr-nsg-egress-blocked-page-flow -->
```mermaid
flowchart TD
    BASE[Capture healthy egress baseline] --> TRIGGER[Apply the lab UDR or NSG blocking condition]
    TRIGGER --> ROUTES[Capture effective route and configured policy evidence]
    ROUTES --> TEST[Run the downstream connectivity check]
    TEST --> FIX[Correct only the lab route or NSG condition]
    FIX --> RETEST[Repeat the same connectivity check]
    RETEST --> COMPARE[Compare this run failure and recovery evidence]
```

The `udr-nsg-egress-blocked-page-flow` diagram separates route evidence from NSG policy evidence, then links the corrected control to a repeated downstream connectivity test.

## See Also

- [Egress Control](../../platform/networking/egress-control.md)
- [Deployment Networking Operations](../../operations/deployment/networking.md)
- [Networking Best Practices](../../best-practices/networking.md)

## Sources

- [User-defined routes in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/user-defined-routes)
- [Use Azure Firewall with Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/firewall-integration)
- [Networking in Azure Container Apps environment](https://learn.microsoft.com/en-us/azure/container-apps/networking)
