---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations/getSkillEncryptionSpec
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations/getSkillEncryptionSpec
title: 'Method: projects.locations.getSkillEncryptionSpec'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations/getSkillEncryptionSpec#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations/getSkillEncryptionSpec#body.PATH_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations/getSkillEncryptionSpec#body.request_body)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations/getSkillEncryptionSpec#body.response_body)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations/getSkillEncryptionSpec#body.aspect)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations/getSkillEncryptionSpec#try-it)

Gets the customer-managed encryption key (CMEK) configuration for Skills in a specific project and location.

### HTTP request

`GET https://agentregistry.googleapis.com/v1alpha/{name=projects/*/locations/*/skillEncryptionSpec}`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                                                             |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| `name`     | `string` Required. The name of the SkillEncryptionSpec to retrieve. Format: `projects/{project}/locations/{location}/skillEncryptionSpec` . |

### Request body

The request body must be empty.

### Response body

If successful, the response body contains an instance of [`SkillEncryptionSpec`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/SkillEncryptionSpec) .

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .
