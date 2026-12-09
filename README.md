# build-workflow

The ptbdynamic platform's shared build workflow for tenant repos (`.github/workflows/build.yml`). It builds the image for linux/arm64, scans it, pushes it to the platform registry by digest, signs it with the caller's GitHub OIDC identity, attaches an SPDX SBOM and SLSA provenance, deploys it to staging (and, on the first build, to production) and keeps the branch `promote/production` ready for the promotion PR.

A tenant repo calls it at a full commit SHA:

```yaml
jobs:
  build:
    permissions:
      contents: write
      pull-requests: read
      id-token: write
    uses: ptbdynamic/build-workflow/.github/workflows/build.yml@<sha> # v4.3.1
```

A tenant with production only (its tenant file's `spec.environments` has no staging) passes `with: {staging: false}`: the build then writes no `.platform/staging.yaml`, its first build deploys to production and later ones keep the promotion branch.

The registry and the cluster accept only images built by this workflow at a SHA listed in the platform's `gitops/shared-build.yaml`, run for the tenant repo's `main`. A copy of these steps, or another ref, builds images the cluster refuses.

Public so that tenant repos in any GitHub owner can call it (GitHub allows calls to a private repo's reusable workflow only from the same organisation). It holds no secrets: it runs as its caller.

## PHP base image

`.github/workflows/php-base.yml` builds `php-base/Dockerfile` (FrankenPHP with the extensions the platform's tenant template needs, Composer, Debian's fixes) daily and on changes, scans it, and pushes it to the platform registry as `registry.tail7d447d.ts.net/platform/php-base:8.4-frankenphp1.14` (moving) and `:8.4-frankenphp1.14-<YYYYMMDD>` (fixed), signed with that workflow's identity. Only that workflow, on main, may write it; every build the registry accepts may read it. From v4.3.0 the shared build is logged in to the registry while it builds, so a tenant's Dockerfile can start `FROM` it.
