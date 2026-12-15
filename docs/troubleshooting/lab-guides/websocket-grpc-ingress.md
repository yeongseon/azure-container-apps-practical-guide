---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview
  diagrams:
    - id: websocket-grpc-ingress-page-flow
      type: flowchart
      source: self-generated
      justification: Synthesized from the page structure and Microsoft Learn sources listed in this document.
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview
    - id: websocket-grpc-ingress-flow
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview
        - https://learn.microsoft.com/en-us/azure/container-apps/sticky-sessions
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: reproduced
    tested_date: 2026-04-29
    az_cli_version: 2.70.0
    notes: "transport Http(broken)→Auto(WS fix)→Http2(gRPC) toggled and verified via ingress show"
  core_claims:
    - claim: Container Apps supports `http2` transport for gRPC workloads.
      source: https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview
      verified: false
    - claim: Session affinity is an HTTP ingress feature and is relevant when multiple replicas can serve the same client.
      source: https://learn.microsoft.com/en-us/azure/container-apps/sticky-sessions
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
# WebSocket and gRPC Ingress Lab

Inspect preserved ingress transport changes for a streaming test app, and separate those configuration observations from unpreserved WebSocket, gRPC, and reconnect outcomes.

## Lab Metadata

| Field | Value |
|---| --- |
| Difficulty | Intermediate |
| Duration | 25-35 min |
| Tier | Inline guide only |
| Category | Networking Advanced |

!!! note "Evidence depth"
    This lab was reproduced with Azure CLI commands and live Azure observations, but it does not yet include dedicated `labs/websocket-grpc-ingress/` infrastructure, `trigger.sh` / `verify.sh`, or reader-facing Azure Portal captures under `docs/assets/troubleshooting/websocket-grpc-ingress/`. Treat this page as a CLI-validated troubleshooting exercise until a future evidence-pack PR adds IaC, verified Portal PNGs, and a capture brief.

## 1. Question

Do the preserved ingress transport changes demonstrate WebSocket or gRPC request failure under `Http` and recovery under `Auto` or `Http2`?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




If transport selection causes the protocol symptom, the same protocol-specific request should fail with the mismatched transport and succeed after only the transport is corrected. WebSocket and gRPC must be evaluated separately.

## 4. Prediction

Ingress inspection should show each configured transport value. A causal result additionally requires the same WebSocket handshake or gRPC call before and after each transport change.

## 5. Experiment




For each protocol, capture one identical request under the baseline transport, the candidate correction, and the baseline again. The preserved run contains transport configuration output but no protocol-specific request results.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record transport state and the same WebSocket handshake or gRPC call result for each state; record cookie and replica identity separately for reconnect testing. The preserved evidence records only transport state.

## 8. Measurement

- [Observed] On 2026-04-29, ingress reported `Http`, then `Auto`, then `Http2` after configuration updates.
- [Not Proven] The retained evidence does not include a WebSocket handshake, gRPC call, reconnect result, replica count, or application response for any of those states.
- [Inferred] The transport settings are relevant because Microsoft Learn documents HTTP ingress support for WebSocket and gRPC and defines `http2` as the HTTP/2 transport; the run does not establish a unique cause.

## 9. Analysis

The captured output proves that the ingress transport configuration changed. It does not preserve any protocol-level failure or recovery, so it cannot distinguish a transport mismatch from application, client, proxy, reconnect, or reachability causes. WebSocket and gRPC also require separate protocol-specific requests rather than one combined conclusion.

## 10. Conclusion

**Inconclusive for WebSocket and gRPC failure causality.** The three transport values are **Observed**. Failure under `Http`, WebSocket recovery under `Auto`, gRPC recovery under `Http2`, and any sticky-session effect are **Not Proven** by the preserved evidence.

## 11. Falsification

No falsification run is preserved. For WebSocket, repeat one captured handshake and message exchange under `Http`, `Auto`, and `Http` again while holding the app and client fixed. For gRPC, repeat one captured RPC under `Http`, `Http2`, and `Http` again. Record protocol status and application response each time; test reconnect affinity separately with stable replica identity. Configuration output by itself cannot falsify competing protocol or application causes.

