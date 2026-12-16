---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/networking
  diagrams:
    - id: subnet-cidr-exhaustion-page-flow
      type: flowchart
      source: self-generated
      justification: Synthesized from the page structure and Microsoft Learn sources listed in this document.
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/networking
    - id: subnet-cidr-exhaustion-flow
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/networking
        - https://learn.microsoft.com/en-us/azure/container-apps/custom-virtual-networks
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: partial
    tested_date: 2026-05-01
    az_cli_version: 2.70.0
    notes: NetcfgSubnetRangesOverlap reproduced; CIDR-exhaustion causality and successful environment provisioning on /24 not proven
  core_claims:
    - claim: Workload profiles environments require a minimum subnet size of /27.
      source: https://learn.microsoft.com/en-us/azure/container-apps/networking
      verified: false
    - claim: A Container Apps environment subnet must be dedicated to that environment.
      source: https://learn.microsoft.com/en-us/azure/container-apps/custom-virtual-networks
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
# Subnet CIDR Exhaustion Lab

Compare retained subnet-overlap, environment-creation, and non-overlapping subnet-creation results. The artifacts do not preserve a successful Container Apps environment deployment after the alleged sizing correction, so CIDR exhaustion remains unproven.

## Lab Metadata

| Field | Value |
|---| --- |
| Difficulty | Intermediate |
| Duration | 20-30 min |
| Tier | Inline guide only |
| Category | Networking Advanced |

!!! note "Evidence depth"
    This page preserves CLI observations from a live Azure run, but the retained artifacts support only the evidence levels stated below and do not fully reproduce the titled causal scenario. It does not yet include dedicated `labs/subnet-cidr-exhaustion/` infrastructure, `trigger.sh` / `verify.sh`, or reader-facing Azure Portal captures under `docs/assets/troubleshooting/subnet-cidr-exhaustion/`.

## 1. Question

Do the retained failures isolate subnet CIDR exhaustion, and does the non-overlapping `/24` subnet creation demonstrate recovery of Container Apps environment provisioning?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




Subnet overlap should be rejected by virtual-network validation. Separately, an environment deployment should follow the documented subnet minimum and delegation rules for its environment type, but the retained run must record that type and a successful post-change environment deployment to attribute the failure to CIDR sizing.

## 4. Prediction

An overlapping subnet should return an overlap-specific error. If CIDR size is the controlling variable for environment creation, otherwise equivalent deployments against undersized and compliant dedicated subnets should fail and succeed respectively with environment-type-specific evidence.

## 5. Experiment




Preserve the environment type, subnet prefix, delegation, and environment-creation result for each attempt. A discriminating control changes only subnet capacity while retaining non-overlap, delegation, region, and environment configuration.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




The retained run records an overlap-specific `/28` subnet failure, an ambiguous Container Apps environment failure on `/27`, and successful creation of a non-overlapping `/24` subnet. It does not record successful environment creation on that `/24` subnet.

## 8. Measurement

- [Observed] The overlapping `/28` subnet request returned `NetcfgSubnetRangesOverlap`.
- [Observed] The `/27` environment attempt returned `ManagedEnvironmentInvalidNetworkConfiguration`, and the non-overlapping `/24` subnet resource was created successfully.
- [Not Proven] The retained output does not identify CIDR exhaustion as the cause of the environment error or show a successful environment deployment after the `/24` subnet was created.

## 9. Analysis

The overlap error isolates overlap for the `/28` subnet request, not Container Apps CIDR exhaustion. The `/27` environment error is ambiguous, and successful creation of a `/24` subnet proves only that the subnet resource did not overlap. Because environment type, equivalent delegation state, and a successful post-change environment deployment are not preserved, the sizing explanation has unresolved confounders.

## 10. Conclusion

Subnet overlap is **Observed** for the overlapping request. CIDR exhaustion as the cause of the Container Apps environment failure is **Inconclusive**, and recovery of environment provisioning is **Not Proven** by the retained artifacts.

## 11. Falsification

A discriminating run would record the environment type and attempt otherwise identical environment deployments on dedicated, non-overlapping subnets that differ only in CIDR capacity. Success on the documented compliant size and failure with a size-specific error on the undersized control would support the sizing claim. Success on the undersized control, or continued failure on the compliant subnet, would falsify subnet size as a sufficient explanation. Those controls are not present in the retained evidence.

## 12. Evidence

