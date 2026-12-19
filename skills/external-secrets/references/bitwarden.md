# Bitwarden Password Manager via the webhook provider

> Source: https://external-secrets.io/latest/examples/bitwarden/ — reviewed 2026-12-19 against ESO v3.0.0 docs.

## Contents

- [Which Bitwarden product?](#which-bitwarden-product)
- [How it works](#how-it-works)
- [SecretStores](#secretstores)
- [remoteRef semantics](#remoteref-semantics)
- [ExternalSecret examples](#externalsecret-examples)
- [Gotchas](#gotchas)

## Which Bitwarden product?

"Bitwarden" refers to two different products, and ESO integrates with them differently:

| Product | What it stores | ESO integration |
|---------|---------------|-----------------|
| **Bitwarden Password Manager** (this document) | Human vaults: logins, custom fields, notes, attachments, SSH keys. Also works with self-hosted Vaultwarden. | No native provider — use the generic `webhook` provider against a `bw serve` CLI container |
| **Bitwarden Secrets Manager (BSM)** | Machine/DevOps secrets with projects and access tokens | Dedicated provider (`bitwarden-secrets-manager`) — see the provider docs |

The setups, auth models, and resource shapes are completely different. When the user says "Bitwarden", confirm which product they mean before writing manifests.

## How it works

1. A container runs the Bitwarden CLI (`bw`) with an unlocked session, serving the CLI's REST API via `bw serve` on port 8087.
2. The CLI syncs with the Bitwarden (or Vaultwarden) server, so vault items are cached locally in the pod.
3. ESO's `webhook` provider issues HTTP requests to that container. Each (Cluster)SecretStore is a URL template that interpolates `{{ .remoteRef.key }}` / `{{ .remoteRef.property }}`, plus a JSONPath that extracts the value from the CLI's JSON response.

Requires External Secrets Operator >= 0.8.0.

## SecretStores

There are five possible (Cluster)SecretStores, each exposing a different part of a vault item. Deploy only the ones you need.

| Store | URL | Extracts |
|-------|-----|----------|
| `bitwarden-login` | `/object/item/<key>` | `$.data.login.<property>` — `username` or `password` |
| `bitwarden-fields` | `/object/item/<key>` | custom field value by name via JSONPath filter |
| `bitwarden-notes` | `/object/item/<key>` | `$.data.notes` (property ignored) |
| `bitwarden-attachments` | `/object/attachment/<property>?itemid=<key>` | raw attachment bytes (`result: {}`) |
| `bitwarden-ssh` | `/object/item/<key>` | `$.data.sshKey.<property>` — `privateKey`, `publicKey`, `keyFingerprint` |

```yaml
---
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
---
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: bitwarden-fields
spec:
  provider:
    webhook:
      url: "http://bitwarden-cli:8087/object/item/{{ .remoteRef.key }}"
      result:
        jsonPath: "$.data.fields[?@.name==\"{{ .remoteRef.property }}\"].value"
---
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: bitwarden-notes
spec:
  provider:
    webhook:
      url: "http://bitwarden-cli:8087/object/item/{{ .remoteRef.key }}"
      result:
        jsonPath: "$.data.notes"
---
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: bitwarden-attachments
spec:
  provider:
    webhook:
      url: "http://bitwarden-cli:8087/object/attachment/{{ .remoteRef.property }}?itemid={{ .remoteRef.key }}"
      result: {}
---
apiVersion: external-secrets.io/v1
kind: ClusterSecretStore
metadata:
  name: bitwarden-ssh
spec:
  provider:
    webhook:
      url: "http://bitwarden-cli:8087/object/item/{{ .remoteRef.key }}"
      headers:
        Content-Type: application/json
      result:
        jsonPath: "$.data.sshKey.{{ .remoteRef.property }}"
```

Use a namespaced `SecretStore` instead of `ClusterSecretStore` when tenant isolation matters; the spec is identical.

## remoteRef semantics

- `key`: the **ID** of the vault item (a UUID), not its name. Find it in the Bitwarden web vault URL: `https://myvault.com/#/vault?type=login&itemId=aaaa....`
- `property`: the field to read, which depends on the store:

| Store | Valid `property` values |
|-------|------------------------|
| `bitwarden-login` | `username`, `password` |
| `bitwarden-fields` | the exact name of a custom field |
| `bitwarden-notes` | ignored |
| `bitwarden-attachments` | the attachment's name or ID (e.g. `id_rsa.pub`) |
| `bitwarden-ssh` | `privateKey`, `publicKey`, `keyFingerprint` |

## ExternalSecret examples

Pull username/password, a custom field, a note, and an attachment into one Secret, assembling a DB URL with the template engine:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: my-secrets
  namespace: default
spec:
  target:
    name: my-secrets
    deletionPolicy: Delete
    template:
      type: Opaque
      data:
        username: |-
          {{ .username }}
        password: |-
          {{ .password }}
        postgres-password: |-
          {{ .postgres_password }}
        postgres-replication-password: |-
          {{ .postgres_replication_password }}
        db_url: |-
          postgresql://{{ .username }}:{{ .password }}@my-postgresql:5432/mydb
        service_account_key: |-
          {{ .service_account_key }}
        ssh_pub_key: |-
          {{ .ssh_pub_key }}
  data:
    - secretKey: username
      sourceRef:
        storeRef:
          name: bitwarden-login
          kind: ClusterSecretStore  # or SecretStore
      remoteRef:
        key: aaaabbbb-cccc-dddd-eeee-000011112222
        property: username
    - secretKey: password
      sourceRef:
        storeRef:
          name: bitwarden-login
          kind: ClusterSecretStore
      remoteRef:
        key: aaaabbbb-cccc-dddd-eeee-000011112222
        property: password
    - secretKey: postgres_password
      sourceRef:
        storeRef:
          name: bitwarden-fields
          kind: ClusterSecretStore
      remoteRef:
        key: aaaabbbb-cccc-dddd-eeee-000011112222
        property: admin-password
    - secretKey: postgres_replication_password
      sourceRef:
        storeRef:
          name: bitwarden-fields
          kind: ClusterSecretStore
      remoteRef:
        key: aaaabbbb-cccc-dddd-eeee-000011112222
        property: postgres-replication-password
    - secretKey: service_account_key
      sourceRef:
        storeRef:
          name: bitwarden-notes
          kind: ClusterSecretStore
      remoteRef:
        key: service_account_key
    - secretKey: ssh_pub_key
      sourceRef:
        storeRef:
          name: bitwarden-attachments
          kind: ClusterSecretStore
      remoteRef:
        key: aaaabbbb-cccc-dddd-eeee-000011112222
        property: id_rsa.pub
```

Create a `kubernetes.io/ssh-auth` Secret from a Bitwarden SSH key item:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: my-secrets-ssh
  namespace: default
spec:
  target:
    template:
      type: kubernetes.io/ssh-auth
      data:
        ssh-privatekey: "{{ .privateKey | toString }}"
  data:
    - secretKey: privateKey
      sourceRef:
        storeRef:
          name: bitwarden-ssh
          kind: ClusterSecretStore
      remoteRef:
        key: aaaabbbb-cccc-dddd-eeee-000011112222
        property: privateKey
```

## Gotchas

- **Item ID, not name.** `remoteRef.key` must be the item's UUID from the vault URL. Using the item's name returns nothing.
- **Unauthenticated `bw serve`.** Anyone who can reach the pod can read the whole synced vault. Always pair it with a NetworkPolicy (and keep the credential Secret tight).
- **`403 Blocking request with disallowed Host`.** The CLI's Host allowlist (2026.6.0+) rejects the service FQDN unless `bw serve` runs with `--hostname all`. See above.
- **Stale values.** Items are cached by the CLI's sync cycle; a rotated password may not appear until the next sync (the liveness probe forces one every 2 minutes in the example setup).
- **Attachments return raw bytes.** `bitwarden-attachments` uses `result: {}` — the whole response body becomes the value, so don't apply JSONPath to it.
- **Wrong Bitwarden product.** Password Manager (this setup) ≠ Secrets Manager (native `bitwarden-secrets-manager` provider with access tokens). Configuring one as the other never works.