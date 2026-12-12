---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/cross-cloud/upgrade
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/cross-cloud/upgrade
title: Upgrade Agent Gateway for cross-cloud
description: Learn how to upgrade the Agent Gateway for cross-cloud control plane and data-plane gateways on standard Kubernetes clusters.
data_source: docs.cloud.google.com
---

> **Preview**
>
> This feature is subject to the "Pre-GA Offerings Terms" in the General Service Terms section of the [Service Specific Terms](https://docs.cloud.google.com/terms/service-terms#1) . Pre-GA features are available "as is" and might have limited support. For more information, see the [launch stage descriptions](https://cloud.google.com/products/#product-launch-stages) .

> **Request access:** Agent Gateway for cross-cloud is available in Limited Preview. To use this feature, complete the [access request form](https://docs.google.com/forms/d/e/1FAIpQLSeUpnNRtYQjLRblii-KoUbJJ7DjEV6fvQAfO21IAXgVSqFjpw/viewform) .

You can upgrade Agent Gateway for cross-cloud on standard Kubernetes clusters to apply controller, telemetry, and proxy updates in Gemini platform. This guide shows cluster administrators how to upgrade to a target release version, such as `0.1.2-preview` . If you haven't deployed a gateway yet, see [Set up Agent Gateway for cross-cloud](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/cross-cloud/setup) .

Upgrading Agent Gateway for cross-cloud involves two stages, completed in order:

- **Upgrade the control plane** : Update the `agent-governance-cross-cloud` Helm release in the `geap-system` namespace.
- **Upgrade data-plane gateway deployments** : List and delete existing agent gateway `Deployment` workloads, and then restart the `agent-governance-cross-cloud-controller` controller so that it re-creates them.

## Inspect your installed configuration

Before you modify your cluster, review your existing control plane Helm release and values:

1.  Inspect the installed control plane Helm release in the `geap-system` namespace:

    ```
    helm list --namespace geap-system
    ```

2.  Review the Helm values configured on the existing release:

    ```
    helm get values agent-governance-cross-cloud --namespace geap-system
    ```

    Note your `gcp.*` settings, including `gcp.orgId` , and any `k8s.tolerations` configuration.

## Upgrade the control plane

Upgrade the `agent-governance-cross-cloud` Helm chart in the `geap-system` namespace to update the `agent-governance-cross-cloud-controller` controller and the Google-Built OpenTelemetry Collector.

1.  Run the following `helm upgrade` command with the values matching your initial installation. If you use custom pod tolerations, include your tolerations YAML file with the `--values` parameter, as described in [Install the control plane Helm chart](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/cross-cloud/setup#install-control-plane) :

    > **Caution:** All flags in this command are necessary to preserve your existing configuration, especially the organization ID and any custom pod tolerations. If you omit any of the required settings, the upgrade fails. If you omit the organization ID or pod tolerations, Helm resets them to empty values, which changes workload identity principals or drops your tolerations.

    ```
    helm upgrade agent-governance-cross-cloud \
        oci://gcr.io/gke-release/agent-governance-cross-cloud \
        --version 0.1.2-preview \
        --namespace geap-system \
        --set gcp.projectId=PROJECT_ID \
        --set-string gcp.projectNumber=PROJECT_NUMBER \
        --set-string gcp.orgId=ORGANIZATION_ID \
        --set gcp.location=LOCATION \
        --set gcp.registeredCluster=CLUSTER_NAME \
        --set gcp.workloadIdentityPool=POOL_ID \
        --set gcp.identityProvider=PROVIDER_ID
    ```

    Replace the following:

    - `PROJECT_ID` : your Google Cloud project ID.
    - `PROJECT_NUMBER` : your Google Cloud project number.
    - `ORGANIZATION_ID` : the ID of your Google Cloud organization. If your project isn't associated with an organization, omit the `--set-string gcp.orgId` flag.
    - `LOCATION` : the region where you [registered the cluster](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/cross-cloud/setup#register-cluster) , such as `us-central1` .
    - `CLUSTER_NAME` : the name of the registered cluster.
    - `POOL_ID` : the ID of the [workload identity pool](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/cross-cloud/setup#create-pool-provider) .
    - `PROVIDER_ID` : the ID of the [workload identity pool provider](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/cross-cloud/setup#create-pool-provider) .

    After the Helm upgrade completes, verify the control plane update.

2.  Wait for the controller deployment to become ready:

    ```
    kubectl rollout status deployment/agent-governance-cross-cloud-controller \
        --namespace geap-system --timeout=180s
    ```

3.  Wait for the telemetry collector deployment to become ready:

    ```
    kubectl rollout status deployment/gboc \
        --namespace geap-system --timeout=180s
    ```

## Upgrade data-plane gateway deployments

Each `GCPAgentGateway` custom resource creates an Agent Gateway data-plane `Deployment` labeled `app.kubernetes.io/name=agent-gateway` and `app.kubernetes.io/managed-by=agent-governance-cross-cloud-controller` . Each gateway pod runs two containers: the `agent-gateway` proxy and the Agent Identity Runtime sidecar.

To upgrade your data-plane gateways, list and delete the existing gateway `Deployment` workloads, and then restart the controller so that it recreates them from the `0.1.2-preview` template. Re-creating the deployments applies all manifest updates, including container images, startup flags, probes, volumes, and tolerations.

> **Caution:** Deleting a gateway `Deployment` discards your custom configuration, such as CA trust settings for private or self-signed destinations. After the controller re-creates each `Deployment` , re-apply your custom configuration using the updated `agent-gateway` container image, as described in [Trust private CAs for destinations](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/cross-cloud/deploy-agents#trust-destination-ca) .

1.  List all your existing data-plane gateway deployments across all namespaces to identify their names, namespaces, and current container images:

    ```
    kubectl get deployments --all-namespaces \
        --selector=app.kubernetes.io/name=agent-gateway,app.kubernetes.io/managed-by=agent-governance-cross-cloud-controller \
        -o wide
    ```

2.  Delete the existing gateway `Deployment` workloads. Choose one of the following options:

    - Delete all gateway deployments across all namespaces:

      ```
      kubectl get deployments --all-namespaces \
          --selector=app.kubernetes.io/name=agent-gateway,app.kubernetes.io/managed-by=agent-governance-cross-cloud-controller \
          --no-headers \
          -o custom-columns=NAMESPACE:.metadata.namespace,NAME:.metadata.name \
        | while read -r ns name; do
            kubectl delete deployment "$name" --namespace "$ns"
          done
      ```

    - Delete a single gateway deployment:

      ```
      kubectl delete deployment GATEWAY_NAME \
          --namespace GATEWAY_NAMESPACE
      ```

      Replace the following:

      - `GATEWAY_NAME` : the name of the `GCPAgentGateway` resource and gateway `Deployment` .
      - `GATEWAY_NAMESPACE` : the dedicated namespace where the gateway runs.

3.  Restart the `agent-governance-cross-cloud-controller` controller to re-create the deleted gateway deployments:

    ```
    kubectl rollout restart deployment/agent-governance-cross-cloud-controller \
        --namespace geap-system
    ```

    Wait for the controller deployment to become ready:

    ```
    kubectl rollout status deployment/agent-governance-cross-cloud-controller \
        --namespace geap-system --timeout=180s
    ```

## Verify the upgrade

Confirm that every data-plane gateway deployment is ready, runs the target container images, and reports a reconciled status:

1.  Wait for each gateway deployment to become ready:

    ```
    kubectl rollout status deployment/GATEWAY_NAME \
        --namespace GATEWAY_NAMESPACE \
        --timeout=300s
    ```

    Replace the following:

    - `GATEWAY_NAME` : the name of the gateway `Deployment`
    - `GATEWAY_NAMESPACE` : the namespace of the gateway `Deployment`

2.  Inspect all gateway deployments and verify that the `IMAGES` column shows `gcr.io/gke-release/agent-governance-cross-cloud/agent-gateway:0.1.2-preview` and `gcr.io/gke-release/agent-governance-cross-cloud/air:0.1.2-preview` :

    ```
    kubectl get deployments --all-namespaces \
        --selector=app.kubernetes.io/name=agent-gateway,app.kubernetes.io/managed-by=agent-governance-cross-cloud-controller \
        -o wide
    ```

3.  Verify that all `GCPAgentGateway` custom resources remain reconciled:

    ```
    kubectl get gcpagentgateways --all-namespaces
    ```

    Wait for a re-created gateway to report the `Reconciled=True` condition:

    ```
    kubectl wait --for=condition=Reconciled=True \
        gcpagentgateway/GATEWAY_NAME \
        --namespace GATEWAY_NAMESPACE \
        --timeout=300s
    ```

> **Note:** After a gateway deployment is re-created or restarted, the `Reconciled` condition can report `True` while configuration initializes. The proxy can take up to two minutes to start accepting connections on port `8443` . Wait before you send traffic, or configure clients to retry failed requests.

## What's next

- To deploy and register new agent workloads, see [Deploy and register cross-cloud agents](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/cross-cloud/deploy-agents) .
- To configure safety and access controls, see [Enforce cross-cloud governance policies](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/cross-cloud/enforce-policies) .
- To monitor gateway traffic and agent traces, see [Configure cross-cloud agent observability](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/cross-cloud/observability) .
- To review the architecture and deployment model, see the [Agent Gateway for cross-cloud overview](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/gateways/cross-cloud/overview) .
