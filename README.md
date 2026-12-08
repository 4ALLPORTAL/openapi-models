# openapi-models

Shared OpenAPI models of 4ALLPORTAL, referenced from the specs of the services by `$ref`.

## cloud-services/

The contract every cloud service offers to the admin area of the Core (RFC-0004 in
development-docs): `problem.yaml` and `admin-configs.yaml`.

- The folder is one contract with one version: the tag `cloud-services-<version>`. File names carry
  no version.
- Reference the files at that tag, never at `main`:
  `https://raw.githubusercontent.com/4ALLPORTAL/openapi-models/cloud-services-<version>/cloud-services/<file>`.
- Files inside the folder reference each other relatively, so they follow the tag they are loaded
  from.
- Tags are set by release-please (`.github/workflows/release-please.yml`) from the Conventional
  Commits touching the folder: `fix:` bumps the patch, `feat:` the minor, `!` or `BREAKING CHANGE`
  the major version. A change opens a release PR; merging it sets the tag. A tag is never moved or
  deleted.
- `cloud-service-problem-1.0.0.yaml` and `cloud-service-admin-config-1.0.0.yaml` in the root are
  frozen predecessors kept for older builds; don't reference them in new code.
