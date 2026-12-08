---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-an-agent
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-an-agent
title: Use an agent
description: Query AI agents using framework templates. Interact with deployed agents in the console, inspecting traces and state.
data_source: docs.cloud.google.com
---

## Using the Agent Platform SDK

When using the Agent Platform SDK, the code for querying an agent is the same regardless of whether it is running [locally](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/create-an-agent) or [deployed](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/deploy-an-agent) remotely. As the set of supported operations varies across frameworks, we provide usage instructions for framework-specific templates:

| Framework                                                                                                                    | Description                                                                                                                                                               |
|------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Agent Development Kit (ADK)](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-an-adk-agent) | Designed based on Google's internal best practices for developers building AI applications or teams needing to rapidly prototype and deploy robust agent-based solutions. |
| [Agent2Agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-an-a2a-agent) (preview)       | The [Agent2Agent (A2A) protocol](https://a2a-protocol.org/) is an open standard designed to enable seamless communication and collaboration between AI agents.            |
| [LangChain](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-a-langchain-agent)              | Easier to use for basic use cases because of its predefined configurations and abstractions.                                                                              |
| [LangGraph](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-a-langgraph-agent)              | Graph-based approach to defining workflows, with advanced human-in-the-loop and rewind/replay capabilities.                                                               |
| [AG2 (formerly AutoGen)](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-an-ag2-agent)      | AG2 provides multi-agent conversation framework as a high-level abstraction for building LLM workflows.                                                                   |
| [LlamaIndex](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-a-llamaindex-agent) (preview)  | LlamaIndex's query pipeline offers a high-level interface for creating Retrieval-Augmented Generation (RAG) workflows.                                                    |
| [Custom](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-a-custom-agent)                    | Agents that were developed and deployed without the use of a framework-specific template.                                                                                 |
| [Runtime contract](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/runtime-contract)            | HTTP API specification for custom container-based agents.                                                                                                                 |

## Use agents served on localhost

If you serve agents through an API server that are listening for requests on `http://localhost: `` PORT_NUMBER` , then you would send requests to

```
http://localhost:PORT_NUMBER/API_PATH
```

where

- `PORT_NUMBER` is the port number that the server is listening on (e.g. `8080` )
- `API_PATH` is the path of the corresponding API endpoint (such as [`run`](https://adk.dev/runtime/api-server/#run-agent-single-response) or [`run_sse`](https://adk.dev/runtime/api-server/#run-agent-streaming) )

## Use deployed agents through their underlying API

If you have [deployed](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/deploy-an-agent) an agent, then you would send requests to the corresponding endpoint:

```
https://LOCATION-aiplatform.googleapis.com/reasoningEngines/v1/projects/PROJECT_NUMBER/locations/LOCATION/reasoningEngines/RESOURCE_ID/api/API_PATH
```

where

- `PROJECT_ID` is the Google Cloud project ID where you [deployed](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/deploy-an-agent) the agent
- `LOCATION` is the [region](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/agent-locations) where the agent is deployed
- `RESOURCE_ID` is the ID of the deployed agent as a [`reasoningEngine` resource](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1/projects.locations.reasoningEngines)
- `API_PATH` is the path of the corresponding API endpoint

For successful ( `2xx` ) responses, this endpoint is equivalent to replacing the localhost base URL with the deployed agent base URL. For non- `2xx` responses, Agent Runtime wraps the container response in an error envelope. For details, see [Error responses](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-an-agent#underlying-api-error-responses) . If you're deploying a custom container, the [runtime contract](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/runtime-contract) defines the API endpoints and request and response structures.

To give a few examples, if you deployed the [ADK API server](https://adk.dev/runtime/api-server) from a [Dockerfile](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/deploy-an-agent#from-dockerfile) or [Container Image](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/deploy-an-agent#from-container-image) , invoke the [API endpoints](https://adk.dev/runtime/api-server/#api-endpoints) as follows:

### [Run agent (single response)](https://adk.dev/runtime/api-server/#run-agent-single-response)

```
curl \
-H "Authorization: Bearer $(gcloud auth print-access-token)" \
-H "Content-Type: application/json" \
https://LOCATION-aiplatform.googleapis.com/reasoningEngines/v1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/RESOURCE_ID/api/run -d '{
  "appName": "my_sample_agent",
  "userId": "u_123",
  "sessionId": "s_abc",
  "newMessage": {
    "role": "user",
    "parts": [{"text": "What is the capital of France?"}]
  }
}'
```

### [Run agent (streaming)](https://adk.dev/runtime/api-server/#run-agent-streaming)

```
curl \
-H "Authorization: Bearer $(gcloud auth print-access-token)" \
-H "Content-Type: application/json" \
https://LOCATION-aiplatform.googleapis.com/reasoningEngines/v1/projects/PROJECT_ID/locations/LOCATION/reasoningEngines/RESOURCE_ID/api/run_sse -d '{
  "appName": "my_sample_agent",
  "userId": "u_123",
  "sessionId": "s_abc",
  "newMessage": {
    "role": "user",
    "parts": [{"text": "What is the weather in New York?"}]
  },
  "streaming": true
}'
```

### Error responses

When your container returns a `4xx` or `5xx` HTTP status code, Agent Runtime doesn't forward the raw response body or `Content-Type` header. Instead, the endpoint returns an `application/json` array containing an error object. When your container returns an error body, `error.message` typically embeds it as an escaped string after `Error Details:` , as shown in the following example:

```
[
  {
    "error": {
      "code": 409,
      "message": "Reasoning Engine Execution failed.\nPlease refer to our documentation (https://docs.cloud.google.com/gemini-enterprise-agent-platform/troubleshooting/agent-usage) for checking logs and other troubleshooting tips.\nError Details: {\"detail\":\"Resource already exists\"}",
      "status": "ABORTED"
    }
  }
]
```

Keep the following behavior in mind when you build clients for this endpoint:

- Common `4xx` status codes ( `400` , `401` , `403` , `404` , `409` , and `429` ) keep their HTTP status code. Unmapped `4xx` status codes, such as `405` , `412` , `415` , and `422` , return HTTP `400` with `FAILED_PRECONDITION` in `error.status` .
- The endpoint replaces custom error media types, such as `application/problem+json` , with `application/json` .
- To read structured container error payloads, inspect the top-level JSON array for `error.message` . Then extract and parse the JSON string after `Error Details:` .

For troubleshooting steps, see [Reasoning Engine Execution failed](https://docs.cloud.google.com/gemini-enterprise-agent-platform/troubleshooting/agent-usage#execution-failed) .

## Use deployed agents in the Google Cloud console

For deployed agents developed using ADK, you can use the Google Cloud console to interact with your agent:

1.  In the Google Cloud console, go to the **Gemini platform** Deployments page.  

    Runtimes that are part of the selected project appear in the list. You can use the **Filter** field to filter the list by your specified column.

2.  Click the name of your runtime.

3.  Click the **Playground** tab.

4.  You can **Type a message** to interact with your agent, and click **New Session** to start a new session with your agent.

5.  If you [enabled traces through OpenTelemetry](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/tracing#write-traces) , you can view details about your agent's behavior during your interactions:

    - **Trace** : Traces of your conversations with the agent.

    - **Event** : A graph of invoked APIs and event details during your conversations with the agent.

    - **State** : Information about your agent's state during your conversations.

    - **Sessions** : A list of sessions associated with your agent. For more information, see [Manage using Google Cloud console or API calls](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/sessions/manage-with-api)

### Playground support

You can use the following frameworks to try your agent:

| Framework         | Chat with agent                                                                                                                                                   | View sessions                                                                                                                                                                                                                                                                                                                                                                                                                     |
|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ADK               | Supported                                                                                                                                                         | Supported. Requires agent to implement [Gemini platform Sessions](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/sessions) for persistency.                                                                                                                                                                                                                                                                 |
| Agent2Agent (A2A) | Supported. Requires agent to implement [Gemini platform Sessions](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/sessions) for persistency. | Supported. Requires agent to use Gemini platform Sessions, and the agent must send the `user_id` value as part of the context object. For an example on how to pass the `user_id` value as part of the agent executor, see the [Get started with A2A](https://colab.sandbox.google.com/github/GoogleCloudPlatform/generative-ai/blob/main/agents/agent_engine/tutorial_a2a_on_agent_engine.ipynb#scrollTo=R-d-VhZi7RIM) notebook. |

> **Note:** Uploading local files isn't supported in the Playground. To send files (such as documents, images, or audio) to an ADK agent, use the Agent Platform SDK or API instead. For more information, see [Query the agent with multimodal content](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/use-an-adk-agent#multimodal-content) .

## What's next

- [Evaluate an agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/agent-evaluation) .
- [Manage deployed agents](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/runtime/manage-deployed-agents) .
- [Get support](https://docs.cloud.google.com/gemini-enterprise-agent-platform/resources/agent-support) .
