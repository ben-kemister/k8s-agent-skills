# Kubernetes provider

> Source: https://external-secrets.io/latest/provider/kubernetes/ — reviewed 2026-12-19 against ESO v3.0.0 docs.

## Contents

- [Overview](#overview)
- [ExternalSecret spec](#externalsecret-spec)
- [Target API-server configuration](#target-api-server-configuration)
- [Authentication](#authentication)
- [Cross-namespace access in the same cluster](#cross-namespace-access-in-the-same-cluster)
- [PushSecret](#pushsecret)
- [Gotchas](#gotchas)

## Overview

The `kubernetes` provider retrieves secrets from a Kubernetes cluster — either a remote cluster or the local one the operator runs in. Use it to replicate secrets between clusters or namespaces without a third-party vault.

- A `SecretStore` points at **one specific namespace** (`remoteNamespace`) in the target cluster; the store can only read Secrets from that namespace, given the right RBAC.
- The reconciler validates read access with `SelfSubjectRulesReview`, falling back to `SelfSubjectAccessReview` when that fails. The auth identity must be able to create those review requests — see [Authentication](#authentication).

## ExternalSecret spec

This provider supports the `property` field: it names the key of the remote Secret. Leave it empty and ESO JSON-encodes **all** key/value pairs of the remote Secret into the target key.

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: database-credentials
spec:
  refreshInterval: 1h0m0s
  secretStoreRef:
    kind: SecretStore
    name: k8s-store             # name of the SecretStore (or kind specified)
  target:
    name: database-credentials  # name of the k8s Secret to be created
  data:
    - secretKey: username
      remoteRef:
        key: database-credentials
        property: username
    - secretKey: password
      remoteRef:
        key: database-credentials
        property: password

    # metadataPolicy: Fetch returns all labels and annotations as JSON
    - secretKey: tags
      remoteRef:
        metadataPolicy: Fetch
        key: database-credentials

    # property: labels returns all labels as JSON
    - secretKey: labels
      remoteRef:
        metadataPolicy: Fetch
        key: database-credentials
        property: labels

    # a single label (dev) from the source secret
    - secretKey: developer
      remoteRef:
        metadataPolicy: Fetch
        key: database-credentials
        property: labels.dev
```

Fetch secrets by label or name pattern with `dataFrom.find`:

```yaml
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: fetch-tls-and-nginx
spec:
  refreshInterval: 1h0m0s
  secretStoreRef:
    kind: SecretStore
    name: k8s-store
  target:
    name: fetch-tls-and-nginx
  dataFrom:
    - find:
        name:
          regexp: "tls-.*"      # match Secret names by regexp
    - find:
        tags:
          app: "nginx"          # match by label combination
```

## Target API-server configuration

- `server.url` may be omitted; it defaults to `kubernetes.default` (the local cluster's API server).
- Without `caBundle` or `caProvider`, the operator uses the system certificate roots from its container image. The default (`distroless/static`) and UBI images include standard CA certificates, so servers with well-known CAs (e.g. Let's Encrypt) work without explicit CA config.
- Each namespace has a `kube-root-ca.crt` ConfigMap holding the internal API server's CA certificate — use it when targeting the same cluster's API server.
- For a remote API server with a self-signed or cluster-internal certificate, you must supply the CA: fetch it, store it as a ConfigMap or Secret, or inline it base64-encoded via `caBundle`.

```yaml
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: k8s-store-default-ns
spec:
  provider:
    kubernetes:
      remoteNamespace: default   # store can only pull from this namespace
      server:
        url: "https://myapiserver.tld"
        caProvider:
          type: ConfigMap
          name: kube-root-ca.crt
          key: ca.crt
```

## Authentication

Exactly **one** authentication method may be configured. The operator's own mounted ServiceAccount **cannot** be used — this is deliberate, to avoid granting cross-namespace secret read access through the store.

The auth identity needs read access to Secrets and permission to create `SelfSubjectRulesReview` in the target namespace:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: eso-store-role
rules:
  - apiGroups: [""]
    resources:
      - secrets
    verbs:
      - get
      - list
      - watch
  - apiGroups:
      - authorization.k8s.io
    resources:
      - selfsubjectrulesreviews
    verbs:
      - create
```

### BearerToken

Store a client token in a Secret, then reference it:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: my-token
stringData:
  token: "...."
---
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: k8s-store-token-auth
spec:
  provider:
    kubernetes:
      remoteNamespace: default
      server:
        # ...
      auth:
        token:
          bearerToken:
            name: my-token
            key: token
```

### ServiceAccount

```shell
kubectl create serviceaccount my-store
kubectl create rolebinding my-store --role=eso-store-role --serviceaccount=default:my-store
```

```yaml
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: k8s-store-sa-auth
spec:
  provider:
    kubernetes:
      remoteNamespace: default
      server:
        # ...
      auth:
        serviceAccount:
          name: "my-store"
```

### Client certificates

```shell
kubectl create secret tls tls-secret --cert=path/to/tls.cert --key=path/to/tls.key
```

```yaml
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: k8s-store-cert-auth
spec:
  provider:
    kubernetes:
      remoteNamespace: default
      server:
        # ...
      auth:
        cert:
          clientCert:
            name: "tls-secret"
            key: "tls.crt"
          clientKey:
            name: "tls-secret"
            key: "tls.key"
```

## Cross-namespace access in the same cluster

Without cluster-wide rights to create a `ClusterExternalSecret`, you can still read a dedicated namespace: create a ServiceAccount in the source namespace, mint a bearer token for it, and use that token from a namespaced SecretStore in the target namespace.

Everything below lives in the **source** namespace (`shared-secrets`):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: user-credentials
  namespace: shared-secrets
type: Opaque
stringData:
  username: peter
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: eso-store-role
  namespace: shared-secrets
rules:
  - apiGroups: [""]
    resources:
      - secrets
    verbs:
      - get
      - list
      - watch
  # allows the role to perform permission reviews for itself in this namespace
  - apiGroups:
      - authorization.k8s.io
    resources:
      - selfsubjectrulesreviews
    verbs:
      - create
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: eso-service-account
  namespace: shared-secrets
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: bind-eso-store-role-to-eso-service-account
  namespace: shared-secrets
subjects:
  - kind: ServiceAccount
    name: eso-service-account
    namespace: shared-secrets
roleRef:
  kind: Role
  name: eso-store-role
  apiGroup: rbac.authorization.k8s.io
```

Mint the token and wire it up in the **target** namespace:

```shell
kubectl create token eso-service-account -n shared-secrets
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: eso-token
  namespace: target-namespace
stringData:
  token: "<paste-bearer-token-here>"
---
apiVersion: external-secrets.io/v1
kind: SecretStore
metadata:
  name: kubernetes-secret-store
  namespace: target-namespace
spec:
  provider:
    kubernetes:
      remoteNamespace: shared-secrets
      server:
        # Skip url — same cluster; use the in-cluster CA ConfigMap
        caProvider:
          type: ConfigMap
          name: kube-root-ca.crt
          key: ca.crt
      auth:
        token:
          bearerToken:
            name: eso-token
            key: token
---
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: eso-kubernetes-secret
  namespace: target-namespace
spec:
  secretStoreRef:
    kind: SecretStore
    name: kubernetes-secret-store
  target:
    name: eso-kubernetes-secret
  data:
    - secretKey: username
      remoteRef:
        key: user-credentials
        property: username
```

## PushSecret

The Kubernetes provider can also replicate a Secret from one namespace or cluster to another (reverse direction). The store's identity needs `create`, `read`, `update` and `delete` on Secrets **in the target** namespace, plus `selfsubjectrulesreviews` creation:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: remote
  name: eso-store-push-role
rules:
  - apiGroups: [""]
    resources:
      - secrets
    verbs:
      - get
      - list
      - watch
      - create
      - update
      - patch
      - delete
  - apiGroups:
      - authorization.k8s.io
    resources:
      - selfsubjectrulesreviews
    verbs:
      - create
```

PushSecret resource (note `remoteRef.property` is **required** — it names the key inside the target Secret):

```yaml
apiVersion: external-secrets.io/v1alpha1
kind: PushSecret
metadata:
  name: example
spec:
  refreshInterval: 1h0m0s
  secretStoreRefs:
    - name: k8s-store-remote-ns
      kind: SecretStore
  selector:
    secret:
      name: pokedex-credentials
  data:
    - match:
        secretKey: best-pokemon
        remoteRef:
          remoteKey: remote-best-pokemon
          property: best-pokemon
```

Parameters:

- **`selector.secret`**: identifies the source Secret to replicate.
- **`match.secretKey`**: the key within the source Secret to push.
- **`remoteRef.remoteKey`**: the target Secret's name; **`remoteRef.property`**: the key it is stored under (required by this provider).

The target Secret's type defaults to a copy of the source type (`Opaque` if none is set). Override it with `spec.template.type`:

```yaml
apiVersion: external-secrets.io/v1alpha1
kind: PushSecret
metadata:
  name: example
spec:
  refreshInterval: 1h0m0s
  secretStoreRefs:
    - name: k8s-store-remote-ns
      kind: SecretStore
  selector:
    secret:
      name: pokedex-credentials
  template:
    type: kubernetes.io/dockerconfigjson
  data:
    - match:
        secretKey: dockerconfigjson
        remoteRef:
          remoteKey: remote-dockerconfigjson
          property: ".dockerconfigjson"
```

### PushSecret metadata

By default the provider pushes both `metadata.labels` and `metadata.annotations` of the source Secret, merged with the target's existing metadata. Declare metadata under `spec.template.metadata` to decouple it from the source:

```yaml
apiVersion: external-secrets.io/v1alpha1
kind: PushSecret
metadata:
  name: example
spec:
  # ...
  template:
    metadata:
      labels:
        app.kubernetes.io/part-of: argocd
    data:
      mysql_connection_string: "mysql://{{ .hostname }}:3306/{{ .database }}"
  data:
    - match:
        secretKey: mysql_connection_string
        remoteRef:
          remoteKey: backend_secrets
          property: mysql_connection_string
```

Per-key control via `data[].metadata`:

```yaml
  data:
    - match:
        secretKey: example-1
        remoteRef:
          remoteKey: example-remote-secret
          property: url
      metadata:
        apiVersion: kubernetes.external-secrets.io/v1alpha1
        kind: PushSecretMetadata
        spec:
          sourceMergePolicy: Merge   # or Replace
          targetMergePolicy: Merge   # or Replace / Ignore
          labels:
            color: red
          annotations:
            yes: please
```

| Field | Values | Description |
|-------|--------|-------------|
| `sourceMergePolicy` | `Merge`, `Replace` | How source Secret metadata combines with `data[].metadata` |
| `targetMergePolicy` | `Merge`, `Replace`, `Ignore` | How the merged metadata combines with the target Secret's existing metadata |
| `labels` / `annotations` | maps | Extra labels/annotations to apply |
| `remoteNamespace` | string | Namespace where the remote Secret is created, if defined |

### Implementation considerations

- Grant the minimum permissions the store needs in the target namespace (least privilege).
- Scope stores deliberately: namespace-scoped `SecretStore` for a single target, `ClusterSecretStore` only when cluster-wide push is genuinely required.

## Gotchas

- **Empty `property` returns a JSON blob.** If you want one key, set `remoteRef.property`; an empty property JSON-encodes the entire remote Secret.
- **The operator's own ServiceAccount is rejected.** Provide a dedicated token, ServiceAccount, or client certificates instead — this is by design.
- **Missing `selfsubjectrulesreviews` permission.** Validation fails without `create` on that resource in the target namespace; the error is easy to misread as a connectivity problem.
- **Self-signed CA needed for remote clusters.** System CA roots only cover well-known CAs; internal clusters need `caBundle`/`caProvider`.
- **PushSecret requires `remoteRef.property`.** Unlike pull, there is no "all keys" mode for the Kubernetes provider's push.
- **Bearer tokens expire.** Tokens minted with `kubectl create token` are short-lived; for long-running syncs prefer the ServiceAccount auth method or rotate the token Secret.