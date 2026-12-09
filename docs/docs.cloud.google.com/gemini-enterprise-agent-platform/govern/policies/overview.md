---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/overview
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/overview
title: Policies overview
description: Learn about policies to govern agent interactions.
data_source: docs.cloud.google.com
---

> **Note:** We recommend that you instead [use Unified Access Policies (UAPs)](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/overview-uap) to manage access to Agent Gateway.

You can define, apply, and manage policies that govern agent interactions.

You can use the following policy types to manage agent interactions:

- [Use Identity and Access Management (IAM) policies to govern agentic communication](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/iam-overview) .

- [Use token management policies to monitor and enforce shared large language model (LLM) token budgets across agentic traffic](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/token-management-overview) ( [Preview](https://cloud.google.com/products#product-launch-stages) ).

- [Use semantic governance policies to govern traffic between agents, Model Context Protocol (MCP) servers, and other tools](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/semantic-governance-overview) ( [Preview](https://cloud.google.com/products#product-launch-stages) ).

## Use IAM policies to govern agentic communication

You can create IAM allow policies and deny policies that Agent Gateway uses to more securely govern agentic communication between your agents and other services, including other agents, MCP servers, and endpoints. Agent Gateway uses Identity-Aware Proxy (IAP) to enforce the policies.

For detailed information about IAM policies for Agent Gateway, see [IAM policies overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/iam-overview) . To create an IAM policy, see [Create IAM policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-iam-policies) .

## Use token management policies

> **Preview**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

Token management policies let you monitor and attribute LLM token usage and enforce shared token budgets across your AI agents. By configuring token aggregation policies and token budget policies on an Agent Gateway, you can help prevent single agents or tenants from exhausting shared model quotas. Set hourly or daily reset windows across model providers, track usage and estimated spend in Cloud Monitoring, and view threshold alerts in Cloud Logging.

To learn more about token management policies, see [Token management policies overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/token-management-overview) . To configure token management policies, see [Configure token management policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-token-management) .

## Use semantic governance policies

Semantic governance policies provide a natural language-based security and compliance layer that helps ensure an AI agent's tool invocations align with both user intent and organizational business constraints. While security mechanisms like IAM are static, semantic governance policies handle the non-deterministic nature of Large Language Models (LLMs) by allowing administrators to define security and business rules using Natural Language Constraints (NLC).

To learn more about semantic governance policies, see [Semantic governance policies overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/semantic-governance-overview) . To configure semantic governance policies, see [Configure semantic governance policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-semantic-governance) .

## What's next

Codelab

### [Codelab: Secure cross-cloud agentic AI applications](https://codelabs.developers.google.com/next26/aiinfra-learning-pod/screen1-securing-cross-cloud-agentic)

Learn how to secure your agentic applications in the Securing Cross-Cloud Agentic AI Applications codelab.

Overview

### [Agent Gateway overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/agent-gateway-overview)

Get an overview of Agent Gateway.

Guide

### [Security controls](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/security-controls)

Learn about security controls for Google Agent Platform.
