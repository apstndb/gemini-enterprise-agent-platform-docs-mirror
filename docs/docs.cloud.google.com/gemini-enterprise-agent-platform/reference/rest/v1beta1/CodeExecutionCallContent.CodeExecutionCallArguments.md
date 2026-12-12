---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/CodeExecutionCallContent.CodeExecutionCallArguments
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/CodeExecutionCallContent.CodeExecutionCallArguments
title: CodeExecutionCallContent.CodeExecutionCallArguments
description: Gemini platform is a central console designed for platform and security administrators to build, scale, monitor, optimize, and govern the entire lifecycle of AI agents.
data_source: docs.cloud.google.com
---

The arguments to pass to the code execution.

Fields

`language` `enum ( `[`CodeExecutionCallContent.CodeExecutionCallArguments.Language`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/v1beta1/CodeExecutionCallContent.CodeExecutionCallArguments#CodeExecutionCallContent.CodeExecutionCallArguments.Language)` )`

Programming language of the `code` .

`code` `string`

The code to be executed.

**JSON representation**

```
{
  "language": enum (CodeExecutionCallContent.CodeExecutionCallArguments.Language),
  "code": string
}
```

## CodeExecutionCallContent.CodeExecutionCallArguments.Language

Supported programming languages for the generated code.

| Enums                  |                                                      |
|------------------------|------------------------------------------------------|
| `LANGUAGE_UNSPECIFIED` | Unspecified language. This value should not be used. |
| `PYTHON`               | Python \>= 3.10, with numpy and simpy available.     |
