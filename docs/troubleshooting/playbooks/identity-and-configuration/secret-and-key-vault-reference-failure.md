---
content_sources:
  diagrams:
    - id: troubleshooting-decision-flow
      type: flowchart
      source: mslearn-adapted
      based_on:
        - https://learn.microsoft.com/en-us/azure/container-apps/manage-secrets
        - https://learn.microsoft.com/en-us/azure/container-apps/manage-secrets#reference-secret-from-key-vault
        - https://learn.microsoft.com/en-us/azure/container-apps/managed-identity
        - https://learn.microsoft.com/en-us/azure/container-apps/firewall-integration
content_validation:
  status: verified
  last_reviewed: 2026-09-11
  reviewer: agent
  core_claims:
    - claim: Azure Container Apps supports both system-assigned and user-assigned managed identities.
      source: https://learn.microsoft.com/en-us/azure/container-apps/managed-identity
      verified: true
    - claim: Each revision in Azure Container Apps is an immutable snapshot of a container app version.
      source: https://learn.microsoft.com/en-us/azure/container-apps/revisions
      verified: true
    - claim: When user-defined routes force Container Apps egress through Azure Firewall, the firewall policy must allow the documented Entra authority endpoints used on this path, including login.microsoftonline.com and login.microsoft.com, so managed identity token acquisition and OIDC discovery can complete.
      source: https://learn.microsoft.com/en-us/azure/container-apps/firewall-integration
      verified: true
---
# Secret and Key Vault Reference Failure

## 1. Summary

### Symptom

Revisions fail or apps crash because secrets are missing, stale, or inaccessible through Key Vault references. Common symptoms include secret resolution errors during revision startup, missing configuration values in application logs, authentication failures, and secret updates that do not appear in running revision behavior.

### Why this scenario is confusing

Secret failures span configuration mapping, revision lifecycle behavior, and Key Vault authorization. A successful `secret set` operation does not mean the running revision is already using the new value, and a valid managed identity does not mean that Key Vault access rights are correct.

### Troubleshooting decision flow

<!-- diagram-id: troubleshooting-decision-flow -->
```mermaid
flowchart TD
    accTitle: Diagnose Container Apps secret resolution
    accDescr: Check the application secret name, optional Key Vault reference identity and access, then apply the documented refresh behavior for updated secrets.

    FAILURE[Secret-related failure]
    DEFINED{Referenced app secret exists?}
    KEYVAULT{Secret uses a Key Vault reference?}
    IDENTITY{Configured identity can read the Key Vault secret?}
    NETWORK{Identity and Key Vault network paths succeed?}
    CHANGE{Was the secret value updated or deleted?}
    MAP[Create or correct the secret name and secretRef mapping]
    ACCESS[Correct the identity, role, vault policy, or secret URI]
    PATH[Correct DNS, route, firewall, or private endpoint policy]
    REFRESH[Deploy a new revision or restart affected revisions after an update]
    DELETE[Remove references before deleting a secret]
    COLLECT[Collect logs, revision state, secret mapping, and dependency evidence]
    RECLASSIFY[Reclassify the failure using the new evidence]
    VERIFY[Verify secret resolution and application behavior]

    FAILURE --> DEFINED
    DEFINED -->|No| MAP
    DEFINED -->|Yes| KEYVAULT
    KEYVAULT -->|No| CHANGE
    KEYVAULT -->|Yes| IDENTITY
    IDENTITY -->|No| ACCESS
    IDENTITY -->|Yes| NETWORK
    NETWORK -->|No| PATH
    NETWORK -->|Yes| CHANGE
    CHANGE -->|Updated| REFRESH
    CHANGE -->|Deleted or planned deletion| DELETE
    CHANGE -->|Neither| COLLECT
    COLLECT --> RECLASSIFY
    RECLASSIFY --> FAILURE
    MAP --> VERIFY
    ACCESS --> VERIFY
    PATH --> VERIFY
    REFRESH --> VERIFY
    DELETE --> VERIFY

    LEGEND["Arrow key<br/>solid = diagnostic progression"]
```

*Figure: Secret updates and deletions require different actions; Key Vault references add identity, authorization, and network gates.*

## 2. Common Misreadings

- "Secret set command succeeded, so app uses it immediately." Secret updates require a new revision or restart path.
- "Key Vault reference means no RBAC checks." Managed identity still needs Key Vault access rights.

## 3. Competing Hypotheses

| Hypothesis | Typical Evidence For | Typical Evidence Against |
|---|---|---|
| Missing secret or wrong `secretRef` | Provisioning logs mention unresolved secret | `secret list` contains exact referenced name |
| Key Vault access denied | 403 from Key Vault and identity token success | Vault access works with same identity |
| Stale revision after secret change | Behavior unchanged until new revision deploy | New revision already active with updated value |
| Managed identity OIDC discovery blocked by egress control (UDR → Azure Firewall) | `az containerapp secret set --identity ... --key-vault-url ...` fails with `Unable to get value using Managed identity` and `Get https://login.microsoftonline.com/<tenant>/.well-known/openid-configuration: EOF` (or the same error on `login.microsoft.com` — the OIDC discovery client picks one Entra authority host at runtime); firewall `Deny` row for **either** `login.microsoftonline.com` **or** `login.microsoft.com` from the workload subnet source IP inside the failure window; MI and RBAC both correct | Direct probes from the workload path to **both** `login.microsoftonline.com` **and** `login.microsoft.com` succeed (a single-host probe is not sufficient because the client may pick the other host); no firewall on the workload path; OR firewall Application Rule permitting **both** Entra authority FQDNs from the workload subnet is present |

## 4. What to Check First

### Metrics

- Deployment failure count and configuration error trend.

### Logs

```kusto
let AppName = "ca-myapp";
ContainerAppSystemLogs_CL
| where ContainerAppName_s == AppName
| where Log_s has_any ("secret", "KeyVault", "vault", "reference", "denied")
| project TimeGenerated, RevisionName_s, Reason_s, Log_s
| order by TimeGenerated desc
```

### Platform Signals

```bash
az containerapp secret list --name "$APP_NAME" --resource-group "$RG"
az containerapp show --name "$APP_NAME" --resource-group "$RG" --query "properties.template.containers[].{container:name, env:env[].{name:name, secretRef:secretRef}}" --output json
az containerapp show --name "$APP_NAME" --resource-group "$RG" --query "identity" --output json
```

| Command/Parameter | Purpose |
|---|---|
| `az containerapp secret list` | Lists secret names and Key Vault references to determine whether the expected reference exists on the app. |
| `--name` (`az containerapp secret list`) | Lists secrets defined on `$APP_NAME`, where the unresolved `secretRef` is consumed. |
| `--resource-group` (`az containerapp secret list`) | Scopes the secret inventory to the resource group containing the app with the unresolved `secretRef`. |
| `az containerapp show` | Projects every container's environment-variable name/`secretRef` bindings so each `secretRef` can be matched to the secret inventory. |
| `--name` (`az containerapp show`) | Reads environment mappings and identity from `$APP_NAME`. |
| `--resource-group` (`az containerapp show`) | Retrieves the affected app configuration from `$RG`. |
| `--query` (`az containerapp show`) | Projects each container's name and each env entry's `name` and `secretRef`, across all containers, beside app identity data. `secretRef` is `null` for a literal-value entry and the referenced secret's name for a secret-backed entry; the raw `value` field is never emitted. |
| `--output` (`az containerapp show`) | Preserves the projected environment and identity structures as JSON for correlation. |

