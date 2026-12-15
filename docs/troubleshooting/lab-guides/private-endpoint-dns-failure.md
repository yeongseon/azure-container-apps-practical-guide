---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns
  diagrams:
    - id: private-endpoint-dns-failure-page-flow
      type: flowchart
      source: self-generated
      justification: Synthesized from the page structure and Microsoft Learn sources listed in this document.
      based_on:
        - https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns
    - id: private-endpoint-dns-failure-flow
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns
        - https://learn.microsoft.com/en-us/azure/container-apps/networking
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: reproduced
    tested_date: 2026-04-29
    az_cli_version: 2.70.0
    notes: "DNS zone without VNet link (empty link list); VNet link created → LinkState=Completed"
  core_claims:
    - claim: Private endpoint scenarios require service-specific private DNS zone mapping.
      source: https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns
      verified: false
    - claim: Container Apps in a custom VNet can access private endpoints in that virtual network.
      source: https://learn.microsoft.com/en-us/azure/container-apps/networking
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
# Private Endpoint DNS Failure Lab

Inspect preserved control-plane evidence for an omitted private DNS zone VNet link, and identify the client-side DNS and request evidence still needed to establish causality.

## Lab Metadata

| Field | Value |
|---|---|
| Difficulty | Intermediate |
| Duration | 25-35 min |
| Tier | Inline guide only |
| Category | Networking Advanced |

!!! note "Evidence depth"
    This lab was reproduced with Azure CLI commands and live Azure observations, but it does not yet include dedicated `labs/private-endpoint-dns-failure/` infrastructure, `trigger.sh` / `verify.sh`, or reader-facing Azure Portal captures under `docs/assets/troubleshooting/private-endpoint-dns-failure/`. Treat this page as a CLI-validated troubleshooting exercise until a future evidence-pack PR adds IaC, verified Portal PNGs, and a capture brief.

## 1. Question

Does the preserved VNet-link inventory demonstrate that the missing private DNS zone link caused application name-resolution and container-pull failures?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




If the absent VNet link is the cause, the same client should fail to resolve the dependency to its private IP before the link is created and should resolve it after the link reaches `Completed`, with the endpoint, DNS record, client, and network path otherwise unchanged.

## 4. Prediction

The zone-link inventory should be empty before creation and show a completed link afterward. A causal result additionally requires paired DNS answers and application or image-pull outcomes from the same controlled run.

## 5. Experiment




List the zone links, run a DNS lookup and dependency request from one fixed client, create only the VNet link, and repeat those client-side checks. The preserved run contains the link listings but not the paired lookup or request results.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record zone-link state, endpoint and record inventory, client-side DNS answers, and the same dependency request before and after link creation. The preserved evidence records only the link state.

## 8. Measurement

- [Observed] On 2026-04-29, the private DNS zone link list was empty before link creation.
- [Observed] After creation, the link state was `Completed` (and the preserved notes record `provisioningState: Succeeded`).
- [Not Proven] The retained evidence does not preserve private-endpoint inventory, paired DNS answers, a failed application or image-pull request, or recovery of that request.

## 9. Analysis

The run demonstrates an absent VNet link followed by successful link provisioning. Microsoft Learn documents that a private DNS zone can be linked to a virtual network to resolve private-endpoint domains, so the configuration change is relevant. However, the retained artifacts do not measure name resolution or application transport before and after the change, and therefore do not isolate the link as the cause of either claimed symptom.

## 10. Conclusion

**Inconclusive for application failure and recovery.** The missing link and later `Completed` link are **Observed**; their effect on DNS answers and container pulls is **Not Proven** in the preserved evidence. The causal explanation remains an inference consistent with the documented private DNS design, not a demonstrated root cause for this run.

## 11. Falsification

No falsification run is preserved. A discriminating control would query the same dependency FQDN from the same client before link creation, after the link reaches `Completed`, and again after removing only that link. It would record the returned IP and the same application or image-pull request each time while holding endpoint, zone records, routes, firewall rules, and app revision constant. A completed control-plane link without those data does not falsify competing DNS or transport causes.

## 12. Evidence

