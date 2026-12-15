---
name: documents/docs.cloud.google.com/agent-registry/reference/libraries
uri: https://docs.cloud.google.com/agent-registry/reference/libraries
title: Client libraries and ADK
description: Learn how to interact with Agent Registry using the ADK and client libraries.
data_source: docs.cloud.google.com
---

To interact with Agent Registry programmatically, you can use Google Cloud client libraries or the Agent Development Kit (ADK). The Google Cloud [client libraries](https://docs.cloud.google.com/agent-registry/reference/libraries#client-libraries) let you manage and query Agent Registry resources by using standard Google Cloud APIs. The [ADK](https://docs.cloud.google.com/agent-registry/reference/libraries#adk) helps you build, evaluate, and deploy orchestrator agents.

## Client libraries

Google Cloud client libraries are the recommended way to call Agent Registry APIs programmatically. Client libraries use the latest features of Agent Registry, provide an idiomatic experience for your supported programming language, and automatically handle authentication, retry logic, and pagination.

Agent Registry provides client libraries for two APIs:

- **Agent Registry API ( `agentregistry.googleapis.com` )** : the control plane API that you use to register and govern writable resources, and to query discovery resources across a project, location, or management boundary. For more information, see the [Agent Registry API REST reference](https://docs.cloud.google.com/agent-registry/reference/rest) and [Agent Registry API RPC reference](https://docs.cloud.google.com/agent-registry/reference/rpc) .
- **Agent Registry Endpoint API ( `agentregistryendpoint.googleapis.com` )** : the localized data plane API for runtime lookups. Orchestrator agents and client applications call this API to list active agents, and to get or list active MCP servers and endpoints. For more information, see the [Agent Registry Endpoint API REST reference](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rest) and [Agent Registry Endpoint API RPC reference](https://docs.cloud.google.com/agent-registry/reference/agentregistryendpoint/rpc) .

For more information about how these APIs serve Agent Registry resources, see [Control plane and data plane APIs](https://docs.cloud.google.com/agent-registry/data-model#control-data-plane-apis) .

Agent Registry provides client libraries in the following languages:

- [C#](https://docs.cloud.google.com/dotnet/docs/reference)
- [Go](https://docs.cloud.google.com/go/docs/reference)
- [Java](https://docs.cloud.google.com/java/docs/reference)
- [Node.js](https://docs.cloud.google.com/nodejs/docs/reference)
- [PHP](https://docs.cloud.google.com/php/docs/reference)
- [Python](https://docs.cloud.google.com/python/docs/reference)
- [Ruby](https://docs.cloud.google.com/ruby/docs/reference)
- [Rust](https://docs.rs/google-cloud-agentregistry-v1/latest) (Agent Registry API only)

Google Cloud client libraries fully support [VPC Service Controls](https://docs.cloud.google.com/vpc-service-controls/docs/overview) , providing secure data perimeters for your API interactions. To route client library requests through a regional or multi-regional API endpoint, see [Regional and multi-regional API endpoints](https://docs.cloud.google.com/agent-registry/regional-endpoints#client-libraries) .

## ADK

The ADK is an open-source Python framework for building, evaluating, and deploying AI agents.

The ADK provides abstractions for Agent Registry, automatically resolves connection details, and handles authentication to produce ADK components that are ready to use. By using the ADK, your orchestrator agents can dynamically resolve endpoints, discover [A2A skills](https://docs.cloud.google.com/agent-registry/skills-architecture#standalone-vs-a2a) , and retrieve MCP tools managed within Agent Registry.

### Install the ADK

Install or upgrade to the latest version of the ADK with the A2A, Agent Identity, and MCP dependencies:

### pip

```bash
pip install --upgrade "google-adk[a2a,agent-identity,mcp]"
```

### uv

```bash
uv add "google-adk[a2a,agent-identity,mcp]"
```

You must upgrade to at least `google-adk>=1.29.0` .

### Python API reference

Review the Python API reference documentation for the ADK:

- [ADK Python API reference](https://google.github.io/adk-docs/api-reference/python/)
- [The GitHub `/google/adk-python` repository](https://github.com/google/adk-python)

### Use the ADK with Agent Registry

You can use the `AgentRegistry` client provided in the ADK to perform lookups and manage your resources from your Python code.

The ADK `AgentRegistry` client connects only to the global Agent Registry API endpoint. If you need to route requests through a [regional or multi-regional API endpoint](https://docs.cloud.google.com/agent-registry/regional-endpoints#client-libraries) , use the Google Cloud client libraries instead.

The following example demonstrates how to initialize the ADK `AgentRegistry` client, discover agents, and dynamically instantiate an MCP toolset directly from the registry:

```python
from typing import Any

from google.adk.agents.remote_a2a_agent import RemoteA2aAgent
from google.adk.integrations.agent_registry import AgentRegistry
from google.adk.tools.mcp_tool.mcp_toolset import McpToolset


# agent_name and mcp_server_name accept short ("agents/AGENT_ID",
# "mcpServers/SERVER_ID") or full resource name format.
def discover_agents_and_toolsets(
    project_id: str = "PROJECT_ID",
    location: str = "global",
    agent_name: str = "agents/AGENT_ID",
    mcp_server_name: str = "mcpServers/SERVER_ID",
    filter_str: str = 'skills.tags:"translation"',
) -> tuple[dict[str, Any], RemoteA2aAgent, McpToolset]:
    """Discovers agents by skill tag and fetches a remote agent and MCP toolset."""
    registry = AgentRegistry(
        project_id=project_id,
        location=location,
    )

    # Discover agents by a required A2A skill, for example, translation
    translator_agents = registry.list_agents(filter_str=filter_str)

    # Connect to a remote A2A agent using its resource name
    summarizer_agent = registry.get_remote_a2a_agent(agent_name=agent_name)

    # Retrieve an MCP toolset using its resource name
    bq_toolset = registry.get_mcp_toolset(mcp_server_name=mcp_server_name)
    return translator_agents, summarizer_agent, bq_toolset
```

Replace the following:

- `PROJECT_ID` : the project ID of your [governance project](https://docs.cloud.google.com/agent-registry/overview#governance-project) for single-project setups. If you configured a [management boundary](https://docs.cloud.google.com/agent-registry/boundaries-and-topology) , specify the ID of your [management project](https://docs.cloud.google.com/agent-registry/boundaries-and-topology#management-project) for boundary-wide usage, or specify a member project ID for single-project operations.
- `AGENT_ID` : your agent ID, for example, `agentregistry-1234-abcd` .
- `SERVER_ID` : the MCP server ID, for example, `agentregistry-5678-efgh` .

For detailed task-based instructions on how to use the ADK to build dynamic agent workflows, see [Integrate Agent Registry with ADK](https://docs.cloud.google.com/agent-registry/resolve-endpoints-and-build-orchestrators) .
