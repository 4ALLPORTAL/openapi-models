# openapi-models

Shared OpenAPI models of 4ALLPORTAL, referenced from the specs of the services by `$ref`.

## cloud-services/

The contract every cloud service offers to the admin area of the Core (RFC-0004 in
development-docs): `problem-1.0.0.yaml` and `admin-configs-1.0.0.yaml`.

- Reference these files at a Git tag, never at `main`:
  `https://raw.githubusercontent.com/4ALLPORTAL/openapi-models/cloud-services-<version>/cloud-services/<file>`.
- `<version>` is the state of the folder. A new file version gets a new tag with a higher version;
  a tag is never moved or deleted.
- Files inside the folder reference each other relatively, so they follow the tag they are loaded
  from.
- `cloud-service-problem-1.0.0.yaml` and `cloud-service-admin-config-1.0.0.yaml` in the root are
  frozen predecessors kept for older builds; don't reference them in new code.
