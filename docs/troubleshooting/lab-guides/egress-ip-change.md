---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/networking
  diagrams:
    - id: egress-ip-change-page-flow
      type: flowchart
      source: self-generated
      justification: Synthesized from the page structure and Microsoft Learn sources listed in this document.
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/networking
    - id: egress-ip-change-flow
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/networking
        - https://learn.microsoft.com/en-us/azure/container-apps/user-defined-routes
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: partial
    tested_date: 2026-04-29
    az_cli_version: 2.70.0
    notes: one outbound IP observed via ifconfig.me job; differs from the retained inbound staticIp observation of 4.230.66.105
  core_claims:
    - claim: NAT Gateway egress is supported for workload profiles environments.
      source: https://learn.microsoft.com/en-us/azure/container-apps/networking
      verified: false
    - claim: Workload profiles environments support user-defined routes and controlled outbound traffic designs.
      source: https://learn.microsoft.com/en-us/azure/container-apps/user-defined-routes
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
# Egress IP Change Lab

Measure outbound identity from a running replica and compare it with the environment inbound IP. The retained run establishes that these identities differ; it does not preserve a post-recreation measurement or a downstream allow-list failure.

## Lab Metadata

| Field | Value |
|---|---|
| Difficulty | Intermediate |
| Duration | 20-30 min |
| Tier | Inline guide only |
| Category | Networking Advanced |

!!! note "Evidence depth"
    This page preserves CLI observations from a live Azure run, but the retained artifacts support only the evidence levels stated below and do not fully reproduce the titled causal scenario. It does not yet include dedicated `labs/egress-ip-change/` infrastructure, `trigger.sh` / `verify.sh`, or reader-facing Azure Portal captures under `docs/assets/troubleshooting/egress-ip-change/`.

## 1. Question

Does the dependency-visible outbound IP differ from the environment inbound `staticIp`, and does the retained evidence demonstrate egress drift after environment recreation?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




The environment inbound `staticIp` is not necessarily the source IP observed for outbound connections. A recreated environment might also use a different outbound IP, but that drift requires measurements from the same dependency before and after recreation.

## 4. Prediction

If inbound and outbound identities differ, a request from the replica to an external IP-reflecting endpoint will report an address other than `staticIp`. Egress drift would be supported only if equivalent pre- and post-recreation requests report different outbound addresses.

## 5. Experiment




Capture the environment `staticIp` and the outbound address reported to the running job. For a future discriminating control, hold the image, destination, region, and network design constant while measuring the same dependency before and after environment recreation.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




The retained run records one environment inbound `staticIp` and one outbound address returned to a job. It contains no preserved pre- and post-recreation pair and no downstream allow-list denial or recovery.

## 8. Measurement

- [Observed] In the retained run, the environment inbound `staticIp` and the job's dependency-visible outbound address were different.
- [Inferred] An allow-list populated only with the inbound `staticIp` would not include the observed outbound address.
- [Not Proven] The evidence does not show an outbound IP change across environment recreation, a downstream rejection, or recovery after an allow-list update.

## 9. Analysis

The single retained comparison supports a narrower identity distinction: inbound `staticIp` is not the outbound address observed by the test endpoint. It does not isolate environment recreation as the cause of an IP change because no before-and-after recreation pair is preserved. It also does not isolate allow-list drift as the cause of an outage because no downstream failure or corrective allow-list change was captured.

## 10. Conclusion

The identity-distinction hypothesis is **Observed** for this run. The egress-drift and allow-list-failure hypotheses are **Not Proven** by the retained evidence, so a causal conclusion about recreation or downstream policy is inconclusive.

## 11. Falsification

A discriminating run would measure the same external endpoint immediately before and after environment recreation while holding the image and network design constant. To test allow-list causality, keep the recreated environment unchanged, alternate only the dependency allow-list between the old and newly observed outbound addresses, and repeat the same request. An unchanged outbound address after recreation would falsify the drift claim for that run; continued failure with the newly observed address allowed would falsify allow-list drift as a sufficient explanation. The preserved evidence does not contain these controls.