- [Observed] The zone had no VNet links in the captured pre-change listing.
- [Observed] The newly created link reached `Completed` and `Succeeded` states.
- [Not Proven] No retained lookup or request result demonstrates the claimed DNS failure, `connection refused`, container-pull failure, or post-link recovery.

### Observed Evidence (Live Azure Test — CLI-only reproduction; no Portal captures yet)

```text
# Private DNS zone without VNet link (failure condition)
az network private-dns link vnet list \
  --resource-group rg-aca-lab-test4 --zone-name "privatelink.azurecr.io"
→ (empty — no links)

# Fix: create VNet link
az network private-dns link vnet create \
  --resource-group rg-aca-lab-test4 --zone-name "privatelink.azurecr.io" \
  --name vnet-pe-link --virtual-network vnet-pe-lab --registration-enabled false

# Verify fix
az network private-dns link vnet list \
  --resource-group rg-aca-lab-test4 --zone-name "privatelink.azurecr.io" \
  --query "[0].properties.virtualNetworkLinkState"
→ "Completed"
```

| Command | Why it is used |
|---|---|
| `az network private-dns link ...` | Creates or inspects networking resources such as VNets, DNS zones, routes, or private endpoints. |

- `[Observed]` Private DNS zone `privatelink.azurecr.io` had **no VNet links** in the captured listing. `[Not Proven]` The retained output does not show a DNS lookup or container-pull failure.
- `[Observed]` After `az network private-dns link vnet create`: `virtualNetworkLinkState: Completed` within ~30 s.
- `[Inferred]` The missing link could prevent clients in that VNet from using this private DNS zone; the retained run does not show the client's DNS path.
- `[Observed]` After `az network private-dns link vnet create`: `linkState: Completed`, `provisioningState: Succeeded`.
- `[Not Proven]` A client-side lookup is required to establish whether this app failed to resolve the private-endpoint record in this run.

## 13. Solution

Create the documented zone link, then verify DNS resolution from the affected client and repeat the original dependency request. Treat link provisioning as a configuration correction, not proof of symptom recovery.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

This run preserves control-plane evidence for a missing and then completed VNet link, but not a reproduced DNS or application failure. Diagnose DNS and transport separately, and do not treat successful link creation alone as proof that it corrected the user-visible symptom.

## 16. Support Takeaway

When escalating or handing off, include the zone-link state, client-side DNS answers, resolved IP, endpoint inventory, and the same before-and-after application request. Label link causality **Not Proven** when only control-plane provisioning state is available.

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
| `az group delete ...` | Removes the private endpoint, DNS zone, and app resources created for the lab. |

## Related Playbook

- [Private Endpoint DNS Failure](../playbooks/networking-advanced/private-endpoint-dns-failure.md)

## Page Flow

<!-- diagram-id: private-endpoint-dns-failure-page-flow -->
```mermaid
flowchart TD
    BASE[Capture healthy private-endpoint baseline] --> BREAK[Remove or misconfigure the lab DNS relationship]
    BREAK --> DNS[Capture name-resolution evidence]
    DNS --> TRANSPORT[Test transport separately from DNS]
    TRANSPORT --> FIX[Restore the documented private DNS zone and link]
    FIX --> VERIFY[Repeat resolution and application checks]
    VERIFY --> COMPARE[Compare this run H1 and H2 evidence]
```

The `private-endpoint-dns-failure-page-flow` diagram separates name-resolution evidence from transport tests so a broken private DNS relationship is not mistaken for a network-path failure.

## See Also

- [Private Endpoints](../../platform/networking/private-endpoints.md)
- [Internal DNS and Private Endpoint Failure](../playbooks/ingress-and-networking/internal-dns-and-private-endpoint-failure.md)
- [Deployment Networking Operations](../../operations/deployment/networking.md)

## Sources

- [Azure private endpoint DNS configuration](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-dns)
- [Networking in Azure Container Apps environment](https://learn.microsoft.com/en-us/azure/container-apps/networking)
- [What is Azure Private DNS?](https://learn.microsoft.com/en-us/azure/dns/private-dns-overview)