!!! warning "Do not dump the raw `env` array"
    `--query "properties.template.containers[].env"` (or `[0].env`) returns every environment variable's `value` field in plaintext for entries that are not `secretRef`-backed. If you must inspect an actual value during local, single-use triage, do so only on your own workstation, write the output to a path outside the repository with `umask 077`, never paste it into tickets, chat, or support evidence, and delete it once the investigation is done.


## 5. Evidence to Collect

### Required Evidence

| Evidence | Command/Query | Purpose |
|---|---|---|
| Secret inventory | `az containerapp secret list --name "$APP_NAME" --resource-group "$RG"` | Verify that each referenced secret exists |
| Environment mapping | `` az containerapp show --name "$APP_NAME" --resource-group "$RG" --query "properties.template.containers[].{container:name, env:env[].{name:name, secretRef:secretRef}}" --output json `` | Confirm `secretRef` names and env mapping across all containers, without exposing plaintext values |
| Identity configuration | `az containerapp show --name "$APP_NAME" --resource-group "$RG" --query "identity" --output json` | Verify managed identity is present |
| Key Vault secret state | `az keyvault secret show --vault-name "my-kv" --name "my-secret" --query "attributes.enabled" --output tsv` | Confirm the referenced secret is enabled |
| Vault access scope | `az role assignment list --scope "$(az keyvault show --name "my-kv" --resource-group "$RG" --query id --output tsv)" --assignee "$(az containerapp show --name "$APP_NAME" --resource-group "$RG" --query identity.principalId --output tsv)" --output table` | Verify the app identity has access |
| Revision freshness | `az containerapp revision list --name "$APP_NAME" --resource-group "$RG" --output table` | Confirm whether a new revision is active after secret change |
| Secret-related system logs | KQL on `ContainerAppSystemLogs_CL` | Identify unresolved secret and Key Vault errors |

### Useful Context

- Whether the app uses direct secrets or Key Vault references.
- Whether the secret was recently rotated or renamed.
- Whether the app is using the expected revision after the secret change.

Observed provisioning baseline:

```text
$ az containerapp show --name "$APP_NAME" --resource-group "$RG" --query provisioningState
"Succeeded"
```

## 6. Validation and Disproof by Hypothesis

### H1: Missing secret or wrong `secretRef`

**Signals that support:**

- Provisioning logs mention unresolved secret.
- `secretRef` names in environment configuration do not match the app secret set.
- `az containerapp secret list --name "$APP_NAME" --resource-group "$RG"` does not contain the exact referenced name.

**Signals that weaken:**

- `secret list` contains the exact referenced name.
- Environment mapping shows the expected `secretRef` values.

**What to verify:**

```bash
az containerapp secret list --name "$APP_NAME" --resource-group "$RG"
az containerapp show --name "$APP_NAME" --resource-group "$RG" --query "properties.template.containers[].{container:name, env:env[].{name:name, secretRef:secretRef}}" --output json
```

| Command/Parameter | Purpose |
|---|---|
| `az containerapp secret list` | Rechecks the app's secret reference metadata after the Key Vault URI or identity assignment is corrected. |
| `--name` (`az containerapp secret list`) | Lists secret names defined on `$APP_NAME`. |
| `--resource-group` (`az containerapp secret list`) | Reads `$APP_NAME` secret names from `$RG`. |
| `az containerapp show` | Shows which environment variables consume each secret across every container, identifying references that still use an obsolete name. |
| `--name` (`az containerapp show`) | Reads environment mappings from `$APP_NAME`. |
| `--resource-group` (`az containerapp show`) | Opens the app in `$RG` before comparing environment references with its secret inventory. |
| `--query` (`az containerapp show`) | Lists every container's environment entry `name` and `secretRef`, so the misspelled or absent `secretRef` name can be found directly, without emitting the raw `value` field. |
| `--output` (`az containerapp show`) | Returns the projected environment array as JSON so every `secretRef` remains visible. |


**Disproof logic:**

If every `secretRef` exactly matches a defined secret and system logs do not report unresolved secret errors, this hypothesis is weakened.

### H2: Key Vault access denied

**Signals that support:**

- 403 from Key Vault and identity token success.
- Managed identity exists, but vault access does not work.
- System logs include `KeyVault`, `vault`, `reference`, or `denied` messages.

**Signals that weaken:**

- Vault access works with the same identity.
- Role assignment output confirms expected access scope.
- The referenced secret is enabled and accessible.

**What to verify:**

```bash
az containerapp show --name "$APP_NAME" --resource-group "$RG" --query "identity" --output json
az keyvault secret show --vault-name "my-kv" --name "my-secret" --query "attributes.enabled" --output tsv
az role assignment list --scope "$(az keyvault show --name "my-kv" --resource-group "$RG" --query id --output tsv)" --assignee "$(az containerapp show --name "$APP_NAME" --resource-group "$RG" --query identity.principalId --output tsv)" --output table
```

| Command/Parameter | Purpose |
|---|---|
| `az keyvault show` | Resolves the Key Vault ARM ID used as the exact RBAC scope for the access check. |
| `--name` (`az keyvault show`) | Selects `my-kv`, matching the vault named in the nested command. |
| `--resource-group` (`az keyvault show`) | Selects the resource group containing `my-kv` so the command returns the exact vault ARM scope used by RBAC. |
| `--query` (`az keyvault show`) | Selects the vault resource ID used as the expected RBAC assignment scope. |
| `--output` (`az keyvault show`) | Assigns the full vault ARM ID to the shell variable without enclosing quotes. |
| `az containerapp show` | Returns the app identity used for Key Vault access so its object can be checked against vault permissions. |
| `--name` (`az containerapp show`) | Selects `$APP_NAME`, whose managed-identity principal is the RBAC assignee. |
| `--resource-group` (`az containerapp show`) | Reads the affected app from `$RG` before extracting its principal ID. |
| `--query` (`az containerapp show`) | Returns the principal ID with its identity configuration to identify which app identity should have vault access. |
| `--output` (`az containerapp show`) | Emits only the principal GUID for use by the role-assignment filter. |
| `az keyvault secret show` | Reads the referenced secret's enabled state independently of the app configuration. |
| `--vault-name` (`az keyvault secret show`) | Opens `my-kv`, the vault backing this example reference. |
| `--name` (`az keyvault secret show`) | Inspects `my-secret`, the referenced secret whose disabled state could mimic access denial. |
| `--query` (`az keyvault secret show`) | Reads the secret's enabled attribute to separate authorization failures from a disabled secret version. |
| `--output` (`az keyvault secret show`) | Prints the enabled state as a plain Boolean for the access check. |
| `az role assignment list` | Enumerates role assignments at the requested principal or scope to evaluate the vault URI, identity, and authorization path. |
| `--scope` (`az role assignment list`) | Limits the RBAC lookup to the Key Vault resource ID returned by the nested `az keyvault show` command. |
| `--assignee` (`az role assignment list`) | Filters grants to the app principal ID returned by the nested `az containerapp show` command. |
| `--output` (`az role assignment list`) | Displays matching vault grants in a table so role and scope can be verified together. |


```kusto
let AppName = "ca-myapp";
ContainerAppSystemLogs_CL
| where ContainerAppName_s == AppName
| where Log_s has_any ("secret", "KeyVault", "vault", "reference", "denied")
| project TimeGenerated, RevisionName_s, Reason_s, Log_s
| order by TimeGenerated desc
```

**Disproof logic:**