## 12. Evidence

- [Observed] The retained run contains one inbound `staticIp` value and one different dependency-visible outbound address.
- [Inferred] The inbound address alone is insufficient to identify the source address observed by that external endpoint.
- [Not Proven] No retained artifact shows environment recreation, post-cutover drift, an allow-list rejection, or recovery caused by an allow-list correction.

### Observed Evidence (Live Azure Test — CLI observations; no Portal captures yet)

```text
# Environment inbound static IP
az containerapp env show --name cae-lab4 --resource-group rg-aca-lab-test4 \
  --query "properties.staticIp"
→ "4.230.66.105"

# Actual outbound egress IP (measured via job running curl ifconfig.me)
az containerapp job start --name job-egress-ip --resource-group rg-aca-lab-test4
→ job stdout: 20.196.243.56
```

| Command | Why it is used |
|---|---|
| `az containerapp env show ...` | Reads managed environment settings for networking, logging, or workload profile verification. |

- `[Observed]` Environment `staticIp` (inbound): `4.230.66.105`.
- `[Observed]` Actual outbound egress IP: `20.196.243.56` — distinct from `staticIp`.
- `[Inferred]` A firewall allow-list containing only this `staticIp` would not contain the outbound address observed in this run; actual blocking behavior was not captured.

## 13. Solution

Measure the source IP observed by the same dependency before and after the environment change, then test the dependency allow-list first with the prior address and then with the newly observed address while holding the environment and request constant. Treat egress drift as the controlling cause only if the dependency outcome follows that address change.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

The retained run reproduces an inbound-versus-outbound identity difference, not an egress IP change. Record the address observed by the real dependency and treat drift or allow-list causality as unproven until controlled before-and-after evidence is available.

## 16. Support Takeaway

When escalating or handing off, preserve the dependency-visible address, environment identity, destination, and capture time. Do not attribute an outage to egress drift without a pre-change baseline and downstream policy evidence.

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
| `az group delete ...` | Removes the environment and any temporary egress components used in the lab. |

## Related Playbook

- [Egress IP Change](../playbooks/networking-advanced/egress-ip-change.md)

## Page Flow

<!-- diagram-id: egress-ip-change-page-flow -->
```mermaid
flowchart TD
    accTitle: Measure and control Container Apps outbound identity
    accDescr: Measure a dependency-visible outbound IP before and after an environment change, then choose a workload-profiles NAT or firewall path when a stable allow-list identity is required.

    REPLICA[Container app replica]
    MANAGED[Platform-managed outbound path]
    CONTROLLED[Customer-controlled outbound path<br/>NAT Gateway or firewall]
    DEPENDENCY[External dependency]
    BASELINE[Record dependency-visible<br/>source IP before the change]
    COMPARE[Compare the post-change<br/>source IP and downstream policy]

    REPLICA ==>|Outbound request| MANAGED
    MANAGED ==>|SNAT request| DEPENDENCY
    DEPENDENCY ==>|Observed source IP| BASELINE
    REPLICA ==>|Outbound request| CONTROLLED
    CONTROLLED ==>|Stable egress identity| DEPENDENCY
    DEPENDENCY ==>|Response and observed source IP| COMPARE
```

*Figure: The lab measures outbound identity at the dependency and keeps the platform-managed path separate from an explicitly configured NAT Gateway or firewall path.*

## See Also

- [Egress Control](../../platform/networking/egress-control.md)
- [Networking Best Practices](../../best-practices/networking.md)
- [UDR and NSG Egress Blocked](../playbooks/networking-advanced/udr-nsg-egress-blocked.md)

## Sources

- [Networking in Azure Container Apps environment](https://learn.microsoft.com/en-us/azure/container-apps/networking)
- [User-defined routes in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/user-defined-routes)