- [Observed] Azure Virtual Network rejected the overlapping `/28` subnet with `NetcfgSubnetRangesOverlap`.
- [Observed] Container Apps environment creation on `/27` returned an ambiguous network-configuration error; creation of a separate non-overlapping `/24` subnet succeeded.
- [Not Proven] No output shows that the `/27` was undersized for the actual environment type, that size was the only changed variable, or that environment creation succeeded on `/24`.

### Observed Evidence (Live Azure Test — CLI observations; no Portal captures yet)

**Environment:** `rg-aca-lab-test7`, `koreacentral`.
**VNet:** `vnet-cidr-lab7` (`10.7.0.0/23`), existing subnet: `subnet-aca` (`10.7.0.0/27`).

[Observed] Creating overlapping subnet `10.7.0.16/28` (inside `10.7.0.0/27`) returned:
```text
ERROR: (NetcfgSubnetRangesOverlap) Subnet 'subnet-overlap' is not valid because its IP address
range overlaps with that of an existing subnet in virtual network 'vnet-cidr-lab7'.
Code: NetcfgSubnetRangesOverlap
```

[Observed] Attempting to create Container Apps Environment on `/27` subnet (30 usable IPs) returned:
```text
ERROR: (ManagedEnvironmentInvalidNetworkConfiguration) The environment network configuration is
invalid: The subnet or its addressPrefix could not be found, or it has multiple addressPrefixes.
```

[Observed] Creating non-overlapping subnet `10.7.1.0/24` (256 IPs) returned `name: subnet-aca-good` — `provisioningState: Succeeded`.

Microsoft Learn states that workload profiles environments require at least `/27`, while legacy Consumption-only environments require at least `/23`; workload profiles subnets are delegated to `Microsoft.App/environments` ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/container-apps/custom-virtual-networks#subnet)). The retained run does not identify which environment model the failed `/27` deployment used. CIDR overlap was observed at the virtual-network layer before Container Apps provisioning in this run.

Environment: `rg-aca-lab-test7`, `koreacentral`, `az network vnet subnet create`.

## 13. Solution

Record the environment type, use a dedicated non-overlapping subnet that meets its documented size and delegation requirements, and preserve the Container Apps environment deployment result. Treat the sizing correction as successful only when the environment itself provisions on that compliant subnet; subnet creation alone is insufficient.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

This run reproduces subnet overlap and an unresolved environment network-configuration failure; it does not reproduce CIDR exhaustion or prove a sizing fix. Record environment type, delegation, and successful environment provisioning before drawing a capacity conclusion.

## 16. Support Takeaway

When escalating or handing off, separate overlap errors from capacity errors and include environment type, subnet prefix, delegation, and the complete environment-creation result. Do not describe successful subnet creation as successful Container Apps recovery.

## Clean Up

```bash
az group delete \
  --name "$RG" \
  --yes \
  --no-wait
```

| Command/Parameter | Purpose |
|---| --- |
| `az group delete` | Releases the constrained subnet and Container Apps environment after address-capacity evidence is saved. |
| `--name` | Targets `"$RG"`, releasing the lab's constrained subnet and managed environment under their shared resource-group boundary. |
| `--yes` | Permits deletion of the exhausted-subnet topology without another prompt. |
| `--no-wait` | Avoids waiting for the managed environment and network resources to finish deleting. |

## Related Playbook

- [Subnet CIDR Exhaustion](../playbooks/networking-advanced/subnet-cidr-exhaustion.md)

## Page Flow

<!-- diagram-id: subnet-cidr-exhaustion-page-flow -->
```mermaid
flowchart TD
    INVENTORY["Record environment type and delegated subnet"] --> DEMAND["Apply the lab's replica or profile demand"]
    DEMAND --> OBSERVE["Collect subnet capacity and provisioning evidence"]
    OBSERVE --> FIX["Use a subnet sized for the documented environment model"]
    FIX --> VERIFY["Repeat the same demand"]
    VERIFY --> FALSIFY["Restore only the constrained capacity and retest"]
```

Subnet requirements differ between workload-profile and legacy consumption-only environments. This flow therefore requires the environment type to be recorded before interpreting the run.

## See Also

- [Networking and CIDR](../../platform/environments/networking-and-cidr.md)
- [VNet Integration](../../platform/networking/vnet-integration.md)
- [Environment Design](../../best-practices/environment-design.md)

## Sources

- [Networking in Azure Container Apps environment](https://learn.microsoft.com/en-us/azure/container-apps/networking)
- [Configure virtual networks in Azure Container Apps environments](https://learn.microsoft.com/en-us/azure/container-apps/custom-virtual-networks)
