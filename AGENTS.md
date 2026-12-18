# Agent Conventions

Guidance for AI agents working in this repository.

## Skill Structure

### Constraint Lists (MUST DO / MUST NOT DO)
- Each bullet must be a **single concise line** — no nested examples, no YAML blocks, no multi-sentence explanations.
- A constraint is an actionable rule ("Use secrets for sensitive data"), not a tutorial.
- If a constraint needs context, examples, or a rationale, move it to a dedicated section below the list.

```markdown
<!-- Good -->
- Add a `kubernetes.io/description` annotation to every resource

<!-- Bad — too long for a list item -->
- Add a `kubernetes.io/description` annotation to every resource with a
  concise one-line summary of what the resource does; this makes
  `kubectl describe` output far more readable, e.g.:
      ```yaml
      ...
      ```
```

### Detailed Explanations
When a constraint or pattern needs supporting detail (examples, rationale, tables of good vs. bad values), create a dedicated section rather than expanding the list item. Place this section **after** Constraints and **before** Common YAML Patterns.

```markdown
## Annotations

### `kubernetes.io/description`
Every resource should include this annotation with a single-line, human-readable
summary of **what the resource does**. ...

| Kind | Description |
|------|-------------|
| Deployment | "`my-api` — stateless web API handling image processing" |
```

### Progressive Disclosure
Follow the three-level structure already established in existing skills:
1. **SKILL.md** — concise rules and patterns (under 500 lines)
2. **references/** — deep-dive docs loaded on demand
3. **scripts/** — deterministic utilities

Do not bloat SKILL.md with content that belongs in `references/`.

### Writing Style
- Explain **why** behind instructions rather than relying on emphasis (all-caps, "must", "always").
- Use imperative mood for actionable rules.
- Prefer tables over paragraphs when presenting reference data.
- Keep examples concrete and drawn from real use cases, not toy examples.

### Sanitizing Sensitive URLs
- Replace all references to internal hostnames, domains, or URLs (e.g. `*.duckdns.org`, Gogs/self-hosted URLs) with generic placeholder domains like `example.com` before sharing code publicly.