---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/dapr-components
  diagrams:
    - id: dapr-pubsub-failure-lab-diagram
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/dapr-components
        - https://learn.microsoft.com/en-us/azure/container-apps/dapr-overview
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: inconclusive
    tested_date: 2026-04-29
    az_cli_version: 2.70.0
    notes: pubsub.azure.servicebus.queues component with fake connectionString accepted by API; component removal was observed, but endpoint recovery and a reversal control were not preserved
  core_claims:
    - claim: Azure Container Apps supports Dapr pub/sub building blocks through components.
      source: https://learn.microsoft.com/en-us/azure/container-apps/dapr-overview
      verified: false
    - claim: Dapr component scopes can restrict which apps load a pub/sub component.
      source: https://learn.microsoft.com/en-us/azure/container-apps/dapr-components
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
# Dapr Pub/Sub Failure Lab

Reproduce a message-flow failure by breaking the Dapr pub/sub component or its scopes, then restore end-to-end publish and subscribe behavior.

## Lab Metadata

| Field | Value |
|---|---|
| Difficulty | Advanced |
| Duration | 35-50 min |
| Tier | Inline guide only |
| Category | Platform Features |

<!-- diagram-id: dapr-pubsub-failure-lab-diagram -->
```mermaid
flowchart TD
    accTitle: Test Dapr pub/sub component recovery
    accDescr: Trace a publication through the publisher sidecar, environment-scoped component, broker, and subscriber sidecar before correcting component metadata or app-ID scopes and replaying the message.

    PUBLISHER[Publisher app]
    PUBSIDECAR[Publisher Dapr sidecar]
    COMPONENT[Environment-level<br/>pub/sub component]
    BROKER[Message broker]
    SUBSIDECAR[Subscriber Dapr sidecar]
    SUBSCRIBER[Subscriber app]
    FAULT[Broken metadata, credentials,<br/>or app-ID scope]
    EVIDENCE[Capture component YAML,<br/>sidecar logs, and timestamps]
    FIX[Correct metadata or scopes]

    PUBLISHER ==>|Publish request| PUBSIDECAR
    COMPONENT -.->|Loaded by scoped app IDs| PUBSIDECAR
    COMPONENT -.->|Loaded by scoped app IDs| SUBSIDECAR
    PUBSIDECAR ==>|Publish| BROKER
    BROKER ==>|Deliver event| SUBSIDECAR
    SUBSIDECAR ==>|Invoke subscription endpoint| SUBSCRIBER
    FAULT -.-> COMPONENT
    COMPONENT --> EVIDENCE
    EVIDENCE --> FIX
    FIX -->|Replay test message| PUBLISHER
```

*Figure: The lab keeps component scope and broker transport distinct, then replays one test message after correcting the verified component fault.*

!!! note "Evidence depth"
    This lab was reproduced with Azure CLI commands and live Azure observations, but it does not yet include dedicated `labs/dapr-pubsub-failure/` infrastructure, `trigger.sh` / `verify.sh`, or reader-facing Azure Portal captures under `docs/assets/troubleshooting/dapr-pubsub-failure/`. Treat this page as a CLI-validated troubleshooting exercise until a future evidence-pack PR adds IaC, verified Portal PNGs, and a capture brief.

## 1. Question

Does registering the preserved invalid Dapr pub/sub component reproduce the captured subscription-endpoint symptom, and does removing that component restore the same endpoint?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




Registering the `pubsub.azure.servicebus.queues` component with the preserved invalid connection string will produce the captured non-JSON subscription-endpoint response, and removing that component will restore a valid response.

## 4. Prediction

If the invalid component is the controlling variable, the same endpoint will return a non-JSON response while the component is registered, return valid subscription JSON after removal, and fail in the same way if the component is reintroduced without any other change.

## 5. Experiment




Run the trigger steps from the runbook, capture system logs and relevant `az containerapp` output, then apply only the stated remediation before taking a second measurement.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record before-and-after CLI output, ContainerAppSystemLogs or ConsoleLogs evidence, and any metrics that show the failure changing after the fix.

## 8. Measurement

- Before-and-after pub/sub component YAML.
- Publisher-side and subscriber-side timestamps for the test message.
- Scope evidence showing that both apps were included after remediation.

## 9. Analysis

`[Observed]` The preserved run shows the invalid component registered, a non-JSON response from `/dapr/subscribe`, and an empty component list after removal. `[Inferred]` Their sequence is consistent with the component contributing to the symptom. `[Not Proven]` The record does not preserve the same endpoint after removal, broker or sidecar error logs, a control component, or a reversal run, so it does not isolate the component as the unique cause.

## 10. Conclusion

**Inconclusive.** The configuration state and failing endpoint response were observed, but endpoint recovery after component removal was not preserved. The current evidence therefore does not prove that the invalid connection string directly caused the response or that removal restored publish/subscribe behavior.

## 11. Falsification

A discriminating control would query `/dapr/subscribe` before removal, after removal, after reintroducing the identical invalid component, and after a second removal while holding the app revision and all other configuration constant. A valid JSON response while the invalid component remains registered, or continued non-JSON responses after removal, would falsify the proposed component-cause explanation. This control was not preserved in the recorded run.

## 12. Evidence

- Before-and-after pub/sub component YAML.
- Publisher-side and subscriber-side timestamps for the test message.
- Scope evidence showing that both apps were included after remediation.

### Observed Evidence (Live Azure Test — CLI-only reproduction; no Portal captures yet)

```text
# Bad component registered: pubsub.azure.servicebus.queues with invalid connectionString
az containerapp env dapr-component set \
  --name cae-lab5 --resource-group rg-aca-lab-test5 \
  --dapr-component-name pubsub-bad --yaml pubsub-bad.yaml
→ Component accepted by API (no immediate error)

az containerapp env dapr-component list \
  --name cae-lab5 --resource-group rg-aca-lab-test5 \
  --query "[].{name:name, type:properties.componentType}"
→ [{ "name": "pubsub-bad", "type": "pubsub.azure.servicebus.queues" }]

# /dapr/subscribe endpoint on helloworld app returns HTML (not JSON)
curl -s https://<container-app-fqdn>/dapr/subscribe
→ <!DOCTYPE html><html lang=en>...  ← HTML, not a JSON topic list

# Fix: remove bad component
az containerapp env dapr-component remove \
  --name cae-lab5 --resource-group rg-aca-lab-test5 \
  --dapr-component-name pubsub-bad

az containerapp env dapr-component list \
  --name cae-lab5 --resource-group rg-aca-lab-test5 \
  --query "length(@)"
→ 0
```

| Command | Why it is used |
|---|---|
| `az containerapp env dapr-component ...` | Runs the Azure CLI operation required by the documented step. |

- `[Observed]` `pubsub.azure.servicebus.queues` component with invalid Service Bus connectionString accepted by API — no registration error.
- `[Observed]` `/dapr/subscribe` on `containerapps-helloworld` returns HTML rather than a JSON topic list.
- `[Not Proven]` No preserved sidecar or broker log attributes that response to credential validation or establishes when Dapr validates the connection string.
- `[Observed]` After `az containerapp env dapr-component remove`: the component list is empty.
- `[Not Proven]` The preserved evidence does not include a post-removal endpoint response or a reversal control.

Environment: `koreacentral`, rg-aca-lab-test5, cae-lab5, Dapr 1.16.4-msft.6.

## 13. Solution

Apply the remediation in the Runbook section for this lab, then verify the corrected Container Apps resource reaches a healthy state and the original symptom no longer appears in logs or metrics.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

The preserved run reproduces registration of the invalid component and the non-JSON endpoint response, not their unique causal relationship. Validate component metadata and scopes, but confirm recovery with the same publish/subscribe probe before treating component removal as the demonstrated fix.

## 16. Support Takeaway

When escalating or handing off, preserve the component definition, sidecar and broker logs, and the same endpoint or message probe before and after the change. Report component causality as inferred until a controlled reversal reproduces the symptom and recovery.

## Clean Up

- Remove test messages from the broker if they are retained.
- Restore any temporary test topic or subscription names used during the lab.

## Related Playbook

- [Dapr Pub/Sub Failure](../playbooks/platform-features/dapr-pubsub-failure.md)

## See Also

- [Dapr State Store Failure Lab](./dapr-state-store-failure.md)
- [Dapr Sidecar or Component Failure](../playbooks/platform-features/dapr-sidecar-or-component-failure.md)

## Sources

- [Dapr components in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/dapr-components)
- [Dapr overview for Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/dapr-overview)