If the same identity can access the vault, the secret is enabled, and role assignment output matches expectations without 403 evidence, access denial becomes less likely.

### H3: Stale revision after secret change

**Signals that support:**

- Behavior remains unchanged until a new revision deploys.
- Secret updates do not appear in running revision behavior.
- Revision list shows that the expected new revision is not active.

**Signals that weaken:**

- New revision already active with updated value.
- Current behavior matches the new secret value.

**What to verify:**

| Command | Why it is used |
|---|---|
| `az containerapp revision list ...` | Lists all revisions for the Container App so you can confirm whether a new revision became active after the secret change; if the same old revision is still `Active`, the running workload has not observed the updated secret yet. |

```bash
az containerapp revision list --name "$APP_NAME" --resource-group "$RG" --output table
```

| Command/Parameter | Purpose |
|---|---|
| `az containerapp revision list` | Lists revision provisioning states to identify the revision rejected while resolving its secret reference. |
| `--name` (`az containerapp revision list`) | Lists revisions belonging to `$APP_NAME` after the secret update. |
| `--resource-group` (`az containerapp revision list`) | Reads revision history for the app in `$RG`. |
| `--output` (`az containerapp revision list`) | Shows active state and creation order in a table to identify whether the expected revision was created. |


**Disproof logic:**

If a new revision is already active and behavior reflects the updated value, stale revision state is not the primary cause.

### H4: Managed Identity OIDC Discovery Blocked by Egress Control (UDR → Azure Firewall)

**Signals that support:**

- `az containerapp secret set --identity system --key-vault-url ...` (or `--identity <user-assigned-id>`) fails with exit code non-zero.
- `stderr` contains the marker phrases `Failed to update secrets` and `Unable to get value using Managed identity`.
- `stderr` includes the substring `.well-known/openid-configuration:` on **either** `login.microsoftonline.com` **or** `login.microsoft.com` (the OIDC discovery client picks one host at runtime), followed by a transport-level error (`EOF`, `connection reset`, `TLS handshake failure`, or timeout) rather than an HTTP status code from Microsoft Entra ID.
- The Container Apps environment uses workload-profile networking with a `0.0.0.0/0 → Azure Firewall private IP` UDR on the workload subnet.
- Azure Firewall policy does not carry an Application Rule that permits `login.microsoftonline.com` and `login.microsoft.com` from the workload subnet source range.
- Azure Firewall application-rule log carries a `Deny` action row for **either** `login.microsoftonline.com` **or** `login.microsoft.com` (whichever host the OIDC discovery client happened to try) from a source IP inside the workload subnet, timestamped inside the failure window.
- The managed identity is correctly assigned to the Container App (`principalId` present) and holds `Key Vault Secrets User` at the target Key Vault scope; the Key Vault firewall / private endpoint allows the caller's outbound path.
- The failure is **only** visible in the control-plane secret-set output. `latestReadyRevisionName` does not change, ingress continues to return HTTP 200, and the app remains `Healthy/Running` (silence gate).

**Signals that weaken:**

- Direct probes from the same egress path to **both** `https://login.microsoftonline.com/<tenant>/.well-known/openid-configuration` **and** `https://login.microsoft.com/<tenant>/.well-known/openid-configuration` succeed and return discovery JSON. Probing only one host is not sufficient to weaken H4 because the OIDC discovery client may pick either host at runtime — a firewall rule that permits only one Entra authority FQDN will silently drop discovery calls that pick the other, so the weakening evidence must confirm both hosts are reachable.
- No firewall or NVA is on the workload subnet egress path (for example, a Consumption-only environment without UDR, or a workload-profile environment with default internet-bound egress).
- The firewall policy already contains an Application Rule that permits the Entra authority FQDNs from the workload subnet, and the firewall log shows an `Allow` row for the same destination in the failure window.
- The failure signature is an HTTP 401 or 403 from Microsoft Entra ID or from Key Vault rather than a transport-level `EOF` on the OIDC discovery URL. HTTP status codes point to H2 (Key Vault access denied) or a token audience / SDK config issue, not to a network path drop.

**What to verify:**

```bash
# 1. Confirm the failure surface (marker strings in stderr)
az containerapp secret set --name "$APP_NAME" --resource-group "$RG" \
    --secrets "kvref-diag=keyvaultref:https://<vault>.vault.azure.net/secrets/<name>,identityref:system" \
    2> /tmp/secret-set-stderr.txt || true
grep -E "Failed to update secrets|Unable to get value using Managed identity|openid-configuration" /tmp/secret-set-stderr.txt

# 2. Confirm the workload subnet routes 0.0.0.0/0 through Azure Firewall
INFRA_SUBNET_ID="$(az containerapp env show --name "$ACA_ENV_NAME" --resource-group "$RG" \
    --query "properties.vnetConfiguration.infrastructureSubnetId" --output tsv)"
ROUTE_TABLE_ID="$(az network vnet subnet show --ids "$INFRA_SUBNET_ID" \
    --query "routeTable.id" --output tsv)"
if [ -n "$ROUTE_TABLE_ID" ]; then
    az network route-table route list --route-table-name "$(basename "$ROUTE_TABLE_ID")" \
        --resource-group "$RG" --output table
fi

# 3. Confirm the firewall policy Application Rules for the Entra authority FQDNs
az network firewall policy rule-collection-group collection list \
    --policy-name "$FIREWALL_POLICY_NAME" \
    --resource-group "$RG" \
    --rule-collection-group-name "$FIREWALL_POLICY_RCG_NAME" \
    --query "[?ruleCollectionType=='FirewallPolicyFilterRuleCollection'].{name:name, rules:rules[?ruleType=='ApplicationRule'].{name:name, targetFqdns:targetFqdns}}" \
    --output json

# 4. Confirm the MI, RBAC, and Key Vault network path are all healthy
#    (rules out the non-H4 hypotheses: missing identity, missing role, or
#     Key Vault firewall blocking the caller). If any of these three
#     surfaces are broken, the failure is not H4.
APP_MI_PRINCIPAL_ID="$(az containerapp show --name "$APP_NAME" --resource-group "$RG" \
    --query "identity.principalId" --output tsv)"
echo "Managed identity principalId: $APP_MI_PRINCIPAL_ID"
KEY_VAULT_ID="$(az keyvault show --name "$KEY_VAULT_NAME" --resource-group "$RG" \
    --query "id" --output tsv)"
az role assignment list --assignee "$APP_MI_PRINCIPAL_ID" --scope "$KEY_VAULT_ID" \
    --query "[].{roleDefinitionName:roleDefinitionName, scope:scope}" --output table
az keyvault show --name "$KEY_VAULT_NAME" --resource-group "$RG" \
    --query "{networkAcls:properties.networkAcls, publicNetworkAccess:properties.publicNetworkAccess}" \
    --output json
```

