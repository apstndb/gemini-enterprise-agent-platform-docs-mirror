---
name: documents/docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest
uri: https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest
title: Agent Registry Endpoint API
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

Agent Registry Endpoint is the localized dataplane API for Agent Registry.

- [REST Resource: v1.projects.locations.aiApplications.agents](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest#v1.projects.locations.aiApplications.agents)
- [REST Resource: v1.projects.locations.aiApplications.endpoints](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest#v1.projects.locations.aiApplications.endpoints)
- [REST Resource: v1.projects.locations.aiApplications.mcpServers](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest#v1.projects.locations.aiApplications.mcpServers)

## Service: agentregistryendpoint.googleapis.com

To call this service, we recommend that you use the Google-provided [client libraries](https://cloud.google.com/apis/docs/client-libraries-explained) . If your application needs to use your own libraries to call this service, use the following information when you make the API requests.

### Discovery document

A [Discovery Document](https://developers.google.com/discovery/v1/reference/apis) is a machine-readable specification for describing and consuming REST APIs. It is used to build client libraries, IDE plugins, and other tools that interact with Google APIs. One service may provide multiple discovery documents. This service provides the following discovery document:

- <https://agentregistryendpoint.googleapis.com/$discovery/rest?version=v1>

### Service endpoint

A [service endpoint](https://cloud.google.com/apis/design/glossary#api_service_endpoint) is a base URL that specifies the network address of an API service. One service might have multiple service endpoints. This service has the following service endpoint and all URIs below are relative to this service endpoint:

- `https://agentregistryendpoint.googleapis.com`

## REST Resource: [v1.projects.locations.aiApplications.agents](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents)

| Methods                                                                                                                                      |                                                                                                                                             |
|----------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| [`list`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.agents/list) | `GET /v1/{parent=projects/*/locations/*/aiApplications/*}/agents` Lists agents active within the localized dataplane of the AI Application. |

## REST Resource: [v1.projects.locations.aiApplications.endpoints](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints)

| Methods                                                                                                                                         |                                                                                                                                                    |
|-------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| [`get`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints/get)   | `GET /v1/{name=projects/*/locations/*/aiApplications/*/endpoints/*}` Gets an endpoint active within the localized dataplane of the AI Application. |
| [`list`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.endpoints/list) | `GET /v1/{parent=projects/*/locations/*/aiApplications/*}/endpoints` Lists endpoints active within the localized dataplane of the AI Application.  |

## REST Resource: [v1.projects.locations.aiApplications.mcpServers](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.mcpServers)

| Methods                                                                                                                                          |                                                                                                                                                       |
|--------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`get`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.mcpServers/get)   | `GET /v1/{name=projects/*/locations/*/aiApplications/*/mcpServers/*}` Gets an MCP server active within the localized dataplane of the AI Application. |
| [`list`](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest/v1/projects.locations.aiApplications.mcpServers/list) | `GET /v1/{parent=projects/*/locations/*/aiApplications/*}/mcpServers` Lists MCP servers active within the localized dataplane of the AI Application.  |
