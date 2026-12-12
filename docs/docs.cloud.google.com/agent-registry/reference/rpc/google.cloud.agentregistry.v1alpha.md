---
name: documents/docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha
uri: https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha
title: Package google.cloud.agentregistry.v1alpha
description: A centralized catalog for discovering and registering agents and MCP servers.
data_source: docs.cloud.google.com
---

## Index

- [`AgentRegistry`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.AgentRegistry) (interface)
- [`Agent`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Agent) (message)
- [`Agent.Card`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Agent.Card) (message)
- [`Agent.Card.Type`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Agent.Card.Type) (enum)
- [`Agent.Protocol`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Agent.Protocol) (message)
- [`Agent.Protocol.Type`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Agent.Protocol.Type) (enum)
- [`Agent.Skill`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Agent.Skill) (message)
- [`AiApplication`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.AiApplication) (message)
- [`AiApplication.State`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.AiApplication.State) (enum)
- [`ArchiveUploadSource`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ArchiveUploadSource) (message)
- [`Binding`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Binding) (message)
- [`Binding.AuthProviderBinding`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Binding.AuthProviderBinding) (message)
- [`Binding.Source`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Binding.Source) (message)
- [`Binding.Target`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Binding.Target) (message)
- [`CreateBindingRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.CreateBindingRequest) (message)
- [`CreateServiceRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.CreateServiceRequest) (message)
- [`CreateSkillRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.CreateSkillRequest) (message)
- [`CreateSkillRevisionRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.CreateSkillRevisionRequest) (message)
- [`DeleteBindingRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.DeleteBindingRequest) (message)
- [`DeleteServiceRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.DeleteServiceRequest) (message)
- [`DeleteSkillRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.DeleteSkillRequest) (message)
- [`DeleteSkillRevisionRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.DeleteSkillRevisionRequest) (message)
- [`Endpoint`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Endpoint) (message)
- [`FetchAvailableBindingsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.FetchAvailableBindingsRequest) (message)
- [`FetchAvailableBindingsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.FetchAvailableBindingsResponse) (message)
- [`Finding`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Finding) (message)
- [`Finding.File`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Finding.File) (message)
- [`Finding.FindingClass`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Finding.FindingClass) (enum)
- [`Frontmatter`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Frontmatter) (message)
- [`GcsSource`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GcsSource) (message)
- [`GetAgentRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetAgentRequest) (message)
- [`GetAiApplicationAgentRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetAiApplicationAgentRequest) (message)
- [`GetAiApplicationEndpointRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetAiApplicationEndpointRequest) (message)
- [`GetAiApplicationMcpServerRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetAiApplicationMcpServerRequest) (message)
- [`GetAiApplicationRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetAiApplicationRequest) (message)
- [`GetBindingRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetBindingRequest) (message)
- [`GetEndpointRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetEndpointRequest) (message)
- [`GetFindingRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetFindingRequest) (message)
- [`GetMcpServerRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetMcpServerRequest) (message)
- [`GetPublisherRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetPublisherRequest) (message)
- [`GetServiceRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetServiceRequest) (message)
- [`GetSkillEncryptionSpecRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetSkillEncryptionSpecRequest) (message)
- [`Interface`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Interface) (message)
- [`Interface.ProtocolBinding`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Interface.ProtocolBinding) (enum)
- [`ListAgentsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAgentsRequest) (message)
- [`ListAgentsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAgentsResponse) (message)
- [`ListAiApplicationAgentsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAiApplicationAgentsRequest) (message)
- [`ListAiApplicationAgentsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAiApplicationAgentsResponse) (message)
- [`ListAiApplicationEndpointsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAiApplicationEndpointsRequest) (message)
- [`ListAiApplicationEndpointsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAiApplicationEndpointsResponse) (message)
- [`ListAiApplicationMcpServersRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAiApplicationMcpServersRequest) (message)
- [`ListAiApplicationMcpServersResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAiApplicationMcpServersResponse) (message)
- [`ListAiApplicationsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAiApplicationsRequest) (message)
- [`ListAiApplicationsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAiApplicationsResponse) (message)
- [`ListBindingsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListBindingsRequest) (message)
- [`ListBindingsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListBindingsResponse) (message)
- [`ListEndpointsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListEndpointsRequest) (message)
- [`ListEndpointsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListEndpointsResponse) (message)
- [`ListFindingsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListFindingsRequest) (message)
- [`ListFindingsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListFindingsResponse) (message)
- [`ListMcpServersRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListMcpServersRequest) (message)
- [`ListMcpServersResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListMcpServersResponse) (message)
- [`ListPublishersRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListPublishersRequest) (message)
- [`ListPublishersResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListPublishersResponse) (message)
- [`ListServicesRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListServicesRequest) (message)
- [`ListServicesResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListServicesResponse) (message)
- [`ListSkillRevisionsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListSkillRevisionsRequest) (message)
- [`ListSkillRevisionsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListSkillRevisionsResponse) (message)
- [`ListSkillsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListSkillsRequest) (message)
- [`ListSkillsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListSkillsResponse) (message)
- [`McpServer`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.McpServer) (message)
- [`McpServer.Tool`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.McpServer.Tool) (message)
- [`McpServer.Tool.Annotations`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.McpServer.Tool.Annotations) (message)
- [`OperationMetadata`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.OperationMetadata) (message)
- [`Publisher`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Publisher) (message)
- [`Publisher.PublisherTier`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Publisher.PublisherTier) (enum)
- [`ScanningConfig`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ScanningConfig) (message)
- [`ScanningConfig.Policy`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ScanningConfig.Policy) (enum)
- [`SearchAgentsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SearchAgentsRequest) (message)
- [`SearchAgentsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SearchAgentsResponse) (message)
- [`SearchMcpServersRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SearchMcpServersRequest) (message)
- [`SearchMcpServersResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SearchMcpServersResponse) (message)
- [`SearchSkillsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SearchSkillsRequest) (message)
- [`SearchSkillsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SearchSkillsResponse) (message)
- [`SearchType`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SearchType) (enum)
- [`Service`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Service) (message)
- [`Service.AgentSpec`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Service.AgentSpec) (message)
- [`Service.AgentSpec.Type`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Service.AgentSpec.Type) (enum)
- [`Service.EndpointSpec`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Service.EndpointSpec) (message)
- [`Service.EndpointSpec.Type`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Service.EndpointSpec.Type) (enum)
- [`Service.McpServerSpec`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Service.McpServerSpec) (message)
- [`Service.McpServerSpec.Type`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Service.McpServerSpec.Type) (enum)
- [`Severity`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Severity) (enum)
- [`Skill.State`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Skill.State) (enum)
- [`Skill.TargetState`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Skill.TargetState) (enum)
- [`Skill.Type`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Skill.Type) (enum)
- [`SkillEncryptionSpec`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SkillEncryptionSpec) (message)
- [`SkillRevision.ScanResult`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SkillRevision.ScanResult) (message)
- [`SkillRevision.ScanResult.ScanState`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SkillRevision.ScanResult.ScanState) (enum)
- [`SkillRevision.State`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SkillRevision.State) (enum)
- [`UpdateBindingRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.UpdateBindingRequest) (message)
- [`UpdateServiceRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.UpdateServiceRequest) (message)
- [`UpdateSkillEncryptionSpecRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.UpdateSkillEncryptionSpecRequest) (message)
- [`UpdateSkillRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.UpdateSkillRequest) (message)

## AgentRegistry

Service for managing Agent Registry resources.

**CreateBinding**

`rpc CreateBinding( `[`CreateBindingRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.CreateBindingRequest)` ) returns ( `[`Operation`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.longrunning#google.longrunning.Operation)` )`

Creates a new Binding in a given project and location.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.bindings.create`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**CreateService**

`rpc CreateService( `[`CreateServiceRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.CreateServiceRequest)` ) returns ( `[`Operation`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.longrunning#google.longrunning.Operation)` )`

Creates a new Service in a given project and location.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.services.create`