| Command/Parameter | Purpose |
|---|---|
| `az containerapp env show` | Reads the managed environment to discover its infrastructure subnet. |
| `--name` (`az containerapp env show`) | Selects `$ACA_ENV_NAME`, whose infrastructure subnet owns the forced egress route. |
| `--resource-group` (`az containerapp env show`) | Scopes the lookup to the environment whose infrastructure subnet supplies the starting point for the forced-egress route trace. |
| `--query` (`az containerapp env show`) | Identifies the environment infrastructure subnet whose route table controls managed-identity discovery traffic. |
| `--output` (`az containerapp env show`) | Captures the subnet ARM ID as a raw string for the nested subnet inspection. |
| `az network vnet subnet show` | Resolves the route table attached to the infrastructure subnet. |
| `--ids` (`az network vnet subnet show`) | Targets the full resource ID `$INFRA_SUBNET_ID`, avoiding ambiguous name-and-scope reconstruction. |
| `--query` (`az network vnet subnet show`) | Selects the attached route-table ID to locate the UDR that may divert identity endpoints through Azure Firewall. |
| `--output` (`az network vnet subnet show`) | Returns the route-table resource ID alone for subsequent route inspection. |
| `az containerapp show` | Retrieves the app's managed-identity principal ID for RBAC comparison. |
| `--name` (`az containerapp show`) | Extracts the managed-identity principal from `$APP_NAME`. |
| `--resource-group` (`az containerapp show`) | Reads the affected app from `$RG` to recover its managed-identity principal. |
| `--query` (`az containerapp show`) | Obtains the managed-identity object ID whose vault role assignments must remain valid after network checks. |
| `--output` (`az containerapp show`) | Emits the identity object ID in command-ready text form for the RBAC query. |
| `az keyvault show` | Reads the Key Vault resource ID and network-access configuration. |
| `--name` (`az keyvault show`) | Opens `$KEY_VAULT_NAME` to verify its network ACLs and ARM scope. |
| `--resource-group` (`az keyvault show`) | Locates the vault in `$RG` before comparing its network ACLs with the egress path. |
| `--query` (`az keyvault show`) | Combines the vault ID with network ACL and public-access settings to test whether the vault path itself is restricted. |
| `--output` (`az keyvault show`) | Returns the selected vault network settings as JSON for the H4 exclusion check. |
| `az containerapp secret set` | Sets `az containerapp secret set` to obtain or change the app identity used for token acquisition. |
| `--name` (`az containerapp secret set`) | Applies the diagnostic Key Vault reference to `$APP_NAME`. |
| `--resource-group` (`az containerapp secret set`) | Applies the diagnostic Key Vault reference to the app deployed in `$RG`. |
| `--secrets` (`az containerapp secret set`) | Creates `kvref-diag` with the shown vault URI and system identity so the failing control-plane lookup can be reproduced. |
| `az network route-table route list` | Lists routes affecting vault traffic to expose a next hop that prevents the app from reaching Key Vault. |
| `--route-table-name` (`az network route-table route list`) | Uses the basename of `$ROUTE_TABLE_ID`, the route table attached to the environment subnet. |
| `--resource-group` (`az network route-table route list`) | Opens the route table from `$RG` that is attached to the environment infrastructure subnet. |
| `--output` (`az network route-table route list`) | Displays routes in columns so the `0.0.0.0/0` next hop can be recognized immediately. |
| `az network firewall policy rule-collection-group collection list` | Lists `az network firewall policy rule-collection-group collection list` to obtain or change the app identity used for token acquisition. |
| `--policy-name` (`az network firewall policy rule-collection-group collection list`) | Selects `$FIREWALL_POLICY_NAME`, the policy on the forced egress path. |
| `--resource-group` (`az network firewall policy rule-collection-group collection list`) | Reads the firewall policy in `$RG` whose collections govern the forced egress route. |
| `--rule-collection-group-name` (`az network firewall policy rule-collection-group collection list`) | Limits inspection to `$FIREWALL_POLICY_RCG_NAME`, where the Entra authority allow rule should reside. |
| `--query` (`az network firewall policy rule-collection-group collection list`) | Filters to firewall policy filter collections and summarizes their rules to find identity-discovery or vault destinations that are denied. |
| `--output` (`az network firewall policy rule-collection-group collection list`) | Returns the projected application rules as JSON so both Entra FQDNs can be checked. |
| `az role assignment list` | Enumerates role assignments at the requested principal or scope to evaluate the app identity used for token acquisition. |
| `--assignee` (`az role assignment list`) | Filters grants to `$APP_MI_PRINCIPAL_ID`, the app's managed identity. |
| `--scope` (`az role assignment list`) | Restricts results to `$KEY_VAULT_ID`, proving authorization at the actual vault boundary. |
| `--query` (`az role assignment list`) | Reduces the app identity's assignments to role names and scopes so valid vault authorization can be confirmed independently of egress. |
| `--output` (`az role assignment list`) | Renders role names and scopes as a table for the non-network hypothesis check. |


```kusto
// Firewall log for Entra authority FQDN during the failure window (schema-tolerant, host-tolerant)
let AcaSubnet = "10.90.0.0/23"; // workload subnet CIDR
let EntraFqdns = dynamic(["login.microsoftonline.com", "login.microsoft.com"]);
let StartTime = todatetime("<failure window start ISO8601>");
let EndTime   = todatetime("<failure window end ISO8601>");
union isfuzzy=true
    (AZFWApplicationRule
        | where TimeGenerated between (StartTime .. EndTime)
        | where Fqdn has_any (EntraFqdns)
        | where ipv4_is_in_range(SourceIp, AcaSubnet)
        | project TimeGenerated, Action, Fqdn, SourceIp, Policy, RuleCollection, Rule),
    (AzureDiagnostics
        | where TimeGenerated between (StartTime .. EndTime)
        | where Category == "AzureFirewallApplicationRule"
        | where msg_s has_any (EntraFqdns)
        | extend Action = extract(@"Action: (\w+)", 1, msg_s)
        | extend SourceIp = extract(@"from (\d+\.\d+\.\d+\.\d+):", 1, msg_s)
        | extend Fqdn = extract(@"Url: https?://([^/]+)", 1, msg_s)
        | where ipv4_is_in_range(SourceIp, AcaSubnet)
        | project TimeGenerated, Action, Fqdn, SourceIp, msg_s)
| order by TimeGenerated asc
```

Both `login.microsoftonline.com` and `login.microsoft.com` are documented Entra authority endpoints; the OIDC discovery client may use either host, and matching only one silently misses drops on the other.

**Disproof logic:**

The following observations weaken H4:

- The firewall log shows an `Allow` row for **either** `login.microsoftonline.com` **or** `login.microsoft.com` from the workload subnet source IP during the failure window, AND the failure persists — the network path is not the controlling variable.
- The workload subnet has no UDR forcing egress through Azure Firewall (no `0.0.0.0/0 → VirtualAppliance` next-hop) — there is no firewall on the path.
- Direct probes from the same egress path to **both** `https://login.microsoftonline.com/<tenant>/.well-known/openid-configuration` **and** `https://login.microsoft.com/<tenant>/.well-known/openid-configuration` (for example via `az containerapp exec` running `curl` against both hosts) succeed and return discovery JSON. Probing a single Entra authority host is not sufficient to disprove H4: the OIDC discovery client picks one host at runtime, so a firewall rule that permits only one FQDN will silently drop discovery requests that happen to pick the other, and a one-host probe cannot distinguish that condition from a fully-open path.
- The failure signature is an HTTP 401 or 403 from Microsoft Entra ID or from Key Vault rather than a transport-level `EOF` on the OIDC discovery URL. HTTP status codes point to H2 (Key Vault RBAC) or a token audience / SDK config issue, not to a network path drop.

