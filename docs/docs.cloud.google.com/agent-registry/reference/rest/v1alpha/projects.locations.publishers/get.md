---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/get
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/get
title: 'Method: projects.locations.publishers.get'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/get#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/get#body.PATH_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/get#body.request_body)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/get#body.response_body)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/get#body.aspect)
- [IAM Permissions](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/get#body.aspect_1)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers/get#try-it)

Fetches details of a specific Publisher.

### HTTP request

`GET https://agentregistry.googleapis.com/v1alpha/{name=projects/*/locations/*/publishers/*}`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                                             |
|------------|-----------------------------------------------------------------------------------------------------------------------------|
| `name`     | `string` Required. Target publisher resource name. Format: `projects/{project}/locations/{location}/publishers/{publisher}` |

### Request body

The request body must be empty.

### Response body

If successful, the response body contains an instance of [`Publisher`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.publishers#Publisher) .

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

### IAM Permissions

Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.publishers.get`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .
