---
content_sources:
  references:
    - type: mslearn-adapted
      url: https://learn.microsoft.com/en-us/azure/container-apps/sticky-sessions
  diagrams:
    - id: session-affinity-failure-page-flow
      type: flowchart
      source: self-generated
      justification: Synthesized from the page structure and Microsoft Learn sources listed in this document.
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/sticky-sessions
    - id: session-affinity-failure-flow
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/sticky-sessions
        - https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview
content_validation:
  status: pending_review
  last_reviewed: 2026-09-11
  reviewer: agent
  lab_validation:
    status: reproduced
    tested_date: 2026-05-01
    az_cli_version: 2.70.0
    notes: acaAffinity cookie present/absent confirmed with sticky/none toggle
  core_claims:
    - claim: Container Apps supports sticky or none affinity modes for session affinity.
      source: https://learn.microsoft.com/en-us/azure/container-apps/sticky-sessions
      verified: false
    - claim: Session affinity is a cookie-based HTTP ingress feature.
      source: https://learn.microsoft.com/en-us/azure/container-apps/sticky-sessions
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
# Session Affinity Failure Lab

Inspect preserved sticky-session configuration and cookie observations, and identify the replica and application-state evidence needed to prove state loss or recovery.

## Lab Metadata

| Field | Value |
|---| --- |
| Difficulty | Intermediate |
| Duration | 20-30 min |
| Tier | Inline guide only |
| Category | Networking Advanced |

!!! note "Evidence depth"
    This lab was reproduced with Azure CLI commands and live Azure observations, but it does not yet include dedicated `labs/session-affinity-failure/` infrastructure, `trigger.sh` / `verify.sh`, or reader-facing Azure Portal captures under `docs/assets/troubleshooting/session-affinity-failure/`. Treat this page as a CLI-validated troubleshooting exercise until a future evidence-pack PR adds IaC, verified Portal PNGs, and a capture brief.

## 1. Question

Do the preserved ingress and cookie observations show that disabled affinity caused session-state loss and that enabling affinity restored continuity?

## 2. Setup




Prepare a dedicated lab resource group, set `$RG`, `$LOCATION`, `$ACA_ENV_NAME`, and `$APP_NAME`, and confirm Azure CLI authentication before running the scenario.

## 3. Hypothesis




If disabled affinity causes the session-state symptom, repeated requests from the same cookie-preserving client should reach different replicas and lose in-process state before affinity is enabled, then remain on one available replica and retain state afterward.

## 4. Prediction

The ingress configuration and response headers should change when affinity is toggled. Proving symptom recovery additionally requires replica identity and application-session results from repeated requests by the same client.

## 5. Experiment




Use one cookie-preserving client to capture replica identity and session state across repeated requests with affinity disabled, enabled, and disabled again. The preserved run contains ingress and response-header observations but no request-level state sequence.

## 6. Execution

Run the commands in the **Experiment** section sequentially in a shell with the Azure CLI authenticated. Capture all terminal output for the Observation section.

## 7. Observation




Record ingress affinity, revision mode, replica count, cookie exchange, replica identity, and application session state for each request. The preserved evidence records configuration and cookie behavior only.

## 8. Measurement

- [Observed] On 2026-05-01, the app had three replicas, ingress reported no sticky-session configuration, and enabling affinity changed the ingress field to `sticky` and produced an `acaAffinity` response cookie.
- [Observed] After affinity was set to `none`, a subsequent response did not include that cookie.
- [Not Proven] The retained evidence does not include replica identities across repeated requests, a session-state failure, or restored application continuity.

## 9. Analysis

The observations demonstrate the configuration and cookie behavior documented for session affinity. They do not measure the lab's stated symptom: no retained request sequence identifies which replica handled each request or whether application state was lost and recovered. The cookie toggle therefore supports feature operation but does not isolate affinity as the cause of a session failure.

## 10. Conclusion

**Inconclusive for session-state loss and recovery.** Cookie absence/presence after the affinity toggle is **Observed** and consistent with Microsoft Learn. Whether disabled affinity caused state loss, and whether enabling it restored continuity, is **Not Proven** by the preserved run.

## 11. Falsification

No falsification run is preserved. A discriminating control would use one cookie jar and an application response that exposes replica identity plus session state; send the same request sequence with affinity `none`, with affinity `sticky`, and again with `none`, while holding revision, replica count, client, and application code fixed. The hypothesis would be weakened if state remains continuous without affinity or fails while the same available replica continues to receive the cookie-bearing requests.

## 12. Evidence

- [Observed] Ingress configuration changed from no sticky-session setting to `sticky`, and the response then set `acaAffinity`.
- [Observed] After affinity returned to `none`, a subsequent response omitted the cookie.
- [Not Proven] No preserved request series shows cross-replica routing, session-state loss, continuity after the change, or recurrence after reversal.

### Observed Evidence (Live Azure Test — CLI-only reproduction; no Portal captures yet)

[Observed] App deployed with `minReplicas=3`. `az containerapp ingress show` confirmed
`stickySessions: null` by default (affinity disabled).

[Observed] After `az containerapp ingress sticky-sessions set --affinity sticky`,
`stickySessions` field changed to `{'affinity': 'sticky'}`.

[Observed] `curl -sv https://${FQDN}` response included:

```text
< set-cookie: acaAffinity="4b163c42b8f13b28"; Path=/; HttpOnly; SameSite=None; Secure;
```

[Observed] After `--affinity none`, no `set-cookie` header was returned on subsequent requests.

[Inferred] The `acaAffinity` cookie is the platform's sticky-session token. Clients that do not
send this cookie will be load-balanced across all replicas, potentially breaking session state
stored in-process.

Environment: `rg-aca-lab-test4` / `cae-lab-test4`, `koreacentral`, Consumption plan. App: `ca-session-affinity` (3 replicas), external ingress.

## 13. Solution

Enable affinity only for a supported single-revision HTTP-ingress scenario, then verify replica identity and application state with the same cookie-preserving client. A returned cookie alone is not a recovery check.

## 14. Prevention

Add the configuration requirement to your infrastructure-as-code templates and pre-deployment checklists. Enable Azure Policy or Advisor recommendations to detect the misconfiguration before it reaches production.

## 15. Takeaway

The retained run validates the affinity setting and cookie behavior, not the claimed state-loss failure. Use sticky sessions only within their documented scope, and verify replica identity plus application state before attributing a continuity problem to affinity.

## 16. Support Takeaway

When escalating or handing off, preserve the affinity setting, cookie exchange, revision mode, replica identities, and application-state results from one repeated request sequence. A cookie alone is not proof that affinity caused or corrected the incident.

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
| `az group delete` | Tears down the sticky-session reproduction once routing evidence has been retained. |
| `--name` | Restricts deletion to `"$RG"`, the dedicated group used for the sticky-session routing reproduction. |
| `--yes` | Approves destruction of the session-affinity lab group without waiting for keyboard confirmation. |
| `--no-wait` | Continues immediately after Azure queues removal of the affinity test resources. |

## Related Playbook

- [Session Affinity Failure](../playbooks/networking-advanced/session-affinity-failure.md)

## Page Flow

<!-- diagram-id: session-affinity-failure-page-flow -->
```mermaid
flowchart TD
    BASELINE["Send repeated HTTP requests with the affinity cookie"] --> TRIGGER["Apply the lab's affinity misconfiguration"]
    TRIGGER --> OBSERVE["Record cookie and replica responses"]
    OBSERVE --> FIX["Restore supported sticky-session settings"]
    FIX --> VERIFY["Repeat the same cookie-preserving requests"]
    VERIFY --> FALSIFY["Reapply only the misconfiguration"]
```

This procedure tests the configured HTTP single-revision scenario; it does not claim that every session-state failure is caused by sticky-session settings.

## See Also

- [Ingress in Azure Container Apps](../../platform/networking/ingress.md)
- [Networking Best Practices](../../best-practices/networking.md)
- [WebSocket and gRPC Ingress](./websocket-grpc-ingress.md)

## Sources

- [Session affinity in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/sticky-sessions)
- [Ingress in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/ingress-overview)