**`No matching row` is not disproof on its own.** The absence of any `Allow` or `Deny` row for the Entra authority FQDNs in the query result can also mean: firewall diagnostic logging is not enabled, diagnostics are configured to a different Log Analytics workspace, the query window is outside the ingestion latency window (ingestion typically takes 60 seconds or more), the source IP filter (`ipv4_is_in_range(SourceIp, AcaSubnet)`) does not match the actual egress subnet CIDR, or the query is targeting the wrong tenant's diagnostics table. Before treating an empty result as a signal, confirm at least one diagnostic setting routes the `AzureFirewallApplicationRule` log category to the queried Log Analytics workspace, confirm whether the workspace uses **resource-specific tables** (which surface rows in the `AZFWApplicationRule` table) or **Azure diagnostics mode** (which surface rows in the `AzureDiagnostics` table with `Category == "AzureFirewallApplicationRule"`) or both, and confirm the query window extends at least five minutes past the failure timestamp.

### H4 Variants: When Base H4 KQL Returns Zero Rows

The base H4 hypothesis assumes a specific topology: hub-spoke networking + `0.0.0.0/0` UDR forcing egress through Azure Firewall Basic/Standard + missing Application Rule + AzFW diagnostic settings enabled + `Deny` row visible in `AZFWApplicationRule`. The reproducer lab reproduces this exact scenario end-to-end.

However, the same failure surface (`Unable to get value using Managed identity` + `.well-known/openid-configuration: EOF` on either Entra authority FQDN) can result from six other topology variants where the base H4 KQL query returns zero rows. Before treating an empty KQL result as evidence against H4, work through the preflight and variants table below.

**Preflight** (must pass before treating zero rows as disproof):

- At least one diagnostic setting on the Firewall resource routes the `AzureFirewallApplicationRule` log category to the queried Log Analytics workspace — verify with `az monitor diagnostic-settings list --resource $FIREWALL_ID`. `AzureFirewallApplicationRule` is the log-category name; the actual destination table depends on the diagnostic setting's delivery mode (resource-specific mode produces rows in the `AZFWApplicationRule` table; Azure diagnostics mode produces rows in the `AzureDiagnostics` table with `Category == "AzureFirewallApplicationRule"`). Query the mode the diagnostic setting actually uses.
- The Log Analytics workspace queried matches the workspace configured in the Firewall's diagnostic settings target.
- The query window (`StartTime`, `EndTime`) extends at least five minutes past the failure timestamp to account for ingestion latency.
- The `ipv4_is_in_range(SourceIp, AcaSubnet)` filter uses the actual workload subnet CIDR — verify with `az containerapp env show --query "properties.vnetConfiguration.infrastructureSubnetId"` and inspect the corresponding subnet's `addressPrefix`.
- The query targets the correct tenant and subscription context.

If preflight passes and the query still returns zero rows for the failure window, the failure is likely a topology variant. Work through the table in the rule-out order at the bottom.

