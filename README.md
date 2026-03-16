# GitLab CI Components – HS25 Group 10

Reusable GitLab CI/CD templates for the **DevOps Foundations** module (FHNW HS25).  
Include them in service repositories via `include:`.

## Available Components
- **Linting:** Python code quality checks
- **Security Scanning:** Filesystem vulnerability scans, container image scans, SBOM generation
- **Build:** Docker image building with Kaniko
- **Release:** Image publishing to registry with Skopeo

See `templates/` directory for all available components.

## Usage
```yaml
stages: [lint, scan-fs, build, scan-image, push-to-registry]

include:
  - project: "spd/module/devops/hs25/hs25-group10/gitlab-components"
    ref: "v5"
    file:
      - "/templates/.lint-python.yml"
      - "/templates/.filesystem-scan.yml"
      - "/templates/.build-image-kaniko.yml"
      - "/templates/.scan-image.yml"
      - "/templates/.scan-grype.yml"
      - "/templates/.container-scanning-gitlab.yml"
      - "/templates/.push-image-to-registry-skopeo.yml"
```

## Notes
- Pre-push scans (Trivy, Grype) block pipeline on HIGH/CRITICAL vulnerabilities
- Post-push GitLab Container Scanning provides Security Dashboard integration
- Uses GitLab Registry vars (`CI_REGISTRY_USER`, `CI_REGISTRY_PASSWORD`)
- Retry mechanisms configured for AWS rate limiting

## Versioning
- When you **add or change components**, create a **new Git tag** (e.g., `v5`) in this repo and **update `ref:`** in the consuming project's `.gitlab-ci.yml`. Avoid force-updating existing tags to keep pipelines reproducible.
