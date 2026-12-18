# Repository Strategies

How to organize Kubernetes manifest repositories when using Kustomize.

Choose a repository strategy that matches your organization's scale and security needs:

| | Mono-repo | Multi-repo |
|---|---|---|
| Best for | Small-to-medium teams with fewer applications | Large organizations with many independent teams |
| Strengths | Simple to maintain, single source of truth | Isolation and autonomy per team |

## Mono-repo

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

Each application keeps the standard `base/` + `overlays/` layout shown in the main SKILL.md, so environment overlays live next to the apps they customize.

## Multi-repo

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

Each app repo is self-contained with its own `base/` and `overlays/` directories. The fleet repo holds only references to the others, so a single checkout is enough to see how every app is wired together.