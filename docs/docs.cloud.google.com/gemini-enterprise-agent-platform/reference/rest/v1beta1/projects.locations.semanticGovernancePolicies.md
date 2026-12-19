---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies
title: 'REST Resource: projects.locations.semanticGovernancePolicies'
description: Gemini platform is a central console designed for platform and security administrators to build, scale, monitor, optimize, and govern the entire lifecycle of AI agents.
data_source: docs.cloud.google.com
---

## Resource: SemanticGovernancePolicy

Represents a governance policy applied to a specific Agent and optionally a specific Tool within that Agent.

Fields

`name` `string`

Identifier. Resource name of the SemanticGovernancePolicy.

`createTime` `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)`

Output only. timestamp when this SemanticGovernancePolicy was created.

Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .

`updateTime` `string ( `[`Timestamp`](https://protobuf.dev/reference/protobuf/google.protobuf/#timestamp)` format)`

Output only. timestamp when this SemanticGovernancePolicy was last updated.

Uses RFC 3339, where generated output will always be Z-normalized and use 0, 3, 6 or 9 fractional digits. Offsets other than "Z" are also accepted. Examples: `"2014-10-02T15:01:23Z"` , `"2014-10-02T15:01:23.045123456Z"` or `"2014-10-02T15:01:23+05:30"` .

`etag` `string`

Optional. Used to perform consistent read-modify-write transactions. If provided, the request will only succeed if the etag matches the current value. Otherwise, an ABORTED error will be returned.

`displayName` `string`

Optional. The user-defined name of the SemanticGovernancePolicy.

`description` `string`

Optional. The description of the SemanticGovernancePolicy.

`naturalLanguageConstraint` `string`

Optional. The natural language constraint of the SemanticGovernancePolicy. Exactly one of this field and `toolCallRule` must be set.

`toolCallRule` `object ( `[`ToolCallRule`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies#ToolCallRule)` )`

Optional. A rule, written in Common Expression Language (CEL), that allows or blocks each call the agent makes to the MCP tool named in `mcpTools` . A policy that sets this field must have exactly one `mcpTools` entry, and that entry's `tools` must list exactly one tool. Exactly one of this field and `naturalLanguageConstraint` must be set.

`agent` `string`

Required. The name of the agent in Agent Registry that is affected by this policy. Format: `projects/{project}/locations/{location}/agents/{agent}`

`mcpTools[]` `object ( `[`SemanticGovernancePolicy.McpTool`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies#SemanticGovernancePolicy.McpTool)` )`

Optional. The McpTools that are affected by this policy.

`agentIdentity` `string`

Output only. Represents the principal of the agent, used by the Policy Decision Point (PDP) for governance checks. For more information, see <https://docs.cloud.google.com/agent-builder/agent-engine/agent-identity>

Format: `principal://TRUST_DOMAIN/NAMESPACE/AGENT_NAME`

Example: `principal://agents.global.org-ORGANIZATION_ID.system.id.goog/resources/aiplatform/projects/PROJECT_NUMBER/locations/LOCATION/reasoningEngines/AGENT_ENGINE_ID`

`agentResponseCustomization` `object ( `[`AgentResponseCustomization`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies#AgentResponseCustomization)` )`

Optional. Settings for customizing the agent's response to end users when this policy is evaluated, such as messages displayed when the policy denies a request.

`dryRun` `boolean`

Optional. If true, this policy is evaluated and its result is reported, but the policy is not enforced: a violation does not block the agent's action. Use this to validate a policy against real traffic before turning enforcement on. Defaults to `false` , meaning the policy is enforced.

This setting applies only to this policy. If the SemanticGovernancePolicyEngine for the project is itself in dry run, every policy behaves as dry run regardless of this field.

**JSON representation**

```
{
  "name": string,
  "createTime": string,
  "updateTime": string,
  "etag": string,
  "displayName": string,
  "description": string,
  "naturalLanguageConstraint": string,
  "toolCallRule": {
    object (ToolCallRule)
  },
  "agent": string,
  "mcpTools": [
    {
      object (SemanticGovernancePolicy.McpTool)
    }
  ],
  "agentIdentity": string,
  "agentResponseCustomization": {
    object (AgentResponseCustomization)
  },
  "dryRun": boolean
}
```

## ToolCallRule

A rule, written in Common Expression Language (CEL), over the arguments of each call to the MCP tool that the policy's `mcpTools` names. Calls are matched by tool name, so a tool with the same name on another MCP server is governed too. On every call to the tool, the runtime evaluates `normalizedExpression` : `true` allows the call and `false` denies it. If evaluation fails, the call is blocked. Evaluation fails, for example, when a call omits an argument that the expression reads and the tool's schema marks as required, or sends such an argument with the wrong type.

Fields

`parameters[]` `object ( `[`ToolCallRule.ParameterDeclaration`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies#ToolCallRule.ParameterDeclaration)` )`

Output only. A declaration for each tool argument that `expression` reads, derived from `toolDefinition` . Arguments the expression doesn't read are not declared and are not checked.

`expression` `string`

Required. The CEL expression, as written. It must evaluate to a boolean: `true` allows the call and `false` denies it. It reads an argument of the tool defined in `toolDefinition` as `toolCall.<name>` , and the text of the latest user turn that has text as `request.prompt` . An argument is readable only if its name is a valid CEL identifier, so an argument such as `user-id` can't be read. For example: `toolCall.amount <= 100 && toolCall.currency == "USD"` .

`normalizedExpression` `string`

Output only. The expression the runtime evaluates: `expression` with each integer literal that is compared with a `DOUBLE` value rewritten as a double (for example, `100` becomes `100.0` ). Equal to `expression` when nothing needs rewriting.

`tool_schema` `Union type`

Where the tool's schema comes from. Required: a rule must set one member. The following is a list of mutually exclusive fields. At most one of the fields will be set in a response:

`toolDefinition` `object ( `[`Struct`](https://protobuf.dev/reference/protobuf/google.protobuf/#struct)` format)`

Optional. The definition of the tool the rule governs, as the MCP server returns it in a `tools/list` result: an object with the tool's `name` and its `inputSchema` , a JSON Schema. `name` must match the tool in the policy's `mcpTools` . The server reads `inputSchema` to derive `parameters` , and stores the definition so that an update can change `expression` alone. Other members of the object are kept but not read.

End of mutually exclusive fields.

**JSON representation**

```
{
  "parameters": [
    {
      object (ToolCallRule.ParameterDeclaration)
    }
  ],
  "expression": string,
  "normalizedExpression": string,

  // tool_schema
  "toolDefinition": {
    object
  }
  // Union type
}
```

## ToolCallRule.ParameterDeclaration

The declaration of one tool argument that `expression` reads, derived from the tool's input schema in `toolDefinition` .

Fields

`name` `string`

Output only. The argument's name in the tool's input schema. The expression reads a top-level argument as `toolCall.<name>` , and a property of an object argument as `toolCall.<argument>.<name>` .

`type` `enum ( `[`ToolCallRule.ParameterDeclaration.Type`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies#ToolCallRule.ParameterDeclaration.Type)` )`

Output only. The type the argument must have.

`elementType` `enum ( `[`ToolCallRule.ParameterDeclaration.Type`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies#ToolCallRule.ParameterDeclaration.Type)` )`

Output only. The type of the elements of a `LIST` : `STRING` , `INT` , `DOUBLE` , `BOOL` , or `TIMESTAMP` . Set only when `type` is `LIST` .

`fields[]` `object ( `[`ToolCallRule.ParameterDeclaration`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies#ToolCallRule.ParameterDeclaration)` )`

Output only. The properties of an object that the expression reads. Set only when `type` is `MESSAGE` .

`required` `boolean`

Output only. Whether a tool call must send a non-null value for the argument. `true` only when the tool's input schema lists the argument as required and its schema doesn't allow null. When `false` , a call can omit the argument or send it as null, so the expression must use `has()` before it reads the argument, for example `!has(toolCall.limit) || toolCall.limit <= 10` . When `true` , a call that omits the argument or sends null is blocked.

**JSON representation**

```
{
  "name": string,
  "type": enum (ToolCallRule.ParameterDeclaration.Type),
  "elementType": enum (ToolCallRule.ParameterDeclaration.Type),
  "fields": [
    {
      object (ToolCallRule.ParameterDeclaration)
    }
  ],
  "required": boolean
}
```

## ToolCallRule.ParameterDeclaration.Type

The type of a declared argument, named for the Common Expression Language (CEL) type that `expression` sees. More values can be added in the future.

| Enums              |                                                           |
|--------------------|-----------------------------------------------------------|
| `TYPE_UNSPECIFIED` | Not specified. A declaration must set a type.             |
| `STRING`           | A string.                                                 |
| `INT`              | A 64-bit signed integer.                                  |
| `DOUBLE`           | A double-precision floating-point number.                 |
| `BOOL`             | A boolean.                                                |
| `TIMESTAMP`        | A timestamp, sent in the tool call as an RFC 3339 string. |
| `LIST`             | A list. `elementType` gives the type of its elements.     |
| `MESSAGE`          | An object. `fields` declares its properties.              |

## SemanticGovernancePolicy.McpTool

Represents a governance policy applied to MCP tools used by an Agent.

Fields

`mcpServer` `string`

Required. The resource name of the McpServer in Agent Registry that is affected by this policy. Format: `projects/{project}/locations/{location}/mcpServers/{mcpServer}`

`tools[]` `string`

Required. The names of the tools on `mcpServer` that this policy governs, as the MCP server returns them in a `tools/list` result (for example, `issue_refund` ). These are tool names, not resource names. Exactly one tool must be specified. For a policy with `toolCallRule` , the name can't contain `/` or leading or trailing whitespace, and must match the `name` in the rule's `toolDefinition` .

**JSON representation**

```
{
  "mcpServer": string,
  "tools": [
    string
  ]
}
```

## AgentResponseCustomization

Customizes the agent's response to the end user when a `SemanticGovernancePolicy` is evaluated (for example, with a custom message shown on denial).

Fields

`denialMessage` `string`

Optional. Custom message shown to the end user when the policy check results in a denial. Use this to explain the rationale to the user. Max 1000 characters.

**JSON representation**

```
{
  "denialMessage": string
}
```

| Methods                                                                                                                                                |                                                       |
|--------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------|
| [`create`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies/create) | Creates a SemanticGovernancePolicy.                   |
| [`delete`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies/delete) | Deletes a SemanticGovernancePolicy.                   |
| [`get`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies/get)       | Gets a SemanticGovernancePolicy.                      |
| [`list`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies/list)     | Lists SemanticGovernancePolicies in a given location. |
| [`patch`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/projects.locations.semanticGovernancePolicies/patch)   | Updates a SemanticGovernancePolicy.                   |