| Variant | Topology delta from H4a | Why AzFW log is silent | Detection command / query | Fix (summary) |
|---|---|---|---|---|
| **H4a (base — this lab reproduces)** | Baseline: Hub-spoke + UDR + AzFW Basic/Standard + missing Application Rule + diagnostic logging enabled | Not silent — Deny row IS visible | Base H4 KQL returns `Deny` row for the Entra authority FQDN from workload subnet source IP | Add or restore an Application Rule permitting both `login.microsoftonline.com` and `login.microsoft.com` from the workload subnet (see [Section 8](#8-immediate-mitigations) Step 5) |
| **H4b (logging gap)** | H4a topology, but AzFW diagnostic settings disabled at the Firewall resource | Firewall is dropping the packet but not emitting logs | `az monitor diagnostic-settings list --resource $FIREWALL_ID --query "[?logs[?category=='AzureFirewallApplicationRule' && enabled]]"` returns empty array | Enable `AzureFirewallApplicationRule` and `AzureFirewallNetworkRule` categories in the Firewall's diagnostic settings, then reproduce the failure and re-run the base H4 KQL (reproducer: [H4b lab](../../lab-guides/aca-secret-kv-ref-mi-network-path-h4b.md)) |
| **H4c (NSG deny)** | Workload subnet NSG blocks outbound 443/tcp to Microsoft Entra ID destinations; in the reproducer topology there is no AzFW at all | No AzFW in this path — the subnet NSG denies the outbound flow directly, so no firewall log is ever produced (this variant does not assert NSG-vs-AzFW evaluation ordering when a firewall is also present) | Enumerate NSG rules on the workload subnet: `az network vnet subnet show --ids $ACA_INFRA_SUBNET_ID --query "networkSecurityGroup.id" --output tsv` to locate the NSG, then `az network nsg rule list --nsg-name $NSG_NAME --resource-group $NSG_RG` and look for outbound rules that deny 443/tcp to the `AzureActiveDirectory` service tag, to Microsoft-published Entra IP ranges, or to `Internet`. If NSG flow logs are enabled on the workload subnet, inspect the actual exported flow-log data in the target storage account or via Traffic Analytics in Log Analytics — `az network watcher flow-log show` only returns the flow-log *configuration*, not the flow records themselves | Add an outbound NSG rule permitting 443/tcp to the `AzureActiveDirectory` service tag (the documented Container Apps outbound dependency for managed identity token acquisition — see [Egress Control — Required Outbound Dependencies](../../../platform/networking/egress-control.md#required-outbound-dependencies)), then re-verify (reproducer: [H4c lab](../../lab-guides/aca-secret-kv-ref-mi-network-path-h4c.md)) |
| **H4d (Virtual WAN + Routing Intent)** | Virtual WAN Hub + Azure Firewall + Routing Intent policy (`InternetTraffic + PrivateTraffic → AzFW`) instead of hub-spoke + UDR | Traffic path differs from hub-spoke UDR model. Routing Intent may route outbound through an unexpected next-hop (a different regional hub, or a bypass path), or the effective route table may not have converged after a recent policy edit. AzFW may never receive the packet if the effective route does not target it. | `az network vhub get-effective-routes --resource-type HubVirtualNetworkConnection --resource-id $ACA_VNET_CONNECTION_ID --name $VHUB_NAME --resource-group $VWAN_RG` — verify next-hop for `0.0.0.0/0` targets the expected AzFW private IP. `--resource-type` accepts `RouteTable`, `ExpressRouteConnection`, `HubVirtualNetworkConnection`, `VpnConnection`, or `P2SConnection` (not `Subnet`); use the VNet-connection resource ID of the ACA infrastructure VNet's connection to this hub. Also: `az network vhub routing-intent show --vhub $VHUB_NAME --name defaultRoutingIntent --resource-group $VWAN_RG` — verify Routing Intent policy is enabled and targets AzFW for `InternetTraffic`. | Verify the Routing Intent policy targets the correct AzFW resource; if the policy was recently edited, wait for the policy provisioning state to reach `Succeeded` and re-check effective routes (route propagation across regional hubs is not instantaneous); temporarily disable Routing Intent to isolate the variable; escalate to Azure Support for Virtual WAN-scope routing behavior investigation (reproducer: [H4d lab](../../lab-guides/aca-secret-kv-ref-mi-network-path-h4d.md)) |
| **H4e (custom DNS override for Entra authority)** | A custom or private DNS configuration overrides the public authority record for `login.microsoftonline.com` or `login.microsoft.com` — via a custom DNS server on the VNet, a conditional forwarder pointing to an on-premises resolver, a split-horizon private DNS zone, or an incorrect A record — and resolves the Entra authority host to an IP that does not route (a private RFC1918 address, a stale public IP, or a black-hole address). Microsoft does not publish a `privatelink.microsoftonline.com` Private Endpoint DNS zone for the Entra authority; the H4e trigger is always a *custom* override, not a supported private-link zone. | TCP connection times out at DNS resolution or at TCP handshake; nothing reaches the firewall | `az containerapp exec --name $APP_NAME --resource-group $RG --command "nslookup login.microsoftonline.com"` returns an unexpected address (RFC1918 private IP or a non-Microsoft public IP); OR `az network vnet show --ids $ACA_INFRA_VNET_ID --query "dhcpOptions.dnsServers"` shows custom DNS server IPs (any DNS server other than Azure-provided `168.63.129.16`); OR `az network private-dns zone list --resource-group $RG` shows a zone containing `login.microsoftonline.com` or `login.microsoft.com` A records linked to the workload VNet | Remove the overriding A record; configure conditional forwarders on the custom DNS resolver so Entra authority hosts resolve against Azure public DNS; unlink the custom private DNS zone from the workload VNet; or switch DHCP options back to Azure-provided DNS (reproducer: [H4e lab](../../lab-guides/aca-secret-kv-ref-mi-network-path-h4e.md)) |
| **H4f (3rd-party NVA)** | A vendor NVA (PaloAlto Panorama, Checkpoint, Fortinet FortiGate, or similar) is in the workload egress path instead of (or in addition to) Azure Firewall | AzFW logs are empty because the traffic is dropped at the NVA before reaching AzFW; only the NVA's own diagnostic tooling shows the block | `az network vhub get-effective-routes` shows the next-hop IP is an IP inside a subnet hosting the NVA rather than the AzFW private IP; OR customer confirms 3rd-party NVA is deployed in path | Configure the NVA's outbound policy to permit HTTPS to `login.microsoftonline.com` and `login.microsoft.com`; NVA-specific troubleshooting is out of Azure Support scope — engage the NVA vendor (reproducer: [H4f lab](../../lab-guides/aca-secret-kv-ref-mi-network-path-h4f.md), which substitutes a Linux forwarding VM for the vendor NVA) |
| **H4g (TLS inspection with untrusted intermediary cert)** | AzFW Premium or 3rd-party NVA performs TLS inspection on outbound HTTPS to the Entra authority, and the intercepting device presents a certificate chain the caller does not trust | The block is at the TLS handshake layer, not at the domain layer. AzFW logs may still show an `AZFWApplicationRule` row for the Entra authority FQDN but with signals of a TLS handshake failure rather than a plain `Deny`. | Query AzFW logs without the `Action == "Deny"` filter and look for TLS/certificate/handshake signals in the row payload for the Entra authority FQDN. Corroborate from the workload subnet: `az containerapp exec --name $APP_NAME --resource-group $RG --command "openssl s_client -connect login.microsoftonline.com:443 -servername login.microsoftonline.com -showcerts"` from a replica shows the certificate chain the caller actually receives — an unexpected intermediary CA in the chain (a corporate TLS inspection CA rather than a public Microsoft-issued chain) indicates the customer's egress path is intercepting TLS. Note: this client-side probe verifies the *network path* is being intercepted; the failing caller in this playbook is the **ACA-managed control-plane worker** (the component that services `az containerapp secret set`), not the workload container, so the workload's own certificate trust store is not the failing component. | **Primary fix:** exempt the Entra authority FQDNs (`login.microsoftonline.com` and `login.microsoft.com`) from TLS inspection at the intercepting device (AzFW Premium TLS-inspection policy exclusion, or the equivalent bypass on a 3rd-party NVA). The `az containerapp secret set` failure is emitted by the ACA-managed control-plane worker on the platform's OIDC discovery call — deploying a corporate root CA into the customer's *workload* container image does not affect that path, because the control-plane worker is not the customer's container. Only disabling or bypassing TLS inspection for the outbound HTTPS flow to the Entra authority resolves the control-plane failure. |

| Command | Why it is used |
|---|---|
| `az monitor diagnostic-settings list --resource $FIREWALL_ID` | Lists diagnostic settings on the Firewall resource so you can confirm whether the `AzureFirewallApplicationRule` and `AzureFirewallNetworkRule` log categories are enabled and where they are routed. If the `AzureFirewallApplicationRule` category is not enabled on any diagnostic setting for this Firewall, both the `AZFWApplicationRule` and the `AzureDiagnostics` tables in the target Log Analytics workspace will be empty even when the firewall is actively dropping packets (H4b). Note also which delivery mode each diagnostic setting uses: resource-specific mode populates the `AZFWApplicationRule` table, Azure diagnostics mode populates the `AzureDiagnostics` table with `Category == "AzureFirewallApplicationRule"`; query the mode the diagnostic setting actually uses. |
| `az network vhub get-effective-routes --resource-type HubVirtualNetworkConnection --resource-id $ACA_VNET_CONNECTION_ID --name $VHUB_NAME --resource-group $VWAN_RG` | Retrieves the effective route table from the Virtual WAN Hub's perspective for the ACA infrastructure VNet's hub connection, so the actual next-hop for `0.0.0.0/0` can be confirmed. The `--resource-type` argument accepts `RouteTable`, `ExpressRouteConnection`, `HubVirtualNetworkConnection`, `VpnConnection`, or `P2SConnection` — pass the VNet-connection resource ID (not a subnet ID). In H4d, this may reveal the traffic is routed to an unexpected hub or bypass path rather than to the expected AzFW private IP. |
| `az network vhub routing-intent show --vhub $VHUB_NAME --name defaultRoutingIntent --resource-group $VWAN_RG` | Reads the Routing Intent policy on the Virtual WAN Hub so the `InternetTraffic` and `PrivateTraffic` next-hop targets can be verified. If Routing Intent is enabled but the policy does not target the expected AzFW, or if the effective route table has not converged after a recent policy edit, egress may bypass firewall inspection entirely (H4d). |
| `az containerapp exec --name $APP_NAME --resource-group $RG --command "nslookup login.microsoftonline.com"` | Executes `nslookup` from inside a running replica to resolve the Entra authority host from the **workload replica's data-plane DNS view**. If the returned address is an RFC1918 private IP (or any non-Microsoft address), a Private DNS zone is overriding the public authority record on that VNet. Paired with the H0 success / H1 failure / H2 recovery pattern, this **strongly suggests** the ACA control-plane secret resolver was affected by a compatible DNS override and the OIDC discovery connection timed out before reaching the firewall (H4e) — but a replica `nslookup` alone does not prove the control-plane resolver saw an identical DNS view, because Azure does not document control-plane/data-plane DNS-view equivalence. |
| `az network private-dns zone list --resource-group $RG` | Enumerates Private DNS zones in the resource group so any zone containing an override A record for the Entra authority (`login.microsoftonline.com` or `login.microsoft.com`) linked to the workload VNet can be identified. Note: Microsoft does not publish a `privatelink.microsoftonline.com` Private Endpoint DNS zone for the Entra authority; the H4e trigger is a *custom* private DNS override (a split-horizon zone, a corporate DNS zone, or a manually-created zone with the Entra authority FQDN as an A record), not a supported private-link zone. |
| `az network nsg rule list --nsg-name $NSG_NAME --resource-group $NSG_RG` (after `az network vnet subnet show --ids $ACA_INFRA_SUBNET_ID --query "networkSecurityGroup.id" --output tsv` to locate the NSG) | Enumerates the outbound rules on the NSG attached to the ACA workload subnet. If an outbound rule denies 443/tcp to the `AzureActiveDirectory` service tag, to Microsoft-published Entra IP ranges, or to `Internet` with higher priority than any Allow rule, an NSG deny is by itself sufficient to explain the OIDC discovery failure and the zero-row H4 KQL result (H4c). When Azure Firewall is also present in the path, empty AzFW logs alone do not prove the NSG acted before the firewall — the NSG deny is the confirmed cause; the relative ordering of NSG versus firewall enforcement is not established by this evidence. `az network watcher flow-log show` only returns the flow-log *configuration* for a given NSG; if flow logs are enabled and you need to see the actual Deny records, query the exported flow-log data in the target storage account or use Traffic Analytics in the linked Log Analytics workspace. |
| `openssl s_client -connect login.microsoftonline.com:443 -servername login.microsoftonline.com -showcerts` (run via `az containerapp exec`) | Establishes a raw TLS connection to the Entra authority from inside a workload replica and prints the full certificate chain the caller receives on that network path. If the leaf certificate is issued by an unexpected intermediary (a corporate TLS inspection CA rather than a public Microsoft-issued chain), the outbound HTTPS flow to the Entra authority is being intercepted for TLS inspection on this network path (H4g). This is a *network-path* diagnostic: the failing caller in this playbook is the ACA-managed control-plane worker, not the workload container's MI client, so the workload's own certificate trust store is not the failing component — the diagnostic value here is confirming the intercepting device is on the path, not that the workload's trust store is missing a CA. |

**Rule-out order** (cheapest verification first):

1. **H4a** — base H4 KQL. If Deny row present → confirmed, apply Section 8 Step 5 mitigation.
2. **H4b** — one CLI call to check diagnostic settings. If diagnostic categories are disabled, enable them and re-reproduce.
3. **H4e** — one `az containerapp exec` call for `nslookup`. Fast to rule out DNS override.
4. **H4c** — NSG rule enumeration. One CLI call pair (`az network vnet subnet show` → `az network nsg rule list`) is enough to rule in or out the documented `AzureActiveDirectory:443` deny pattern; flow logs are optional corroboration only.
5. **H4d** — multiple `az network vhub` calls plus understanding of Virtual WAN topology. Requires the customer environment to have Virtual WAN deployed.
6. **H4g** — TLS inspection scan. Requires understanding of the AzFW Premium or NVA TLS inspection configuration.
7. **H4f** — NVA vendor-specific tooling. Escalate to the NVA vendor.

**Customer scenario mapping**:

- **"Virtual WAN Hub + Firewall + Routing Intent" + "customer reports no firewall block logs"** → most commonly **H4d combined with H4b**, and in customer environments that layer additional egress controls, potentially also **H4g** (Premium TLS inspection on the Entra authority) or **H4e** (custom DNS override on the workload VNet). Verify Routing Intent policy state, Firewall diagnostic settings, TLS-inspection policy scope, and workload-VNet DNS configuration in parallel. If Routing Intent effective routes look correct AND diagnostic settings are enabled AND KQL still returns zero rows for the failure window, treat the empty result as pointing to a route-convergence gap or an interception path rather than a missing Application Rule — re-check effective routes after the policy's provisioning state reaches `Succeeded`, and inspect TLS-inspection exclusions and the workload VNet's `dhcpOptions.dnsServers` before concluding the network path is not the controlling variable.
- **"3rd-party NVA in path" + "no AzFW logs"** → **H4f**. Engage the NVA vendor with the failure timestamp and destination FQDN list.
- **"AzFW logs show TLS handshake errors on Entra authority FQDN"** → **H4g**. Exempt the Entra authority FQDNs (`login.microsoftonline.com` and `login.microsoft.com`) from TLS inspection at the intercepting device. Do not attempt to fix this by installing a corporate root CA into the customer workload image — the failing caller is the ACA-managed control-plane worker, not the customer's container, and the workload image's trust store does not gate that path.
- **"OIDC discovery succeeds sometimes, fails sometimes"** → intermittent behavior — verify the OIDC discovery client host selection (either `login.microsoftonline.com` or `login.microsoft.com`) and confirm the firewall rule permits both FQDNs. This is the base H4a case with a partial rule, not a topology variant.

The H4b (logging-gap) variant now has a fully reproducible end-to-end lab — see the [ACA Secret Key Vault Reference — Logging Gap Variant (H4b) Lab](../../lab-guides/aca-secret-kv-ref-mi-network-path-h4b.md), which proves that re-enabling the `AzureFirewallApplicationRule` diagnostic category restores observability of the denial without restoring connectivity. The H4e (custom DNS override) variant also has a fully reproducible end-to-end lab — see the [ACA Secret Key Vault Reference — DNS Override Variant (H4e) Lab](../../lab-guides/aca-secret-kv-ref-mi-network-path-h4e.md), which proves that a custom Private DNS zone overriding the Entra authority record breaks OIDC discovery before egress reaches the firewall, and that removing the override restores connectivity. The H4d (Virtual WAN + Routing Intent) variant also has a fully reproducible end-to-end lab — see the [ACA Secret Key Vault Reference — Virtual WAN Routing Intent Variant (H4d) Lab](../../lab-guides/aca-secret-kv-ref-mi-network-path-h4d.md), which proves that enabling Routing Intent to route the ACA infrastructure VNet's egress through the Virtual WAN Hub firewall breaks Entra authority reachability, and that disabling Routing Intent — with the firewall policy left unchanged — restores connectivity. The H4c (NSG deny) variant also has a fully reproducible end-to-end lab — see the [ACA Secret Key Vault Reference — NSG Deny Variant (H4c) Lab](../../lab-guides/aca-secret-kv-ref-mi-network-path-h4c.md), which proves that an outbound NSG rule denying AzureActiveDirectory:443 on the ACA workload subnet breaks Entra authority reachability before any firewall path, and that adding the documented higher-priority Allow restores connectivity. The H4g (Azure Firewall Premium TLS inspection) variant also has a fully reproducible end-to-end lab — see the [ACA Secret Key Vault Reference — Firewall Premium TLS Inspection Variant (H4g) Lab](../../lab-guides/aca-secret-kv-ref-mi-network-path-h4g.md), which proves that enabling TLS inspection on the Entra authority FQDNs breaks the control-plane's OIDC discovery call, and that exempting those FQDNs from TLS inspection — with all other topology unchanged — restores connectivity. The H4f (3rd-party NVA) variant also has a fully reproducible end-to-end lab — see the [ACA Secret Key Vault Reference — Third-Party NVA Surrogate Variant (H4f) Lab](../../lab-guides/aca-secret-kv-ref-mi-network-path-h4f.md), which substitutes a Linux forwarding VM for a vendor NVA and proves that a single forwarding-plane DROP rule for the `AzureActiveDirectory` service-tag prefixes on tcp/443 breaks Entra authority reachability — with no Azure Firewall and no TLS inspection anywhere in the topology — and that removing the same rule restores connectivity. With H4f complete, all six H4 network-path variants (H4b, H4c, H4d, H4e, H4f, H4g) now have end-to-end reproducer labs; the shared tracking issue is [issue #307](https://github.com/yeongseon/azure-container-apps-practical-guide/issues/307).

For a fully reproducible end-to-end proof of this hypothesis — including an offline verifier that re-validates the reader-generated H0 → H1 → H2 cohort against 17 gates and enumerates the 8 documented explicit drops (`stderr wording`, `log ingestion latency`, `retry cadence`, `component identity`, `response body shape`, `token caching`, `SKU generality`, `region generality`) — see the [ACA Secret Key Vault Reference — Managed Identity Network Path Lab](../../lab-guides/aca-secret-kv-ref-mi-network-path.md).

## 7. Likely Root Cause Patterns

| Pattern | Frequency | First Signal | Typical Resolution |
|---|---|---|---|
| `secretRef` name mismatch | Common | Unresolved secret in provisioning logs | Fix secret name mapping |
| Missing Key Vault permissions | Common | 403 or denied messages | Grant the app identity the required Key Vault access |
| Secret rotated without revision refresh | Common | Old behavior persists after secret change | Deploy a new revision or restart path |
| MI OIDC discovery blocked by egress control (UDR → Azure Firewall) | Occasional | `Unable to get value using Managed identity` with a transport-level error (`EOF`, connection reset) on `login.microsoftonline.com/<tenant>/.well-known/openid-configuration` (or `login.microsoft.com` — the OIDC discovery client picks one host at runtime); firewall `Deny` row for **either** Entra authority FQDN from the workload subnet source IP | Add or restore an Azure Firewall Application Rule permitting both `login.microsoftonline.com` and `login.microsoft.com` from the workload subnet |
| MI OIDC discovery blocked, non-Application-Rule variant (Virtual WAN Routing Intent, NSG deny, 3rd-party NVA, TLS inspection, Private DNS override, or AzFW diagnostic logging disabled) | Occasional | Base H4 KQL returns zero rows in the failure window despite the `Unable to get value using Managed identity` + OIDC EOF symptom; preflight checks pass; customer topology deviates from hub-spoke + UDR + AzFW Basic/Standard | Work through the [H4 Variants table](#h4-variants-when-base-h4-kql-returns-zero-rows) in rule-out order (H4b diagnostic logging → H4e Private DNS → H4c NSG → H4d Virtual WAN + Routing Intent → H4g TLS inspection → H4f 3rd-party NVA); apply the variant-specific fix from that table |

## 8. Immediate Mitigations

1. Ensure all `secretRef` values map to existing secrets.
2. For Key Vault references, confirm managed identity and vault RBAC/policy access.
3. Rotate or set secret values and deploy a new revision.
4. Validate app behavior with expected config value present.
5. If the workload subnet routes egress through Azure Firewall (or another NVA), verify the firewall policy contains an Application Rule permitting outbound HTTPS to **both** `login.microsoftonline.com` and `login.microsoft.com` from the workload subnet, and confirm the firewall log shows an `Allow` row for **either** Entra authority FQDN in the failure window. If the rule is missing, add or restore it:

    ```bash
    az network firewall policy rule-collection-group collection add-filter-collection \
        --resource-group "$RG" \
        --policy-name "$FIREWALL_POLICY_NAME" \
        --rule-collection-group-name "$FIREWALL_POLICY_RCG_NAME" \
        --name "aca-entra-authority-allow" \
        --collection-priority 200 \
        --action Allow \
        --rule-type ApplicationRule \
        --rule-name "allow-entra-authority" \
        --source-addresses "$ACA_WORKLOAD_SUBNET_CIDR" \
        --protocols Https=443 \
        --target-fqdns "login.microsoftonline.com" "login.microsoft.com"
    ```

    | Command/Parameter | Purpose |
    |---|---|
    | `az network firewall policy rule-collection-group collection add-filter-collection` | Adds the Entra authority allow collection to the selected firewall policy rule-collection group. |
    | `--resource-group` (`az network firewall policy rule-collection-group collection add-filter-collection`) | Uses `$RG`, which contains the firewall policy being repaired. |
    | `--policy-name` (`az network firewall policy rule-collection-group collection add-filter-collection`) | Selects `$FIREWALL_POLICY_NAME`, the policy on the Container Apps egress path. |
    | `--rule-collection-group-name` (`az network firewall policy rule-collection-group collection add-filter-collection`) | Selects `$FIREWALL_POLICY_RCG_NAME`, where the application rule collection is added. |
    | `--name` (`az network firewall policy rule-collection-group collection add-filter-collection`) | Names the new collection `aca-entra-authority-allow`. |
    | `--collection-priority` (`az network firewall policy rule-collection-group collection add-filter-collection`) | Assigns priority `200` within the rule-collection group. |
    | `--action` (`az network firewall policy rule-collection-group collection add-filter-collection`) | Allows traffic matching the new application rules. |
    | `--rule-type` (`az network firewall policy rule-collection-group collection add-filter-collection`) | Creates an `ApplicationRule` collection for FQDN-based HTTPS matching. |
    | `--rule-name` (`az network firewall policy rule-collection-group collection add-filter-collection`) | Names the rule `allow-entra-authority`. |
    | `--source-addresses` (`az network firewall policy rule-collection-group collection add-filter-collection`) | Limits the rule source to `$ACA_WORKLOAD_SUBNET_CIDR`. |
    | `--protocols` (`az network firewall policy rule-collection-group collection add-filter-collection`) | Allows HTTPS on port 443. |
    | `--target-fqdns` (`az network firewall policy rule-collection-group collection add-filter-collection`) | Allows both documented Entra authority hosts: `login.microsoftonline.com` and `login.microsoft.com`. |

6. If Step 5 confirms the firewall Application Rule for both Entra authority FQDNs is already present AND the base H4 KQL returns zero rows in the failure window, work through the [H4 Variants table](#h4-variants-when-base-h4-kql-returns-zero-rows) in rule-out order. Cheapest verification first: check AzFW diagnostic settings enabled at the Firewall resource (H4b, one CLI call), then verify DNS resolution of the Entra authority hosts from the workload path (H4e, one `az containerapp exec` call for `nslookup` plus a check of the workload VNet's `dhcpOptions.dnsServers`), then inspect the outbound NSG rules on the workload subnet for a Deny on 443/tcp to `AzureActiveDirectory` or Entra IP ranges (H4c), then verify Virtual WAN Hub Routing Intent and effective routes if the customer environment uses Virtual WAN (H4d), then verify whether outbound TLS to the Entra authority is being intercepted by running `openssl s_client` from a workload replica and inspecting the returned certificate chain (H4g — if intercepted, exempt the Entra authority FQDNs from TLS inspection at the intercepting device rather than modifying the workload image), and finally 3rd-party NVA policy if the customer environment has a vendor NVA in path (H4f). The customer scenario "Virtual WAN Hub + Firewall + Routing Intent + no firewall block logs" typically resolves as H4d combined with H4b — verify Routing Intent state and Firewall diagnostic settings in parallel, and if effective routes look correct but the base H4 KQL is still empty, re-check the effective routes after the routing policy's provisioning state reaches `Succeeded` before concluding the route topology is not the controlling variable.

## 9. Prevention

- Standardize secret naming and reference patterns.
- Add secret existence checks in deployment pipelines.
- Schedule regular Key Vault permission audits.

## See Also

- [Managed Identity Auth Failure](managed-identity-auth-failure.md)
- [Revision Provisioning Failure](../startup-and-provisioning/revision-provisioning-failure.md)
- [Secret Reference Failures KQL](../../kql/identity-and-secrets/secret-reference-failures.md)
- [ACA Secret Key Vault Reference — Managed Identity Network Path Lab](../../lab-guides/aca-secret-kv-ref-mi-network-path.md)
- [Egress Control — Required Outbound Dependencies](../../../platform/networking/egress-control.md#required-outbound-dependencies)

## Sources

- [Manage secrets in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/manage-secrets)
- [Use managed identity to authenticate to Azure Key Vault from Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/manage-secrets#reference-secret-from-key-vault)
- [Managed identities in Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/managed-identity)
- [User-defined routes with Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/user-defined-routes)
- [Configure a firewall in Azure Container Apps environments](https://learn.microsoft.com/en-us/azure/container-apps/firewall-integration)