Requires **one of** the following [IAM](https://cloud.google.com/iam/docs) permissions on the `resourceTarget` resource, depending on the resource type:

- `agentregistry.agents.get`
- `agentregistry.endpoints.get`
- `agentregistry.mcpServers.get`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**CreateSkill**

`rpc CreateSkill( `[`CreateSkillRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.CreateSkillRequest)` ) returns ( `[`Operation`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.longrunning#google.longrunning.Operation)` )`

Creates a Skill resource container, optionally publishing the initial SkillRevision inline in a single, atomic CRUD roundtrip.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.skills.create`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**CreateSkillRevision**

`rpc CreateSkillRevision( `[`CreateSkillRevisionRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.CreateSkillRevisionRequest)` ) returns ( `[`Operation`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.longrunning#google.longrunning.Operation)` )`

Creates a new immutable revision and triggers validation pipelines.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.skillRevisions.create`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**DeleteBinding**

`rpc DeleteBinding( `[`DeleteBindingRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.DeleteBindingRequest)` ) returns ( `[`Operation`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.longrunning#google.longrunning.Operation)` )`

Deletes a single Binding.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.bindings.delete`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**DeleteService**

`rpc DeleteService( `[`DeleteServiceRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.DeleteServiceRequest)` ) returns ( `[`Operation`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.longrunning#google.longrunning.Operation)` )`

Deletes a single Service.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.services.delete`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**DeleteSkill**

`rpc DeleteSkill( `[`DeleteSkillRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.DeleteSkillRequest)` ) returns ( `[`Operation`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.longrunning#google.longrunning.Operation)` )`

Deletes a Skill container along with all its revisions.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.skills.delete`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**DeleteSkillRevision**

`rpc DeleteSkillRevision( `[`DeleteSkillRevisionRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.DeleteSkillRevisionRequest)` ) returns ( `[`Operation`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.longrunning#google.longrunning.Operation)` )`

Deletes a specific revision (restricted to admins to purge accidentally committed secrets).

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.skillRevisions.delete`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**FetchAvailableBindings**

`rpc FetchAvailableBindings( `[`FetchAvailableBindingsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.FetchAvailableBindingsRequest)` ) returns ( `[`FetchAvailableBindingsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.FetchAvailableBindingsResponse)` )`

Fetches available Bindings.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.bindings.fetchAvailable`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**GetAgent**

`rpc GetAgent( `[`GetAgentRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetAgentRequest)` ) returns ( `[`Agent`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Agent)` )`

Gets details of a single Agent.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.agents.get`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**GetAiApplication**

`rpc GetAiApplication( `[`GetAiApplicationRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetAiApplicationRequest)` ) returns ( `[`AiApplication`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.AiApplication)` )`

Gets details of a single AI Application.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.aiApplications.get`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**GetAiApplicationAgent**

`rpc GetAiApplicationAgent( `[`GetAiApplicationAgentRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetAiApplicationAgentRequest)` ) returns ( `[`Agent`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Agent)` )`

Gets details of a single Agent under an AI Application.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.agents.get`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**GetAiApplicationEndpoint**

`rpc GetAiApplicationEndpoint( `[`GetAiApplicationEndpointRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetAiApplicationEndpointRequest)` ) returns ( `[`Endpoint`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Endpoint)` )`

Gets details of a single Endpoint under an AI Application.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.endpoints.get`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**GetAiApplicationMcpServer**

`rpc GetAiApplicationMcpServer( `[`GetAiApplicationMcpServerRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetAiApplicationMcpServerRequest)` ) returns ( `[`McpServer`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.McpServer)` )`

Gets details of a single McpServer under an AI Application.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.mcpServers.get`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**GetBinding**

`rpc GetBinding( `[`GetBindingRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetBindingRequest)` ) returns ( `[`Binding`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Binding)` )`

Gets details of a single Binding.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.bindings.get`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**GetEndpoint**

`rpc GetEndpoint( `[`GetEndpointRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetEndpointRequest)` ) returns ( `[`Endpoint`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Endpoint)` )`

Gets details of a single Endpoint.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.endpoints.get`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**GetFinding**

`rpc GetFinding( `[`GetFindingRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetFindingRequest)` ) returns ( `[`Finding`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Finding)` )`

Gets details of a single Finding.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

**GetMcpServer**

`rpc GetMcpServer( `[`GetMcpServerRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetMcpServerRequest)` ) returns ( `[`McpServer`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.McpServer)` )`

Gets details of a single McpServer.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.mcpServers.get`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**GetPublisher**

`rpc GetPublisher( `[`GetPublisherRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetPublisherRequest)` ) returns ( `[`Publisher`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Publisher)` )`

Fetches details of a specific Publisher.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.publishers.get`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**GetService**

`rpc GetService( `[`GetServiceRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetServiceRequest)` ) returns ( `[`Service`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Service)` )`

Gets details of a single Service.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.services.get`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**GetSkillEncryptionSpec**

`rpc GetSkillEncryptionSpec( `[`GetSkillEncryptionSpecRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.GetSkillEncryptionSpecRequest)` ) returns ( `[`SkillEncryptionSpec`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SkillEncryptionSpec)` )`

Gets the customer-managed encryption key (CMEK) configuration for Skills in a specific project and location.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

**ListAgents**

`rpc ListAgents( `[`ListAgentsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAgentsRequest)` ) returns ( `[`ListAgentsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAgentsResponse)` )`

Lists Agents in a given project and location.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.agents.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**ListAiApplicationAgents**

`rpc ListAiApplicationAgents( `[`ListAiApplicationAgentsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAiApplicationAgentsRequest)` ) returns ( `[`ListAiApplicationAgentsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAiApplicationAgentsResponse)` )`

Lists Agents under an AI Application.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.agents.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**ListAiApplicationEndpoints**

`rpc ListAiApplicationEndpoints( `[`ListAiApplicationEndpointsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAiApplicationEndpointsRequest)` ) returns ( `[`ListAiApplicationEndpointsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAiApplicationEndpointsResponse)` )`

Lists Endpoints under an AI Application.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.endpoints.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**ListAiApplicationMcpServers**

`rpc ListAiApplicationMcpServers( `[`ListAiApplicationMcpServersRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAiApplicationMcpServersRequest)` ) returns ( `[`ListAiApplicationMcpServersResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAiApplicationMcpServersResponse)` )`

Lists McpServers under an AI Application.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.mcpServers.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**ListAiApplications**

`rpc ListAiApplications( `[`ListAiApplicationsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAiApplicationsRequest)` ) returns ( `[`ListAiApplicationsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListAiApplicationsResponse)` )`

Lists AI Applications in a given project and location.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.aiApplications.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**ListBindings**

`rpc ListBindings( `[`ListBindingsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListBindingsRequest)` ) returns ( `[`ListBindingsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListBindingsResponse)` )`

Lists Bindings in a given project and location.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.bindings.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**ListEndpoints**

`rpc ListEndpoints( `[`ListEndpointsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListEndpointsRequest)` ) returns ( `[`ListEndpointsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListEndpointsResponse)` )`

Lists Endpoints in a given project and location.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.endpoints.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**ListFindings**

`rpc ListFindings( `[`ListFindingsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListFindingsRequest)` ) returns ( `[`ListFindingsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListFindingsResponse)` )`

Lists Findings in a given project and location.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

**ListMcpServers**

`rpc ListMcpServers( `[`ListMcpServersRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListMcpServersRequest)` ) returns ( `[`ListMcpServersResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListMcpServersResponse)` )`

Lists McpServers in a given project and location.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.mcpServers.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**ListPublishers**

`rpc ListPublishers( `[`ListPublishersRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListPublishersRequest)` ) returns ( `[`ListPublishersResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListPublishersResponse)` )`

Lists all Publishers in a location.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.publishers.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**ListServices**

`rpc ListServices( `[`ListServicesRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListServicesRequest)` ) returns ( `[`ListServicesResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListServicesResponse)` )`

Lists Services in a given project and location.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.services.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**ListSkillRevisions**

`rpc ListSkillRevisions( `[`ListSkillRevisionsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListSkillRevisionsRequest)` ) returns ( `[`ListSkillRevisionsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListSkillRevisionsResponse)` )`

Lists all revisions belonging to a parent Skill.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.skillRevisions.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**ListSkills**

`rpc ListSkills( `[`ListSkillsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListSkillsRequest)` ) returns ( `[`ListSkillsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ListSkillsResponse)` )`

Lists logical Skills available in a project.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.skills.list`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**SearchAgents**

`rpc SearchAgents( `[`SearchAgentsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SearchAgentsRequest)` ) returns ( `[`SearchAgentsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SearchAgentsResponse)` )`

Searches Agents in a given project and location.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.agents.search`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**SearchMcpServers**

`rpc SearchMcpServers( `[`SearchMcpServersRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SearchMcpServersRequest)` ) returns ( `[`SearchMcpServersResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SearchMcpServersResponse)` )`

Searches McpServers in a given project and location.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.mcpServers.search`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**SearchSkills**

`rpc SearchSkills( `[`SearchSkillsRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SearchSkillsRequest)` ) returns ( `[`SearchSkillsResponse`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SearchSkillsResponse)` )`

Custom deep-search method to filter by frontmatter or query SKILL.md text blobs.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `parent` resource:

- `agentregistry.skills.search`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**UpdateBinding**

`rpc UpdateBinding( `[`UpdateBindingRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.UpdateBindingRequest)` ) returns ( `[`Operation`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.longrunning#google.longrunning.Operation)` )`

Updates the parameters of a single Binding.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.bindings.update`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**UpdateService**

`rpc UpdateService( `[`UpdateServiceRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.UpdateServiceRequest)` ) returns ( `[`Operation`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.longrunning#google.longrunning.Operation)` )`

Updates the parameters of a single Service.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.services.update`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**UpdateSkill**

`rpc UpdateSkill( `[`UpdateSkillRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.UpdateSkillRequest)` ) returns ( `[`Operation`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.longrunning#google.longrunning.Operation)` )`

Updates Skill metadata or overrides active pointers/state using REST standard PATCH.

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

<!-- -->

IAM Permissions  
Requires the following [IAM](https://cloud.google.com/iam/docs) permission on the `name` resource:

- `agentregistry.skills.update`

For more information, see the [IAM documentation](https://cloud.google.com/iam/docs) .

**UpdateSkillEncryptionSpec**

`rpc UpdateSkillEncryptionSpec( `[`UpdateSkillEncryptionSpecRequest`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.UpdateSkillEncryptionSpecRequest)` ) returns ( `[`Operation`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.longrunning#google.longrunning.Operation)` )`

Updates the customer-managed encryption key (CMEK) configuration for Skills in a specific project and location.

This method is only allowed when no Skills exist in the target project and location. If any Skill already exists in the location, the request fails with `FAILED_PRECONDITION` .

Authorization scopes  
Requires one of the following OAuth scopes:

- `https://www.googleapis.com/auth/cloud-platform`
- `https://www.googleapis.com/auth/cloud-platform.read-only`
- `https://www.googleapis.com/auth/agentregistry.read-write`
- `https://www.googleapis.com/auth/agentregistry.read-only`

For more information, see the [Authentication Overview](https://docs.cloud.google.com/docs/authentication#authorization-gcp) .

## Agent

Represents an Agent. "A2A" below refers to the Agent-to-Agent protocol.

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>name</code></td>
<td><p><code>string</code></p>
<p>Identifier. The resource name of an Agent. Format: <code>projects/{project}/locations/{location}/agents/{agent}</code> .</p></td>
</tr>
<tr class="even">
<td><code>agent_id</code></td>
<td><p><code>string</code></p>
<p>Output only. A stable, globally unique identifier for agents.</p></td>
</tr>
<tr class="odd">
<td><code>location</code></td>
<td><p><code>string</code></p>
<p>Output only. The location where agent is hosted. The value is defined by the hosting environment (i.e. cloud provider).</p></td>
</tr>
<tr class="even">
<td><code>display_name</code></td>
<td><p><code>string</code></p>
<p>Output only. The display name of the agent, often obtained from the A2A Agent Card.</p></td>
</tr>
<tr class="odd">
<td><code>description</code></td>
<td><p><code>string</code></p>
<p>Output only. The description of the Agent, often obtained from the A2A Agent Card. Empty if Agent Card has no description.</p></td>
</tr>
<tr class="even">
<td><code>version</code></td>
<td><p><code>string</code></p>
<p>Output only. The version of the Agent, often obtained from the A2A Agent Card. Empty if Agent Card has no version or agent is not an A2A Agent.</p></td>
</tr>
<tr class="odd">
<td><code>protocols[]</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Agent.Protocol"><code>Protocol</code></a></p>
<p>Output only. The connection details for the Agent.</p></td>
</tr>
<tr class="even">
<td><code>skills[]</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Agent.Skill"><code>Skill</code></a></p>
<p>Output only. Skills the agent possesses, often obtained from the A2A Agent Card.</p></td>
</tr>
<tr class="odd">
<td><code>uid</code></td>
<td><p><code>string</code></p>
<p>Output only. A universally unique identifier for the Agent.</p></td>
</tr>
<tr class="even">
<td><code>create_time</code></td>
<td><p><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a></p>
<p>Output only. Create time.</p></td>
</tr>
<tr class="odd">
<td><code>update_time</code></td>
<td><p><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a></p>
<p>Output only. Update time.</p></td>
</tr>
<tr class="even">
<td><code>attributes</code></td>
<td><p><code>map&lt;string, </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#struct"><code>Struct</code></a><code> &gt;</code></p>
<p>Output only. Attributes of the Agent. Valid values:</p>
<ul>
<li><code>agentregistry.googleapis.com/system/Framework</code> : {"framework": "google-adk"} - the agent framework used to develop the Agent. Example values: "google-adk", "langchain", "custom".</li>
<li><code>agentregistry.googleapis.com/system/RuntimeIdentity</code> : {"principal": "principal://..."} - the runtime identity associated with the Agent.</li>
<li><code>agentregistry.googleapis.com/system/RuntimeReference</code> : {"uri": "//..."}</li>
<li>the URI of the underlying resource hosting the Agent, for example, the Reasoning Engine URI.</li>
</ul></td>
</tr>
<tr class="odd">
<td><code>card</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Agent.Card"><code>Card</code></a></p>
<p>Output only. Full Agent Card payload, when available.</p></td>
</tr>
</tbody>
</table>

## Card

Full Agent Card payload, often obtained from the A2A Agent Card.

| Fields    |                                                                                                                                                                                                 |
|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type`    | [`Type`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Agent.Card.Type) Output only. The type of agent card. |
| `content` | [`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct) Output only. The content of the agent card.                                                                         |

## Type

Represents the type of the agent card.

| Enums              |                                               |
|--------------------|-----------------------------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.                             |
| `A2A_AGENT_CARD`   | Indicates that the card is an A2A Agent Card. |

## Protocol

Represents the protocol of an Agent.

| Fields             |                                                                                                                                                                                                              |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type`             | [`Type`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Agent.Protocol.Type) Output only. The type of the protocol.        |
| `protocol_version` | `string` Output only. The version of the protocol, for example, the A2A Agent Card version.                                                                                                                  |
| `interfaces[]`     | [`Interface`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Interface) Output only. The connection details for the Agent. |

## Type

The type of the protocol.

| Enums              |                                                                       |
|--------------------|-----------------------------------------------------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.                                                     |
| `A2A_AGENT`        | The interfaces point to an A2A Agent following the A2A specification. |
| `CUSTOM`           | Agent does not follow any standard protocol.                          |

## Skill

Represents the skills of an Agent.

| Fields        |                                                                           |
|---------------|---------------------------------------------------------------------------|
| `id`          | `string` Output only. A unique identifier for the agent's skill.          |
| `name`        | `string` Output only. A human-readable name for the agent's skill.        |
| `description` | `string` Output only. A more detailed description of the skill.           |
| `tags[]`      | `string` Output only. Keywords describing the skill.                      |
| `examples[]`  | `string` Output only. Example prompts or scenarios this skill can handle. |

## AiApplication

Represents an AI Application.

| Fields                   |                                                                                                                                                                                                                                                                  |
|--------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`                   | `string` Identifier. Resource name of the AI Application. Format: `projects/{project}/locations/{location}/aiApplications/{ai_application}`                                                                                                                      |
| `display_name`           | `string` Optional. User-defined name for the AI Application.                                                                                                                                                                                                     |
| `description`            | `string` Optional. User-defined description of the AI Application.                                                                                                                                                                                               |
| `uid`                    | `string` Output only. Universally unique identifier (UUID4) for the AI Application.                                                                                                                                                                              |
| `create_time`            | [`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp) Output only. Creation time.                                                                                                                                                    |
| `update_time`            | [`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp) Output only. Last update time.                                                                                                                                                 |
| `state`                  | [`State`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.AiApplication.State) Output only. The current state of the AI Application.                                            |
| `attributes`             | [`Attributes`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.Attributes) Optional. Consumer provided attributes.                                                                            |
| `application_properties` | [`ApplicationProperties`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.apphub.v1alpha#google.cloud.apphub.v1alpha.ApplicationProperties) Output only. Properties of an underlying cloud resource that can comprise an AI Application. |

## State

The lifecycle states of an AI Application.

| Enums               |                                                  |
|---------------------|--------------------------------------------------|
| `STATE_UNSPECIFIED` | Default value. This value is unused.             |
| `CREATING`          | The resource is being provisioned or created.    |
| `ACTIVE`            | The resource is active and ready for use.        |
| `DELETING`          | The resource is in the process of being deleted. |

## ArchiveUploadSource

Direct write-only raw archive payload upload.

| Fields            |                                                                                                          |
|-------------------|----------------------------------------------------------------------------------------------------------|
| `archive_content` | `bytes` Required. Input only. Write-only raw ZIP/TAR archive payload bytes containing the skill package. |

## Binding

Represents a user-defined Binding.

| Fields                                                                                                 |                                                                                                                                                                                                                          |
|--------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`                                                                                                 | `string` Required. Identifier. The resource name of the Binding. Format: `projects/{project}/locations/{location}/bindings/{binding}` .                                                                                  |
| `display_name`                                                                                         | `string` Optional. User-defined display name for the Binding. Can have a maximum length of `63` characters.                                                                                                              |
| `description`                                                                                          | `string` Optional. User-defined description of a Binding. Can have a maximum length of `2048` characters.                                                                                                                |
| `source`                                                                                               | [`Source`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Binding.Source) Optional. The source Agent of the Binding.                   |
| `target`                                                                                               | [`Target`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Binding.Target) Required. The target Agent Registry Resource of the Binding. |
| `create_time`                                                                                          | [`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp) Output only. Timestamp when this binding was created.                                                                                  |
| `update_time`                                                                                          | [`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp) Output only. Timestamp when this binding was last updated.                                                                             |
| Union field `binding` . The configuration for the Binding. `binding` can be only one of the following: |                                                                                                                                                                                                                          |
| `auth_provider_binding`                                                                                | [`AuthProviderBinding`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Binding.AuthProviderBinding) The binding for AuthProvider.      |

## AuthProviderBinding

The AuthProvider of the Binding.

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>auth_provider</code></td>
<td><p><code>string</code></p>
<p>Required. The resource name of the target AuthProvider. Format:</p>
<ul>
<li><code>projects/{project}/locations/{location}/authProviders/{auth_provider}</code></li>
</ul></td>
</tr>
<tr class="even">
<td><code>scopes[]</code></td>
<td><p><code>string</code></p>
<p>Optional. The list of OAuth2 scopes of the AuthProvider.</p></td>
</tr>
<tr class="odd">
<td><code>continue_uri</code></td>
<td><p><code>string</code></p>
<p>Optional. The continue URI of the AuthProvider. The URI is used to reauthenticate the user and finalize the managed OAuth flow.</p></td>
</tr>
</tbody>
</table>

## Source

The source of the Binding.

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Union field <code>source_type</code> . The type of the source, currently only supports Agents. Potential future fields include 'tag', etc. <code>source_type</code> can be only one of the following:</td>
<td></td>
</tr>
<tr class="even">
<td><code>identifier</code></td>
<td><p><code>string</code></p>
<p>The identifier of the source Agent. Format:</p>
<ul>
<li><code>urn:agent:{publisher}:{namespace}:{name}</code></li>
</ul></td>
</tr>
</tbody>
</table>

## Target

The target of the Binding.

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Union field <code>target_type</code> . The type of the target, currently only supports an AgentRegistry Resource. Potential future fields include 'tag', etc. <code>target_type</code> can be only one of the following:</td>
<td></td>
</tr>
<tr class="even">
<td><code>identifier</code></td>
<td><p><code>string</code></p>
<p>The identifier of the target Agent, MCP Server, or Endpoint. Format:</p>
<ul>
<li><code>urn:agent:{publisher}:{namespace}:{name}</code></li>
<li><code>urn:mcp:{publisher}:{namespace}:{name}</code></li>
<li><code>urn:endpoint:{publisher}:{namespace}:{name}</code></li>
</ul></td>
</tr>
</tbody>
</table>

## CreateBindingRequest

Message for creating a Binding

| Fields       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`     | `string` Required. The project and location to create the Binding in. Expected format: `projects/{project}/locations/{location}` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `binding_id` | `string` Required. The ID to use for the binding, which will become the final component of the binding's resource name. This value should be 4-63 characters, and must conform to RFC-1034. Specifically, it must match the regular expression `^[a-z]([a-z0-9-]{0,61}[a-z0-9])?$` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `binding`    | [`Binding`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Binding) Required. The Binding resource that is being created.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `request_id` | `string` Optional. An optional request ID to identify requests. Specify a unique request ID so that if you must retry your request, the server will know to ignore the request if it has already been completed. The server will guarantee that for at least 60 minutes since the first request. For example, consider a situation where you make an initial request and the request times out. If you make the request again with the same request ID, the server can check if original operation with the same request ID was received, and if so, will ignore the second request. This prevents clients from accidentally creating duplicate commitments. The request ID must be a valid UUID with the exception that zero UUID is not supported (00000000-0000-0000-0000-000000000000). |

## CreateServiceRequest

Message for creating a Service

| Fields       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`     | `string` Required. The project and location to create the Service in. Expected format: `projects/{project}/locations/{location}` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `service_id` | `string` Required. The ID to use for the service, which will become the final component of the service's resource name. This value should be 4-63 characters, and valid characters are `/[a-z][0-9]-/` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `service`    | [`Service`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Service) Required. The Service resource that is being created. Format: `projects/{project}/locations/{location}/services/{service}` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `request_id` | `string` Optional. An optional request ID to identify requests. Specify a unique request ID so that if you must retry your request, the server will know to ignore the request if it has already been completed. The server will guarantee that for at least 60 minutes since the first request. For example, consider a situation where you make an initial request and the request times out. If you make the request again with the same request ID, the server can check if original operation with the same request ID was received, and if so, will ignore the second request. This prevents clients from accidentally creating duplicate commitments. The request ID must be a valid UUID with the exception that zero UUID is not supported (00000000-0000-0000-0000-000000000000). |

## CreateSkillRequest

Message requesting creation of a logical Skill container.

| Fields       |                                                                                                                                                                                                              |
|--------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`     | `string` Required. The project and location location to bootstrap.                                                                                                                                           |
| `skill_id`   | `string` Required. Custom, user-defined unique container identifier. Must be unique within the parent project and location. This value should be 4-64 characters, and valid characters are `/[a-z][0-9]-/` . |
| `skill`      | `Skill` Required. Skill container body config.                                                                                                                                                               |
| `request_id` | `string` Optional. Signed UUID request idempotency token.                                                                                                                                                    |

## CreateSkillRevisionRequest

Requesting creation of a new SkillRevision snapshot.

| Fields              |                                                                                                                                                 |
|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`            | `string` Required. Parent logical container name.                                                                                               |
| `skill_revision`    | `SkillRevision` Required. Immutable SkillRevision snapshot definition schema.                                                                   |
| `skill_revision_id` | `string` Optional. Custom, user-defined unique revision identifier. Format: 4-63 characters, matching regex `^[a-z]([a-z0-9-]{0,61}[a-z0-9])?$` |
| `request_id`        | `string` Optional. Signed UUID request idempotency token.                                                                                       |

## DeleteBindingRequest

Message for deleting a Binding

| Fields       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`       | `string` Required. The name of the Binding. Format: `projects/{project}/locations/{location}/bindings/{binding}` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `request_id` | `string` Optional. An optional request ID to identify requests. Specify a unique request ID so that if you must retry your request, the server will know to ignore the request if it has already been completed. The server will guarantee that for at least 60 minutes after the first request. For example, consider a situation where you make an initial request and the request times out. If you make the request again with the same request ID, the server can check if original operation with the same request ID was received, and if so, will ignore the second request. This prevents clients from accidentally creating duplicate commitments. The request ID must be a valid UUID with the exception that zero UUID is not supported (00000000-0000-0000-0000-000000000000). |

## DeleteServiceRequest

Message for deleting a Service

| Fields       |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`       | `string` Required. The name of the Service. Format: `projects/{project}/locations/{location}/services/{service}` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `request_id` | `string` Optional. An optional request ID to identify requests. Specify a unique request ID so that if you must retry your request, the server will know to ignore the request if it has already been completed. The server will guarantee that for at least 60 minutes after the first request. For example, consider a situation where you make an initial request and the request times out. If you make the request again with the same request ID, the server can check if original operation with the same request ID was received, and if so, will ignore the second request. This prevents clients from accidentally creating duplicate commitments. The request ID must be a valid UUID with the exception that zero UUID is not supported (00000000-0000-0000-0000-000000000000). |

## DeleteSkillRequest

Message requesting deletion of a Skill.

| Fields       |                                                                                                                                                                                     |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`       | `string` Required. Target Skill container name to remove.                                                                                                                           |
| `request_id` | `string` Optional. Signed UUID request idempotency token.                                                                                                                           |
| `force`      | `bool` Optional. If set to true, any child SkillRevisions under this Skill will also be deleted. Otherwise, the request will only succeed if the Skill has no child SkillRevisions. |

## DeleteSkillRevisionRequest

Requesting deletion of a specific Revision.

| Fields       |                                                           |
|--------------|-----------------------------------------------------------|
| `name`       | `string` Required. Target revision name to remove.        |
| `request_id` | `string` Optional. Signed UUID request idempotency token. |

## Endpoint

Represents an Endpoint.

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>name</code></td>
<td><p><code>string</code></p>
<p>Identifier. The resource name of the Endpoint. Format: <code>projects/{project}/locations/{location}/endpoints/{endpoint}</code> .</p></td>
</tr>
<tr class="even">
<td><code>endpoint_id</code></td>
<td><p><code>string</code></p>
<p>Output only. A stable, globally unique identifier for Endpoint.</p></td>
</tr>
<tr class="odd">
<td><code>display_name</code></td>
<td><p><code>string</code></p>
<p>Output only. Display name for the Endpoint.</p></td>
</tr>
<tr class="even">
<td><code>description</code></td>
<td><p><code>string</code></p>
<p>Output only. Description of an Endpoint.</p></td>
</tr>
<tr class="odd">
<td><code>interfaces[]</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Interface"><code>Interface</code></a></p>
<p>Required. The connection details for the Endpoint.</p></td>
</tr>
<tr class="even">
<td><code>create_time</code></td>
<td><p><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a></p>
<p>Output only. Create time.</p></td>
</tr>
<tr class="odd">
<td><code>update_time</code></td>
<td><p><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a></p>
<p>Output only. Update time.</p></td>
</tr>
<tr class="even">
<td><code>attributes</code></td>
<td><p><code>map&lt;string, </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#struct"><code>Struct</code></a><code> &gt;</code></p>
<p>Output only. Attributes of the Endpoint.</p>
<p>Valid values:</p>
<ul>
<li><code>agentregistry.googleapis.com/system/RuntimeReference</code> : {"uri": "//..."} - the URI of the underlying resource hosting the Endpoint, for example, the GKE Deployment.</li>
</ul></td>
</tr>
</tbody>
</table>

## FetchAvailableBindingsRequest

Message for fetching available Bindings.

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>parent</code></td>
<td><p><code>string</code></p>
<p>Required. The parent, in the format <code>projects/{project}/locations/{location}</code> .</p></td>
</tr>
<tr class="even">
<td><code>page_size</code></td>
<td><p><code>int32</code></p>
<p>Optional. Requested page size. Server may return fewer items than requested. Page size is 500 if unspecified and is capped at <code>500</code> even if a larger value is given.</p></td>
</tr>
<tr class="odd">
<td><code>page_token</code></td>
<td><p><code>string</code></p>
<p>Optional. A token identifying a page of results the server should return.</p></td>
</tr>
<tr class="even">
<td>Union field <code>source</code> . Required. The reference of the source Agent Registry resource. <code>source</code> can be only one of the following:</td>
<td></td>
</tr>
<tr class="odd">
<td><code>source_identifier</code></td>
<td><p><code>string</code></p>
<p>The identifier of the source Agent. Format:</p>
<ul>
<li><code>urn:agent:{publisher}:{namespace}:{name}</code></li>
</ul></td>
</tr>
<tr class="even">
<td>Union field <code>target</code> . The reference of the target Agent Registry resource. <code>target</code> can be only one of the following:</td>
<td></td>
</tr>
<tr class="odd">
<td><code>target_identifier</code></td>
<td><p><code>string</code></p>
<p>Optional. The identifier of the target Agent, MCP Server, or Endpoint. Format:</p>
<ul>
<li><code>urn:agent:{publisher}:{namespace}:{name}</code></li>
<li><code>urn:mcp:{publisher}:{namespace}:{name}</code></li>
<li><code>urn:endpoint:{publisher}:{namespace}:{name}</code></li>
</ul></td>
</tr>
</tbody>
</table>

## FetchAvailableBindingsResponse

Message for response to fetching available Bindings.

| Fields            |                                                                                                                                                                             |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `bindings[]`      | [`Binding`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Binding) The list of Bindings. |
| `next_page_token` | `string` A token identifying a page of results the server should return.                                                                                                    |

## Finding

Represents a security Finding.

| Fields          |                                                                                                                                                                                                         |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`          | `string` Identifier. Resource name of the Finding. Format: `projects/{project}/locations/{location}/findings/{finding}` .                                                                               |
| `uid`           | `string` Output only. Universally unique identifier (UUID4) for the Finding.                                                                                                                            |
| `create_time`   | [`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp) Output only. Create time.                                                                                             |
| `update_time`   | [`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp) Output only. Update time.                                                                                             |
| `severity`      | [`Severity`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Severity) Optional. Severity of the finding.              |
| `finding_class` | [`FindingClass`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Finding.FindingClass) Optional. Class of the finding. |
| `files[]`       | [`File`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Finding.File) Optional. File associated with the finding.     |
| `detail`        | `string` Optional. Detailed description of the finding.                                                                                                                                                 |
| `resource`      | `string` Optional. The resource that the finding is associated with.                                                                                                                                    |

## File

File location of the finding.

| Fields        |                                                                        |
|---------------|------------------------------------------------------------------------|
| `path`        | `string` Optional. Relative path of the file containing the finding.   |
| `line_number` | `int64` Optional. Line number (1-based), or 0 if whole File / unknown. |

## FindingClass

Represents what kind of Finding it is. For more information on finding classes, see <https://cloud.google.com/security-command-center/docs/concepts-vulnerabilities-findings#classes> .

| Enums                       |                                                                                                                          |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------------|
| `FINDING_CLASS_UNSPECIFIED` | Unspecified finding class.                                                                                               |
| `VULNERABILITY`             | Describes a potential weakness in software that increases risk to Confidentiality & Integrity & Availability.            |
| `SECRET`                    | Describes a potential security risk due to plaintext credentials, keys, or tokens being exposed in an asset or workload. |

## Frontmatter

Structured metadata attributes extracted from the package's local SKILL.md frontmatter.

| Fields          |                                                                                                                |
|-----------------|----------------------------------------------------------------------------------------------------------------|
| `name`          | `string` Required. The name of the skill.                                                                      |
| `description`   | `string` Required. Functional description.                                                                     |
| `license`       | `string` Optional. License.                                                                                    |
| `compatibility` | `string` Optional. Environmental dependencies or companion services.                                           |
| `metadata`      | `map<string, string>` Optional. Extensible flattened map mapping custom tags, authors, and version parameters. |

## GcsSource

Specifications for Cloud Storage objects.

| Fields       |                                                                                                        |
|--------------|--------------------------------------------------------------------------------------------------------|
| `uri`        | `string` Required. Cloud Storage object URI. Format: `gs://{bucket_name}/{object_name}`                |
| `generation` | `int64` Optional. Cloud Storage object generation ID. If not specified, the latest generation is used. |

## GetAgentRequest

Message for getting a Agent

| Fields |                                         |
|--------|-----------------------------------------|
| `name` | `string` Required. Name of the resource |

## GetAiApplicationAgentRequest

Message for getting an Agent under an AI Application.

| Fields |                                                                                                                                           |
|--------|-------------------------------------------------------------------------------------------------------------------------------------------|
| `name` | `string` Required. Name of the resource. Format: `projects/{project}/locations/{location}/aiApplications/{ai_application}/agents/{agent}` |

## GetAiApplicationEndpointRequest

Message for getting an Endpoint under an AI Application.

| Fields |                                                                                                                                                 |
|--------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| `name` | `string` Required. Name of the resource. Format: `projects/{project}/locations/{location}/aiApplications/{ai_application}/endpoints/{endpoint}` |

## GetAiApplicationMcpServerRequest

Message for getting an McpServer under an AI Application.

| Fields |                                                                                                                                                    |
|--------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| `name` | `string` Required. Name of the resource. Format: `projects/{project}/locations/{location}/aiApplications/{ai_application}/mcpServers/{mcp_server}` |

## GetAiApplicationRequest

Message for getting an AI Application.

| Fields |                                                                                                                                           |
|--------|-------------------------------------------------------------------------------------------------------------------------------------------|
| `name` | `string` Required. Target AI Application resource name. Format: `projects/{project}/locations/{location}/aiApplications/{ai_application}` |

## GetBindingRequest

Message for getting a Binding

| Fields |                                                                                                                    |
|--------|--------------------------------------------------------------------------------------------------------------------|
| `name` | `string` Required. The name of the Binding. Format: `projects/{project}/locations/{location}/bindings/{binding}` . |

## GetEndpointRequest

Message for getting a Endpoint

| Fields |                                                                                                                                 |
|--------|---------------------------------------------------------------------------------------------------------------------------------|
| `name` | `string` Required. The name of the endpoint to retrieve. Format: `projects/{project}/locations/{location}/endpoints/{endpoint}` |

## GetFindingRequest

Message for getting a Finding.

| Fields |                                                                                                                                |
|--------|--------------------------------------------------------------------------------------------------------------------------------|
| `name` | `string` Required. The name of the Finding to retrieve. Format: `projects/{project}/locations/{location}/findings/{finding}` . |

## GetMcpServerRequest

Message for getting a McpServer

| Fields |                                         |
|--------|-----------------------------------------|
| `name` | `string` Required. Name of the resource |

## GetPublisherRequest

Requesting details of a specific Publisher.

| Fields |                                                                                                                             |
|--------|-----------------------------------------------------------------------------------------------------------------------------|
| `name` | `string` Required. Target publisher resource name. Format: `projects/{project}/locations/{location}/publishers/{publisher}` |

## GetServiceRequest

Message for getting a Service

| Fields |                                                                                                                    |
|--------|--------------------------------------------------------------------------------------------------------------------|
| `name` | `string` Required. The name of the Service. Format: `projects/{project}/locations/{location}/services/{service}` . |

## GetSkillEncryptionSpecRequest

Message for requesting a SkillEncryptionSpec.

| Fields |                                                                                                                                             |
|--------|---------------------------------------------------------------------------------------------------------------------------------------------|
| `name` | `string` Required. The name of the SkillEncryptionSpec to retrieve. Format: `projects/{project}/locations/{location}/skillEncryptionSpec` . |

## Interface

Represents the connection details for an Agent or MCP Server.

| Fields             |                                                                                                                                                                                                                                  |
|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `url`              | `string` Required. The destination URL.                                                                                                                                                                                          |
| `protocol_binding` | [`ProtocolBinding`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Interface.ProtocolBinding) Required. The protocol binding of the interface. |

## ProtocolBinding

The protocol binding of the interface.

| Enums                          |                                 |
|--------------------------------|---------------------------------|
| `PROTOCOL_BINDING_UNSPECIFIED` | Unspecified transport protocol. |
| `JSONRPC`                      | JSON-RPC specification.         |
| `GRPC`                         | gRPC specification.             |
| `HTTP_JSON`                    | HTTP+JSON specification.        |

## ListAgentsRequest

Message for requesting list of Agents

| Fields       |                                                                                                                                               |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`     | `string` Required. Parent value for ListAgentsRequest                                                                                         |
| `page_size`  | `int32` Optional. Requested page size. Server may return fewer items than requested. If unspecified, server will pick an appropriate default. |
| `page_token` | `string` Optional. A token identifying a page of results the server should return.                                                            |
| `filter`     | `string` Optional. Filtering results                                                                                                          |
| `order_by`   | `string` Optional. Hint for how to order the results                                                                                          |

## ListAgentsResponse

Message for response to listing Agents

| Fields            |                                                                                                                                                                       |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `agents[]`        | [`Agent`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Agent) The list of Agents. |
| `next_page_token` | `string` A token identifying a page of results the server should return.                                                                                              |

## ListAiApplicationAgentsRequest

Message for requesting list of Agents under an AI Application.

| Fields       |                                                                                                                                                                        |
|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`     | `string` Required. Parent value (AI Application) for ListAiApplicationAgentsRequest. Format: `projects/{project}/locations/{location}/aiApplications/{ai_application}` |
| `page_size`  | `int32` Optional. Requested page size. Server may return fewer items than requested. If unspecified, server will pick an appropriate default.                          |
| `page_token` | `string` Optional. A token identifying a page of results the server should return.                                                                                     |

## ListAiApplicationAgentsResponse

Message for response to listing Agents under an AI Application.

| Fields            |                                                                                                                                                                       |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `agents[]`        | [`Agent`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Agent) The list of Agents. |
| `next_page_token` | `string` A token identifying a page of results the server should return.                                                                                              |

## ListAiApplicationEndpointsRequest

Message for requesting list of Endpoints under an AI Application.

| Fields       |                                                                                                                                                                           |
|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`     | `string` Required. Parent value (AI Application) for ListAiApplicationEndpointsRequest. Format: `projects/{project}/locations/{location}/aiApplications/{ai_application}` |
| `page_size`  | `int32` Optional. Requested page size. Server may return fewer items than requested. If unspecified, server will pick an appropriate default.                             |
| `page_token` | `string` Optional. A token identifying a page of results the server should return.                                                                                        |

## ListAiApplicationEndpointsResponse

Message for response to listing Endpoints under an AI Application.

| Fields            |                                                                                                                                                                                |
|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `endpoints[]`     | [`Endpoint`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Endpoint) The list of Endpoints. |
| `next_page_token` | `string` A token identifying a page of results the server should return.                                                                                                       |

## ListAiApplicationMcpServersRequest

Message for requesting list of McpServers under an AI Application.

| Fields       |                                                                                                                                                                            |
|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`     | `string` Required. Parent value (AI Application) for ListAiApplicationMcpServersRequest. Format: `projects/{project}/locations/{location}/aiApplications/{ai_application}` |
| `page_size`  | `int32` Optional. Requested page size. Server may return fewer items than requested. If unspecified, server will pick an appropriate default.                              |
| `page_token` | `string` Optional. A token identifying a page of results the server should return.                                                                                         |

## ListAiApplicationMcpServersResponse

Message for response to listing McpServers under an AI Application.

| Fields            |                                                                                                                                                                                   |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `mcp_servers[]`   | [`McpServer`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.McpServer) The list of McpServers. |
| `next_page_token` | `string` A token identifying a page of results the server should return.                                                                                                          |

## ListAiApplicationsRequest

Message for requesting a list of AiApplications.

| Fields       |                                                                                                                                               |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`     | `string` Required. Parent project and location to query. Format: `projects/{project}/locations/{location}`                                    |
| `page_size`  | `int32` Optional. Requested page size. Server may return fewer items than requested. If unspecified, server will pick an appropriate default. |
| `page_token` | `string` Optional. A token identifying a page of results the server should return.                                                            |
| `filter`     | `string` Optional. Filtering results.                                                                                                         |
| `order_by`   | `string` Optional. Hint for how to order the results.                                                                                         |

## ListAiApplicationsResponse

Message for response to listing AiApplications.

| Fields              |                                                                                                                                                                                               |
|---------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ai_applications[]` | [`AiApplication`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.AiApplication) The list of AiApplications. |
| `next_page_token`   | `string` A token identifying a page of results the server should return.                                                                                                                      |
| `unreachable[]`     | `string` Unordered list. Locations that could not be reached.                                                                                                                                 |

## ListBindingsRequest

Message for requesting a list of Bindings.

| Fields       |                                                                                                                                                                              |
|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`     | `string` Required. The project and location to list bindings in. Expected format: `projects/{project}/locations/{location}` .                                                |
| `page_size`  | `int32` Optional. Requested page size. Server may return fewer items than requested. Page size is 500 if unspecified and is capped at `500` even if a larger value is given. |
| `page_token` | `string` Optional. A token identifying a page of results the server should return.                                                                                           |
| `filter`     | `string` Optional. A query string used to filter the list of bindings returned. The filter expression must follow AIP-160 syntax.                                            |
| `order_by`   | `string` Optional. Hint for how to order the results                                                                                                                         |

## ListBindingsResponse

Message for response to listing Bindings

| Fields            |                                                                                                                                                                                                                                                                                                                                                      |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `bindings[]`      | [`Binding`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Binding) The list of Binding resources matching the parent and filter criteria in the request. Each Binding resource follows the format: `projects/{project}/locations/{location}/bindings/{binding}` . |
| `next_page_token` | `string` A token identifying a page of results the server should return. Used in `page_token` .                                                                                                                                                                                                                                                      |

## ListEndpointsRequest

Message for requesting list of Endpoints

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>parent</code></td>
<td><p><code>string</code></p>
<p>Required. The project and location to list endpoints in. Expected format: <code>projects/{project}/locations/{location}</code> .</p></td>
</tr>
<tr class="even">
<td><code>page_size</code></td>
<td><p><code>int32</code></p>
<p>Optional. Requested page size. Server may return fewer items than requested. If unspecified, server will pick an appropriate default.</p></td>
</tr>
<tr class="odd">
<td><code>page_token</code></td>
<td><p><code>string</code></p>
<p>Optional. A token identifying a page of results the server should return.</p></td>
</tr>
<tr class="even">
<td><code>filter</code></td>
<td><p><code>string</code></p>
<p>Optional. A query string used to filter the list of endpoints returned. The filter expression must follow AIP-160 syntax.</p>
<p>Filtering is supported on the <code>name</code> , <code>display_name</code> , <code>description</code> , <code>version</code> , and <code>interfaces</code> fields.</p>
<p>Some examples:</p>
<ul>
<li><code>name = "projects/p1/locations/l1/endpoints/e1"</code></li>
<li><code>display_name = "my-endpoint"</code></li>
<li><code>description = "my-endpoint-description"</code></li>
<li><code>version = "v1"</code></li>
<li><code>interfaces.transport = "HTTP_JSON"</code></li>
</ul></td>
</tr>
</tbody>
</table>

## ListEndpointsResponse

Message for response to listing Endpoints

| Fields            |                                                                                                                                                                                                                                                                                                                                                            |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `endpoints[]`     | [`Endpoint`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Endpoint) The list of Endpoint resources matching the parent and filter criteria in the request. Each Endpoint resource follows the format: `projects/{project}/locations/{location}/endpoints/{endpoint}` . |
| `next_page_token` | `string` A token identifying a page of results the server should return. Used in `page_token` .                                                                                                                                                                                                                                                            |

## ListFindingsRequest

Message for requesting list of Findings.

| Fields       |                                                                                                                                               |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`     | `string` Required. Parent value for ListFindingsRequest. Format: `projects/{project}/locations/{location}` .                                  |
| `page_size`  | `int32` Optional. Requested page size. Server may return fewer items than requested. If unspecified, server will pick an appropriate default. |
| `page_token` | `string` Optional. A token identifying a page of results the server should return.                                                            |
| `filter`     | `string` Optional. Filtering results                                                                                                          |
| `order_by`   | `string` Optional. Hint for how to order the results                                                                                          |

## ListFindingsResponse

Message for response to listing Findings.

| Fields            |                                                                                                                                                                             |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `findings[]`      | [`Finding`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Finding) The list of Findings. |
| `next_page_token` | `string` A token identifying a page of results the server should return.                                                                                                    |

## ListMcpServersRequest

Message for requesting list of McpServers

| Fields       |                                                                                                                                               |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| `parent`     | `string` Required. Parent value for ListMcpServersRequest. Format: `projects/{project}/locations/{location}` .                                |
| `page_size`  | `int32` Optional. Requested page size. Server may return fewer items than requested. If unspecified, server will pick an appropriate default. |
| `page_token` | `string` Optional. A token identifying a page of results the server should return.                                                            |
| `filter`     | `string` Optional. Filtering results                                                                                                          |
| `order_by`   | `string` Optional. Hint for how to order the results                                                                                          |

## ListMcpServersResponse

Message for response to listing McpServers

| Fields            |                                                                                                                                                                                   |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `mcp_servers[]`   | [`McpServer`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.McpServer) The list of McpServers. |
| `next_page_token` | `string` A token identifying a page of results the server should return.                                                                                                          |

## ListPublishersRequest

Requesting a list of Publishers.

| Fields       |                                                                                                |
|--------------|------------------------------------------------------------------------------------------------|
| `parent`     | `string` Required. Parent location to query. Format: `projects/{project}/locations/{location}` |
| `page_size`  | `int32` Optional. Page limit size.                                                             |
| `page_token` | `string` Optional. Page offset token.                                                          |

## ListPublishersResponse

Response listing Publishers.

| Fields            |                                                                                                                                                                                            |
|-------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `publishers[]`    | [`Publisher`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Publisher) The returned list of Publishers. |
| `next_page_token` | `string` Page offset continuation token.                                                                                                                                                   |

## ListServicesRequest

Message for requesting list of Services

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>parent</code></td>
<td><p><code>string</code></p>
<p>Required. The project and location to list services in. Expected format: <code>projects/{project}/locations/{location}</code> .</p></td>
</tr>
<tr class="even">
<td><code>page_size</code></td>
<td><p><code>int32</code></p>
<p>Optional. Requested page size. Server may return fewer items than requested. If unspecified, server will pick an appropriate default.</p></td>
</tr>
<tr class="odd">
<td><code>page_token</code></td>
<td><p><code>string</code></p>
<p>Optional. A token identifying a page of results the server should return.</p></td>
</tr>
<tr class="even">
<td><code>filter</code></td>
<td><p><code>string</code></p>
<p>Optional. A query string used to filter the list of services returned. The filter expression must follow AIP-160 syntax.</p>
<p>Filtering is supported on the <code>name</code> , <code>display_name</code> , <code>description</code> , and <code>labels</code> fields.</p>
<p>Some examples:</p>
<ul>
<li><code>name = "projects/p1/locations/l1/services/s1"</code></li>
<li><code>display_name = "my-service"</code></li>
<li><code>description : "myservice description"</code></li>
<li><code>labels.env = "prod"</code></li>
</ul></td>
</tr>
</tbody>
</table>

## ListServicesResponse

Message for response to listing Services

| Fields            |                                                                                                                                                                                                                                                                                                                                                      |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `services[]`      | [`Service`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Service) The list of Service resources matching the parent and filter criteria in the request. Each Service resource follows the format: `projects/{project}/locations/{location}/services/{service}` . |
| `next_page_token` | `string` A token identifying a page of results the server should return. Used in `page_token` .                                                                                                                                                                                                                                                      |

## ListSkillRevisionsRequest

Requesting a list of Revisions under a Skill.

| Fields       |                                                            |
|--------------|------------------------------------------------------------|
| `parent`     | `string` Required. Parent logical container name to query. |
| `page_size`  | `int32` Optional. Page limit size.                         |
| `page_token` | `string` Optional. Page offset token.                      |

## ListSkillRevisionsResponse

Response listing Revisions.

| Fields              |                                                 |
|---------------------|-------------------------------------------------|
| `skill_revisions[]` | `SkillRevision` Returned version snapshot list. |
| `next_page_token`   | `string` Page offset continuation token.        |

## ListSkillsRequest

Requesting a list of Skills inside a location.

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>parent</code></td>
<td><p><code>string</code></p>
<p>Required. Parent value for ListSkillsRequest</p></td>
</tr>
<tr class="even">
<td><code>page_size</code></td>
<td><p><code>int32</code></p>
<p>Optional. Requested page size. Server may return fewer items than requested. If unspecified, server will pick an appropriate default.</p></td>
</tr>
<tr class="odd">
<td><code>page_token</code></td>
<td><p><code>string</code></p>
<p>Optional. A token identifying a page of results the server should return.</p></td>
</tr>
<tr class="even">
<td><code>filter</code></td>
<td><p><code>string</code></p>
<p>Optional. Use this field to specify filter criteria on list results. Filter expressions can be used to restrict results based upon filterable fields, where equality operators can be used. See <a href="https://docs.cloud.google.com/agent-registry/search-agents-and-tools">instructions</a> for more details.</p>
<p>Allowed operators: <code>=</code> , <code>&lt;</code> , <code>&gt;</code> , <code>NOT</code> , <code>AND</code> , <code>OR</code> , and <code>()</code> .</p>
<table>
<thead>
<tr class="header">
<th>Field</th>
<th><code>=</code></th>
<th><code>&lt;</code> , <code>&gt;</code></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>state</td>
<td>Yes</td>
<td>No</td>
</tr>
<tr class="even">
<td>targetState</td>
<td>Yes</td>
<td>No</td>
</tr>
<tr class="odd">
<td>createTime</td>
<td>Yes</td>
<td>Yes</td>
</tr>
<tr class="even">
<td>updateTime</td>
<td>Yes</td>
<td>Yes</td>
</tr>
</tbody>
</table>
<p>Examples:</p>
<ul>
<li><code>state=ACTIVE</code> to restrict results to skills in the <code>ACTIVE</code> state.</li>
</ul></td>
</tr>
<tr class="odd">
<td><code>order_by</code></td>
<td><p><code>string</code></p>
<p>Optional. Hint for how to order the results</p></td>
</tr>
</tbody>
</table>

## ListSkillsResponse

Response structure listing logical Skills.

| Fields            |                                                |
|-------------------|------------------------------------------------|
| `skills[]`        | `Skill` Returned container list.               |
| `next_page_token` | `string` Page continuation continuation token. |
| `unreachable[]`   | `string` Unreachable locations or failures.    |

## McpServer

Represents an MCP (Model Context Protocol) Server.

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>name</code></td>
<td><p><code>string</code></p>
<p>Identifier. The resource name of the MCP Server. Format: <code>projects/{project}/locations/{location}/mcpServers/{mcp_server}</code> .</p></td>
</tr>
<tr class="even">
<td><code>mcp_server_id</code></td>
<td><p><code>string</code></p>
<p>Output only. A stable, globally unique identifier for MCP Servers.</p></td>
</tr>
<tr class="odd">
<td><code>display_name</code></td>
<td><p><code>string</code></p>
<p>Output only. The display name of the MCP Server.</p></td>
</tr>
<tr class="even">
<td><code>description</code></td>
<td><p><code>string</code></p>
<p>Output only. The description of the MCP Server.</p></td>
</tr>
<tr class="odd">
<td><code>interfaces[]</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Interface"><code>Interface</code></a></p>
<p>Output only. The connection details for the MCP Server.</p></td>
</tr>
<tr class="even">
<td><code>tools[]</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.McpServer.Tool"><code>Tool</code></a></p>
<p>Output only. Tools provided by the MCP Server.</p></td>
</tr>
<tr class="odd">
<td><code>create_time</code></td>
<td><p><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a></p>
<p>Output only. Create time.</p></td>
</tr>
<tr class="even">
<td><code>update_time</code></td>
<td><p><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a></p>
<p>Output only. Update time.</p></td>
</tr>
<tr class="odd">
<td><code>attributes</code></td>
<td><p><code>map&lt;string, </code><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#struct"><code>Struct</code></a><code> &gt;</code></p>
<p>Output only. Attributes of the MCP Server. Valid values:</p>
<ul>
<li><code>agentregistry.googleapis.com/system/RuntimeIdentity</code> : {"principal": "principal://..."} - the runtime identity associated with the MCP Server.</li>
<li><code>agentregistry.googleapis.com/system/RuntimeReference</code> : {"uri": "//..."}</li>
<li>the URI of the underlying resource hosting the MCP Server, for example, the GKE Deployment.</li>
</ul></td>
</tr>
</tbody>
</table>

## Tool

Represents a single tool provided by an MCP Server.

| Fields        |                                                                                                                                                                                                                                 |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`        | `string` Output only. Human-readable name of the tool.                                                                                                                                                                          |
| `description` | `string` Output only. Description of what the tool does.                                                                                                                                                                        |
| `annotations` | [`Annotations`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.McpServer.Tool.Annotations) Output only. Annotations associated with the tool. |
| `meta`        | [`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct) Output only. Protocol-level tool metadata conforming to MCP \_meta specification. Output only.                                                      |

## Annotations

Annotations describing the characteristics and behavior of a tool or operation.

| Fields             |                                                                                                                                                                                                                                                               |
|--------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `title`            | `string` Output only. A human-readable title for the tool.                                                                                                                                                                                                    |
| `destructive_hint` | `bool` Output only. If true, the tool may perform destructive updates to its environment. If false, the tool performs only additive updates. NOTE: This property is meaningful only when `read_only_hint == false` Default: true                              |
| `idempotent_hint`  | `bool` Output only. If true, calling the tool repeatedly with the same arguments will have no additional effect on its environment. NOTE: This property is meaningful only when `read_only_hint == false` Default: false                                      |
| `open_world_hint`  | `bool` Output only. If true, this tool may interact with an "open world" of external entities. If false, the tool's domain of interaction is closed. For example, the world of a web search tool is open, whereas that of a memory tool is not. Default: true |
| `read_only_hint`   | `bool` Output only. If true, the tool does not modify its environment. Default: false                                                                                                                                                                         |

## OperationMetadata

Represents the metadata of the long-running operation.

| Fields                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `create_time`            | [`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp) Output only. The time the operation was created.                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `end_time`               | [`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp) Output only. The time the operation finished running.                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `target`                 | `string` Output only. Server-defined resource path for the target of the operation.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `verb`                   | `string` Output only. Name of the verb executed by the operation.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `status_message`         | `string` Output only. Human-readable status of the operation, if any.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `requested_cancellation` | `bool` Output only. Identifies whether the user has requested cancellation of the operation. Operations that have been cancelled successfully have [`google.longrunning.Operation.error`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.longrunning#google.longrunning.Operation.FIELDS.google.rpc.Status.google.longrunning.Operation.error) value with a [`google.rpc.Status.code`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.rpc#google.rpc.Status.FIELDS.int32.google.rpc.Status.code) of `1` , corresponding to `Code.CANCELLED` . |
| `api_version`            | `string` Output only. API version used to start the operation.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

## Publisher

Represents a verified Publisher of Skills. Prepopulated publishers include `publishers/cloud.google.com` and `publishers/workspace.google.com` .

| Fields              |                                                                                                                                                                                                                                             |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`              | `string` Identifier. Resource name of the publisher. Format: `projects/{project}/locations/{location}/publishers/{publisher}`                                                                                                               |
| `verified_prefix`   | `string` Required. The verified prefix (e.g. "snowflake-", "google-") associated with this publisher. The system uses this prefix to enforce name-squatting rules during Skill registration. Must be globally unique across all publishers. |
| `display_name`      | `string` Optional. Human readable display name of the publisher.                                                                                                                                                                            |
| `publisher_tier`    | [`PublisherTier`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Publisher.PublisherTier) Output only. The curation tier of the publisher.                |
| `documentation_uri` | `string` Optional. URI pointing to official publisher documentation.                                                                                                                                                                        |
| `support_uri`       | `string` Optional. URI pointing to the support portal or email.                                                                                                                                                                             |

## PublisherTier

Curation tier representing the publisher's level of verification.

| Enums                        |                                                              |
|------------------------------|--------------------------------------------------------------|
| `PUBLISHER_TIER_UNSPECIFIED` | Default value. Unspecified.                                  |
| `FIRST_PARTY`                | First-party Google-curated and verified global publishers.   |
| `THIRD_PARTY`                | Third-party verified enterprise partner publishers.          |
| `PRIVATE`                    | Private publishers within the developer's workspace/project. |

## ScanningConfig

Configuration for scanning of the skill.

| Fields   |                                                                                                                                                                                                            |
|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `policy` | [`Policy`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.ScanningConfig.Policy) Optional. The security scanning policy. |

## Policy

Defines the policy for security scanning.

This enum is not frozen; new values may be added in the future.

| Enums                 |                                                                                     |
|-----------------------|-------------------------------------------------------------------------------------|
| `POLICY_UNSPECIFIED`  | Default value. Inherits system default (ENABLED_BLOCKING).                          |
| `DISABLED`            | Bypasses scanning.                                                                  |
| `ENABLED_BLOCKING`    | Scans the skill package and blocks download if security or safety issues are found. |
| `ENABLED_NONBLOCKING` | Scans the skill package in audit mode without blocking downloads.                   |

## SearchAgentsRequest

Message for searching Agents

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>parent</code></td>
<td><p><code>string</code></p>
<p>Required. Parent value for SearchAgentsRequest. Format: <code>projects/{project}/locations/{location}</code> .</p></td>
</tr>
<tr class="even">
<td><code>search_string</code></td>
<td><p><code>string</code></p>
<p>Optional. Search criteria used to select the Agents to return. If no search criteria is specified then all accessible Agents will be returned.</p>
<p>Search expressions can be used to restrict results based upon searchable fields, where the operators can be used along with the suffix wildcard symbol <code>*</code> . See <a href="https://docs.cloud.google.com/agent-registry/search-agents-and-tools">instructions</a> for more details.</p>
<p>Allowed operators: <code>=</code> , <code>:</code> , <code>NOT</code> , <code>AND</code> , <code>OR</code> , and <code>()</code> .</p>
<p>Searchable fields:</p>
<table>
<thead>
<tr class="header">
<th>Field</th>
<th><code>=</code></th>
<th><code>:</code></th>
<th><code>*</code></th>
<th>Keyword Search</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>agentId</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Included</td>
</tr>
<tr class="even">
<td>name</td>
<td>No</td>
<td>Yes</td>
<td>Yes</td>
<td>Included</td>
</tr>
<tr class="odd">
<td>displayName</td>
<td>No</td>
<td>Yes</td>
<td>Yes</td>
<td>Included</td>
</tr>
<tr class="even">
<td>description</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Included</td>
</tr>
<tr class="odd">
<td>skills</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Included</td>
</tr>
<tr class="even">
<td>skills.id</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Included</td>
</tr>
<tr class="odd">
<td>skills.name</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Included</td>
</tr>
<tr class="even">
<td>skills.description</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Included</td>
</tr>
<tr class="odd">
<td>skills.tags</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Included</td>
</tr>
<tr class="even">
<td>skills.examples</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Included</td>
</tr>
</tbody>
</table>
<p>Examples:</p>
<ul>
<li><code>agentId="urn:agent:projects-123:projects:123:locations:us-central1:aiplatform:reasoningEngines:1234"</code> to find the agent with the specified agent ID.</li>
<li><code>name:important</code> to find agents whose name contains <code>important</code> as a word.</li>
<li><code>displayName:works*</code> to find agents whose display name contains words that start with <code>works</code> .</li>
<li><code>skills.tags:test</code> to find agents whose skills tags contain <code>test</code> .</li>
<li><code>planner OR booking</code> to find agents whose metadata contains the words <code>planner</code> or <code>booking</code> .</li>
</ul></td>
</tr>
<tr class="odd">
<td><code>page_size</code></td>
<td><p><code>int32</code></p>
<p>Optional. The maximum number of search results to return per page. The page size is capped at <code>100</code> , even if a larger value is specified. A negative value will result in an <code>INVALID_ARGUMENT</code> error. If unspecified or set to <code>0</code> , a default value of <code>20</code> will be used. The server may return fewer results than requested.</p></td>
</tr>
<tr class="even">
<td><code>page_token</code></td>
<td><p><code>string</code></p>
<p>Optional. If present, retrieve the next batch of results from the preceding call to this method. <code>page_token</code> must be the value of <code>next_page_token</code> from the previous response. The values of all other method parameters, must be identical to those in the previous call.</p></td>
</tr>
</tbody>
</table>

## SearchAgentsResponse

Message for response to searching Agents

| Fields            |                                                                                                                                                                                                                             |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `agents[]`        | [`Agent`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Agent) A list of Agents that match the `search_string` .                         |
| `next_page_token` | `string` If there are more results than those appearing in this response, then `next_page_token` is included. To get the next set of results, call this method again using the value of `next_page_token` as `page_token` . |

## SearchMcpServersRequest

Message for searching MCP Servers

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>parent</code></td>
<td><p><code>string</code></p>
<p>Required. Parent value for SearchMcpServersRequest. Format: <code>projects/{project}/locations/{location}</code> .</p></td>
</tr>
<tr class="even">
<td><code>search_string</code></td>
<td><p><code>string</code></p>
<p>Optional. Search criteria used to select the MCP Servers to return. If no search criteria is specified then all accessible MCP Servers will be returned.</p>
<p>Search expressions can be used to restrict results based upon searchable fields, where the operators can be used along with the suffix wildcard symbol <code>*</code> . See <a href="https://docs.cloud.google.com/agent-registry/search-agents-and-tools">instructions</a> for more details.</p>
<p>Allowed operators: <code>=</code> , <code>:</code> , <code>NOT</code> , <code>AND</code> , <code>OR</code> , and <code>()</code> .</p>
<p>Searchable fields:</p>
<table>
<thead>
<tr class="header">
<th>Field</th>
<th><code>=</code></th>
<th><code>:</code></th>
<th><code>*</code></th>
<th>Keyword Search</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>mcpServerId</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Included</td>
</tr>
<tr class="even">
<td>name</td>
<td>No</td>
<td>Yes</td>
<td>Yes</td>
<td>Included</td>
</tr>
<tr class="odd">
<td>displayName</td>
<td>No</td>
<td>Yes</td>
<td>Yes</td>
<td>Included</td>
</tr>
</tbody>
</table>
<p>Examples:</p>
<ul>
<li><code>mcpServerId="urn:mcp:projects-123:projects:123:locations:us-central1:agentregistry:services:service-id"</code> to find the MCP Server with the specified MCP Server ID.</li>
<li><code>name:important</code> to find MCP Servers whose name contains <code>important</code> as a word.</li>
<li><code>displayName:works*</code> to find MCP Servers whose display name contains words that start with <code>works</code> .</li>
<li><code>planner OR booking</code> to find MCP Servers whose metadata contains the words <code>planner</code> or <code>booking</code> .</li>
<li><code>mcpServerId:service-id AND (displayName:planner OR displayName:booking)</code> to find MCP Servers whose MCP Server ID contains <code>service-id</code> and whose display name contains <code>planner</code> or <code>booking</code> .</li>
</ul></td>
</tr>
<tr class="odd">
<td><code>page_size</code></td>
<td><p><code>int32</code></p>
<p>Optional. The maximum number of search results to return per page. The page size is capped at <code>100</code> , even if a larger value is specified. A negative value will result in an <code>INVALID_ARGUMENT</code> error. If unspecified or set to <code>0</code> , a default value of <code>20</code> will be used. The server may return fewer results than requested.</p></td>
</tr>
<tr class="even">
<td><code>page_token</code></td>
<td><p><code>string</code></p>
<p>Optional. If present, retrieve the next batch of results from the preceding call to this method. <code>page_token</code> must be the value of <code>next_page_token</code> from the previous response. The values of all other method parameters, must be identical to those in the previous call.</p></td>
</tr>
</tbody>
</table>

## SearchMcpServersResponse

Message for response to searching MCP Servers

| Fields            |                                                                                                                                                                                                                             |
|-------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `mcp_servers[]`   | [`McpServer`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.McpServer) A list of McpServers that match the `search_string` .             |
| `next_page_token` | `string` If there are more results than those appearing in this response, then `next_page_token` is included. To get the next set of results, call this method again using the value of `next_page_token` as `page_token` . |

## SearchSkillsRequest

Requesting a deep search of Skills.

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>parent</code></td>
<td><p><code>string</code></p>
<p>Required. Parent value for SearchSkillsRequest. Format: <code>projects/{project}/locations/{location}</code> .</p></td>
</tr>
<tr class="even">
<td><code>search_type</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SearchType"><code>SearchType</code></a></p>
<p>Optional. The type of search.</p></td>
</tr>
<tr class="odd">
<td><code>search_string</code></td>
<td><p><code>string</code></p>
<p>Optional. Search criteria used to select the Skills to return. If no search criteria is specified then all accessible Skills will be returned.</p>
<p>Search expressions can be used to restrict results based upon searchable fields, where the operators can be used along with the suffix wildcard symbol <code>*</code> . See <a href="https://docs.cloud.google.com/agent-registry/search-agents-and-tools">instructions</a> for more details.</p>
<p>Allowed operators: <code>=</code> , <code>:</code> , <code>NOT</code> , <code>AND</code> , <code>OR</code> , and <code>()</code> .</p>
<p>Searchable fields:</p>
<table>
<thead>
<tr class="header">
<th>Field</th>
<th><code>=</code></th>
<th><code>:</code></th>
<th><code>*</code></th>
<th>Keyword Search</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>skillId</td>
<td>Yes</td>
<td>Yes</td>
<td>Yes</td>
<td>Included</td>
</tr>
<tr class="even">
<td>name</td>
<td>No</td>
<td>Yes</td>
<td>Yes</td>
<td>Included</td>
</tr>
<tr class="odd">
<td>displayName</td>
<td>No</td>
<td>Yes</td>
<td>Yes</td>
<td>Included</td>
</tr>
<tr class="even">
<td>description</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Included</td>
</tr>
<tr class="odd">
<td>frontmatter.name</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Included</td>
</tr>
<tr class="even">
<td>frontmatter.description</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Included</td>
</tr>
<tr class="odd">
<td>frontmatter.compatibility</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Included</td>
</tr>
<tr class="even">
<td>frontmatter.license</td>
<td>No</td>
<td>Yes</td>
<td>No</td>
<td>Included</td>
</tr>
</tbody>
</table>
<p>Examples:</p>
<ul>
<li><code>skillId="urn:skill:projects-1234:locations:global:private-important-skill"</code> to find the skill with the specified skill ID.</li>
<li><code>name:important</code> to find skills whose name contains <code>important</code> as a word.</li>
<li><code>displayName:works*</code> to find skills whose display name contains words that start with <code>works</code> .</li>
</ul></td>
</tr>
<tr class="even">
<td><code>filter</code></td>
<td><p><code>string</code></p>
<p>Optional. Use this field to specify additional filter criteria on search results. Filter expressions can be used to restrict results based upon filterable fields, where equality operators can be used. See <a href="https://docs.cloud.google.com/agent-registry/search-agents-and-tools">instructions</a> for more details.</p>
<p>Allowed operators: <code>=</code> , <code>&lt;</code> , <code>&gt;</code> , <code>NOT</code> , <code>AND</code> , <code>OR</code> , and <code>()</code> .</p>
<table>
<thead>
<tr class="header">
<th>Field</th>
<th><code>=</code></th>
<th><code>&lt;</code> , <code>&gt;</code></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>state</td>
<td>Yes</td>
<td>No</td>
</tr>
<tr class="even">
<td>targetState</td>
<td>Yes</td>
<td>No</td>
</tr>
<tr class="odd">
<td>createTime</td>
<td>Yes</td>
<td>Yes</td>
</tr>
<tr class="even">
<td>updateTime</td>
<td>Yes</td>
<td>Yes</td>
</tr>
</tbody>
</table>
<p>Examples:</p>
<ul>
<li><code>state=ACTIVE</code> to restrict results to skills in the <code>ACTIVE</code> state.</li>
</ul></td>
</tr>
<tr class="odd">
<td><code>page_size</code></td>
<td><p><code>int32</code></p>
<p>Optional. The maximum number of search results to return per page. The page size is capped at <code>100</code> , even if a larger value is specified. A negative value will result in an <code>INVALID_ARGUMENT</code> error. If unspecified or set to <code>0</code> , a default value of <code>20</code> will be used. The server may return fewer results than requested.</p></td>
</tr>
<tr class="even">
<td><code>page_token</code></td>
<td><p><code>string</code></p>
<p>Optional. If present, retrieve the next batch of results from the preceding call to this method. <code>page_token</code> must be the value of <code>next_page_token</code> from the previous response. The values of all other method parameters, must be identical to those in the previous call.</p></td>
</tr>
</tbody>
</table>

## SearchSkillsResponse

Response listing searched Skills.

| Fields            |                                                |
|-------------------|------------------------------------------------|
| `skills[]`        | `Skill` Matched Skills list.                   |
| `next_page_token` | `string` Query page offset continuation token. |

## SearchType

The type of search to perform. Additional search types may be supported in the future.

| Enums                     |                                                                     |
|---------------------------|---------------------------------------------------------------------|
| `SEARCH_TYPE_UNSPECIFIED` | Invalid search type.                                                |
| `KEYWORD`                 | Search for a keyword across all searchable fields.                  |
| `SEMANTIC`                | Search based on the meaning and intent of a natural language query. |

## Service

Represents a user-defined Service.

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Fields</th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><code>name</code></td>
<td><p><code>string</code></p>
<p>Identifier. The resource name of the Service. Format: <code>projects/{project}/locations/{location}/services/{service}</code> .</p></td>
</tr>
<tr class="even">
<td><code>display_name</code></td>
<td><p><code>string</code></p>
<p>Optional. User-defined display name for the Service. Can have a maximum length of <code>63</code> characters.</p></td>
</tr>
<tr class="odd">
<td><code>description</code></td>
<td><p><code>string</code></p>
<p>Optional. User-defined description of an Service. Can have a maximum length of <code>2048</code> characters.</p></td>
</tr>
<tr class="even">
<td><code>interfaces[]</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Interface"><code>Interface</code></a></p>
<p>Optional. The connection details for the Service.</p></td>
</tr>
<tr class="odd">
<td><code>registry_resource</code></td>
<td><p><code>string</code></p>
<p>Output only. The resource name of the resulting Agent, MCP Server, or Endpoint. Format:</p>
<ul>
<li><code>projects/{project}/locations/{location}/mcpServers/{mcp_server}</code></li>
<li><code>projects/{project}/locations/{location}/agents/{agent}</code></li>
<li><code>projects/{project}/locations/{location}/endpoints/{endpoint}</code></li>
</ul></td>
</tr>
<tr class="even">
<td><code>create_time</code></td>
<td><p><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a></p>
<p>Output only. Create time.</p></td>
</tr>
<tr class="odd">
<td><code>update_time</code></td>
<td><p><a href="https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp"><code>Timestamp</code></a></p>
<p>Output only. Update time.</p></td>
</tr>
<tr class="even">
<td>Union field <code>spec</code> . The spec of the service. At least one of the specs must be set. <code>spec</code> can be only one of the following:</td>
<td></td>
</tr>
<tr class="odd">
<td><code>agent_spec</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Service.AgentSpec"><code>AgentSpec</code></a></p>
<p>Optional. The spec of the Agent. When <code>agent_spec</code> is set, the type of the service is Agent.</p></td>
</tr>
<tr class="even">
<td><code>mcp_server_spec</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Service.McpServerSpec"><code>McpServerSpec</code></a></p>
<p>Optional. The spec of the MCP Server. When <code>mcp_server_spec</code> is set, the type of the service is MCP Server.</p></td>
</tr>
<tr class="odd">
<td><code>endpoint_spec</code></td>
<td><p><a href="https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Service.EndpointSpec"><code>EndpointSpec</code></a></p>
<p>Optional. The spec of the Endpoint. When <code>endpoint_spec</code> is set, the type of the service is Endpoint.</p></td>
</tr>
</tbody>
</table>

## AgentSpec

The spec of the agent.

| Fields    |                                                                                                                                                                                                                                                      |
|-----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type`    | [`Type`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Service.AgentSpec.Type) Required. Immutable. The type of the agent spec content.                           |
| `content` | [`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct) Optional. The content of the Agent spec in the JSON format. This payload is validated against the schema for the specified type. The content size is limited to `10KB` . |

## Type

The type of the agent spec.

| Enums              |                                                                                                         |
|--------------------|---------------------------------------------------------------------------------------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.                                                                                       |
| `NO_SPEC`          | There is no spec for the Agent. The `content` field must be empty.                                      |
| `A2A_AGENT_CARD`   | The content is an A2A Agent Card following the A2A specification. The `interfaces` field must be empty. |

## EndpointSpec

The spec of the endpoint.

| Fields    |                                                                                                                                                                                                                                  |
|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type`    | [`Type`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Service.EndpointSpec.Type) Required. Immutable. The type of the endpoint spec content. |
| `content` | [`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct) Optional. The content of the endpoint spec. Reserved for future use.                                                                                 |

## Type

The type of the endpoint spec. Additional values may be added in the future.

| Enums              |                                                                       |
|--------------------|-----------------------------------------------------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.                                                     |
| `NO_SPEC`          | There is no spec for the Endpoint. The `content` field must be empty. |

## McpServerSpec

The spec of the MCP Server.

| Fields    |                                                                                                                                                                                                                                        |
|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type`    | [`Type`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Service.McpServerSpec.Type) Required. Immutable. The type of the MCP Server spec content.    |
| `content` | [`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct) Optional. The content of the MCP Server spec. This payload is validated against the schema for the specified type. The content size is limited to `10KB` . |

## Type

The type of the MCP Server spec. Additional values may be added in the future.

| Enums              |                                                                                                                           |
|--------------------|---------------------------------------------------------------------------------------------------------------------------|
| `TYPE_UNSPECIFIED` | Unspecified type.                                                                                                         |
| `NO_SPEC`          | There is no spec for the MCP Server. The `content` field must be empty.                                                   |
| `TOOL_SPEC`        | The content is a MCP Tool Spec following the One MCP specification. The payload is the same as the `tools/list` response. |

## Severity

The severity of the finding.

| Enums                  |                                                                               |
|------------------------|-------------------------------------------------------------------------------|
| `SEVERITY_UNSPECIFIED` | This value is used for findings when a source doesn't write a severity value. |
| `SEVERITY_CRITICAL`    | Critical severity.                                                            |
| `SEVERITY_HIGH`        | High severity.                                                                |
| `SEVERITY_MEDIUM`      | Medium severity.                                                              |
| `SEVERITY_LOW`         | Low severity.                                                                 |

## State

System-managed state.

| Enums                  |                                                                    |
|------------------------|--------------------------------------------------------------------|
| `STATE_UNSPECIFIED`    | Default value. This value is unused.                               |
| `STATE_CREATING`       | The skill is being created. It is not served.                      |
| `STATE_DRAFT`          | The skill is in draft, or lacks a valid payload. It is not served. |
| `STATE_ACTIVE`         | The skill is active and is served.                                 |
| `STATE_DISABLED`       | The skill is disabled and is not served.                           |
| `STATE_DEPRECATED`     | The skill is deprecated. It is served, but emits warnings.         |
| `STATE_DECOMMISSIONED` | The skill is decommissioned and is not served.                     |
| `STATE_DELETING`       | The skill is being deleted. It is not served.                      |

## TargetState

User-configurable target state.

| Enums                         |                                                                      |
|-------------------------------|----------------------------------------------------------------------|
| `TARGET_STATE_UNSPECIFIED`    | Default value. This value is unused.                                 |
| `TARGET_STATE_DRAFT`          | The skill is in draft and cannot be served.                          |
| `TARGET_STATE_ACTIVE`         | The skill is active and can be served.                               |
| `TARGET_STATE_DISABLED`       | The skill is disabled and cannot be served.                          |
| `TARGET_STATE_DEPRECATED`     | The skill is deprecated. It can still be served, but emits warnings. |
| `TARGET_STATE_DECOMMISSIONED` | The skill is decommissioned and cannot be served.                    |

## Type

The structural type of the Skill.

| Enums              |                                                                         |
|--------------------|-------------------------------------------------------------------------|
| `TYPE_UNSPECIFIED` | Default value. This value is unused.                                    |
| `SIMPLE`           | A standard, leaf executable skill containing natural language and code. |

## SkillEncryptionSpec

Once the SkillEncryptionSpec is configured, new Skill payloads are protected using the provided customer-managed encryption key instead of a Google-managed encryption key.

SkillEncryptionSpec cannot be set if any Skills have already been created in the project and location.

| Fields            |                                                                                                                                                                                                                                                                                                                                                                                                                      |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`            | `string` Identifier. Resource name of the SkillEncryptionSpec. Format: `projects/{project}/locations/{location}/skillEncryptionSpec`                                                                                                                                                                                                                                                                                 |
| `crypto_key_name` | `string` Required. The Cloud KMS CryptoKey resource name used to protect Skill payloads in this project and location. This field can be set or updated only when no Skills exist in the target project and location. Once any Skill exists in the location, updating this field is rejected with `FAILED_PRECONDITION` . Format: `projects/{project}/locations/{location}/keyRings/{keyRing}/cryptoKeys/{cryptoKey}` |
| `create_time`     | [`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp) Output only. Creation timestamp.                                                                                                                                                                                                                                                                                                   |
| `update_time`     | [`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp) Output only. Most recent update timestamp.                                                                                                                                                                                                                                                                                         |

## ScanResult

Scan result of the skill revision.

| Fields          |                                                                                                                                                                                                                                       |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `scan_state`    | [`ScanState`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SkillRevision.ScanResult.ScanState) Output only. The state of the vulnerability check. |
| `scan_time`     | [`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp) Output only. The time when the scan was completed.                                                                                                  |
| `error_message` | `string` Output only. The error message if the scan failed.                                                                                                                                                                           |
| `findings[]`    | `string` Output only. The finding resource names for the skill revision.                                                                                                                                                              |

## ScanState

Represents the lifecycle state of the vulnerability scan.

| Enums                    |                                                                     |
|--------------------------|---------------------------------------------------------------------|
| `SCAN_STATE_UNSPECIFIED` | Should not be used.                                                 |
| `FAILED`                 | The underlying scanning system failed to execute the scan.          |
| `UNSUPPORTED_FORMAT`     | The uploaded artifact format is unsupported by the scanning system. |
| `SUCCEEDED`              | The scan has completed successfully.                                |
| `DISABLED`               | The scan was disabled.                                              |
| `RUNNING`                | The scan is running.                                                |

## State

System-managed computed state.

| Enums               |                                           |
|---------------------|-------------------------------------------|
| `STATE_UNSPECIFIED` | Default value. This value is unused.      |
| `CREATING`          | The revision is being created.            |
| `ACTIVE`            | The revision is active.                   |
| `FAILED`            | The revision failed to compile or ingest. |
| `DELETING`          | The revision is being deleted.            |

## UpdateBindingRequest

Message for updating a Binding

| Fields        |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `binding`     | [`Binding`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Binding) Required. The Binding resource that is being updated.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| `update_mask` | [`FieldMask`](https://protobuf.dev/reference/protobuf/google.protobuf/#field-mask) Optional. Field mask is used to specify the fields to be overwritten in the Binding resource by the update. The fields specified in the update_mask are relative to the resource, not the full request. A field will be overwritten if it is in the mask. If the user does not provide a mask then all fields present in the request will be overwritten.                                                                                                                                                                                                                                                                                                                                                |
| `request_id`  | `string` Optional. An optional request ID to identify requests. Specify a unique request ID so that if you must retry your request, the server will know to ignore the request if it has already been completed. The server will guarantee that for at least 60 minutes since the first request. For example, consider a situation where you make an initial request and the request times out. If you make the request again with the same request ID, the server can check if original operation with the same request ID was received, and if so, will ignore the second request. This prevents clients from accidentally creating duplicate commitments. The request ID must be a valid UUID with the exception that zero UUID is not supported (00000000-0000-0000-0000-000000000000). |

## UpdateServiceRequest

Message for updating a Service

| Fields        |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `update_mask` | [`FieldMask`](https://protobuf.dev/reference/protobuf/google.protobuf/#field-mask) Optional. Field mask is used to specify the fields to be overwritten in the Service resource by the update. The fields specified in the update_mask are relative to the resource, not the full request. A field will be overwritten if it is in the mask. If the user does not provide a mask then all fields present in the request will be overwritten.                                                                                                                                                                                                                                                                                                                                                |
| `service`     | [`Service`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.Service) Required. The Service resource that is being updated. Format: `projects/{project}/locations/{location}/services/{service}` .                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| `request_id`  | `string` Optional. An optional request ID to identify requests. Specify a unique request ID so that if you must retry your request, the server will know to ignore the request if it has already been completed. The server will guarantee that for at least 60 minutes since the first request. For example, consider a situation where you make an initial request and the request times out. If you make the request again with the same request ID, the server can check if original operation with the same request ID was received, and if so, will ignore the second request. This prevents clients from accidentally creating duplicate commitments. The request ID must be a valid UUID with the exception that zero UUID is not supported (00000000-0000-0000-0000-000000000000). |

## UpdateSkillEncryptionSpecRequest

Message for updating a SkillEncryptionSpec.

| Fields                  |                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `skill_encryption_spec` | [`SkillEncryptionSpec`](https://docs.cloud.google.com/agent-registry/reference/rpc/google.cloud.agentregistry.v1alpha#google.cloud.agentregistry.v1alpha.SkillEncryptionSpec) Required. The SkillEncryptionSpec to update.                                                                                                                                                                                                                               |
| `update_mask`           | [`FieldMask`](https://protobuf.dev/reference/protobuf/google.protobuf/#field-mask) Optional. Field mask is used to specify the fields to be overwritten in the SkillEncryptionSpec resource by the update. The fields specified in the update_mask are relative to the resource, not the full request. A field will be overwritten if it is in the mask. If the user does not provide a mask then all fields present in the request will be overwritten. |

## UpdateSkillRequest

Message requesting a metadata update of a Skill.

| Fields        |                                                                                                                                                   |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| `skill`       | `Skill` Required. Mutable Skill container config fields to write.                                                                                 |
| `update_mask` | [`FieldMask`](https://protobuf.dev/reference/protobuf/google.protobuf/#field-mask) Optional. Standard update target mask mapping relative fields. |
| `request_id`  | `string` Optional. Signed UUID request idempotency token.                                                                                         |