## 12. Evidence

- [Observed] CLI output recorded transport values `Http`, `Auto`, and `Http2` after successive configuration changes.
- [Not Proven] No protocol request or reconnect artifact demonstrates failure, recovery, or recurrence in those states.
- [Not Proven] No retained replica or cookie evidence supports the page's sticky-session scenario.

### Observed Evidence (Live Azure Test — CLI-only reproduction; no Portal captures yet)

```text
# Default transport
az containerapp ingress show --name ca-ws-lab --resource-group rg-aca-lab-test2 \
  --query "transport"
→ "Http"

# Fix for WebSocket
az containerapp ingress update ... --transport Auto
→ "Auto"

# Fix for gRPC
az containerapp ingress update ... --transport Http2
→ "Http2"
```

| Command | Why it is used |
|---| --- |
| `az containerapp ingress show ...` | Reads ingress configuration such as exposure, target port, transport, and affinity. |

- `[Observed]` Default `transport: Http` confirmed via `az containerapp ingress show`.
- `[Observed]` `transport: Auto` confirmed after update (WebSocket fix path).
- `[Observed]` `transport: Http2` confirmed after update (gRPC fix path).
- `[Not Proven]` This run did not exercise a WebSocket handshake or gRPC call, so it cannot show that `Http` caused a connection failure or that either update restored the protocol path. Microsoft Learn documents support for both protocols over HTTP ingress and the available transport modes.

## 13. Solution

Select the transport appropriate to the tested application protocol, then repeat the same protocol-specific request. Report recovery only when request-level evidence, not configuration output alone, shows it.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

The retained run validates transport configuration changes only. Diagnose WebSocket and gRPC with protocol-specific requests, and treat transport as one hypothesis until a controlled before-and-after request demonstrates the behavior change.

## 16. Support Takeaway

When escalating or handing off, include the exact transport, client command, handshake or RPC result, intermediaries, revision, and replica evidence. Report configuration changes as **Observed** and protocol causality as **Not Proven** unless the same request was controlled and repeated.

## Clean Up

Use a dedicated lab resource group before running this guide. Delete the resource group only if it contains lab-only resources.

```bash
az group delete \
  --name "$RG" \
  --yes \
  --no-wait
```

| Command/Parameter | Purpose |
|---| --- |
| `az group delete` | Removes the protocol-test app and ingress environment after WebSocket and gRPC observations are captured. |
| `--name` | Selects `"$RG"`, the lab-only resource group that contains the protocol test app and ingress environment. |
| `--yes` | Accepts destruction of the protocol experiment without presenting a confirmation question. |
| `--no-wait` | Leaves Azure to complete ingress-environment deletion after the request has been submitted. |

## Related Playbook

- [WebSocket and gRPC Ingress](../playbooks/networking-advanced/websocket-grpc-ingress.md)

## Page Flow

<!-- diagram-id: websocket-grpc-ingress-page-flow -->
```mermaid
flowchart TD
    BASELINE["Record the working HTTP ingress configuration"] --> TEST["Send the protocol-specific WebSocket or gRPC request"]
    TEST --> OBSERVE["Capture handshake or RPC evidence"]
    OBSERVE --> FIX["Restore the documented ingress transport setting"]
    FIX --> VERIFY["Repeat the same protocol request"]
    VERIFY --> FALSIFY["Reapply only the tested mismatch and retest"]
```

WebSocket and gRPC are supported through HTTP ingress, but the result here is specific to the protocol and configuration exercised by this lab.

## See Also

- [Ingress in Azure Container Apps](../../platform/networking/ingress.md)
- [Networking Best Practices](../../best-practices/networking.md)
- [Session Affinity Failure](./session-affinity-failure.md)

## Sources

- [Ingress in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview)
- [Session affinity in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/sticky-sessions)
