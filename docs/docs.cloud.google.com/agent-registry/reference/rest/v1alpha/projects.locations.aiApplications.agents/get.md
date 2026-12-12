---
name: documents/docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/get
uri: https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/get
title: 'Method: projects.locations.aiApplications.agents.get'
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

- [HTTP request](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/get#body.HTTP_TEMPLATE)
- [Path parameters](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/get#body.PATH_PARAMETERS)
- [Request body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/get#body.request_body)
- [Response body](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/get#body.response_body)
- [Authorization scopes](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/get#body.aspect)
- [IAM Permissions](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/get#body.aspect_1)
- [Try it!](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.aiApplications.agents/get#try-it)

Gets details of a single Agent under an AI Application.

### HTTP request

`GET https://agentregistry.googleapis.com/v1alpha/{name=projects/*/locations/*/aiApplications/*/agents/*}`

The URL uses [gRPC Transcoding](https://google.aip.dev/127) syntax.

### Path parameters

| Parameters |                                                                                                                                          |
|------------|------------------------------------------------------------------------------------------------------------------------------------------|
| `name`     | `string` Required. Name of the resource. Format: `projects/{project}/locations/{location}/aiApplications/{aiApplication}/agents/{agent}` |

### Request body

The request body must be empty.

### Response body

If successful, the response body contains an instance of [`Agent`](https://docs.cloud.google.com/agent-registry/reference/rest/v1alpha/projects.locations.agents#Agent) .

### Authorization scopes

Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

### IAM Permissions

Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.agents.get`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .
