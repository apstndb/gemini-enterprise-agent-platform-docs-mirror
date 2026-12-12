---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/get
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/get
title: 'Method: projects.locations.findings.get'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/get#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/get#body.PATH_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/get#body.request_body)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/get#body.response_body)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/get#body.aspect)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings/get#try-it)

Gets details of a single Finding.

### HTTP request

`GET https://agentregistry.googleapis.com/v1alpha/{name=projects/*/locations/*/findings/*}`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                                                |
|------------|--------------------------------------------------------------------------------------------------------------------------------|
| `name`     | `string` Required. The name of the Finding to retrieve. Format: `projects/{project}/locations/{location}/findings/{finding}` . |

### Request body

The request body must be empty.

### Response body

If successful, the response body contains an instance of [`Finding`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.findings#Finding) .

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .
