# GitOps for Kubernetes

## GitOps Principles

1. **Declarative** - Entire system described declaratively
2. **Versioned and immutable** - Desired state stored in Git
3. **Pulled automatically** - The GitOps controller pulls state from Git and reconciles it with the cluster
4. **Continuously reconciled** - Controller ensures actual cluster state matches desired state

## Sealed Secrets

Encrypt secrets for storage in Git so they remain safe even if the repository is public:

```bash
# Install controller
kubectl apply -f https://github.com/bitnami-labs/sealed-secrets/releases/download/v0.24.0/controller.yaml

# Install kubeseal CLI
brew install kubeseal

# Create sealed secret
kubectl create secret generic db-credentials \
  --from-literal=username=admin \
  --from-literal=password=<password> \
  --dry-run=client -o yaml | \
  kubeseal --format yaml > sealed-db-credentials.yaml

# Apply sealed secret
kubectl apply -f sealed-db-credentials.yaml
```

```yaml
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: db-credentials
  namespace: production
spec:
  encryptedData:
    username: <sealed-ciphertext>
    password: <sealed-ciphertext>
  template:
    type: Opaque
    metadata:
      labels:
        app: myapp
```

## SOPS with Age

Use Mozilla SOPS to encrypt individual fields in YAML manifests using age encryption keys:

```bash
# Install SOPS
brew install sops

# Generate age key
age-keygen -o age.agekey

# Create SOPS config
cat > .sops.yaml << EOF
creation_rules:
  - path_regex: .*\.enc\.yaml$
    encrypted_regex: ^(data|stringData)$
    age: age1...publickey...
EOF

# Encrypt secret
sops --encrypt --in-place secrets.enc.yaml
```

## Repository Strategies

Choose a repository strategy that matches your organization's scale and security needs.

### Mono-repo

All applications and infrastructure live in a single Git repository:

```
fleet-repo/
├── apps/
│   ├── myapp/
│   │   ├── base/
│   │   └── overlays/
│   └── another-app/
├── infrastructure/
│   ├── cert-manager/
│   └── ingress-nginx/
└── clusters/
    ├── dev/
    ├── staging/
    └── production/
```

**Best for:** Small-to-medium teams with fewer applications. Simple to maintain, single source of truth.

### Multi-repo

Each application has its own repository plus a separate fleet/infrastructure repo:

```
# App repos (one per app)
myapp-manifests/
├── base/
└── overlays/

# Infrastructure repo
infrastructure/
├── cert-manager/
└── ingress-nginx/

# Fleet repo (references others)
fleet-infra/
├── apps.yaml       # Points to app repos
└── infra.yaml      # Points to infra repo
```

**Best for:** Large organizations with many independent teams. Provides isolation and autonomy per team.

## Best Practices

1. **Use separate repos** for app code and manifests to keep concerns separated
2. **Protect main branch** with required reviews to prevent unreviewed changes from reaching production
3. **Use sealed secrets or SOPS** for sensitive data — never store plaintext secrets in Git
4. **Enable auto-sync with prune** for drift correction when using a GitOps controller
5. **Set up notifications** for sync failures so issues are surfaced quickly
6. **Use ApplicationSets** (or equivalent controllers) for multi-environment deployments
7. **Implement progressive delivery** for safe rollouts and easy rollbacks
8. **Version your Helm charts** semantically for predictable upgrades
9. **Keep manifests DRY** with Kustomize overlays to reduce duplication
10. **Monitor reconciliation metrics** and set up alerts for drift detection
