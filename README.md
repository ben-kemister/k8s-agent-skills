K8s Agent Skills
---

My personalized repository of Kubernetes AI (OpenCode) agent skills.

## Skills

* [argocd-gitops](skills/argocd-gitops) - ArgoCD GitOps deployments
* [kubernetes-specialist](skills/kubernetes-specialist) - Kubernetes fundamentals
* [kustomize](skills/kustomize) - Customize Kubernetes resource manifests without templating using Kustomize


## Installing selected Skills

```shell
npx skills add https://github.com/ben-kemister/k8s-agent-skills.git --skill argocd-gitops --agent opencode
```

> Use the `--global` flag to install the skill globally (i.e. available across the entire system)

### Install **ALL** Skills in the repository

```shell
npx skills add https://github.com/ben-kemister/k8s-agent-skills.git --global --agent opencode
```


## Removing a Skill

```shell
# Interactive remove
npx skills remove
```

```shell
skills rm --global argocd-gitops
```

## Original Sources

Some of the skills were originally sourced from other repositories but have since been customized to suit my needs.

* [kubernetes-specialist](https://github.com/Jeffallan/claude-skills)
* [kustomize](https://github.com/bagelhole/devops-security-agent-skills)
* [external-secrets](https://github.com/Kubexa-Technologies/k8s-agent-skills/tree/main)