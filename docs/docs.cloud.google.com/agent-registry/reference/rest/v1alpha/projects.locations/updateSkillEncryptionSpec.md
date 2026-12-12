---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations/updateSkillEncryptionSpec
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations/updateSkillEncryptionSpec
title: 'Method: projects.locations.updateSkillEncryptionSpec'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations/updateSkillEncryptionSpec#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations/updateSkillEncryptionSpec#body.PATH_PARAMETERS)
- [Query parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations/updateSkillEncryptionSpec#body.QUERY_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations/updateSkillEncryptionSpec#body.request_body)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations/updateSkillEncryptionSpec#body.response_body)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations/updateSkillEncryptionSpec#body.aspect)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations/updateSkillEncryptionSpec#try-it)

Updates the customer-managed encryption key (CMEK) configuration for Skills in a specific project and location.

This method is only allowed when no Skills exist in the target project and location. If any Skill already exists in the location, the request fails with `FAILED_PRECONDITION` .

### HTTP request

`PATCH https://agentregistry.googleapis.com/v1alpha/{skillEncryptionSpec.name=projects/*/locations/*/skillEncryptionSpec}`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters                 |                                                                                                                                      |
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| `skillEncryptionSpec.name` | `string` Identifier. Resource name of the SkillEncryptionSpec. Format: `projects/{project}/locations/{location}/skillEncryptionSpec` |

### Query parameters

| Parameters   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `updateMask` | `string ( `[`FieldMask`](https://protobuf.dev/reference/protobuf/google.protobuf/#field-mask)` format)` Optional. Field mask is used to specify the fields to be overwritten in the SkillEncryptionSpec resource by the update. The fields specified in the updateMask are relative to the resource, not the full request. A field will be overwritten if it is in the mask. If the user does not provide a mask then all fields present in the request will be overwritten. This is a comma-separated list of fully qualified names of fields. Example: `"user.displayName,photo"` . |

### Request body

The request body contains an instance of [`SkillEncryptionSpec`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/SkillEncryptionSpec) .

### Response body

If successful, the response body contains an instance of [`Operation`](https://docs.cloud.google.com/agent-registry/reference/rest/Shared.Types/ListOperationsResponse#Operation) .

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .
