My Agent Skills
---

My personalized repository of AI (OpenCode) agent skills.

## Skills

* [argocd-gitops](skills/argocd-gitops)
* [kubernetes-specialist](skills/kubernetes-specialist)


## Installing a Skill

```shell
npx skills add https://github.com/ben-kemister/my-agent-skills.git --skill argocd-gitops --agent opencode
```

> Use the `--global` flag to install the skill globally (i.e. available across the entire system)

### Install **ALL** Skills in the repository

```shell
npx skills add https://github.com/ben-kemister/my-agent-skills.git --global --agent opencode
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

Some of the skills were originally sourced from other repositories and have since been customized to suit my needs.

* [kubernetes-specialist](https://github.com/Jeffallan/claude-skills)