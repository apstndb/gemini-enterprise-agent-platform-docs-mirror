---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/observability
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/observability
title: Configure cross-cloud agent observability
description: Configure observability and telemetry for Agent Gateway for cross-cloud using Agent Gateway access logs and Cloud Logging.
data_source: docs.cloud.google.com
---

> **Preview**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

> **Request access:** Agent Gateway for cross-cloud is available in Limited Preview. To use this feature, complete the [access request form](https://docs.google.com/forms/d/e/1FAIpQLSeUpnNRtYQjLRblii-KoUbJJ7DjEV6fvQAfO21IAXgVSqFjpw/viewform) .

[Agent Gateway for cross-cloud](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/overview) lets you monitor agent traffic, policy decisions, and distributed traces across Kubernetes clusters in Gemini Enterprise Agent Platform. When you [install the control plane](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/setup#install-control-plane) , the [Google-Built OpenTelemetry Collector](https://docs.cloud.google.com/stackdriver/docs/instrumentation/google-built-otel) starts automatically to export telemetry to Cloud Logging and Cloud Trace.

You don't need to configure telemetry pipelines, edit Envoy logging settings, or add cloud metadata attributes. [Agent Gateway access logs](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/observability#access-logs) and the [gateway observability dashboard](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/observability#view-dashboards) work automatically. The one setup step is to [configure your agents to emit traces](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/observability#agent-traces) if you want to inspect trace spans.

## How cross-cloud observability works

The collector runs as a `ClusterIP` service in the `geap-system` namespace, receiving in-cluster OTLP traffic on TCP ports `4317` (gRPC) and `4318` (HTTP). It requires no inbound internet ports and exports telemetry outbound over TLS on TCP port `443` using Workload Identity Federation. During Preview, gateway observability covers outbound agent traffic alongside agent-emitted trace spans.

## View Agent Gateway access logs

You don't need to customize Envoy's bootstrap configuration or define an access log schema. Google Cloud automatically configures each proxy to capture HTTP request metadata along with MCP and Agent Registry context and sends those logs to Cloud Logging under the [`networkservices.googleapis.com/AgentGateway` resource type](https://docs.cloud.google.com/logging/docs/api/v2/resource-list#tag_networkservices.googleapis.com/AgentGateway) .

After you complete [gateway setup](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/setup) and [agent deployment](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/deploy-agents) , gateway access logs populate with no additional configuration. Each `networkservices.googleapis.com/agent_gateway_hybrid_access` entry includes the following fields:

- **HTTP and proxy metadata** : Top-level `httpRequest` fields (method, URL, `status` , and `latency` ) and `jsonPayload` connection fields ( `tlsSniHostname` , `upstream_cluster` , `response_flags` , and `response_code_details` ).
- **Agent and MCP context ( `jsonPayload.agentGatewayInfo` )** : `agentRegistryResource` and `destinationUrn` when the destination matches a resource in Agent Registry, and `mcpInfo` ( `method` and `parameter` , such as the tool name for `tools/call` ) for MCP requests.

If you bind [IAP or Model Armor policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/enforce-policies#centralized-cloud-policies) , blocked requests return an HTTP error status (such as `403` ), which is recorded in `httpRequest.status` . For IAP bindings, including `DRY_RUN` evaluations, IAP logs the agent's federated workload identity ( `principal_subject` ) and authorization verdict in Cloud Audit Logs ( `cloudaudit.googleapis.com/data_access` ).

To read the access logs, use the Logs Explorer or the gcloud CLI:

### Console

1.  In the Google Cloud console, go to the **Logs Explorer** page.

2.  Select your Google Cloud project in the project picker.

3.  Click the **Show query** toggle.

4.  Paste the following query into the query pane:

    ```
    resource.type="networkservices.googleapis.com/AgentGateway"
    resource.labels.location="LOCATION"
    log_id("networkservices.googleapis.com/agent_gateway_hybrid_access")
    ```

    Replace the following:

    - `LOCATION` : the region where you [registered the cluster](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/setup#register-cluster) .

5.  Click **Run query** .

### gcloud CLI

Run the following command:

```
gcloud logging read \
  'resource.type="networkservices.googleapis.com/AgentGateway"
  resource.labels.location="LOCATION"
  logName="projects/PROJECT_ID/logs/networkservices.googleapis.com%2Fagent_gateway_hybrid_access"' \
  --project=PROJECT_ID
```

Replace the following:

- `LOCATION` : the region where you [registered the cluster](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/setup#register-cluster) .
- `PROJECT_ID` : your Google Cloud project ID.

### Filter logs for a specific gateway

If you have multiple gateways in the same location, add the following line to your query filter to show logs for a specific gateway:

```
resource.labels.gateway_name="HASHED_GATEWAY_NAME"
```

The controller assigns a generated, hashed name to each backing Google Cloud `AgentGateway` resource and stores it in an annotation on the Kubernetes `GCPAgentGateway` resource. To get the value for `HASHED_GATEWAY_NAME` , query the `GCPAgentGateway` resource:

```
kubectl get gcpagentgateway GATEWAY_NAME \
    --namespace=GATEWAY_NAMESPACE \
    -o jsonpath='{.metadata.annotations.networkservices\.googleapis\.com/agent-gateway}'
```

Replace the following:

- `GATEWAY_NAME` : the name of your `GCPAgentGateway` Kubernetes resource.
- `GATEWAY_NAMESPACE` : the namespace of your `GCPAgentGateway` Kubernetes resource.

## View dashboards and traces

You can monitor cross-cloud gateways and agents using the following views in the Google Cloud console.

### Agent Gateway dashboard

When you open a gateway's details and select the **Observability** tab, you can view request scorecards, authorization failure charts, and egress traffic tables derived from gateway access logs. To populate the charts, [upgrade the `_Default` log bucket to Observability Analytics](https://docs.cloud.google.com/logging/docs/buckets#upgrade-bucket) .

Unlike Google Cloud-hosted gateways, cross-cloud gateways omit the Identity and Access Management (IAM) (IAM) denials table. That table only tracks Google Cloud API permission denials for Reasoning Engine principals, whereas cross-cloud Kubernetes agents authenticate using Workload Identity Federation. Gateway and IAP denials still appear in the dashboard's authorization failure charts and traffic tables. For general dashboard details, see [Observability dashboard](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/monitor-agent-gateway#observability-dashboard) .

### Agent Registry dashboards

To inspect usage and trace data for a registered agent in Agent Registry, open its details page and select the **Observability** and **Traces** tabs:

- **Observability** : Displays session counts, latency percentiles, and token usage, with detailed sections for **Models** , **Tools** , **Usage** , and **Logs** . The **Overview** , **Models** , **Tools** , and **Usage** charts populate after you [configure your agents to emit traces](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/observability#agent-traces) .
- **Traces** : Displays span trees, conversation flows, inputs, and outputs. This tab is empty until you [configure your agents to emit traces](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/observability#agent-traces) .

For details about using these tabs, see [Observability overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/observability/overview) and [View agent traces](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/observability/traces) .

To map a registered agent back to its Kubernetes `Deployment` , list the `agentregistry.cloud.google.com/service-uri` annotations on your workloads as described in [Find the registered service resource](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/deploy-agents#find-service-resource) . If you [configure your agents to emit traces](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/observability#agent-traces) , you can also inspect Kubernetes workload metadata directly on span attributes in the **Traces** tab.

## Configure agents to emit traces

You can instrument your agents to emit trace spans that follow the OpenTelemetry [semantic conventions for generative AI agent spans](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/) . The in-cluster collector receives these spans and exports them to Cloud Trace.

You don't need to hardcode Agent Registry identifiers or Kubernetes labels in your application. The collector populates `gen_ai.main_agent.id` , `cloud.resource.id` , `gen_ai.main_agent.name` , Kubernetes workload metadata, and `cloud.provider` attributes. These attributes let Trace correlate spans with your registered agent. However, you must make sure that your agent workload is [registered in Agent Registry](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/deploy-agents#annotate-workloads) .

To send spans to the collector, point your agent's OpenTelemetry exporter to one of the following in-cluster OTLP endpoints:

- **gRPC** : `http://gboc.geap-system.svc.cluster.local:4317`
- **HTTP** : `http://gboc.geap-system.svc.cluster.local:4318`

> **Note:** Route OpenTelemetry traffic through the Agent Gateway for cross-cloud proxy rather than bypassing it with `NO_PROXY` . As with other governed connections, don't include `gboc.geap-system.svc.cluster.local` or wildcard `.cluster.local` and `.svc` suffixes in `NO_PROXY` , and attach the projected KSA token in the `Proxy-Authorization` header. For details, see [Attach projected KSA OIDC tokens](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/deploy-agents#attach-projected-tokens) and [Route agent traffic](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/deploy-agents#route-traffic) .

### Configure a forward-proxy exporter

Stock OpenTelemetry SDKs can't route OTLP traffic through the Agent Gateway for cross-cloud proxy using only `HTTP_PROXY` and `HTTPS_PROXY` environment variables:

- Stock exporters don't read `/var/run/secrets/tokens/ksa-token` and send it as `Proxy-Authorization` . A static header also fails when the hourly projected KSA token rotates, and gRPC's built-in proxy handshaker doesn't send bearer tokens.
- The gateway's port `8443` listener requires HTTP `CONNECT` tunnels, whereas the collector endpoints use plaintext `http://` . Standard HTTP clients send `http://` requests through a proxy as plain forwarded requests instead of `CONNECT` tunnels.

Instead, configure your exporter with a custom dialer or transport that opens a TCP connection to `GATEWAY_NAME `` . `` GATEWAY_NAMESPACE `` .svc.cluster.local:8443` , issues an HTTP `CONNECT` request with a freshly read `Proxy-Authorization` bearer token for each new connection, and sends plaintext OTLP over that tunnel.

The following Go snippet is an illustrative example of this pattern for OTLP over HTTP ( `http/protobuf` ) and OTLP over gRPC:

```
const (
    gatewayAddr  = "GATEWAY_NAME.GATEWAY_NAMESPACE.svc.cluster.local:8443"
    ksaTokenPath = "/var/run/secrets/tokens/ksa-token"
)

// dialViaGateway opens a CONNECT tunnel to addr through the Agent Gateway.
func dialViaGateway(ctx context.Context, _, addr string) (net.Conn, error) {
    tok, err := os.ReadFile(ksaTokenPath)
    if err != nil {
        return nil, err
    }
    var d net.Dialer
    conn, err := d.DialContext(ctx, "tcp", gatewayAddr)
    if err != nil {
        return nil, err
    }
    fmt.Fprintf(conn,
        "CONNECT %s HTTP/1.1\r\nHost: %s\r\nProxy-Authorization: Bearer %s\r\n\r\n",
        addr, addr, strings.TrimSpace(string(tok)))
    resp, err := http.ReadResponse(
        bufio.NewReader(conn), &http.Request{Method: http.MethodConnect})
    if err == nil {
        resp.Body.Close()
    }
    if err != nil || resp.StatusCode != http.StatusOK {
        conn.Close()
        return nil, fmt.Errorf("CONNECT %s via Agent Gateway failed: %v %v", addr, resp, err)
    }
    return conn, nil
}

// OTLP over HTTP (http/protobuf).
httpExporter, err := otlptracehttp.New(ctx,
    otlptracehttp.WithEndpointURL("http://gboc.geap-system.svc.cluster.local:4318"),
    otlptracehttp.WithHTTPClient(&http.Client{
        Transport: &http.Transport{DialContext: dialViaGateway},
    }),
)

// OTLP over gRPC.
grpcExporter, err := otlptracegrpc.New(ctx,
    otlptracegrpc.WithEndpoint("passthrough:///gboc.geap-system.svc.cluster.local:4317"),
    otlptracegrpc.WithInsecure(),
    otlptracegrpc.WithDialOption(
        grpc.WithNoProxy(), // The dialer opens the CONNECT tunnel directly.
        grpc.WithContextDialer(func(ctx context.Context, addr string) (net.Conn, error) {
            return dialViaGateway(ctx, "tcp", addr)
        }),
    ),
)
```

Replace the following:

- `GATEWAY_NAME` : the name of the `GCPAgentGateway` resource that you [created during setup](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/setup#create-gateway) .
- `GATEWAY_NAMESPACE` : the namespace of the `GCPAgentGateway` resource.

Any language or OpenTelemetry client library works as long as you configure a custom transport or dialer that sends HTTP `CONNECT` to the gateway's port `8443` forward-proxy listener with a freshly read `Proxy-Authorization: Bearer` token on each new connection.

### Set environment variables for transparent proxy mode

If your service mesh or network stack intercepts outbound traffic in transparent proxy mode (port `80` ) and handles `Proxy-Authorization` token injection outside the SDK, you can configure standard OpenTelemetry environment variables:

To export over gRPC:

```
env:
- name: OTEL_EXPORTER_OTLP_ENDPOINT
  value: "http://gboc.geap-system.svc.cluster.local:4317"
- name: OTEL_EXPORTER_OTLP_PROTOCOL
  value: "grpc"
```

To export over HTTP:

```
env:
- name: OTEL_EXPORTER_OTLP_ENDPOINT
  value: "http://gboc.geap-system.svc.cluster.local:4318"
- name: OTEL_EXPORTER_OTLP_PROTOCOL
  value: "http/protobuf"
```

For framework instrumentation guides, including LangGraph and Agent Development Kit (ADK), and for instructions on storing multimodal prompts and responses in Cloud Storage, see [Observability for AI agent developers](https://docs.cloud.google.com/stackdriver/docs/opentelemetry/ai-agent-developers) and [Collect and view multimodal prompts and responses](https://docs.cloud.google.com/stackdriver/docs/instrumentation/collect-view-multimodal-prompts-responses) .

## What's next

- [Review the Agent Gateway for cross-cloud overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/overview)
- [Enforce cross-cloud governance policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/governance/agent-gateway-cross-cloud/enforce-policies)
- [Monitor Agent Gateway traffic](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/monitor-agent-gateway)
- [View agent traces](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/observability/traces)
