---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services/get
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services/get
title: 'Method: projects.locations.services.get'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services/get#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services/get#body.PATH_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services/get#body.request_body)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services/get#body.response_body)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services/get#body.aspect)
- [IAM Permissions](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services/get#body.aspect_1)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services/get#try-it)

Gets details of a single Service.

### HTTP request

`GET https://agentregistry.googleapis.com/v1alpha/{name=projects/*/locations/*/services/*}`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                                    |
|------------|--------------------------------------------------------------------------------------------------------------------|
| `name`     | `string` Required. The name of the Service. Format: `projects/{project}/locations/{location}/services/{service}` . |

### Request body

The request body must be empty.

### Response body

If successful, the response body contains an instance of [`Service`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.services#Service) .

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

### IAM Permissions

Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.services.get`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .
