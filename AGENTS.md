<!-- ontrack:begin -->
## Project instructions (ontrack)

When asked to review, rule on or supersede an ADR, run `npx ontrack review [adr]` and follow its output. When asked to record a new decision, run `npx ontrack decide` and follow its output.

### Record architecture decisions (engineering/ADR-0001-record-architecture-decisions)

```yaml
record-architecture-decisions:
  format: nygard
```

### Localization (engineering/ADR-0002-localization)

```yaml
localization:
  language:
    default: french
    documentation:
    commits:
    code: english
    comments:
```

### Software architecture (engineering/ADR-0003-architecture)

```yaml
architecture:
  pattern: hexagonal
```

### Languages (engineering/ADR-0004-languages)

```yaml
languages:
  main:
    name: Python
```

### Validation (engineering/ADR-0005-validation)

```yaml
validation:
  boundary: pydantic
  data_files: json-schema
```

### Commits (engineering/ADR-0006-commits)

```yaml
commits:
  scopes: []
  tool: commitlint
```

### Tests (engineering/ADR-0007-tests)

```yaml
tests:
  coverage_target: 90
```

### Documentation (engineering/ADR-0008-documentation)

```yaml
docs:
  tool: starlight
  root: docs/
  audience: team
  channels: [release, main]
```

### Branching (engineering/ADR-0009-branching)

```yaml
branching:
  model: github-flow
  merge: squash
  prefixes: [feat, fix, docs]
```

### Architecture documentation (engineering/ADR-0010-architecture-documentation)

```yaml
architecture:
  document: arc42
  model: likec4
  diagrams: mermaid
```

### Forge and continuous integration (engineering/ADR-0011-forge-and-ci)

```yaml
forge:
  vendor: github
  gate: blocking
  audit: zizmor
  integration: up-to-date
```

### Delivery (engineering/ADR-0012-delivery)

```yaml
delivery:
  target: container
  environments:
    - { name: staging, trigger: merge }
    - { name: production, trigger: tag }
  release_tool: release-please
  release_notes: highlights
  registry: ghcr.io/trivoallan
deployment:
  manifests: deploy
```

### Work tracking (engineering/ADR-0014-work-tracking)

```yaml
tracking:
  tool: github-issues
  project: trivoallan/ontrack-vide
```

### Secrets (engineering/ADR-0015-secrets)

```yaml
secrets:
  storage: keychain
  guard: gitleaks
```

### Changes (engineering/ADR-0016-changes)

```yaml
changes:
  framework: openspec
  schema: spec-driven-with-adr
```

### Agent tooling (engineering/ADR-0017-agent-tooling)

```yaml
agent:
  hosts: [claude-code, opencode]
```

### Dependencies (engineering/ADR-0018-dependencies)

```yaml
dependencies:
  updater: dependabot
  automerge: patch
```

### Vulnerabilities (engineering/ADR-0019-vulnerabilities)

```yaml
vulnerabilities:
  sbom: cyclonedx
  scanner: grype
  fail_on: critical
```

### Adding a dependency (engineering/ADR-0020-adding-dependencies)

```yaml
admission:
  approver: person
  install_scripts: ignored
```

### Build provenance (engineering/ADR-0021-build-provenance)

```yaml
supply_chain:
  build_level: 2
```

### Review and merge (engineering/ADR-0022-review-and-merge)

```yaml
review:
  by: maintainer
  approvals: 0
```

### License (engineering/ADR-0023-license)

```yaml
license:
  spdx: MIT
```

### Code scanning (engineering/ADR-0024-code-scanning)

```yaml
code_scanning:
  tool: codeql
  fail_on: critical
```

### Tools outside the package manager (engineering/ADR-0025-tools)

```yaml
tools:
  manager: mise
```

### Agent identity (engineering/ADR-0026-agent-identity)

```yaml
agent:
  identity: maintainer
```

### Infrastructure (engineering/ADR-0027-infrastructure)

```yaml
infrastructure:
  tool: terraform
  source: infra
  state: s3
  apply: manual
```

<!-- ontrack:end -->
