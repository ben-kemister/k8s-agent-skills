---
name: external-secrets
description: Use when working with External Secrets Operator (ESO) — syncing K8s Secrets from external providers (HashiCorp Vault, AWS, GCP, Azure, Bitwarden, Kubernetes). Covers SecretStore, ExternalSecret, PushSecret, template engine, Vault provider auth, Bitwarden Password Manager webhook setup, and the Kubernetes provider. Use this skill whenever the user wants to fetch, sync, or push secrets in a Kubernetes cluster from any external source.
---

# External Secrets Operator

## Overview

External Secrets Operator (ESO) synchronizes Kubernetes Secrets from external secret management systems. It watches custom resources and reconciles K8s Secrets from the provider's values.

**CRDs:** `SecretStore`, `ClusterSecretStore`, `ExternalSecret`, `ClusterExternalSecret`, `PushSecret`, `ClusterPushSecret`.

**Latest:** chart 3.0.0, app v3.0.0 (released 2026-12-18). v3.0 removed the `v1beta1` API: SecretStore, ClusterSecretStore, ExternalSecret, and ClusterExternalSecret are `external-secrets.io/v1` only; PushSecret remains `external-secrets.io/v1alpha1`.

## Architecture

```
K8s API (ExternalSecret CR)
  → ESO controller watches for changes
    → Queries external provider (Vault, AWS, GCP, Azure, Bitwarden, Kubernetes...)
      → Creates/updates K8s Secret
        → Template engine processes data (v2)
```

Three components:

| Component | Role |
|-----------|------|
| **Core Controller** | Watches ExternalSecret/SecretStore CRs, reconciles Secrets, calls provider APIs |
| **Cert Controller** | Manages webhook certificate lifecycle (can use cert-manager) |
| **Webhook** | Validating/mutating webhook for CRD validation |

## Secret Providers

ESO ships native providers for most secret backends. The `webhook` provider covers anything else that exposes an HTTP API — including Bitwarden Password Manager.

