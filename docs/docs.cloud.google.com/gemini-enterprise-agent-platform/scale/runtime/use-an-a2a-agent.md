---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-an-a2a-agent
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-an-a2a-agent
title: Use an Agent2Agent (A2A) agent
description: Operate Agent2Agent (A2A) agents on Agent Runtime on Gemini Enterprise Agent Platform. Send messages, manage tasks, and access agent capabilities using SDKs or HTTP.
data_source: docs.cloud.google.com
---

> **Preview**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

This page explains how to connect to a deployed Agent2Agent (A2A) agent on Agent Runtime, retrieve its `AgentCard` , send messages, and manage tasks using the Agent Platform SDK, the A2A Python SDK, or HTTP requests.

> **Note:** For the complete end-to-end walkthrough that covers defining an `AgentCard` and `AgentExecutor` , testing locally, [deploying to Agent Runtime](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#deploy-a2a-agent) with agent identity, [granting least-privilege Identity and Access Management (IAM) permissions](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#configure-a2a-access) , and [delegating tasks from an Agent Development Kit (ADK) orchestrator agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#orchestrator-delegation) in one place, see [Create, deploy, and use an Agent2Agent (A2A) agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent) .

## Before you begin

Before you invoke a deployed A2A agent, make sure that you have completed the following steps:

- [Create, deploy, and use an Agent2Agent (A2A) agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#deploy-a2a-agent) to define an `AgentCard` and `AgentExecutor` and deploy an instance of [`A2aAgent`](https://docs.cloud.google.com/python/docs/reference/agentplatform/latest/agentplatform.frameworks.A2aAgent) to Agent Runtime.
- [Grant least-privilege access for cross-agent delegation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#configure-a2a-access) to authorize the calling user, service account, or agent identity.
- [User authentication](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/setup#authentication) to authenticate as a user or service principal for querying the agent.
- [Import and initialize the SDK](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/setup#sdk-import) to initialize the client for getting a deployed runtime instance.

## Get an instance of an agent

To query an [`A2aAgent`](https://docs.cloud.google.com/python/docs/reference/agentplatform/latest/agentplatform.frameworks.A2aAgent) , you can use the `remote_agent` returned by [deploying a new instance](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#deploy-a2a-agent) or [get an existing instance](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/manage-deployed-agents#get) .

To connect to the [`A2aAgent`](https://docs.cloud.google.com/python/docs/reference/agentplatform/latest/agentplatform.frameworks.A2aAgent) that corresponds to a specific resource ID:

### Agent Platform SDK

```
import agentplatform
from agentplatform import types

PROJECT_ID = "PROJECT_ID"
LOCATION = "LOCATION"
RESOURCE_ID = "RESOURCE_ID"
RESOURCE_NAME = f"projects/{PROJECT_ID}/locations/{LOCATION}/reasoningEngines/{RESOURCE_ID}"

client = agentplatform.Client(
    project=PROJECT_ID,
    location=LOCATION,
    http_options={"api_version": "v1beta1"},
)

remote_agent = client.runtimes.get(name=RESOURCE_NAME)

print(remote_agent)
```

Replace the following values:

- `PROJECT_ID` : the Google Cloud [project ID](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/setup#project) under which you [create](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent) and [deploy](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/deploy-an-agent) agents.
- `LOCATION` : one of the [supported regions](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/agent-locations) .
- `RESOURCE_ID` : the ID of the deployed agent as a [`reasoningEngine` resource](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1/projects.locations.reasoningEngines) .

### A2A Python SDK

This method uses the official A2A Python SDK, which provides a client library for interacting with A2A-compliant agents. For more information, see the [A2A Python SDK documentation](https://a2a-protocol.org/latest/sdk/python/) .

First, install the SDK and HTTP client library:

```
pip install "google-cloud-agentplatform[a2a,adk]>=2.0.1" httpx
```

Then, retrieve the agent's extended card to create a client instance:

```
from google.auth import default
from google.auth.transport.requests import Request
from a2a.client import ClientConfig, ClientFactory
from a2a.types import GetExtendedAgentCardRequest
from a2a.utils.constants import TransportProtocol
import httpx

# Retrieve the extended AgentCard from the deployed runtime
agent_card = await remote_agent.on_get_extended_agent_card(
    request=GetExtendedAgentCardRequest()
)
a2a_url = f"https://{LOCATION}-aiplatform.googleapis.com/v1beta1/{remote_agent.api_resource.name}/a2a"
agent_card.supported_interfaces[0].url = a2a_url

# Fetch credentials for authentication for demo purpose. Use your own auth
credentials, _ = default(scopes=["https://www.googleapis.com/auth/cloud-platform"])
credentials.refresh(Request())

# Create the client by chaining the factory and config initialization.
factory = ClientFactory(
    ClientConfig(
        supported_protocol_bindings=[TransportProtocol.HTTP_JSON],
        use_client_preference=True,
        httpx_client=httpx.AsyncClient(
            headers={
                "Authorization": f"Bearer {credentials.token}",
                "Content-Type": "application/json",
            }
        ),
    )
)
a2a_client = factory.create(agent_card)
```

### HTTP (httpx)

The A2A protocol is built on standard HTTP endpoints. You can interact with these endpoints using any HTTP client.

Construct the A2A URL and define the request headers:

```
from google.auth import default
from google.auth.transport.requests import Request

a2a_url = f"https://{LOCATION}-aiplatform.googleapis.com/v1beta1/{remote_agent.api_resource.name}/a2a"

# Get an authentication token for demonstration purposes. Use your own authentication mechanism.
credentials, _ = default(scopes=["https://www.googleapis.com/auth/cloud-platform"])
credentials.refresh(Request())

headers = {
    "Authorization": f"Bearer {credentials.token}",
    "Content-Type": "application/json",
    "A2A-Version": "1.0",
}
```

When using the Agent Platform SDK, the `remote_agent` object corresponds to an [`AgentRuntime`](https://docs.cloud.google.com/python/docs/reference/agentplatform/latest/agentplatform.types.AgentRuntime) class that contains the following properties:

- [`remote_agent.api_resource`](https://docs.cloud.google.com/python/docs/reference/agentplatform/latest/agentplatform.types.ReasoningEngine) with information about the deployed agent. You can also call `remote_agent.operation_schemas()` to return the list of operations that the `remote_agent` supports. See [Supported operations](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-an-a2a-agent#supported-operations) for details.
- [`remote_agent.api_client`](https://docs.cloud.google.com/python/docs/reference/agentplatform/latest/agentplatform.runtimes.Runtimes) that allows for synchronous service interactions.
- [`remote_agent.async_api_client`](https://docs.cloud.google.com/python/docs/reference/agentplatform/latest/agentplatform.runtimes.AsyncRuntimes) that allows for asynchronous service interactions.

The rest of this section assumes that you have an `AgentRuntime` instance named `remote_agent` .

## Supported operations

An A2A agent hosted on Agent Runtime exposes a set of operations that correspond directly to the A2A protocol's API endpoints:

- [`on_message_send`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-an-a2a-agent#send_a_message) : Sends a new message to the agent to start a task.
- [`on_get_task`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-an-a2a-agent#get_a_task) : Retrieves the status and artifacts of an existing task.
- [`on_cancel_task`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-an-a2a-agent#cancel_a_task) : Cancels a running task.
- [`on_get_extended_agent_card`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-an-a2a-agent#retrieve_the_agent_card) : Retrieves the agent's extended `AgentCard` , capabilities, and skills.

## Retrieve the agent card

Agent Runtime mounts the primary `AgentCard` at `{a2a_url}/card` and `{a2a_url}/v1/card` and the extended card at `{a2a_url}/extendedAgentCard` , all protected by IAM on the Agent Runtime endpoint. To retrieve the agent card:

### Agent Platform SDK

```
from a2a.types import GetExtendedAgentCardRequest

response = await remote_agent.on_get_extended_agent_card(
    request=GetExtendedAgentCardRequest()
)
```

### A2A Python SDK

```
from a2a.types import GetExtendedAgentCardRequest

response = await a2a_client.get_extended_agent_card(
    GetExtendedAgentCardRequest()
)
```

### HTTP (httpx)

```
import httpx
import json

card_endpoint = f"{a2a_url}/card"
response = httpx.get(card_endpoint, headers=headers)
print(json.dumps(response.json(), indent=4))
```

## Send a message

To send a message:

### Agent Platform SDK

```
from a2a.types import Message, Part, SendMessageRequest

message = Message(
    message_id="remote-agent-message-id",
    role="ROLE_USER",
    parts=[Part(text="What is the exchange rate from USD to EUR today?")],
)

response = await remote_agent.on_message_send(
    request=SendMessageRequest(message=message)
)
```

You can override the timeout used for `on_message_send` by setting the `timeout` field of `HttpOptions` when creating `agentplatform.Client` .

### A2A Python SDK

```
from a2a.types import Message, Part, SendMessageRequest
import pprint

message = Message(
    message_id="remote-agent-message-id",
    role="ROLE_USER",
    parts=[Part(text="What's the currency rate of USD and EUR")],
)

response_iterator = a2a_client.send_message(
    SendMessageRequest(message=message)
)

async for chunk in response_iterator:
    pprint.pp(chunk)
```

### HTTP (httpx)

```
import httpx
import json

endpoint = f"{a2a_url}/message:send"

payload = {
    "message": {
        "messageId": "remote-agent-message-id",
        "role": "ROLE_USER",
        "parts": [{"text": "What is the exchange rate from USD to EUR today?"}],
    },
    "metadata": {"source": "python_script"},
}

response = httpx.post(endpoint, json=payload, headers=headers)
print(json.dumps(response.json(), indent=4))
```

## Get a task

To get a task and its status:

### Agent Platform SDK

```
from a2a.types import GetTaskRequest

response = await remote_agent.on_get_task(
    request=GetTaskRequest(id=task_id)
)
```

### A2A Python SDK

```
from a2a.types import GetTaskRequest

response = await a2a_client.get_task(GetTaskRequest(id=task_id))
```

### HTTP (httpx)

```
import httpx
import json

task_endpoint = f"{a2a_url}/tasks/{task_id}"
response = httpx.get(task_endpoint, headers=headers)
print(json.dumps(response.json(), indent=4))
```

## Cancel a task

To cancel a task:

### Agent Platform SDK

```
from a2a.types import CancelTaskRequest

response = await remote_agent.on_cancel_task(
    request=CancelTaskRequest(id=task_id)
)
```

### A2A Python SDK

```
from a2a.types import CancelTaskRequest

response = await a2a_client.cancel_task(CancelTaskRequest(id=task_id))
```

### HTTP (httpx)

```
import httpx
import json

task_endpoint = f"{a2a_url}/tasks/{task_id}:cancel"
response = httpx.post(task_endpoint, headers=headers)
print(json.dumps(response.json(), indent=4))
```

## Delegate tasks from an ADK orchestrator agent

To resolve a deployed A2A agent from Agent Registry into a `RemoteA2aAgent` sub-agent and delegate tasks from an ADK orchestrator `LlmAgent` , see [Delegate tasks from an ADK orchestrator agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#orchestrator-delegation) and [Grant least-privilege access for cross-agent delegation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#configure-a2a-access) .

## What's next

- [Create, deploy, and use an Agent2Agent (A2A) agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent)
- [Use an agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-an-agent)
- [Evaluate an agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/agent-evaluation)
- [Manage deployed agents](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/manage-deployed-agents)
- [Get support](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/agent-support)
