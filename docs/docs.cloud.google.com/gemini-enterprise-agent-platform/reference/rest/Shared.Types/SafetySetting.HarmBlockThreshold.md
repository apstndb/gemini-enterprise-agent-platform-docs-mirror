---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/Shared.Types/SafetySetting.HarmBlockThreshold
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/rest/Shared.Types/SafetySetting.HarmBlockThreshold
title: SafetySetting.HarmBlockThreshold
description: Gemini platform is a central console designed for platform and security administrators to build, scale, monitor, optimize, and govern the entire lifecycle of AI agents.
data_source: docs.cloud.google.com
---

Thresholds for blocking content based on harm probability.

| Enums                              |                                                               |
|------------------------------------|---------------------------------------------------------------|
| `HARM_BLOCK_THRESHOLD_UNSPECIFIED` | The harm block threshold is unspecified.                      |
| `BLOCK_LOW_AND_ABOVE`              | Block content with a low harm probability or higher.          |
| `BLOCK_MEDIUM_AND_ABOVE`           | Block content with a medium harm probability or higher.       |
| `BLOCK_ONLY_HIGH`                  | Block content with a high harm probability.                   |
| `BLOCK_NONE`                       | Do not block any content, regardless of its harm probability. |
| `OFF`                              | Turn off the safety filter entirely.                          |