| Provider | Integration | Notes |
|----------|-------------|-------|
| HashiCorp Vault / OpenBao | Native | Auth methods table under [SecretStore](#secretstore--clustersecretstore) |
| AWS Secrets Manager / Parameter Store, GCP Secret Manager, Azure Key Vault | Native | Cloud IAM / workload identity auth |
| Bitwarden Password Manager | `webhook` provider + `bw serve` CLI container | See below; full setup in [references/bitwarden.md](references/bitwarden.md) |
| Bitwarden Secrets Manager (BSM) | Native `bitwarden-secrets-manager` provider | Different product from Password Manager — don't mix them up |
| Kubernetes | Native | Read/push Secrets across namespaces and clusters; see below; full setup in [references/kubernetes.md](references/kubernetes.md) |
| Others | 1Password, CyberArk Conjur, Infisical, Doppler, GitLab, Chef, Akeyless, webhook, CRD, ... | See the ESO provider docs for auth specifics |

### Bitwarden Password Manager (webhook provider)

Password Manager has no dedicated ESO provider. Instead, run the Bitwarden CLI in a pod with `bw serve` (port 8087), synced to your Bitwarden or Vaultwarden server, and point `webhook` SecretStores at it. Each store is a URL template into the CLI API plus a JSONPath that extracts the value:

```yaml
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: bitwarden-login
spec:
  provider:
    webhook:
      url: "http://bitwarden-cli:8087/object/item/{{ .remoteRef.key }}"
      headers:
        Content-Type: application/json
      result:
        jsonPath: "$.data.login.{{ .remoteRef.property }}"
```

| Store flavor | `remoteRef.key` | `remoteRef.property` |
|--------------|-----------------|----------------------|
| login | item UUID | `username` / `password` |
| fields | item UUID | custom field name |
| notes | item UUID | (ignored) |
| attachments | item UUID | attachment name or ID |
| ssh | item UUID | `privateKey` / `publicKey` / `keyFingerprint` |

Two security details that bite people: `bw serve` has **no authentication** (deploy a NetworkPolicy allowing only the ESO pods), and since CLI 2026.6.0 it must run with `--hostname all` or requests carrying the service FQDN as Host get `403`. Full manifests, the CLI image, and ExternalSecret examples: [references/bitwarden.md](references/bitwarden.md).

### Kubernetes provider

The `kubernetes` provider reads Secrets from another namespace or cluster — useful for cross-cluster or cross-namespace replication without a third-party vault. A SecretStore pins one `remoteNamespace`.

Key constraints (full examples in [references/kubernetes.md](references/kubernetes.md)):

- Exactly one auth method: bearer token, ServiceAccount, or client certificates. The operator's own mounted ServiceAccount is rejected by design, to avoid cluster-wide cross-namespace secret reads.
- The auth identity needs `get/list/watch` on Secrets plus `create` on `selfsubjectrulesreviews` in the target namespace, or validation fails.
- `remoteRef.property` selects a single key. Empty property → the whole remote Secret is written JSON-encoded.
- Omit `server.url` to target `kubernetes.default`. Self-signed cluster CAs need an explicit `caBundle`/`caProvider` — system CA roots only cover well-known CAs.
- PushSecret (K8s → K8s replication) is supported; `remoteRef.property` is required there.

## CRDs

### SecretStore / ClusterSecretStore

Defines how ESO authenticates to a provider. `SecretStore` is namespaced, `ClusterSecretStore` is cluster-scoped.

```yaml
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: vault-backend
spec:
  provider:
    vault:
      server: "http://vault.vault:8200"
      path: "secret"
      version: v2
      auth:
        kubernetes:
          mountPath: "kubernetes"
          role: "eso-reader"
          serviceAccountRef:
            name: "external-secrets"
```

Key fields:

| Field | Description |
|-------|-------------|
| `spec.provider` | Provider type (vault, aws, gcp, azure, webhook, kubernetes, etc.) |
| `spec.retrySettings` | Max retries + retry interval on provider failure |
| `spec.conditions` | Service reference for namespace validation |

**Provider auth methods (Vault):**

| Auth | Config | Use case |
|------|--------|----------|
| `kubernetes` | SA bound to role via `vault policy write` + K8s auth role | In-cluster, SA-based |
| `token` | Static token from SecretKeyRef | External or bootstrapping |
| `approle` | roleId + secretId from SecretKeyRef | Machine-to-machine |
| `cert` | Client cert from SecretKeyRef | mTLS |
| `jwt` | JWT from SA or SecretKeyRef | OIDC-integrated |

### ExternalSecret

Defines what secret to fetch and how to store it as a K8s Secret.

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: app-secrets
spec:
  refreshInterval: "1h"
  secretStoreRef:
    name: vault-backend
    kind: ClusterSecretStore
  target:
    name: my-app-secret          # K8s Secret name
    creationPolicy: Owner
    deletionPolicy: Retain
    template:
      type: Opaque
      metadata:
        labels:
          app: my-app
  data:
    - secretKey: password
      remoteRef:
        key: secret/data/myapp
        property: password
  dataFrom:
    - extract:
        key: secret/data/myapp
```

Key fields:

| Field | Description |
|-------|-------------|
| `spec.refreshInterval` | How often to re-fetch from provider (`1h`, `5m`, `CreatedOnce`) |
| `spec.secretStoreRef` | Reference to SecretStore or ClusterSecretStore |
| `spec.target.name` | Name of the K8s Secret to create/update |
| `spec.target.creationPolicy` | `Owner` (ESO manages), `Orphan`, `Merge`, `None` |
| `spec.target.deletionPolicy` | `Retain` (keep Secret on ES delete), `Delete` |
| `spec.target.template` | Template engine to transform data before writing to Secret |
| `spec.data` | Individual key mapping with `remoteRef` |
| `spec.dataFrom` | Bulk fetch: `extract` (all keys), `find` (by regex/name) |

### PushSecret

Pushes a K8s Secret value to an external provider (reverse sync).

```yaml
apiVersion: external-secrets.io/v1alpha1
kind: PushSecret
metadata:
  name: push-myapp
spec:
  refreshInterval: "1h"
  secretStoreRefs:
    - name: vault-backend
      kind: ClusterSecretStore
  data:
    - match:
        secretKey: password
        remoteRef:
          remoteKey: secret/data/pushed/myapp
```

### ClusterExternalSecret

Cluster-scoped ExternalSecret that projects into multiple namespaces:

```yaml
apiVersion: external-secrets.io/v1
kind: ClusterExternalSecret
metadata:
  name: cluster-app-secrets
spec:
  externalSecretName: app-secrets
  namespaceSelector:
    matchLabels:
      eso-inject: "true"
  refreshTime: "1h"
```

## Template Engine (v2)

ESO's template engine uses Go `text/template`. Applied via `spec.target.template`:

```yaml
spec:
  target:
    template:
      type: kubernetes.io/tls
      data:
        tls.crt: "{{ .crt | base64decode }}"
        tls.key: |
          {{ .key | base64decode | strings.TrimSuffix "\n" }}
```

Available functions:

| Function | Description |
|----------|-------------|
| `base64decode` / `base64encode` | Base64 encode/decode |
| `upper` / `lower` | String casing |
| `trim` / `trimSuffix` / `trimPrefix` | String trimming |
| `replaceAll` | String replacement |
| `toJSON` / `fromJSON` | JSON marshal/unmarshal |
| `keys` / `values` | Map key/value iteration |
| `toString` / `toBytes` | Type conversion |

**mergePolicy:** Controls how template data merges with secret data:

| Policy | Behavior |
|--------|----------|
| `Replace` | Template output entirely replaces fetched data (default) |
| `Merge` | Template keys override fetched keys, others pass through |

## Refresh Policies

| Policy | Behavior |
|--------|----------|
| `Periodic` | Re-fetch at `refreshInterval` (default `1h`) |
| `CreatedOnce` | Fetch once at creation, never refresh |
| `OnChange` | Watch the provider for changes (provider-dependent) |

## Common Mistakes

- **KV v1 vs v2 path mismatch.** Vault KV v2 paths use `data/` prefix internally. ESO handles this when `version: v2` is set. Set `version: v1` for KV v1 engines. Wrong version = `404` errors.
- **K8s auth role without policy.** The role `eso-reader` must be created in Vault first with a policy attached. ESO errors with `permission denied` if the role exists but has no policy.
- **ServiceAccount in wrong namespace.** `serviceAccountRef.name` must exist in the ESO controller namespace (not the ExternalSecret namespace). Cross-namespace SA references require `serviceAccountRef.namespace`.
- **`refreshInterval: "CreatedOnce"` doesn't update.** If the provider value changes, ESO won't re-fetch. Use `Periodic` for dynamic secrets.
- **Template errors are silent.** A bad template renders the secret with empty values. Use `kubectl describe externalsecret` to check status conditions.
- **`creationPolicy: Orphan` on existing Secret.** ESO won't take ownership but also won't update it. The Secret becomes read-only from ESO's perspective.
- **ClusterSecretStore can reference any namespace SA.** Make sure the SA referenced has appropriate permissions. ClusterSecretStore is NOT namespace-scoped.
- **Bitwarden product mix-up.** Password Manager (vault items via webhook + `bw serve`) and Secrets Manager (native provider with access tokens) are different products; configuring one as the other never works.
- **Empty `remoteRef.property` on the Kubernetes provider.** ESO writes the whole Secret JSON-encoded instead of a single key.
- **Kubernetes provider reusing the operator's ServiceAccount.** Rejected by design; use a dedicated token/SA/cert with RBAC including `selfsubjectrulesreviews` create.
- **`v1beta1` manifests on ESO 3.0.** The API version was removed in 3.0; `kubectl apply` fails with `no matches for kind`. Use `external-secrets.io/v1` (PushSecret: `v1alpha1`).
- **SecretStore writes denied after upgrading to 3.0.** The built-in `edit`/`admin` roles keep write access to ExternalSecret/PushSecret only; platform admins need the `external-secrets-platform-admin` role.

## References

- [references/bitwarden.md](references/bitwarden.md) — full Bitwarden Password Manager setup: CLI container image and entrypoint, Deployment/Service/NetworkPolicy manifests, all five webhook SecretStore variants, remoteRef semantics, ExternalSecret examples. Read before writing any Bitwarden manifests.
- [references/kubernetes.md](references/kubernetes.md) — Kubernetes provider deep dive: the three auth methods and required RBAC, CA configuration, cross-namespace access pattern, PushSecret replication with metadata merge policies. Read before wiring cross-cluster or cross-namespace secret sync.
