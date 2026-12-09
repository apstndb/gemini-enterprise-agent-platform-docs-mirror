---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/troubleshooting/tool-retrieval
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/troubleshooting/tool-retrieval
title: Troubleshoot tool retrieval on the Interactions API
description: Diagnose and resolve HTTP 400 validation errors, stateless circulation failures, and schema issues when you use tool retrieval with the Interactions API.
data_source: docs.cloud.google.com
---

> **Preview**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) , and the [Additional Terms for Generative AI Preview Products](https://cloud.google.com/trustedtester/aitos) . You can process personal data for this feature as outlined in the [Cloud Data Processing Addendum](https://docs.cloud.google.com/terms/data-processing-addendum) , subject to the obligations and restrictions described in the agreement under which you access Google Cloud. Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

This page helps you diagnose and resolve common errors when you use server-side or client-side [tool retrieval](https://docs.cloud.google.com/gemini/platform/models/capabilities/interactions/tool-retrieval) with the Interactions API. Use the following sections to inspect logs, resolve `HTTP 400` validation failures, fix multi-turn state errors, and handle runtime step discrepancies.

## Before you begin

### Required roles

To get the permissions that you need to inspect diagnostic logs and model quotas in the Google Cloud console, ask your administrator to grant you the following IAM roles on your Google Cloud project:

- View diagnostic logs: [Logs Viewer](https://docs.cloud.google.com/iam/docs/roles-permissions/logging#logging.viewer) ( `roles/logging.viewer` )
- View model quotas: [Quota Viewer](https://docs.cloud.google.com/iam/docs/roles-permissions/servicemanagement#servicemanagement.quotaViewer) ( `roles/servicemanagement.quotaViewer` )

For more information about granting roles, see [Manage access to projects, folders, and organizations](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

You might also be able to get the required permissions through [custom roles](https://docs.cloud.google.com/iam/docs/creating-custom-roles) or other [predefined roles](https://docs.cloud.google.com/iam/docs/roles-overview#predefined) .

## Diagnose tool retrieval errors in Cloud Logging

When an `interactions.create` request fails or returns unexpected tool search steps, collect the interaction ID and inspect your project's diagnostic logs and quota usage:

1.  In the Google Cloud console, go to the **Logs Explorer** page to inspect request and error payloads for your project:

2.  If your requests fail intermittently with `429 RESOURCE_EXHAUSTED` , in the Google Cloud console, go to the **IAM & Admin \> Quotas & System Limits** page to verify your available model token and request quotas:

## HTTP 400 validation errors

The Interactions API validates your `tools` configuration before invoking the model. Find the `HTTP 400` error message you received in the following table to identify the cause and resolution:

| Error message                                                                                                                                                       | Cause                                                                                                                                                                                        | Resolution                                                                                                                                                                                                                                                 |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `400: Unknown parameter 'defer_loading' at 'tools[1]'.` (or `Unknown parameter 'short_description'` )                                                               | You set `defer_loading: true` or `short_description` on a built-in tool (such as `google_search` or `code_execution` ) instead of a custom `function` declaration.                           | Set `defer_loading` and `short_description` only on custom `function` declarations ( `"type": "function"` ).                                                                                                                                               |
| `400: tool_search tool must be specified when using defer_loading.`                                                                                                 | One or more function declarations set `defer_loading: true` , but the `tools` array doesn't include `{"type": "tool_search"}` .                                                              | Add `{"type": "tool_search"}` to your `tools` list, or remove `defer_loading: true` from your function declarations.                                                                                                                                       |
| `400: Only a single ToolSearch definition is expected.`                                                                                                             | The `tools` array contains more than one `tool_search` entry.                                                                                                                                | Include at most one `tool_search` declaration per request.                                                                                                                                                                                                 |
| `400: Cannot specify both client-side and server-side tool_search tools.`                                                                                           | The `tools` array contains both a server-side `{"type": "tool_search"}` entry and a client-side `{"type": "tool_search", "execution": "client"}` entry.                                      | Choose a single retrieval mode per request. Don't combine server-side and client-side `tool_search` declarations in the same request.                                                                                                                      |
| `400: ToolSearch name must be specified when execution mode is CLIENT_SIDE.` or `400: ToolSearch description must be specified when execution mode is CLIENT_SIDE.` | A client-side `tool_search` declaration ( `"execution": "client"` ) omits the `name` or `description` field.                                                                                 | Provide both a non-empty `name` and `description` (plus an optional `parameters` schema) when `"execution"` is `"client"` .                                                                                                                                |
| `400: ToolSearch name must not be specified when execution mode is SERVER_SIDE.` (or `description` / `parameters` )                                                 | A server-side `tool_search` declaration includes `name` , `description` , or `parameters` .                                                                                                  | Remove `name` , `description` , and `parameters` from server-side `{"type": "tool_search"}` declarations, or set `"execution": "client"` if you intend to run client-side search.                                                                          |
| `400: When defer_loading is set on a FunctionDeclaration, a Tool with tool_search must also be provided in the request.`                                            | You set `defer_loading: true` on a function declaration when you use a client-side `tool_search` tool ( `"execution": "client"` ), or you omitted `tool_search` on a chained follow-up turn. | If you use client-side tool retrieval, remove `defer_loading: true` from all tools in the request. If you use server-side retrieval, resend `{"type": "tool_search"}` on every turn.                                                                       |
| `400: short_description can only be set if defer_loading is true`                                                                                                   | A function declaration includes `short_description` , but `defer_loading` is `false` or unset.                                                                                               | Set `"defer_loading": true` on the function declaration, or remove the `short_description` field.                                                                                                                                                          |
| `400: Request contains an invalid argument.` (or `MCP server tool is not supported yet.` )                                                                          | You included a remote Model Context Protocol ( `mcp_server` ) tool declaration in the request.                                                                                               | Convert your external tools into standard `function` declarations or retrieve their schemas dynamically by using [client-side tool retrieval](https://docs.cloud.google.com/gemini/platform/models/capabilities/interactions/tool-retrieval#client-side) . |
| `400: Unknown name "toolSearch"`                                                                                                                                    | You passed `tool_search` or `defer_loading` to the `models.generateContent` endpoint instead of the Interactions API.                                                                        | Send tool retrieval requests to the `interactions.create` endpoint ( `/v1beta1/projects/ `` PROJECT_ID `` /locations/global/interactions` ).                                                                                                               |
| `400: deferred loading is not supported for this model`                                                                                                             | The `model` field specifies a model that doesn't support tool retrieval (for example, `gemini-3-flash-preview` or `gemini-3.1-flash-lite` ).                                                 | Switch to a supported model: Gemini 4 and later models (starting with `gemini-4-argon` ), `gemini-3.8-flash` , `gemini-3.7-flash` , or `gemini-3.6-flash` .                                                                                                |
| `400: The GenerateContentRequest proto is invalid: * contents[...].parts[0].function_response.name: [REQUIRED_FIELD_MISSING]`                                       | A `function_result` item in your `input` array omits the `name` field.                                                                                                                       | Include both `"call_id"` and `"name"` (matching the `id` and `name` from the model's `function_call` step) in every `function_result` .                                                                                                                    |

## Stateless turn fails on missing context

**Issue:**

When you run a multi-turn stateless interaction ( `store=False` ), Turn 2 fails with one of the following `HTTP 400` errors:

```
400 invalid_request: Server side tool call context must be circulated when using deferred loading functions.
```

```
400 invalid_request: Tool call part is missing thought_signature.
400 invalid_request: Tool response part is missing thought_signature.
```

```
400 invalid_request: Request contains an invalid argument.
```

**Cause:**

Stateless requests require you to circulate every step generated in previous turns (including `thought` , `tool_search_call` , and `tool_search_result` steps) along with their `signature` strings:

- Omitting `tool_search_call` or `tool_search_result` steps returns `Server side tool call context must be circulated` .
- Stripping `signature` fields from retrieval steps returns `Tool call part is missing thought_signature.` or `Tool response part is missing thought_signature.`
- Dropping `thought` steps before a `function_call` step or modifying a `signature` string returns `Request contains an invalid argument.`
- Using an older version of the Google Gen AI SDK ( `google-genai < 3.6.0` or `@google/genai < 3.6.0` ) deserializes `tool_search_call` and `tool_search_result` steps as `UNKNOWN` ( `UnknownStep` ) and drops their fields when calling `model_dump()` .

**Resolution:**

- Upgrade your SDK to `google-genai >= 3.6.0` (Python) or `@google/genai >= 3.6.0` (TypeScript/JavaScript), and serialize steps with `model_dump()` (for example, `history = [user_turn] + [s.model_dump() for s in turn1.steps]` ).
- Append the complete, unmodified `interaction.steps` list from earlier turns to your `input` array before appending your new `function_result` step. Don't filter out `thought` , `tool_search_call` , or `tool_search_result` steps or strip their `signature` fields. For more information, see [Circulate retrieval steps and signatures in stateless mode](https://docs.cloud.google.com/gemini/platform/models/capabilities/interactions/tool-retrieval#stateless) .

## Client-side results ignored or rejected

**Issue:**

When your application returns discovered tool definitions in a `function_result` for a client-side `tool_search` call, one of the following problems occurs:

- The request succeeds with `HTTP 200` , but the model ignores the returned tool definitions and calls your client-side search tool again.

- The request fails with one of the following `HTTP 400` errors:

  ```
  400 invalid_request: Invalid function_response.response: field tools[0].parameters.required has an empty value. All values must have a type (null, bool, number, string, list, or object).
  ```

  ```
  400 invalid_request: Unsupported list item type in tool result step.
  ```

**Cause:**

- The `result` field of your `function_result` contains a JSON-serialized string (such as `"[{\"type\": \"function\", ...}]"` from `json.dumps(...)` ) or omits `"type": "function"` , instead of passing structured JSON function declaration objects.
- Passing a top-level JSON array in `result` ( `[{"type": "function", ...}]` ) on an endpoint where list-value function conversion isn't active yet returns `Unsupported list item type in tool result step.`
- One or more returned function schemas include an empty `"required": []` array in their `parameters` definition.

**Resolution:**

- Send discovered function declarations as structured JSON objects inside a `tools` array ( `"result": {"tools": [{...}]}` ) or as a single typed `"result": {"type": "function", ...}` object, not as a JSON-serialized string:

  ```
  {
    "type": "function_result",
    "call_id": "call_1958191",
    "name": "db_tool_search",
    "result": {
      "tools": [
        {
          "type": "function",
          "name": "get_billing_history",
          "description": "Retrieve billing history for a given user ID.",
          "parameters": {
            "type": "object",
            "properties": {
              "user_id": {"type": "integer"}
            },
            "required": ["user_id"]
          }
        }
      ]
    }
  }
  ```

- If a discovered tool has no required parameters, omit the `required` key from its `parameters` object instead of passing `"required": []` .

## Deferred tools fail on later turns

**Issue:**

On Turn 2 or later of a multi-turn conversation, the model fails to find deferred tools, returns `400 When defer_loading is set on a FunctionDeclaration` , or emits a raw `function_call` with a `retriever:` prefix.

**Cause:**

In the Interactions API, the `tools` configuration isn't persisted automatically across turns, even when you use `store=true` with `previous_interaction_id` . Omitting the `tools` parameter or `{"type": "tool_search"}` on a follow-up turn leaves the model without its `tool_search` configuration and deferred catalog.

**Resolution:**

For best results, pass the full `tools` list (including `{"type": "tool_search"}` and all deferred function declarations) on every turn of the conversation, even when you use `store=true` with `previous_interaction_id` .

## Prefix or step status mismatches

**Issue:**

Your application fails to execute a retrieved tool or fails to match tool names in server-side search logs because of one of the following behaviors:

- Your client checks `if interaction.status == "requires_action":` before inspecting `interaction.steps` , and stops early because `interaction.status` is `"completed"` .
- `tool_search_result` entries contain names prefixed with `default_api:` (such as `default_api:convert_currency` ).
- Your streaming parser looks only for `tool_search_call` and `tool_search_result` , missing `tool_call` and `tool_result` events.

**Resolution:**

- **Check `step.type == "function_call"` directly** : Always scan `interaction.steps` for `function_call` steps regardless of whether `interaction.status` is `"requires_action"` or `"completed"` .
- **Strip `default_api:` when matching `tool_search_result` entries** : If your application inspects `tool_search_result` step names, strip any leading `default_api:` prefix before comparing against your declared function names. Both `tool_search_call.arguments.function_names` and the `function_call` step use the unprefixed function name.
- **Accept both streaming step names** : In streaming mode, handle both `tool_search_call` / `tool_search_result` and `tool_call` / `tool_result` event types.

## What's next

- To configure server-side or client-side tool discovery, see [Retrieve tools dynamically](https://docs.cloud.google.com/gemini/platform/models/capabilities/interactions/tool-retrieval) .
- To manage stateful and background interactions, see the [Interactions API developer guide](https://docs.cloud.google.com/gemini/platform/models/capabilities/interactions/developer-guide) .
- To browse errors for other Gemini platform features, see the [Troubleshooting overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/troubleshooting) .
