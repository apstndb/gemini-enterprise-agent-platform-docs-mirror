---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent
title: Create, deploy, and use an Agent2Agent (A2A) agent
description: Learn how to build, test, deploy, and invoke Agent2Agent (A2A) agents end-to-end on Agent Runtime.
data_source: docs.cloud.google.com
---

> **Preview**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

Agent Runtime lets you build, deploy, and invoke agents that communicate using the Agent2Agent (A2A) protocol. A2A is an open standard that lets AI agents communicate and delegate tasks interoperably across frameworks and teams.

This end-to-end guide shows you how to define an A2A agent with `AgentCard` and `AgentExecutor` , test it locally, deploy it to Agent Runtime with an agent identity, configure least-privilege access for cross-team delegation, and invoke the deployed agent using the Agent Platform SDK, the A2A Python SDK, HTTP requests, or an Agent Development Kit (ADK) orchestrator agent.

For more information about managing deployed agents, see [Manage deployed agents](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/manage-deployed-agents) .

> To see an example of Get started with A2A on Agent Runtime on Gemini Enterprise Agent Platform, run the "Get started with A2A on Agent Runtime" notebook in one of the following environments:
>
> [Open in Colab](https://colab.research.google.com/github/GoogleCloudPlatform/generative-ai/blob/main/agents/agent_engine/tutorial_a2a_on_agent_engine.ipynb) \| [Open in Colab Enterprise](https://console.cloud.google.com/agent-platform/colab/import/https%3A%2F%2Fraw.githubusercontent.com%2FGoogleCloudPlatform%2Fgenerative-ai%2Fmain%2Fagents%2Fagent_engine%2Ftutorial_a2a_on_agent_engine.ipynb) \| [Open in Agent Platform Workbench](https://console.cloud.google.com/agent-platform/workbench/deploy-notebook?download_url=https%3A%2F%2Fraw.githubusercontent.com%2FGoogleCloudPlatform%2Fgenerative-ai%2Fmain%2Fagents%2Fagent_engine%2Ftutorial_a2a_on_agent_engine.ipynb) \| [View on GitHub](https://github.com/GoogleCloudPlatform/generative-ai/blob/main/agents/agent_engine/tutorial_a2a_on_agent_engine.ipynb)

The end-to-end workflow includes the following goals:

1.  [Set up your environment](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#before-you-begin)
2.  [Build the core agent logic](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#define_agent_components)
3.  [Assemble your local A2A service](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#create_a_local_agent)
4.  [Verify your agent locally before deployment](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#test_the_local_agent)
5.  [Deploy your agent to Agent Runtime](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#deploy-a2a-agent)
6.  [Grant least-privilege access for cross-agent delegation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#configure-a2a-access)
7.  [Invoke and orchestrate your deployed agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#use-deployed-a2a-agent)

## Before you begin

Before you create and deploy an A2A agent, complete the following prerequisites:

1.  Follow the steps in [Set up the environment](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/setup) to enable the required APIs, configure authentication, and create a Cloud Storage staging bucket if you deploy from an in-memory agent object.

2.  Install the Agent Platform SDK for Python, the ADK A2A integration, and the HTTP client libraries by running the following command:

    ```
    pip install "google-cloud-agentplatform[a2a,adk]>=2.0.1" "google-adk[a2a,agent-identity]" mcp httpx requests
    ```

3.  Initialize the Agent Platform SDK client in your Python environment:

    ```
    import agentplatform
    from agentplatform import types

    PROJECT_ID = "PROJECT_ID"
    LOCATION = "LOCATION"
    STAGING_BUCKET = "gs://BUCKET_NAME"

    client = agentplatform.Client(
        project=PROJECT_ID,
        location=LOCATION,
        http_options={"api_version": "v1beta1"},
    )
    ```

    Replace the following values:

    - `PROJECT_ID` : your Google Cloud project ID.
    - `LOCATION` : a [supported region](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/agent-locations) for Agent Runtime, such as `us-central1` .
    - `BUCKET_NAME` : the name of your Cloud Storage staging bucket.

## Build the core agent logic

To build your A2A agent, define the following three components that establish its discoverable identity, execution handler, and reasoning model:

- `AgentCard` : a metadata document that describes your agent's identity, capabilities, and skills. Other agents and Agent Registry use the `AgentCard` to discover what your agent can do. For more details, see the [Agent Card specification](https://a2a-protocol.org/dev/specification/agent-card/) .
- `AgentExecutor` : the execution handler that contains your agent's core logic and defines how it processes incoming A2A tasks and lifecycle events. For more details, see the [A2A protocol specification](https://a2a-protocol.org/dev/specification/) .
- Optional: `LlmAgent` : the ADK agent definition, including its system instructions, generative model, and tools.

### Publish your agent's identity and capabilities

The following code sample defines an `AgentSkill` and creates an `AgentCard` for a currency exchange rate agent:

```
from a2a.types import AgentCard, AgentSkill
from agentplatform.frameworks.a2a import create_agent_card

# Define the skill for the CurrencyAgent
currency_skill = AgentSkill(
    id='get_exchange_rate',
    name='Get Currency Exchange Rate',
    description='Retrieves the exchange rate between two currencies on a specified date.',
    tags=['Finance', 'Currency', 'Exchange Rate'],
    examples=[
        'What is the exchange rate from USD to EUR?',
        'How many Japanese Yen is 1 US dollar worth today?',
    ],
)

# Create the agent card using the utility function
agent_card = create_agent_card(
    agent_name='Currency Exchange Agent',
    description='An agent that can provide currency exchange rates',
    skills=[currency_skill],
)
```

> **Note:** If you use the legacy `google-cloud-aiplatform` (1.x) package instead of `google-cloud-agentplatform` (2.0.1 or later), import `A2aAgent` and `create_agent_card` from `vertexai.agent_engines.templates.a2a` instead of `agentplatform.frameworks.a2a` . For migration details, see the [Agent Runtime SDK migration guide](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/sdk-migration) .

### Handle incoming A2A tasks and lifecycle events

The following code sample defines an `AgentExecutor` that responds with the currency exchange rate. It takes an `LlmAgent` instance and initializes the ADK `Runner` to execute requests:

```
import requests
from a2a.server.agent_execution.agent_executor import AgentExecutor
from a2a.server.agent_execution.context import RequestContext
from a2a.server.events.event_queue import EventQueue
from a2a.server.tasks import TaskUpdater
from a2a import types as a2a_types

from google.adk import Runner
from google.adk.agents import LlmAgent
from google.adk.artifacts.in_memory_artifact_service import InMemoryArtifactService
from google.adk.memory.in_memory_memory_service import InMemoryMemoryService
from google.adk.sessions.in_memory_session_service import InMemorySessionService
from google.genai import types as genai_types

class CurrencyAgentExecutorWithRunner(AgentExecutor):
    """Executor that takes an LlmAgent instance and initializes the ADK Runner internally."""

    def __init__(self, agent: LlmAgent):
        self.agent = agent
        self.runner = None

    def _init_adk(self):
        if not self.runner:
            self.runner = Runner(
                app_name=self.agent.name,
                agent=self.agent,
                artifact_service=InMemoryArtifactService(),
                session_service=InMemorySessionService(),
                memory_service=InMemoryMemoryService(),
            )

    async def cancel(self, context: RequestContext, event_queue: EventQueue) -> None:
        task_id = context.task_id
        updater = TaskUpdater(
            event_queue=event_queue,
            task_id=task_id or "",
            context_id=context.context_id or "",
        )
        await updater.cancel()

    async def execute(
        self,
        context: RequestContext,
        event_queue: EventQueue,
    ) -> None:
        self._init_adk()  # Initialize on first execute call

        if not context.message:
            return

        user_id = (
            context.message.metadata.get('user_id')
            if context.message and context.message.metadata
            else 'a2a_user'
        )

        updater = TaskUpdater(event_queue, context.task_id, context.context_id)

        task = a2a_types.Task(
            id=context.task_id,
            context_id=context.context_id,
            status=a2a_types.TaskStatus(state=a2a_types.TaskState.TASK_STATE_SUBMITTED),
            history=[context.message] if context.message else [],
        )
        await event_queue.enqueue_event(task)

        await updater.start_work()

        query = context.get_user_input()
        content = genai_types.Content(role='user', parts=[genai_types.Part.from_text(text=query)])

        try:
            session = await self.runner.session_service.get_session(
                app_name=self.runner.app_name,
                user_id=user_id,
                session_id=context.context_id,
            ) or await self.runner.session_service.create_session(
                app_name=self.runner.app_name,
                user_id=user_id,
                session_id=context.context_id,
            )

            final_event = None
            async for event in self.runner.run_async(
                session_id=session.id,
                user_id=user_id,
                new_message=content,
            ):
                if event.is_final_response():
                    final_event = event

            if final_event and final_event.content and final_event.content.parts:
                response_text = "".join(
                    part.text for part in final_event.content.parts if hasattr(part, 'text') and part.text
                )
                if response_text:
                    await updater.add_artifact(
                        [a2a_types.Part(text=response_text)],
                        name='result',
                        last_chunk=True,
                    )
                    await updater.complete()
                    return

            await updater.update_status(
                a2a_types.TaskState.TASK_STATE_FAILED,
                message=updater.new_agent_message([a2a_types.Part(text='Failed to generate a final response with text content.')]),
            )

        except Exception as e:
            await updater.update_status(
                a2a_types.TaskState.TASK_STATE_FAILED,
                message=updater.new_agent_message([a2a_types.Part(text=f"An error occurred: {str(e)}")]),
            )
```

### Equip your agent with tools and instructions

First, define a currency exchange tool for the `LlmAgent` to use:

```
def get_exchange_rate(
    currency_from: str = "USD",
    currency_to: str = "EUR",
    currency_date: str = "latest",
):
    """Retrieves the exchange rate between two currencies on a specified date.
    Uses the Frankfurter API (https://api.frankfurter.app/) to obtain
    exchange rate data.
    """
    try:
        response = requests.get(
            f"https://api.frankfurter.app/{currency_date}",
            params={"from": currency_from, "to": currency_to},
        )
        response.raise_for_status()
        return response.json()
    except requests.exceptions.RequestException as e:
        return {"error": str(e)}
```

Then, define an ADK `LlmAgent` that uses the tool:

```
my_llm_agent = LlmAgent(
    model='gemini-3.5-flash',
    name='currency_exchange_agent',
    description='An agent that can provide currency exchange rates.',
    instruction="""You are a helpful currency exchange assistant.
                   Use the get_exchange_rate tool to answer user questions.
                   If the tool returns an error, inform the user about the error.""",
    tools=[get_exchange_rate],
)
```

**What you have accomplished so far** : you have defined the discoverable metadata and skills for your agent in an `AgentCard` , implemented the task execution and lifecycle handler in an `AgentExecutor` , and configured an ADK `LlmAgent` with a currency exchange tool. Next, you assemble these components into a local A2A service and verify how the agent responds to requests before deployment.

## Assemble your local A2A service

After you build your agent's core components, create an instance of the [`A2aAgent`](https://docs.cloud.google.com/python/docs/reference/agentplatform/latest/agentplatform.frameworks.A2aAgent) class that wraps the `AgentCard` , `AgentExecutor` , and `LlmAgent` for local verification and deployment:

```
import os
from agentplatform.frameworks.a2a import A2aAgent

# Set the environment variables for your project and region before testing locally
os.environ["GOOGLE_CLOUD_PROJECT"] = PROJECT_ID
os.environ["GOOGLE_CLOUD_LOCATION"] = LOCATION

a2a_agent = A2aAgent(
    agent_card=agent_card,
    extended_agent_card=agent_card,
    agent_executor_builder=lambda: CurrencyAgentExecutorWithRunner(
        agent=my_llm_agent,
    ),
)
a2a_agent.set_up()
```

The `A2aAgent` template creates an A2A-compliant service that handles protocol serialization and request routing for your executor.

## Verify your agent locally before deployment

Before deploying to Agent Runtime, verify that your local agent exposes its capabilities and processes A2A tasks end-to-end by completing the following checks:

- [Verify the agent's identity and capabilities](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#test-handle-authenticated-agent-card)
- [Start a new task with the local agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#test-on-message-send)
- [Inspect the task status and output artifacts](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#test-on-get-task)

### Verify the agent's identity and capabilities

Run the following code to retrieve the agent's extended card and confirm that it advertises the expected metadata and skills:

```
from a2a.types import GetExtendedAgentCardRequest
from a2a.server.context import ServerCallContext

# Test the extended agent card handler locally.
response_get_card = await a2a_agent.on_get_extended_agent_card(
    request=GetExtendedAgentCardRequest(),
    context=ServerCallContext(),
)
print(response_get_card)
```

### Start a new task with the local agent

Run the following code to simulate a client sending a currency exchange question to your local agent. The [`A2aAgent`](https://docs.cloud.google.com/python/docs/reference/agentplatform/latest/agentplatform.frameworks.A2aAgent) creates a new task and returns the task details:

```
from a2a.types import SendMessageRequest, Message, Part
from a2a.server.context import ServerCallContext

# 1. Define the message
message = Message(
    role="ROLE_USER",
    message_id="local-test-message-id",
    parts=[Part(text="What is the exchange rate from USD to EUR today?")],
)

# 2. Construct the request
request = SendMessageRequest(message=message)

# 3. Construct context
context = ServerCallContext()

# 4. Call the agent
send_message_response = await a2a_agent.on_message_send(request=request, context=context)

print(send_message_response)
```

### Inspect the task status and output artifacts

Run the following code to retrieve the execution status and final answer artifacts of the task that you started in the previous step:

```
from a2a.types import GetTaskRequest

# 1. Provide the task_id from the previous step.
task_id_to_get = send_message_response.id

# 2. Construct the request
request = GetTaskRequest(id=task_id_to_get)

# 3. Call the agent's handler to get the task status.
task_status_response = await a2a_agent.on_get_task(request=request, context=context)

print(f"Successfully retrieved status for Task ID: {task_id_to_get}")
print("\nFull task status response:")
print(task_status_response)
```

**What you have accomplished so far** : you have assembled your `AgentCard` , `AgentExecutor` , and `LlmAgent` into a local `A2aAgent` service and verified that the agent serves its extended card, accepts incoming task messages, and returns completed response artifacts in memory. Next, you deploy this verified agent to Agent Runtime so that remote clients and orchestrators can invoke it.

## Deploy your agent to Agent Runtime

After verifying your A2A agent locally, deploy the `a2a_agent` instance to Agent Runtime using `client.runtimes.create` .

Configure `identity_type=types.IdentityType.AGENT_IDENTITY` so that your deployed agent receives a dedicated, per-agent principal for least-privilege access control. For more configuration options (such as environment variables, custom service accounts, or resource limits), see [Deploy an agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/deploy-an-agent) .

Run the following code to package and deploy the A2A agent to Agent Runtime:

```
remote_agent = client.runtimes.create(
    agent=a2a_agent,
    config={
        "staging_bucket": STAGING_BUCKET,
        "display_name": "Currency Exchange A2A Agent",
        "description": "An A2A agent that provides currency exchange rates.",
        "requirements": [
            "google-cloud-agentplatform[a2a,adk]>=2.0.1",
            "google-adk[a2a,agent-identity]",
            "mcp",
            "requests",
        ],
        "identity_type": types.IdentityType.AGENT_IDENTITY,
    },
)
```

Deployment takes a few minutes while Agent Runtime packages your agent, installs dependencies, and starts the A2A service container. When deployment completes, retrieve the agent's resource name and provisioned agent identity:

```
# Full reasoningEngine resource name:
# projects/PROJECT_NUMBER/locations/LOCATION/reasoningEngines/RESOURCE_ID
print("Resource name:", remote_agent.api_resource.name)

# Provisioned agent identity principal:
print("Effective identity:", remote_agent.api_resource.spec.effective_identity)
```

When you deploy an A2A agent to Agent Runtime, Agent Registry automatically discovers the agent and indexes its `AgentCard` skills and endpoint in the same project and location. To view the registered agent in Agent Registry, see [Automatic registration in Agent Registry](https://docs.cloud.google.com/agent-registry/automatic-registration) .

**What you have accomplished so far** : your A2A agent is running on Agent Runtime with a dedicated agent identity principal, and Agent Registry has automatically indexed its `AgentCard` skills and endpoint. Next, you grant least-privilege access controls so that authorized users and orchestrator agents can discover and invoke your deployed agent.

## Grant least-privilege access for cross-agent delegation

By default, an A2A agent deployed on Agent Runtime requires authenticated and authorized callers. When an end user, a service account, or an orchestrator agent in another team's project delegates tasks to your deployed A2A agent, grant the caller least-privilege Identity and Access Management (IAM) permissions:

1.  **Identify the caller's principal** :

    - If the caller is another agent deployed on Agent Runtime with [agent identity](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/agent-identity) , use its effective identity principal:

      ```
      principal://agents.global.org-ORG_ID.system.id.goog/resources/aiplatform/projects/CALLER_PROJECT_NUMBER/locations/LOCATION/reasoningEngines/CALLER_AGENT_ID
      ```

    - If the caller is a service account or user, use `serviceAccount: `` SA_EMAIL` or `user: `` USER_EMAIL` .

2.  **Grant Agent Registry discovery access (optional)** : If the calling agent discovers your A2A agent's endpoint and `AgentCard` through Agent Registry, grant the caller least-privilege search and get permissions on the governance project where Agent Registry is enabled (the hosting project in a standalone setup, or your central governance project when using management boundaries).

    To grant least-privilege discovery access without exposing other Agent Registry resources (such as MCP servers, skills, or models), create a custom role containing `agentregistry.agents.search` and `agentregistry.agents.get` :

    ```
    gcloud iam roles create agentDiscoveryViewer \
        --project=GOVERNANCE_PROJECT_ID \
        --title="Agent Discovery Viewer" \
        --description="Least-privilege role to search and view registered agents" \
        --permissions="agentregistry.agents.search,agentregistry.agents.get" \
        --stage=GA
    gcloud projects add-iam-policy-binding GOVERNANCE_PROJECT_ID \
        --member="CALLER_PRINCIPAL" \
        --role="projects/GOVERNANCE_PROJECT_ID/roles/agentDiscoveryViewer"
    ```

    Alternatively, you can grant the predefined `roles/agentregistry.viewer` role. For more information about searching registered agents, see [Search agents and tools](https://docs.cloud.google.com/agent-registry/search-agents-and-tools) .

3.  **Grant permission to invoke the A2A agent** : To follow the principle of least privilege, create a custom role containing only the permissions needed to inspect and query a deployed reasoning engine ( `aiplatform.reasoningEngines.get` and `aiplatform.reasoningEngines.query` ), or grant the predefined `roles/aiplatform.user` role:

    ```
    gcloud iam roles create agentInvoker \
        --project=PROJECT_ID \
        --title="Agent Invoker" \
        --description="Least-privilege role to read and query deployed agents" \
        --permissions="aiplatform.reasoningEngines.get,aiplatform.reasoningEngines.query" \
        --stage=GA
    ```

    To avoid opening access to all agents across the project, scope the role binding directly to the specific deployed reasoning engine resource using Python (or Terraform with `google_vertex_ai_reasoning_engine_iam_member` ):

    ```
    from google.api_core.client_options import ClientOptions
    from google.cloud.aiplatform_v1 import ReasoningEngineServiceClient

    iam_client = ReasoningEngineServiceClient(
        client_options=ClientOptions(
            api_endpoint=f"{LOCATION}-aiplatform.googleapis.com"
        )
    )
    resource = f"projects/{PROJECT_ID}/locations/{LOCATION}/reasoningEngines/{RESOURCE_ID}"

    policy = iam_client.get_iam_policy(request={"resource": resource})
    binding = policy.bindings.add()
    binding.role = f"projects/{PROJECT_ID}/roles/agentInvoker"
    binding.members.append(CALLER_PRINCIPAL)

    iam_client.set_iam_policy(request={"resource": resource, "policy": policy})
    ```

4.  **Optional: Route A2A traffic through Agent Gateway** : If your organization requires centralized ingress or egress traffic governance, authentication enforcement, or cross-network routing for A2A traffic, see [Route Agent Runtime traffic through Agent Gateway](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/agent-gateway-runtime-deploy) .

**What you have accomplished so far** : you have identified your caller principals and granted least-privilege IAM roles for Agent Registry discovery and Agent Runtime invocation. Your deployed A2A agent is ready to receive authenticated requests from client applications and multi-agent orchestrators.

## Invoke and orchestrate your deployed agent

After deploying your A2A agent and configuring permissions, you can interact with it directly using the Agent Platform SDK, the A2A Python SDK, or standard HTTP requests, or delegate tasks to it from an ADK orchestrator agent. For additional task management examples, see [Use an Agent2Agent (A2A) agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-an-a2a-agent) .

### Choose an A2A operation for your workflow

An A2A agent hosted on Agent Runtime exposes operations that map directly to the A2A protocol endpoints:

- [`on_get_extended_agent_card`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#retrieve_the_agent_card) : retrieves the deployed agent's extended `AgentCard` , capabilities, and skills.
- [`on_message_send`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#send_a_message) : sends a message to the agent to start or continue a task.
- [`on_get_task`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#get_a_task) : retrieves the current status and output artifacts of a task.
- [`on_cancel_task`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-a2a-agent#cancel_a_task) : cancels an in-progress task.

### Connect your client to the deployed agent

Select your preferred client method to connect to the deployed A2A agent:

### Agent Platform SDK

If you already created `remote_agent` in the deployment step, you can use it directly. To reconnect to an existing deployed A2A agent by its resource ID, call `client.runtimes.get` :

```
import agentplatform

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
print(remote_agent.operation_schemas())
```

### A2A Python SDK

Use `ClientFactory` from the official [A2A Python SDK](https://a2a-protocol.org/latest/sdk/python/) together with the deployed agent's `AgentCard` :

```
from google.auth import default
from google.auth.transport.requests import Request
from a2a.client import ClientConfig, ClientFactory
from a2a.types import GetExtendedAgentCardRequest
from a2a.utils.constants import TransportProtocol
import httpx

# Retrieve the authenticated AgentCard from the deployed runtime
agent_card = await remote_agent.on_get_extended_agent_card(
    request=GetExtendedAgentCardRequest()
)
a2a_url = f"https://{LOCATION}-aiplatform.googleapis.com/v1beta1/{remote_agent.api_resource.name}/a2a"
agent_card.supported_interfaces[0].url = a2a_url

credentials, _ = default(scopes=["https://www.googleapis.com/auth/cloud-platform"])
credentials.refresh(Request())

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

Construct the A2A endpoint URL and authenticated HTTP headers:

```
from google.auth import default
from google.auth.transport.requests import Request

a2a_url = f"https://{LOCATION}-aiplatform.googleapis.com/v1beta1/{remote_agent.api_resource.name}/a2a"

credentials, _ = default(scopes=["https://www.googleapis.com/auth/cloud-platform"])
credentials.refresh(Request())

headers = {
    "Authorization": f"Bearer {credentials.token}",
    "Content-Type": "application/json",
    "A2A-Version": "1.0",
}
```

### Verify the deployed agent's identity and capabilities

Agent Runtime mounts the primary `AgentCard` at `{a2a_url}/card` and `{a2a_url}/v1/card` and the extended card at `{a2a_url}/extendedAgentCard` , all protected by IAM on the Agent Runtime endpoint. To verify the deployed agent's identity and capabilities by retrieving its `AgentCard` , select your preferred client method:

### Agent Platform SDK

```
from a2a.types import GetExtendedAgentCardRequest

response = await remote_agent.on_get_extended_agent_card(
    request=GetExtendedAgentCardRequest()
)
print(response)
```

### A2A Python SDK

```
from a2a.types import GetExtendedAgentCardRequest

response = await a2a_client.get_extended_agent_card(
    GetExtendedAgentCardRequest()
)
print(response)
```

### HTTP (httpx)

```
import httpx
import json

card_endpoint = f"{a2a_url}/card"
response = httpx.get(card_endpoint, headers=headers)
print(json.dumps(response.json(), indent=4))
```

### Start a new task with the agent

To start a new currency conversion task with the deployed A2A agent, send a message using your preferred client method:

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
print(response)
```

### A2A Python SDK

```
from a2a.types import Message, Part, SendMessageRequest
import pprint

message = Message(
    message_id="remote-agent-message-id",
    role="ROLE_USER",
    parts=[Part(text="What is the exchange rate from USD to EUR today?")],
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

### Check task progress and retrieve results

To check the status and retrieve the output artifacts of a task by its task ID, run the following code:

> **Note:** When sending a message to a deployed agent using the Agent Platform SDK ( `on_message_send` ) or A2A Python SDK ( `send_message` ), the response returns event chunks. You can extract the `task_id` from the task event returned in the stream, or supply a known `task_id` :

```
# Example: extract task_id from the first task chunk
task_id = response.task.id if hasattr(response, "task") and response.task else "local-test-task-id"
```

### Agent Platform SDK

```
from a2a.types import GetTaskRequest

response = await remote_agent.on_get_task(
    request=GetTaskRequest(id=task_id)
)
print(response)
```

### A2A Python SDK

```
from a2a.types import GetTaskRequest

response = await a2a_client.get_task(GetTaskRequest(id=task_id))
print(response)
```

### HTTP (httpx)

```
import httpx
import json

task_endpoint = f"{a2a_url}/tasks/{task_id}"
response = httpx.get(task_endpoint, headers=headers)
print(json.dumps(response.json(), indent=4))
```

### Stop an in-progress task

To stop an in-progress task before it completes, pass the task ID to the cancel operation:

### Agent Platform SDK

```
from a2a.types import CancelTaskRequest

response = await remote_agent.on_cancel_task(
    request=CancelTaskRequest(id=task_id)
)
print(response)
```

### A2A Python SDK

```
from a2a.types import CancelTaskRequest

response = await a2a_client.cancel_task(CancelTaskRequest(id=task_id))
print(response)
```

### HTTP (httpx)

```
import httpx
import json

task_endpoint = f"{a2a_url}/tasks/{task_id}:cancel"
response = httpx.post(task_endpoint, headers=headers)
print(json.dumps(response.json(), indent=4))
```

### Delegate tasks from an ADK orchestrator agent

In a multi-agent system, an orchestrator agent can dynamically discover your deployed A2A agent through Agent Registry and delegate specialized sub-tasks to it over the A2A protocol.

The following example uses the ADK `AgentRegistry` client with an authenticated `httpx.AsyncClient` to resolve the deployed A2A agent into a `RemoteA2aAgent` sub-agent and attaches it to an orchestrator `LlmAgent` :

```
import google.auth
from google.auth.transport.requests import Request
import httpx
from google.adk.agents import LlmAgent
from google.adk.integrations.agent_registry import AgentRegistry

class _GoogleCloudAuth(httpx.Auth):
    def __init__(self):
        self._credentials, _ = google.auth.default(
            scopes=["https://www.googleapis.com/auth/cloud-platform"]
        )

    def auth_flow(self, request: httpx.Request):
        if not self._credentials.valid:
            self._credentials.refresh(Request())
        request.headers["Authorization"] = f"Bearer {self._credentials.token}"
        yield request

http_client = httpx.AsyncClient(auth=_GoogleCloudAuth())

# Initialize the Agent Registry client for the project hosting the A2A agent
registry = AgentRegistry(
    project_id=PROJECT_ID,
    location=LOCATION,
)

# Resolve the registered A2A agent into an ADK-compatible RemoteA2aAgent
remote_currency_agent = registry.get_remote_a2a_agent(
    f"projects/{PROJECT_ID}/locations/{LOCATION}/agents/AGENT_ID",
    httpx_client=http_client,
)

# Define an orchestrator agent that delegates currency questions to the A2A sub-agent
orchestrator_agent = LlmAgent(
    model="gemini-3.5-flash",
    name="travel_expense_orchestrator",
    instruction="""You are a travel expense assistant.
                   Delegate currency conversion and exchange rate questions to the
                   currency exchange sub-agent.""",
    sub_agents=[remote_currency_agent],
)
```

Replace `AGENT_ID` with the registered agent's ID in Agent Registry. For more details on discovering endpoints and building orchestrators with Agent Registry, see [Resolve endpoints and build orchestrators](https://docs.cloud.google.com/agent-registry/resolve-endpoints-and-build-orchestrators) .

**What you have accomplished so far** : you have built, verified, deployed, secured, and invoked an end-to-end A2A agent on Agent Runtime, and connected it to an ADK orchestrator agent through Agent Registry.

## What's next

Guide

### [Deploy agents](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/deploy-an-agent)

Learn the five ways to deploy an agent on Agent Platform Runtime based on your development needs.

Guide

### [Use an Agent2Agent agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-an-a2a-agent)

Use an Agent2Agent agent with Agent Platform Runtime.

Guide

### [Evaluate your agents](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-agents)

Create and deploy a basic agent and use the Gen AI evaluation service to evaluate the agent

Troubleshooting

### [Troubleshoot agent creation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/troubleshooting/agent-creation)

Learn how to resolve common errors when creating custom agents.

Resource

### [Get support](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/agent-support)

Find resources and support for Google Agent Platform.

Resource

### [Agent2Agent samples repository](https://github.com/a2aproject/a2a-samples/tree/main/samples/python/agents)

Explore Agent2Agent samples in Python on GitHub.
