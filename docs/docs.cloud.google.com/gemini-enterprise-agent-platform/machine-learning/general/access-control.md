---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control
title: Gemini platform access control with IAM
description: Control access to Gemini platform resources with IAM.
data_source: docs.cloud.google.com
---

This page describes how to use [Identity and Access Management (IAM)](https://docs.cloud.google.com/iam/docs) to manage access to Gemini platform resources. To manage access to Gemini Enterprise Agent Platform Workbench instances, see [Agent Platform Workbench instances access control](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/iam) .

## Overview

Gemini platform uses IAM to manage access to resources. When you plan access control for your resources, consider the following:

- You can manage access at the project level or resource level. Project-level access applies to all of the resources in that project. Access to a specific resource only applies to that resource. See [Project-level versus resource-level access](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#resource-policy) .

- You grant access by assigning IAM roles to principals. Predefined roles are available to make it easier to set up access, but custom roles are recommended because you create them, so you can limit their access to only the permissions that are required. See [IAM roles](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#roles) .

## IAM roles

There are different types of IAM roles that can be used in Gemini platform:

- [Custom roles](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#custom-roles) let you choose a specific set of permissions, create your own role with those permissions, and grant the role to users in your organization.

- [Predefined roles](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#predefined-roles) let you grant a set of related permissions to your Gemini platform resources at the project level.

- [Basic roles](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#basic-roles) (Owner, Editor, and Viewer) provide access control to your Gemini platform resources at the project level, and are common to all Google Cloud services.

To add, update, or remove these roles in your Gemini platform project, see the documentation on [granting, changing, and revoking access](https://docs.cloud.google.com/iam/docs/granting-changing-revoking-access) .

### Custom roles

Custom roles let you choose a specific set of permissions, create your own role with those permissions, and grant the role to users in your organization. For more information, see [Understanding IAM custom roles](https://docs.cloud.google.com/iam/docs/roles-overview#custom) .

### Use custom roles to grant least-privilege permissions

Predefined roles often contain more permissions than you need. You can create custom roles to grant your principals only the specific permissions that are required.

For example, you can create a custom role with the `aiplatform.endpoints.predict` permission, and then assign the role to a service account on an endpoint. This grants the service account the ability to call the endpoint for predictions, but not the ability of controlling the endpoint.

> **Note:** When using custom roles, granting the `aiplatform.endpoints.deploy` permission might allow a user to export other deployed or deployable models from the project. If you want to grant the ability to deploy specific models but not others, we recommend using separate projects.

### Predefined roles for Gemini platform

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Role</th>
<th>Permissions</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Agent Platform Administrator
<p>( <code>roles/ aiplatform.admin</code> )</p>
<p>Grants full access to all resources in Agent Platform.</p></td>
<td><p><code>aiplatform. agentAnomalyDetectionScopes.*</code></p>
<ul>
<li><code>aiplatform. agentAnomalyDetectionScopes. create</code></li>
<li><code>aiplatform. agentAnomalyDetectionScopes. delete</code></li>
<li><code>aiplatform. agentAnomalyDetectionScopes. get</code></li>
<li><code>aiplatform. agentAnomalyDetectionScopes. list</code></li>
</ul>
<p><code>aiplatform.agentExamples.*</code></p>
<ul>
<li><code>aiplatform. agentExamples. create</code></li>
<li><code>aiplatform. agentExamples. delete</code></li>
<li><code>aiplatform.agentExamples.get</code></li>
<li><code>aiplatform.agentExamples.list</code></li>
<li><code>aiplatform. agentExamples. update</code></li>
</ul>
<p><code>aiplatform.agents.create</code></p>
<p><code>aiplatform.agents.search</code></p>
<p><code>aiplatform. analyzedInvocations.*</code></p>
<ul>
<li><code>aiplatform. analyzedInvocations. get</code></li>
<li><code>aiplatform. analyzedInvocations. list</code></li>
</ul>
<p><code>aiplatform.analyzedSessions.*</code></p>
<ul>
<li><code>aiplatform. analyzedSessions. aggregate</code></li>
<li><code>aiplatform. analyzedSessions. get</code></li>
<li><code>aiplatform. analyzedSessions. list</code></li>
</ul>
<p><code>aiplatform.annotationSpecs.*</code></p>
<ul>
<li><code>aiplatform. annotationSpecs. create</code></li>
<li><code>aiplatform. annotationSpecs. delete</code></li>
<li><code>aiplatform.annotationSpecs.get</code></li>
<li><code>aiplatform. annotationSpecs. list</code></li>
<li><code>aiplatform. annotationSpecs. update</code></li>
</ul>
<p><code>aiplatform.annotations.*</code></p>
<ul>
<li><code>aiplatform.annotations.create</code></li>
<li><code>aiplatform.annotations.delete</code></li>
<li><code>aiplatform.annotations.get</code></li>
<li><code>aiplatform.annotations.list</code></li>
<li><code>aiplatform.annotations.update</code></li>
</ul>
<p><code>aiplatform.apps.*</code></p>
<ul>
<li><code>aiplatform.apps.create</code></li>
<li><code>aiplatform.apps.delete</code></li>
<li><code>aiplatform.apps.get</code></li>
<li><code>aiplatform.apps.list</code></li>
<li><code>aiplatform.apps.update</code></li>
</ul>
<p><code>aiplatform.artifacts.*</code></p>
<ul>
<li><code>aiplatform.artifacts.create</code></li>
<li><code>aiplatform.artifacts.delete</code></li>
<li><code>aiplatform.artifacts.get</code></li>
<li><code>aiplatform.artifacts.list</code></li>
<li><code>aiplatform.artifacts.update</code></li>
</ul>
<p><code>aiplatform.backtests.*</code></p>
<ul>
<li><code>aiplatform.backtests.create</code></li>
<li><code>aiplatform.backtests.get</code></li>
<li><code>aiplatform.backtests.list</code></li>
</ul>
<p><code>aiplatform. batchPredictionJobs.*</code></p>
<ul>
<li><code>aiplatform. batchPredictionJobs. cancel</code></li>
<li><code>aiplatform. batchPredictionJobs. create</code></li>
<li><code>aiplatform. batchPredictionJobs. delete</code></li>
<li><code>aiplatform. batchPredictionJobs. get</code></li>
<li><code>aiplatform. batchPredictionJobs. list</code></li>
</ul>
<p><code>aiplatform.cacheConfigs.*</code></p>
<ul>
<li><code>aiplatform.cacheConfigs.get</code></li>
<li><code>aiplatform.cacheConfigs.update</code></li>
</ul>
<p><code>aiplatform.cachedContents.*</code></p>
<ul>
<li><code>aiplatform. cachedContents. create</code></li>
<li><code>aiplatform. cachedContents. delete</code></li>
<li><code>aiplatform.cachedContents.get</code></li>
<li><code>aiplatform.cachedContents.list</code></li>
<li><code>aiplatform. cachedContents. update</code></li>
</ul>
<p><code>aiplatform.claudeFiles.*</code></p>
<ul>
<li><code>aiplatform.claudeFiles.create</code></li>
<li><code>aiplatform.claudeFiles.delete</code></li>
<li><code>aiplatform. claudeFiles. download</code></li>
<li><code>aiplatform.claudeFiles.get</code></li>
<li><code>aiplatform.claudeFiles.list</code></li>
</ul>
<p><code>aiplatform.consents.*</code></p>
<ul>
<li><code>aiplatform.consents.get</code></li>
<li><code>aiplatform.consents.update</code></li>
</ul>
<p><code>aiplatform.contexts.*</code></p>
<ul>
<li><code>aiplatform. contexts. addContextArtifactsAndExecutions</code></li>
<li><code>aiplatform. contexts. addContextChildren</code></li>
<li><code>aiplatform.contexts.create</code></li>
<li><code>aiplatform.contexts.delete</code></li>
<li><code>aiplatform.contexts.get</code></li>
<li><code>aiplatform.contexts.list</code></li>
<li><code>aiplatform. contexts. queryContextLineageSubgraph</code></li>
<li><code>aiplatform.contexts.update</code></li>
</ul>
<p><code>aiplatform.customJobs.*</code></p>
<ul>
<li><code>aiplatform.customJobs.cancel</code></li>
<li><code>aiplatform.customJobs.create</code></li>
<li><code>aiplatform.customJobs.delete</code></li>
<li><code>aiplatform.customJobs.get</code></li>
<li><code>aiplatform.customJobs.list</code></li>
</ul>
<p><code>aiplatform.dataItems.*</code></p>
<ul>
<li><code>aiplatform.dataItems.create</code></li>
<li><code>aiplatform.dataItems.delete</code></li>
<li><code>aiplatform.dataItems.get</code></li>
<li><code>aiplatform.dataItems.list</code></li>
<li><code>aiplatform.dataItems.update</code></li>
</ul>
<p><code>aiplatform.dataLabelingJobs.*</code></p>
<ul>
<li><code>aiplatform. dataLabelingJobs. cancel</code></li>
<li><code>aiplatform. dataLabelingJobs. create</code></li>
<li><code>aiplatform. dataLabelingJobs. delete</code></li>
<li><code>aiplatform. dataLabelingJobs. get</code></li>
<li><code>aiplatform. dataLabelingJobs. list</code></li>
</ul>
<p><code>aiplatform.datasetVersions.*</code></p>
<ul>
<li><code>aiplatform. datasetVersions. create</code></li>
<li><code>aiplatform. datasetVersions. delete</code></li>
<li><code>aiplatform.datasetVersions.get</code></li>
<li><code>aiplatform. datasetVersions. list</code></li>
<li><code>aiplatform. datasetVersions. restore</code></li>
</ul>
<p><code>aiplatform.datasets.*</code></p>
<ul>
<li><code>aiplatform.datasets.create</code></li>
<li><code>aiplatform.datasets.delete</code></li>
<li><code>aiplatform.datasets.export</code></li>
<li><code>aiplatform.datasets.get</code></li>
<li><code>aiplatform.datasets.import</code></li>
<li><code>aiplatform.datasets.list</code></li>
<li><code>aiplatform.datasets.update</code></li>
</ul>
<p><code>aiplatform. deploymentResourcePools.*</code></p>
<ul>
<li><code>aiplatform. deploymentResourcePools. create</code></li>
<li><code>aiplatform. deploymentResourcePools. delete</code></li>
<li><code>aiplatform. deploymentResourcePools. get</code></li>
<li><code>aiplatform. deploymentResourcePools. list</code></li>
<li><code>aiplatform. deploymentResourcePools. queryDeployedModels</code></li>
<li><code>aiplatform. deploymentResourcePools. update</code></li>
</ul>
<p><code>aiplatform.detectors.*</code></p>
<ul>
<li><code>aiplatform.detectors.create</code></li>
<li><code>aiplatform.detectors.delete</code></li>
<li><code>aiplatform.detectors.disable</code></li>
<li><code>aiplatform.detectors.enable</code></li>
<li><code>aiplatform.detectors.get</code></li>
<li><code>aiplatform.detectors.list</code></li>
<li><code>aiplatform.detectors.update</code></li>
</ul>
<p><code>aiplatform. edgeDeploymentJobs.*</code></p>
<ul>
<li><code>aiplatform. edgeDeploymentJobs. create</code></li>
<li><code>aiplatform. edgeDeploymentJobs. delete</code></li>
<li><code>aiplatform. edgeDeploymentJobs. get</code></li>
<li><code>aiplatform. edgeDeploymentJobs. list</code></li>
</ul>
<p><code>aiplatform. edgeDeviceDebugInfo. get</code></p>
<p><code>aiplatform.edgeDevices.*</code></p>
<ul>
<li><code>aiplatform.edgeDevices.create</code></li>
<li><code>aiplatform.edgeDevices.delete</code></li>
<li><code>aiplatform.edgeDevices.get</code></li>
<li><code>aiplatform.edgeDevices.list</code></li>
<li><code>aiplatform.edgeDevices.update</code></li>
</ul>
<p><code>aiplatform.endpoints.*</code></p>
<ul>
<li><code>aiplatform.endpoints.create</code></li>
<li><code>aiplatform.endpoints.delete</code></li>
<li><code>aiplatform.endpoints.deploy</code></li>
<li><code>aiplatform.endpoints.explain</code></li>
<li><code>aiplatform. endpoints. fetchPublisherModelConfig</code></li>
<li><code>aiplatform.endpoints.get</code></li>
<li><code>aiplatform. endpoints. getIamPolicy</code></li>
<li><code>aiplatform.endpoints.list</code></li>
<li><code>aiplatform.endpoints.predict</code></li>
<li><code>aiplatform. endpoints. setIamPolicy</code></li>
<li><code>aiplatform. endpoints. setPublisherModelConfig</code></li>
<li><code>aiplatform.endpoints.undeploy</code></li>
<li><code>aiplatform.endpoints.update</code></li>
</ul>
<p><code>aiplatform.entityTypes.*</code></p>
<ul>
<li><code>aiplatform.entityTypes.create</code></li>
<li><code>aiplatform.entityTypes.delete</code></li>
<li><code>aiplatform. entityTypes. deleteFeatureValues</code></li>
<li><code>aiplatform. entityTypes. exportFeatureValues</code></li>
<li><code>aiplatform.entityTypes.get</code></li>
<li><code>aiplatform. entityTypes. getIamPolicy</code></li>
<li><code>aiplatform. entityTypes. importFeatureValues</code></li>
<li><code>aiplatform.entityTypes.list</code></li>
<li><code>aiplatform. entityTypes. readFeatureValues</code></li>
<li><code>aiplatform. entityTypes. setIamPolicy</code></li>
<li><code>aiplatform. entityTypes. streamingReadFeatureValues</code></li>
<li><code>aiplatform.entityTypes.update</code></li>
<li><code>aiplatform. entityTypes. writeFeatureValues</code></li>
</ul>
<p><code>aiplatform. evaluationExperiments.*</code></p>
<ul>
<li><code>aiplatform. evaluationExperiments. create</code></li>
<li><code>aiplatform. evaluationExperiments. delete</code></li>
<li><code>aiplatform. evaluationExperiments. get</code></li>
<li><code>aiplatform. evaluationExperiments. list</code></li>
<li><code>aiplatform. evaluationExperiments. update</code></li>
</ul>
<p><code>aiplatform. evaluationItemRevisions. get</code></p>
<p><code>aiplatform.evaluationItems.*</code></p>
<ul>
<li><code>aiplatform. evaluationItems. create</code></li>
<li><code>aiplatform. evaluationItems. delete</code></li>
<li><code>aiplatform.evaluationItems.get</code></li>
<li><code>aiplatform. evaluationItems. list</code></li>
<li><code>aiplatform. evaluationItems. update</code></li>
</ul>
<p><code>aiplatform.evaluationMetrics.*</code></p>
<ul>
<li><code>aiplatform. evaluationMetrics. create</code></li>
<li><code>aiplatform. evaluationMetrics. delete</code></li>
<li><code>aiplatform. evaluationMetrics. get</code></li>
<li><code>aiplatform. evaluationMetrics. list</code></li>
</ul>
<p><code>aiplatform.evaluationRuns.*</code></p>
<ul>
<li><code>aiplatform. evaluationRuns. cancel</code></li>
<li><code>aiplatform. evaluationRuns. create</code></li>
<li><code>aiplatform. evaluationRuns. delete</code></li>
<li><code>aiplatform. evaluationRuns. execute</code></li>
<li><code>aiplatform.evaluationRuns.get</code></li>
<li><code>aiplatform.evaluationRuns.list</code></li>
<li><code>aiplatform. evaluationRuns. update</code></li>
</ul>
<p><code>aiplatform. evaluationSetRevisions.*</code></p>
<ul>
<li><code>aiplatform. evaluationSetRevisions. delete</code></li>
<li><code>aiplatform. evaluationSetRevisions. get</code></li>
</ul>
<p><code>aiplatform.evaluationSets.*</code></p>
<ul>
<li><code>aiplatform. evaluationSets. create</code></li>
<li><code>aiplatform. evaluationSets. delete</code></li>
<li><code>aiplatform.evaluationSets.get</code></li>
<li><code>aiplatform. evaluationSets. import</code></li>
<li><code>aiplatform.evaluationSets.list</code></li>
<li><code>aiplatform. evaluationSets. update</code></li>
</ul>
<p><code>aiplatform.exampleStores.*</code></p>
<ul>
<li><code>aiplatform. exampleStores. create</code></li>
<li><code>aiplatform. exampleStores. delete</code></li>
<li><code>aiplatform.exampleStores.get</code></li>
<li><code>aiplatform.exampleStores.list</code></li>
<li><code>aiplatform. exampleStores. readExample</code></li>
<li><code>aiplatform. exampleStores. update</code></li>
<li><code>aiplatform. exampleStores. writeExample</code></li>
</ul>
<p><code>aiplatform.executions.*</code></p>
<ul>
<li><code>aiplatform. executions. addExecutionEvents</code></li>
<li><code>aiplatform.executions.create</code></li>
<li><code>aiplatform.executions.delete</code></li>
<li><code>aiplatform.executions.get</code></li>
<li><code>aiplatform.executions.list</code></li>
<li><code>aiplatform. executions. queryExecutionInputsAndOutputs</code></li>
<li><code>aiplatform.executions.update</code></li>
</ul>
<p><code>aiplatform.extensions.*</code></p>
<ul>
<li><code>aiplatform.extensions.delete</code></li>
<li><code>aiplatform.extensions.execute</code></li>
<li><code>aiplatform.extensions.get</code></li>
<li><code>aiplatform.extensions.import</code></li>
<li><code>aiplatform.extensions.list</code></li>
<li><code>aiplatform.extensions.update</code></li>
</ul>
<p><code>aiplatform.featureGroups.*</code></p>
<ul>
<li><code>aiplatform. featureGroups. create</code></li>
<li><code>aiplatform. featureGroups. delete</code></li>
<li><code>aiplatform.featureGroups.get</code></li>
<li><code>aiplatform. featureGroups. getIamPolicy</code></li>
<li><code>aiplatform.featureGroups.list</code></li>
<li><code>aiplatform. featureGroups. setIamPolicy</code></li>
<li><code>aiplatform. featureGroups. update</code></li>
</ul>
<p><code>aiplatform. featureMonitorJobs.*</code></p>
<ul>
<li><code>aiplatform. featureMonitorJobs. create</code></li>
<li><code>aiplatform. featureMonitorJobs. get</code></li>
<li><code>aiplatform. featureMonitorJobs. list</code></li>
</ul>
<p><code>aiplatform.featureMonitors.*</code></p>
<ul>
<li><code>aiplatform. featureMonitors. create</code></li>
<li><code>aiplatform. featureMonitors. delete</code></li>
<li><code>aiplatform.featureMonitors.get</code></li>
<li><code>aiplatform. featureMonitors. list</code></li>
<li><code>aiplatform. featureMonitors. update</code></li>
</ul>
<p><code>aiplatform. featureOnlineStores.*</code></p>
<ul>
<li><code>aiplatform. featureOnlineStores. create</code></li>
<li><code>aiplatform. featureOnlineStores. delete</code></li>
<li><code>aiplatform. featureOnlineStores. get</code></li>
<li><code>aiplatform. featureOnlineStores. getIamPolicy</code></li>
<li><code>aiplatform. featureOnlineStores. list</code></li>
<li><code>aiplatform. featureOnlineStores. setIamPolicy</code></li>
<li><code>aiplatform. featureOnlineStores. update</code></li>
</ul>
<p><code>aiplatform.featureViewSyncs.*</code></p>
<ul>
<li><code>aiplatform. featureViewSyncs. get</code></li>
<li><code>aiplatform. featureViewSyncs. list</code></li>
</ul>
<p><code>aiplatform.featureViews.*</code></p>
<ul>
<li><code>aiplatform.featureViews.create</code></li>
<li><code>aiplatform.featureViews.delete</code></li>
<li><code>aiplatform. featureViews. directWrite</code></li>
<li><code>aiplatform. featureViews. fetchFeatureValues</code></li>
<li><code>aiplatform.featureViews.get</code></li>
<li><code>aiplatform. featureViews. getIamPolicy</code></li>
<li><code>aiplatform.featureViews.list</code></li>
<li><code>aiplatform. featureViews. searchNearestEntities</code></li>
<li><code>aiplatform. featureViews. setIamPolicy</code></li>
<li><code>aiplatform.featureViews.sync</code></li>
<li><code>aiplatform.featureViews.update</code></li>
</ul>
<p><code>aiplatform.features.*</code></p>
<ul>
<li><code>aiplatform.features.create</code></li>
<li><code>aiplatform.features.delete</code></li>
<li><code>aiplatform.features.get</code></li>
<li><code>aiplatform.features.list</code></li>
<li><code>aiplatform.features.update</code></li>
</ul>
<p><code>aiplatform.featurestores.*</code></p>
<ul>
<li><code>aiplatform. featurestores. batchReadFeatureValues</code></li>
<li><code>aiplatform. featurestores. create</code></li>
<li><code>aiplatform. featurestores. delete</code></li>
<li><code>aiplatform. featurestores. exportFeatures</code></li>
<li><code>aiplatform.featurestores.get</code></li>
<li><code>aiplatform. featurestores. getIamPolicy</code></li>
<li><code>aiplatform. featurestores. importFeatures</code></li>
<li><code>aiplatform.featurestores.list</code></li>
<li><code>aiplatform. featurestores. readFeatures</code></li>
<li><code>aiplatform. featurestores. setIamPolicy</code></li>
<li><code>aiplatform. featurestores. update</code></li>
<li><code>aiplatform. featurestores. writeFeatures</code></li>
</ul>
<p><code>aiplatform.humanInTheLoops.*</code></p>
<ul>
<li><code>aiplatform. humanInTheLoops. cancel</code></li>
<li><code>aiplatform. humanInTheLoops. create</code></li>
<li><code>aiplatform. humanInTheLoops. delete</code></li>
<li><code>aiplatform.humanInTheLoops.get</code></li>
<li><code>aiplatform. humanInTheLoops. list</code></li>
<li><code>aiplatform. humanInTheLoops. queryAnnotationStats</code></li>
<li><code>aiplatform. humanInTheLoops. send</code></li>
<li><code>aiplatform. humanInTheLoops. update</code></li>
</ul>
<p><code>aiplatform. hyperparameterTuningJobs.*</code></p>
<ul>
<li><code>aiplatform. hyperparameterTuningJobs. cancel</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. create</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. delete</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. get</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. list</code></li>
</ul>
<p><code>aiplatform.indexEndpoints.*</code></p>
<ul>
<li><code>aiplatform. indexEndpoints. create</code></li>
<li><code>aiplatform. indexEndpoints. delete</code></li>
<li><code>aiplatform. indexEndpoints. deploy</code></li>
<li><code>aiplatform.indexEndpoints.get</code></li>
<li><code>aiplatform.indexEndpoints.list</code></li>
<li><code>aiplatform. indexEndpoints. queryVectors</code></li>
<li><code>aiplatform. indexEndpoints. undeploy</code></li>
<li><code>aiplatform. indexEndpoints. update</code></li>
</ul>
<p><code>aiplatform.indexes.*</code></p>
<ul>
<li><code>aiplatform.indexes.create</code></li>
<li><code>aiplatform.indexes.delete</code></li>
<li><code>aiplatform.indexes.get</code></li>
<li><code>aiplatform.indexes.list</code></li>
<li><code>aiplatform.indexes.update</code></li>
</ul>
<p><code>aiplatform.interactions.*</code></p>
<ul>
<li><code>aiplatform.interactions.cancel</code></li>
<li><code>aiplatform.interactions.create</code></li>
<li><code>aiplatform.interactions.delete</code></li>
<li><code>aiplatform.interactions.get</code></li>
<li><code>aiplatform.interactions.list</code></li>
</ul>
<p><code>aiplatform.locations.*</code></p>
<ul>
<li><code>aiplatform. locations. evaluateInstances</code></li>
<li><code>aiplatform.locations.get</code></li>
<li><code>aiplatform.locations.list</code></li>
</ul>
<p><code>aiplatform.memories.*</code></p>
<ul>
<li><code>aiplatform.memories.create</code></li>
<li><code>aiplatform.memories.delete</code></li>
<li><code>aiplatform.memories.generate</code></li>
<li><code>aiplatform.memories.get</code></li>
<li><code>aiplatform.memories.list</code></li>
<li><code>aiplatform.memories.retrieve</code></li>
<li><code>aiplatform.memories.update</code></li>
</ul>
<p><code>aiplatform.memoryBanks.*</code></p>
<ul>
<li><code>aiplatform.memoryBanks.create</code></li>
<li><code>aiplatform.memoryBanks.delete</code></li>
<li><code>aiplatform.memoryBanks.get</code></li>
<li><code>aiplatform.memoryBanks.list</code></li>
<li><code>aiplatform.memoryBanks.update</code></li>
</ul>
<p><code>aiplatform.memoryRevisions.*</code></p>
<ul>
<li><code>aiplatform.memoryRevisions.get</code></li>
<li><code>aiplatform. memoryRevisions. list</code></li>
<li><code>aiplatform. memoryRevisions. rollback</code></li>
</ul>
<p><code>aiplatform.metadataSchemas.*</code></p>
<ul>
<li><code>aiplatform. metadataSchemas. create</code></li>
<li><code>aiplatform. metadataSchemas. delete</code></li>
<li><code>aiplatform.metadataSchemas.get</code></li>
<li><code>aiplatform. metadataSchemas. list</code></li>
</ul>
<p><code>aiplatform.metadataStores.*</code></p>
<ul>
<li><code>aiplatform. metadataStores. create</code></li>
<li><code>aiplatform. metadataStores. delete</code></li>
<li><code>aiplatform.metadataStores.get</code></li>
<li><code>aiplatform.metadataStores.list</code></li>
</ul>
<p><code>aiplatform. migratableResources.*</code></p>
<ul>
<li><code>aiplatform. migratableResources. migrate</code></li>
<li><code>aiplatform. migratableResources. search</code></li>
</ul>
<p><code>aiplatform. modelDeploymentMonitoringJobs.*</code></p>
<ul>
<li><code>aiplatform. modelDeploymentMonitoringJobs. create</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. delete</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. get</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. list</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. pause</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. resume</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. searchStatsAnomalies</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. update</code></li>
</ul>
<p><code>aiplatform. modelEvaluationSlices.*</code></p>
<ul>
<li><code>aiplatform. modelEvaluationSlices. get</code></li>
<li><code>aiplatform. modelEvaluationSlices. import</code></li>
<li><code>aiplatform. modelEvaluationSlices. list</code></li>
</ul>
<p><code>aiplatform.modelEvaluations.*</code></p>
<ul>
<li><code>aiplatform. modelEvaluations. exportEvaluatedDataItems</code></li>
<li><code>aiplatform. modelEvaluations. get</code></li>
<li><code>aiplatform. modelEvaluations. import</code></li>
<li><code>aiplatform. modelEvaluations. list</code></li>
</ul>
<p><code>aiplatform. modelMonitoringJobs.*</code></p>
<ul>
<li><code>aiplatform. modelMonitoringJobs. create</code></li>
<li><code>aiplatform. modelMonitoringJobs. delete</code></li>
<li><code>aiplatform. modelMonitoringJobs. get</code></li>
<li><code>aiplatform. modelMonitoringJobs. list</code></li>
</ul>
<p><code>aiplatform.modelMonitors.*</code></p>
<ul>
<li><code>aiplatform. modelMonitors. create</code></li>
<li><code>aiplatform. modelMonitors. delete</code></li>
<li><code>aiplatform.modelMonitors.get</code></li>
<li><code>aiplatform.modelMonitors.list</code></li>
<li><code>aiplatform. modelMonitors. searchModelMonitoringAlerts</code></li>
<li><code>aiplatform. modelMonitors. searchModelMonitoringStats</code></li>
<li><code>aiplatform. modelMonitors. update</code></li>
</ul>
<p><code>aiplatform.models.*</code></p>
<ul>
<li><code>aiplatform.models.delete</code></li>
<li><code>aiplatform.models.export</code></li>
<li><code>aiplatform.models.get</code></li>
<li><code>aiplatform.models.list</code></li>
<li><code>aiplatform.models.update</code></li>
<li><code>aiplatform.models.upload</code></li>
</ul>
<p><code>aiplatform.monitoredAgents.*</code></p>
<ul>
<li><code>aiplatform. monitoredAgents. clearTrainingData</code></li>
<li><code>aiplatform. monitoredAgents. disable</code></li>
<li><code>aiplatform. monitoredAgents. enable</code></li>
<li><code>aiplatform.monitoredAgents.get</code></li>
<li><code>aiplatform. monitoredAgents. list</code></li>
</ul>
<p><code>aiplatform.nasJobs.*</code></p>
<ul>
<li><code>aiplatform.nasJobs.cancel</code></li>
<li><code>aiplatform.nasJobs.create</code></li>
<li><code>aiplatform.nasJobs.delete</code></li>
<li><code>aiplatform.nasJobs.get</code></li>
<li><code>aiplatform.nasJobs.list</code></li>
</ul>
<p><code>aiplatform.nasTrialDetails.*</code></p>
<ul>
<li><code>aiplatform.nasTrialDetails.get</code></li>
<li><code>aiplatform. nasTrialDetails. list</code></li>
</ul>
<p><code>aiplatform. notebookExecutionJobs.*</code></p>
<ul>
<li><code>aiplatform. notebookExecutionJobs. create</code></li>
<li><code>aiplatform. notebookExecutionJobs. delete</code></li>
<li><code>aiplatform. notebookExecutionJobs. get</code></li>
<li><code>aiplatform. notebookExecutionJobs. list</code></li>
</ul>
<p><code>aiplatform. notebookRuntimeTemplates.*</code></p>
<ul>
<li><code>aiplatform. notebookRuntimeTemplates. apply</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. create</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. delete</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. get</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. getIamPolicy</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. list</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. setDefault</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. setIamPolicy</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. update</code></li>
</ul>
<p><code>aiplatform.notebookRuntimes.*</code></p>
<ul>
<li><code>aiplatform. notebookRuntimes. assign</code></li>
<li><code>aiplatform. notebookRuntimes. delete</code></li>
<li><code>aiplatform. notebookRuntimes. get</code></li>
<li><code>aiplatform. notebookRuntimes. list</code></li>
<li><code>aiplatform. notebookRuntimes. start</code></li>
<li><code>aiplatform. notebookRuntimes. update</code></li>
<li><code>aiplatform. notebookRuntimes. upgrade</code></li>
</ul>
<p><code>aiplatform.onlineEvaluators.*</code></p>
<ul>
<li><code>aiplatform. onlineEvaluators. create</code></li>
<li><code>aiplatform. onlineEvaluators. delete</code></li>
<li><code>aiplatform. onlineEvaluators. get</code></li>
<li><code>aiplatform. onlineEvaluators. list</code></li>
<li><code>aiplatform. onlineEvaluators. update</code></li>
</ul>
<p><code>aiplatform.operations.list</code></p>
<p><code>aiplatform. persistentResources.*</code></p>
<ul>
<li><code>aiplatform. persistentResources. create</code></li>
<li><code>aiplatform. persistentResources. delete</code></li>
<li><code>aiplatform. persistentResources. get</code></li>
<li><code>aiplatform. persistentResources. list</code></li>
</ul>
<p><code>aiplatform.pipelineJobs.*</code></p>
<ul>
<li><code>aiplatform.pipelineJobs.cancel</code></li>
<li><code>aiplatform.pipelineJobs.create</code></li>
<li><code>aiplatform.pipelineJobs.delete</code></li>
<li><code>aiplatform.pipelineJobs.get</code></li>
<li><code>aiplatform.pipelineJobs.list</code></li>
</ul>
<p><code>aiplatform. provisionedThroughputRevisions.*</code></p>
<ul>
<li><code>aiplatform. provisionedThroughputRevisions. get</code></li>
<li><code>aiplatform. provisionedThroughputRevisions. list</code></li>
</ul>
<p><code>aiplatform. provisionedThroughputs.*</code></p>
<ul>
<li><code>aiplatform. provisionedThroughputs. cancel</code></li>
<li><code>aiplatform. provisionedThroughputs. changeScope</code></li>
<li><code>aiplatform. provisionedThroughputs. create</code></li>
<li><code>aiplatform. provisionedThroughputs. get</code></li>
<li><code>aiplatform. provisionedThroughputs. list</code></li>
<li><code>aiplatform. provisionedThroughputs. split</code></li>
<li><code>aiplatform. provisionedThroughputs. update</code></li>
</ul>
<p><code>aiplatform.ragCorpora.*</code></p>
<ul>
<li><code>aiplatform.ragCorpora.create</code></li>
<li><code>aiplatform.ragCorpora.delete</code></li>
<li><code>aiplatform.ragCorpora.get</code></li>
<li><code>aiplatform.ragCorpora.list</code></li>
<li><code>aiplatform.ragCorpora.query</code></li>
<li><code>aiplatform.ragCorpora.update</code></li>
</ul>
<p><code>aiplatform.ragEngineConfigs.*</code></p>
<ul>
<li><code>aiplatform. ragEngineConfigs. get</code></li>
<li><code>aiplatform. ragEngineConfigs. update</code></li>
</ul>
<p><code>aiplatform.ragFiles.*</code></p>
<ul>
<li><code>aiplatform.ragFiles.delete</code></li>
<li><code>aiplatform.ragFiles.get</code></li>
<li><code>aiplatform.ragFiles.import</code></li>
<li><code>aiplatform.ragFiles.list</code></li>
<li><code>aiplatform.ragFiles.upload</code></li>
</ul>
<p><code>aiplatform. reasoningEngineRuntimeRevisions.*</code></p>
<ul>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. delete</code></li>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. get</code></li>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. list</code></li>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. query</code></li>
</ul>
<p><code>aiplatform.reasoningEngines.*</code></p>
<ul>
<li><code>aiplatform. reasoningEngines. create</code></li>
<li><code>aiplatform. reasoningEngines. delete</code></li>
<li><code>aiplatform. reasoningEngines. get</code></li>
<li><code>aiplatform. reasoningEngines. getIamPolicy</code></li>
<li><code>aiplatform. reasoningEngines. list</code></li>
<li><code>aiplatform. reasoningEngines. query</code></li>
<li><code>aiplatform. reasoningEngines. setIamPolicy</code></li>
<li><code>aiplatform. reasoningEngines. update</code></li>
</ul>
<p><code>aiplatform.responses.*</code></p>
<ul>
<li><code>aiplatform.responses.delete</code></li>
<li><code>aiplatform.responses.get</code></li>
</ul>
<p><code>aiplatform. sandboxEnvironments.*</code></p>
<ul>
<li><code>aiplatform. sandboxEnvironments. create</code></li>
<li><code>aiplatform. sandboxEnvironments. delete</code></li>
<li><code>aiplatform. sandboxEnvironments. execute</code></li>
<li><code>aiplatform. sandboxEnvironments. get</code></li>
<li><code>aiplatform. sandboxEnvironments. list</code></li>
</ul>
<p><code>aiplatform.schedules.*</code></p>
<ul>
<li><code>aiplatform.schedules.create</code></li>
<li><code>aiplatform.schedules.delete</code></li>
<li><code>aiplatform.schedules.get</code></li>
<li><code>aiplatform.schedules.list</code></li>
<li><code>aiplatform.schedules.update</code></li>
</ul>
<p><code>aiplatform. semanticGovernancePolicies.*</code></p>
<ul>
<li><code>aiplatform. semanticGovernancePolicies. create</code></li>
<li><code>aiplatform. semanticGovernancePolicies. delete</code></li>
<li><code>aiplatform. semanticGovernancePolicies. get</code></li>
<li><code>aiplatform. semanticGovernancePolicies. list</code></li>
<li><code>aiplatform. semanticGovernancePolicies. update</code></li>
</ul>
<p><code>aiplatform. semanticGovernancePolicyEngine.*</code></p>
<ul>
<li><code>aiplatform. semanticGovernancePolicyEngine. get</code></li>
<li><code>aiplatform. semanticGovernancePolicyEngine. update</code></li>
</ul>
<p><code>aiplatform.sessionEvents.*</code></p>
<ul>
<li><code>aiplatform. sessionEvents. append</code></li>
<li><code>aiplatform.sessionEvents.list</code></li>
</ul>
<p><code>aiplatform.sessions.*</code></p>
<ul>
<li><code>aiplatform.sessions.create</code></li>
<li><code>aiplatform.sessions.delete</code></li>
<li><code>aiplatform.sessions.get</code></li>
<li><code>aiplatform.sessions.list</code></li>
<li><code>aiplatform.sessions.run</code></li>
<li><code>aiplatform.sessions.update</code></li>
</ul>
<p><code>aiplatform.specialistPools.*</code></p>
<ul>
<li><code>aiplatform. specialistPools. create</code></li>
<li><code>aiplatform. specialistPools. delete</code></li>
<li><code>aiplatform.specialistPools.get</code></li>
<li><code>aiplatform. specialistPools. list</code></li>
<li><code>aiplatform. specialistPools. update</code></li>
</ul>
<p><code>aiplatform.studies.*</code></p>
<ul>
<li><code>aiplatform.studies.create</code></li>
<li><code>aiplatform.studies.delete</code></li>
<li><code>aiplatform.studies.get</code></li>
<li><code>aiplatform.studies.list</code></li>
<li><code>aiplatform.studies.update</code></li>
</ul>
<p><code>aiplatform. tensorboardExperiments.*</code></p>
<ul>
<li><code>aiplatform. tensorboardExperiments. create</code></li>
<li><code>aiplatform. tensorboardExperiments. delete</code></li>
<li><code>aiplatform. tensorboardExperiments. get</code></li>
<li><code>aiplatform. tensorboardExperiments. list</code></li>
<li><code>aiplatform. tensorboardExperiments. update</code></li>
<li><code>aiplatform. tensorboardExperiments. write</code></li>
</ul>
<p><code>aiplatform.tensorboardRuns.*</code></p>
<ul>
<li><code>aiplatform. tensorboardRuns. batchCreate</code></li>
<li><code>aiplatform. tensorboardRuns. create</code></li>
<li><code>aiplatform. tensorboardRuns. delete</code></li>
<li><code>aiplatform.tensorboardRuns.get</code></li>
<li><code>aiplatform. tensorboardRuns. list</code></li>
<li><code>aiplatform. tensorboardRuns. update</code></li>
<li><code>aiplatform. tensorboardRuns. write</code></li>
</ul>
<p><code>aiplatform. tensorboardTimeSeries.*</code></p>
<ul>
<li><code>aiplatform. tensorboardTimeSeries. batchCreate</code></li>
<li><code>aiplatform. tensorboardTimeSeries. batchRead</code></li>
<li><code>aiplatform. tensorboardTimeSeries. create</code></li>
<li><code>aiplatform. tensorboardTimeSeries. delete</code></li>
<li><code>aiplatform. tensorboardTimeSeries. get</code></li>
<li><code>aiplatform. tensorboardTimeSeries. list</code></li>
<li><code>aiplatform. tensorboardTimeSeries. read</code></li>
<li><code>aiplatform. tensorboardTimeSeries. update</code></li>
</ul>
<p><code>aiplatform.tensorboards.*</code></p>
<ul>
<li><code>aiplatform.tensorboards.create</code></li>
<li><code>aiplatform.tensorboards.delete</code></li>
<li><code>aiplatform.tensorboards.get</code></li>
<li><code>aiplatform.tensorboards.list</code></li>
<li><code>aiplatform. tensorboards. recordAccess</code></li>
<li><code>aiplatform.tensorboards.update</code></li>
</ul>
<p><code>aiplatform.trainingPipelines.*</code></p>
<ul>
<li><code>aiplatform. trainingPipelines. cancel</code></li>
<li><code>aiplatform. trainingPipelines. create</code></li>
<li><code>aiplatform. trainingPipelines. delete</code></li>
<li><code>aiplatform. trainingPipelines. get</code></li>
<li><code>aiplatform. trainingPipelines. list</code></li>
</ul>
<p><code>aiplatform.trials.*</code></p>
<ul>
<li><code>aiplatform.trials.create</code></li>
<li><code>aiplatform.trials.delete</code></li>
<li><code>aiplatform.trials.get</code></li>
<li><code>aiplatform.trials.list</code></li>
<li><code>aiplatform.trials.update</code></li>
</ul>
<p><code>aiplatform.tuningJobs.*</code></p>
<ul>
<li><code>aiplatform.tuningJobs.cancel</code></li>
<li><code>aiplatform.tuningJobs.create</code></li>
<li><code>aiplatform.tuningJobs.delete</code></li>
<li><code>aiplatform.tuningJobs.get</code></li>
<li><code>aiplatform.tuningJobs.list</code></li>
<li><code>aiplatform. tuningJobs. optimizePrompt</code></li>
<li><code>aiplatform. tuningJobs. validateReinforcementTuningReward</code></li>
<li><code>aiplatform. tuningJobs. vertexTune</code></li>
</ul>
<p><code>aiplatform.voices.*</code></p>
<ul>
<li><code>aiplatform.voices.create</code></li>
<li><code>aiplatform.voices.delete</code></li>
<li><code>aiplatform.voices.get</code></li>
<li><code>aiplatform.voices.list</code></li>
</ul>
<p><code>cloudkms.keyHandles.*</code></p>
<ul>
<li><code>cloudkms.keyHandles.create</code></li>
<li><code>cloudkms.keyHandles.get</code></li>
<li><code>cloudkms.keyHandles.list</code></li>
</ul>
<p><code>cloudkms.operations.get</code></p>
<p><code>cloudkms. projects. showEffectiveAutokeyConfig</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p></td>
</tr>
<tr class="even">
<td>Aiplatform Editor
<p>( <code>roles/ aiplatform.editor</code> )</p>
<p>Editor role for aiplatform</p></td>
<td><p><code>aiplatform. agentAnomalyDetectionScopes.*</code></p>
<ul>
<li><code>aiplatform. agentAnomalyDetectionScopes. create</code></li>
<li><code>aiplatform. agentAnomalyDetectionScopes. delete</code></li>
<li><code>aiplatform. agentAnomalyDetectionScopes. get</code></li>
<li><code>aiplatform. agentAnomalyDetectionScopes. list</code></li>
</ul>
<p><code>aiplatform.agentExamples.*</code></p>
<ul>
<li><code>aiplatform. agentExamples. create</code></li>
<li><code>aiplatform. agentExamples. delete</code></li>
<li><code>aiplatform.agentExamples.get</code></li>
<li><code>aiplatform.agentExamples.list</code></li>
<li><code>aiplatform. agentExamples. update</code></li>
</ul>
<p><code>aiplatform.agents.create</code></p>
<p><code>aiplatform.agents.search</code></p>
<p><code>aiplatform. analyzedInvocations.*</code></p>
<ul>
<li><code>aiplatform. analyzedInvocations. get</code></li>
<li><code>aiplatform. analyzedInvocations. list</code></li>
</ul>
<p><code>aiplatform.analyzedSessions.*</code></p>
<ul>
<li><code>aiplatform. analyzedSessions. aggregate</code></li>
<li><code>aiplatform. analyzedSessions. get</code></li>
<li><code>aiplatform. analyzedSessions. list</code></li>
</ul>
<p><code>aiplatform.annotationSpecs.*</code></p>
<ul>
<li><code>aiplatform. annotationSpecs. create</code></li>
<li><code>aiplatform. annotationSpecs. delete</code></li>
<li><code>aiplatform.annotationSpecs.get</code></li>
<li><code>aiplatform. annotationSpecs. list</code></li>
<li><code>aiplatform. annotationSpecs. update</code></li>
</ul>
<p><code>aiplatform.annotations.*</code></p>
<ul>
<li><code>aiplatform.annotations.create</code></li>
<li><code>aiplatform.annotations.delete</code></li>
<li><code>aiplatform.annotations.get</code></li>
<li><code>aiplatform.annotations.list</code></li>
<li><code>aiplatform.annotations.update</code></li>
</ul>
<p><code>aiplatform.apps.*</code></p>
<ul>
<li><code>aiplatform.apps.create</code></li>
<li><code>aiplatform.apps.delete</code></li>
<li><code>aiplatform.apps.get</code></li>
<li><code>aiplatform.apps.list</code></li>
<li><code>aiplatform.apps.update</code></li>
</ul>
<p><code>aiplatform.artifacts.*</code></p>
<ul>
<li><code>aiplatform.artifacts.create</code></li>
<li><code>aiplatform.artifacts.delete</code></li>
<li><code>aiplatform.artifacts.get</code></li>
<li><code>aiplatform.artifacts.list</code></li>
<li><code>aiplatform.artifacts.update</code></li>
</ul>
<p><code>aiplatform.backtests.*</code></p>
<ul>
<li><code>aiplatform.backtests.create</code></li>
<li><code>aiplatform.backtests.get</code></li>
<li><code>aiplatform.backtests.list</code></li>
</ul>
<p><code>aiplatform. batchPredictionJobs.*</code></p>
<ul>
<li><code>aiplatform. batchPredictionJobs. cancel</code></li>
<li><code>aiplatform. batchPredictionJobs. create</code></li>
<li><code>aiplatform. batchPredictionJobs. delete</code></li>
<li><code>aiplatform. batchPredictionJobs. get</code></li>
<li><code>aiplatform. batchPredictionJobs. list</code></li>
</ul>
<p><code>aiplatform.cacheConfigs.*</code></p>
<ul>
<li><code>aiplatform.cacheConfigs.get</code></li>
<li><code>aiplatform.cacheConfigs.update</code></li>
</ul>
<p><code>aiplatform.cachedContents.*</code></p>
<ul>
<li><code>aiplatform. cachedContents. create</code></li>
<li><code>aiplatform. cachedContents. delete</code></li>
<li><code>aiplatform.cachedContents.get</code></li>
<li><code>aiplatform.cachedContents.list</code></li>
<li><code>aiplatform. cachedContents. update</code></li>
</ul>
<p><code>aiplatform.claudeFiles.*</code></p>
<ul>
<li><code>aiplatform.claudeFiles.create</code></li>
<li><code>aiplatform.claudeFiles.delete</code></li>
<li><code>aiplatform. claudeFiles. download</code></li>
<li><code>aiplatform.claudeFiles.get</code></li>
<li><code>aiplatform.claudeFiles.list</code></li>
</ul>
<p><code>aiplatform.consents.*</code></p>
<ul>
<li><code>aiplatform.consents.get</code></li>
<li><code>aiplatform.consents.update</code></li>
</ul>
<p><code>aiplatform.contexts.*</code></p>
<ul>
<li><code>aiplatform. contexts. addContextArtifactsAndExecutions</code></li>
<li><code>aiplatform. contexts. addContextChildren</code></li>
<li><code>aiplatform.contexts.create</code></li>
<li><code>aiplatform.contexts.delete</code></li>
<li><code>aiplatform.contexts.get</code></li>
<li><code>aiplatform.contexts.list</code></li>
<li><code>aiplatform. contexts. queryContextLineageSubgraph</code></li>
<li><code>aiplatform.contexts.update</code></li>
</ul>
<p><code>aiplatform.customJobs.*</code></p>
<ul>
<li><code>aiplatform.customJobs.cancel</code></li>
<li><code>aiplatform.customJobs.create</code></li>
<li><code>aiplatform.customJobs.delete</code></li>
<li><code>aiplatform.customJobs.get</code></li>
<li><code>aiplatform.customJobs.list</code></li>
</ul>
<p><code>aiplatform.dataItems.*</code></p>
<ul>
<li><code>aiplatform.dataItems.create</code></li>
<li><code>aiplatform.dataItems.delete</code></li>
<li><code>aiplatform.dataItems.get</code></li>
<li><code>aiplatform.dataItems.list</code></li>
<li><code>aiplatform.dataItems.update</code></li>
</ul>
<p><code>aiplatform.dataLabelingJobs.*</code></p>
<ul>
<li><code>aiplatform. dataLabelingJobs. cancel</code></li>
<li><code>aiplatform. dataLabelingJobs. create</code></li>
<li><code>aiplatform. dataLabelingJobs. delete</code></li>
<li><code>aiplatform. dataLabelingJobs. get</code></li>
<li><code>aiplatform. dataLabelingJobs. list</code></li>
</ul>
<p><code>aiplatform.datasetVersions.*</code></p>
<ul>
<li><code>aiplatform. datasetVersions. create</code></li>
<li><code>aiplatform. datasetVersions. delete</code></li>
<li><code>aiplatform.datasetVersions.get</code></li>
<li><code>aiplatform. datasetVersions. list</code></li>
<li><code>aiplatform. datasetVersions. restore</code></li>
</ul>
<p><code>aiplatform.datasets.*</code></p>
<ul>
<li><code>aiplatform.datasets.create</code></li>
<li><code>aiplatform.datasets.delete</code></li>
<li><code>aiplatform.datasets.export</code></li>
<li><code>aiplatform.datasets.get</code></li>
<li><code>aiplatform.datasets.import</code></li>
<li><code>aiplatform.datasets.list</code></li>
<li><code>aiplatform.datasets.update</code></li>
</ul>
<p><code>aiplatform. deploymentResourcePools.*</code></p>
<ul>
<li><code>aiplatform. deploymentResourcePools. create</code></li>
<li><code>aiplatform. deploymentResourcePools. delete</code></li>
<li><code>aiplatform. deploymentResourcePools. get</code></li>
<li><code>aiplatform. deploymentResourcePools. list</code></li>
<li><code>aiplatform. deploymentResourcePools. queryDeployedModels</code></li>
<li><code>aiplatform. deploymentResourcePools. update</code></li>
</ul>
<p><code>aiplatform.detectors.*</code></p>
<ul>
<li><code>aiplatform.detectors.create</code></li>
<li><code>aiplatform.detectors.delete</code></li>
<li><code>aiplatform.detectors.disable</code></li>
<li><code>aiplatform.detectors.enable</code></li>
<li><code>aiplatform.detectors.get</code></li>
<li><code>aiplatform.detectors.list</code></li>
<li><code>aiplatform.detectors.update</code></li>
</ul>
<p><code>aiplatform. edgeDeploymentJobs.*</code></p>
<ul>
<li><code>aiplatform. edgeDeploymentJobs. create</code></li>
<li><code>aiplatform. edgeDeploymentJobs. delete</code></li>
<li><code>aiplatform. edgeDeploymentJobs. get</code></li>
<li><code>aiplatform. edgeDeploymentJobs. list</code></li>
</ul>
<p><code>aiplatform. edgeDeviceDebugInfo. get</code></p>
<p><code>aiplatform.edgeDevices.*</code></p>
<ul>
<li><code>aiplatform.edgeDevices.create</code></li>
<li><code>aiplatform.edgeDevices.delete</code></li>
<li><code>aiplatform.edgeDevices.get</code></li>
<li><code>aiplatform.edgeDevices.list</code></li>
<li><code>aiplatform.edgeDevices.update</code></li>
</ul>
<p><code>aiplatform.endpoints.create</code></p>
<p><code>aiplatform.endpoints.delete</code></p>
<p><code>aiplatform.endpoints.deploy</code></p>
<p><code>aiplatform.endpoints.explain</code></p>
<p><code>aiplatform. endpoints. fetchPublisherModelConfig</code></p>
<p><code>aiplatform.endpoints.get</code></p>
<p><code>aiplatform. endpoints. getIamPolicy</code></p>
<p><code>aiplatform.endpoints.list</code></p>
<p><code>aiplatform.endpoints.predict</code></p>
<p><code>aiplatform. endpoints. setPublisherModelConfig</code></p>
<p><code>aiplatform.endpoints.undeploy</code></p>
<p><code>aiplatform.endpoints.update</code></p>
<p><code>aiplatform.entityTypes.create</code></p>
<p><code>aiplatform.entityTypes.delete</code></p>
<p><code>aiplatform. entityTypes. deleteFeatureValues</code></p>
<p><code>aiplatform. entityTypes. exportFeatureValues</code></p>
<p><code>aiplatform.entityTypes.get</code></p>
<p><code>aiplatform. entityTypes. getIamPolicy</code></p>
<p><code>aiplatform. entityTypes. importFeatureValues</code></p>
<p><code>aiplatform.entityTypes.list</code></p>
<p><code>aiplatform. entityTypes. readFeatureValues</code></p>
<p><code>aiplatform. entityTypes. streamingReadFeatureValues</code></p>
<p><code>aiplatform.entityTypes.update</code></p>
<p><code>aiplatform. entityTypes. writeFeatureValues</code></p>
<p><code>aiplatform. evaluationExperiments.*</code></p>
<ul>
<li><code>aiplatform. evaluationExperiments. create</code></li>
<li><code>aiplatform. evaluationExperiments. delete</code></li>
<li><code>aiplatform. evaluationExperiments. get</code></li>
<li><code>aiplatform. evaluationExperiments. list</code></li>
<li><code>aiplatform. evaluationExperiments. update</code></li>
</ul>
<p><code>aiplatform. evaluationItemRevisions. get</code></p>
<p><code>aiplatform.evaluationItems.*</code></p>
<ul>
<li><code>aiplatform. evaluationItems. create</code></li>
<li><code>aiplatform. evaluationItems. delete</code></li>
<li><code>aiplatform.evaluationItems.get</code></li>
<li><code>aiplatform. evaluationItems. list</code></li>
<li><code>aiplatform. evaluationItems. update</code></li>
</ul>
<p><code>aiplatform.evaluationMetrics.*</code></p>
<ul>
<li><code>aiplatform. evaluationMetrics. create</code></li>
<li><code>aiplatform. evaluationMetrics. delete</code></li>
<li><code>aiplatform. evaluationMetrics. get</code></li>
<li><code>aiplatform. evaluationMetrics. list</code></li>
</ul>
<p><code>aiplatform.evaluationRuns.*</code></p>
<ul>
<li><code>aiplatform. evaluationRuns. cancel</code></li>
<li><code>aiplatform. evaluationRuns. create</code></li>
<li><code>aiplatform. evaluationRuns. delete</code></li>
<li><code>aiplatform. evaluationRuns. execute</code></li>
<li><code>aiplatform.evaluationRuns.get</code></li>
<li><code>aiplatform.evaluationRuns.list</code></li>
<li><code>aiplatform. evaluationRuns. update</code></li>
</ul>
<p><code>aiplatform. evaluationSetRevisions.*</code></p>
<ul>
<li><code>aiplatform. evaluationSetRevisions. delete</code></li>
<li><code>aiplatform. evaluationSetRevisions. get</code></li>
</ul>
<p><code>aiplatform.evaluationSets.*</code></p>
<ul>
<li><code>aiplatform. evaluationSets. create</code></li>
<li><code>aiplatform. evaluationSets. delete</code></li>
<li><code>aiplatform.evaluationSets.get</code></li>
<li><code>aiplatform. evaluationSets. import</code></li>
<li><code>aiplatform.evaluationSets.list</code></li>
<li><code>aiplatform. evaluationSets. update</code></li>
</ul>
<p><code>aiplatform.exampleStores.*</code></p>
<ul>
<li><code>aiplatform. exampleStores. create</code></li>
<li><code>aiplatform. exampleStores. delete</code></li>
<li><code>aiplatform.exampleStores.get</code></li>
<li><code>aiplatform.exampleStores.list</code></li>
<li><code>aiplatform. exampleStores. readExample</code></li>
<li><code>aiplatform. exampleStores. update</code></li>
<li><code>aiplatform. exampleStores. writeExample</code></li>
</ul>
<p><code>aiplatform.executions.*</code></p>
<ul>
<li><code>aiplatform. executions. addExecutionEvents</code></li>
<li><code>aiplatform.executions.create</code></li>
<li><code>aiplatform.executions.delete</code></li>
<li><code>aiplatform.executions.get</code></li>
<li><code>aiplatform.executions.list</code></li>
<li><code>aiplatform. executions. queryExecutionInputsAndOutputs</code></li>
<li><code>aiplatform.executions.update</code></li>
</ul>
<p><code>aiplatform.extensions.*</code></p>
<ul>
<li><code>aiplatform.extensions.delete</code></li>
<li><code>aiplatform.extensions.execute</code></li>
<li><code>aiplatform.extensions.get</code></li>
<li><code>aiplatform.extensions.import</code></li>
<li><code>aiplatform.extensions.list</code></li>
<li><code>aiplatform.extensions.update</code></li>
</ul>
<p><code>aiplatform. featureGroups. create</code></p>
<p><code>aiplatform. featureGroups. delete</code></p>
<p><code>aiplatform.featureGroups.get</code></p>
<p><code>aiplatform. featureGroups. getIamPolicy</code></p>
<p><code>aiplatform.featureGroups.list</code></p>
<p><code>aiplatform. featureGroups. update</code></p>
<p><code>aiplatform. featureMonitorJobs.*</code></p>
<ul>
<li><code>aiplatform. featureMonitorJobs. create</code></li>
<li><code>aiplatform. featureMonitorJobs. get</code></li>
<li><code>aiplatform. featureMonitorJobs. list</code></li>
</ul>
<p><code>aiplatform.featureMonitors.*</code></p>
<ul>
<li><code>aiplatform. featureMonitors. create</code></li>
<li><code>aiplatform. featureMonitors. delete</code></li>
<li><code>aiplatform.featureMonitors.get</code></li>
<li><code>aiplatform. featureMonitors. list</code></li>
<li><code>aiplatform. featureMonitors. update</code></li>
</ul>
<p><code>aiplatform. featureOnlineStores. create</code></p>
<p><code>aiplatform. featureOnlineStores. delete</code></p>
<p><code>aiplatform. featureOnlineStores. get</code></p>
<p><code>aiplatform. featureOnlineStores. getIamPolicy</code></p>
<p><code>aiplatform. featureOnlineStores. list</code></p>
<p><code>aiplatform. featureOnlineStores. update</code></p>
<p><code>aiplatform.featureViewSyncs.*</code></p>
<ul>
<li><code>aiplatform. featureViewSyncs. get</code></li>
<li><code>aiplatform. featureViewSyncs. list</code></li>
</ul>
<p><code>aiplatform.featureViews.create</code></p>
<p><code>aiplatform.featureViews.delete</code></p>
<p><code>aiplatform. featureViews. directWrite</code></p>
<p><code>aiplatform. featureViews. fetchFeatureValues</code></p>
<p><code>aiplatform.featureViews.get</code></p>
<p><code>aiplatform. featureViews. getIamPolicy</code></p>
<p><code>aiplatform.featureViews.list</code></p>
<p><code>aiplatform. featureViews. searchNearestEntities</code></p>
<p><code>aiplatform.featureViews.sync</code></p>
<p><code>aiplatform.featureViews.update</code></p>
<p><code>aiplatform.features.*</code></p>
<ul>
<li><code>aiplatform.features.create</code></li>
<li><code>aiplatform.features.delete</code></li>
<li><code>aiplatform.features.get</code></li>
<li><code>aiplatform.features.list</code></li>
<li><code>aiplatform.features.update</code></li>
</ul>
<p><code>aiplatform. featurestores. batchReadFeatureValues</code></p>
<p><code>aiplatform. featurestores. create</code></p>
<p><code>aiplatform. featurestores. delete</code></p>
<p><code>aiplatform. featurestores. exportFeatures</code></p>
<p><code>aiplatform.featurestores.get</code></p>
<p><code>aiplatform. featurestores. getIamPolicy</code></p>
<p><code>aiplatform. featurestores. importFeatures</code></p>
<p><code>aiplatform.featurestores.list</code></p>
<p><code>aiplatform. featurestores. readFeatures</code></p>
<p><code>aiplatform. featurestores. update</code></p>
<p><code>aiplatform. featurestores. writeFeatures</code></p>
<p><code>aiplatform.humanInTheLoops.*</code></p>
<ul>
<li><code>aiplatform. humanInTheLoops. cancel</code></li>
<li><code>aiplatform. humanInTheLoops. create</code></li>
<li><code>aiplatform. humanInTheLoops. delete</code></li>
<li><code>aiplatform.humanInTheLoops.get</code></li>
<li><code>aiplatform. humanInTheLoops. list</code></li>
<li><code>aiplatform. humanInTheLoops. queryAnnotationStats</code></li>
<li><code>aiplatform. humanInTheLoops. send</code></li>
<li><code>aiplatform. humanInTheLoops. update</code></li>
</ul>
<p><code>aiplatform. hyperparameterTuningJobs.*</code></p>
<ul>
<li><code>aiplatform. hyperparameterTuningJobs. cancel</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. create</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. delete</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. get</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. list</code></li>
</ul>
<p><code>aiplatform.indexEndpoints.*</code></p>
<ul>
<li><code>aiplatform. indexEndpoints. create</code></li>
<li><code>aiplatform. indexEndpoints. delete</code></li>
<li><code>aiplatform. indexEndpoints. deploy</code></li>
<li><code>aiplatform.indexEndpoints.get</code></li>
<li><code>aiplatform.indexEndpoints.list</code></li>
<li><code>aiplatform. indexEndpoints. queryVectors</code></li>
<li><code>aiplatform. indexEndpoints. undeploy</code></li>
<li><code>aiplatform. indexEndpoints. update</code></li>
</ul>
<p><code>aiplatform.indexes.*</code></p>
<ul>
<li><code>aiplatform.indexes.create</code></li>
<li><code>aiplatform.indexes.delete</code></li>
<li><code>aiplatform.indexes.get</code></li>
<li><code>aiplatform.indexes.list</code></li>
<li><code>aiplatform.indexes.update</code></li>
</ul>
<p><code>aiplatform.interactions.*</code></p>
<ul>
<li><code>aiplatform.interactions.cancel</code></li>
<li><code>aiplatform.interactions.create</code></li>
<li><code>aiplatform.interactions.delete</code></li>
<li><code>aiplatform.interactions.get</code></li>
<li><code>aiplatform.interactions.list</code></li>
</ul>
<p><code>aiplatform.locations.*</code></p>
<ul>
<li><code>aiplatform. locations. evaluateInstances</code></li>
<li><code>aiplatform.locations.get</code></li>
<li><code>aiplatform.locations.list</code></li>
</ul>
<p><code>aiplatform.memories.*</code></p>
<ul>
<li><code>aiplatform.memories.create</code></li>
<li><code>aiplatform.memories.delete</code></li>
<li><code>aiplatform.memories.generate</code></li>
<li><code>aiplatform.memories.get</code></li>
<li><code>aiplatform.memories.list</code></li>
<li><code>aiplatform.memories.retrieve</code></li>
<li><code>aiplatform.memories.update</code></li>
</ul>
<p><code>aiplatform.memoryBanks.*</code></p>
<ul>
<li><code>aiplatform.memoryBanks.create</code></li>
<li><code>aiplatform.memoryBanks.delete</code></li>
<li><code>aiplatform.memoryBanks.get</code></li>
<li><code>aiplatform.memoryBanks.list</code></li>
<li><code>aiplatform.memoryBanks.update</code></li>
</ul>
<p><code>aiplatform.memoryRevisions.*</code></p>
<ul>
<li><code>aiplatform.memoryRevisions.get</code></li>
<li><code>aiplatform. memoryRevisions. list</code></li>
<li><code>aiplatform. memoryRevisions. rollback</code></li>
</ul>
<p><code>aiplatform.metadataSchemas.*</code></p>
<ul>
<li><code>aiplatform. metadataSchemas. create</code></li>
<li><code>aiplatform. metadataSchemas. delete</code></li>
<li><code>aiplatform.metadataSchemas.get</code></li>
<li><code>aiplatform. metadataSchemas. list</code></li>
</ul>
<p><code>aiplatform.metadataStores.*</code></p>
<ul>
<li><code>aiplatform. metadataStores. create</code></li>
<li><code>aiplatform. metadataStores. delete</code></li>
<li><code>aiplatform.metadataStores.get</code></li>
<li><code>aiplatform.metadataStores.list</code></li>
</ul>
<p><code>aiplatform. migratableResources.*</code></p>
<ul>
<li><code>aiplatform. migratableResources. migrate</code></li>
<li><code>aiplatform. migratableResources. search</code></li>
</ul>
<p><code>aiplatform. modelDeploymentMonitoringJobs.*</code></p>
<ul>
<li><code>aiplatform. modelDeploymentMonitoringJobs. create</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. delete</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. get</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. list</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. pause</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. resume</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. searchStatsAnomalies</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. update</code></li>
</ul>
<p><code>aiplatform. modelEvaluationSlices.*</code></p>
<ul>
<li><code>aiplatform. modelEvaluationSlices. get</code></li>
<li><code>aiplatform. modelEvaluationSlices. import</code></li>
<li><code>aiplatform. modelEvaluationSlices. list</code></li>
</ul>
<p><code>aiplatform.modelEvaluations.*</code></p>
<ul>
<li><code>aiplatform. modelEvaluations. exportEvaluatedDataItems</code></li>
<li><code>aiplatform. modelEvaluations. get</code></li>
<li><code>aiplatform. modelEvaluations. import</code></li>
<li><code>aiplatform. modelEvaluations. list</code></li>
</ul>
<p><code>aiplatform. modelMonitoringJobs.*</code></p>
<ul>
<li><code>aiplatform. modelMonitoringJobs. create</code></li>
<li><code>aiplatform. modelMonitoringJobs. delete</code></li>
<li><code>aiplatform. modelMonitoringJobs. get</code></li>
<li><code>aiplatform. modelMonitoringJobs. list</code></li>
</ul>
<p><code>aiplatform.modelMonitors.*</code></p>
<ul>
<li><code>aiplatform. modelMonitors. create</code></li>
<li><code>aiplatform. modelMonitors. delete</code></li>
<li><code>aiplatform.modelMonitors.get</code></li>
<li><code>aiplatform.modelMonitors.list</code></li>
<li><code>aiplatform. modelMonitors. searchModelMonitoringAlerts</code></li>
<li><code>aiplatform. modelMonitors. searchModelMonitoringStats</code></li>
<li><code>aiplatform. modelMonitors. update</code></li>
</ul>
<p><code>aiplatform.models.*</code></p>
<ul>
<li><code>aiplatform.models.delete</code></li>
<li><code>aiplatform.models.export</code></li>
<li><code>aiplatform.models.get</code></li>
<li><code>aiplatform.models.list</code></li>
<li><code>aiplatform.models.update</code></li>
<li><code>aiplatform.models.upload</code></li>
</ul>
<p><code>aiplatform.monitoredAgents.*</code></p>
<ul>
<li><code>aiplatform. monitoredAgents. clearTrainingData</code></li>
<li><code>aiplatform. monitoredAgents. disable</code></li>
<li><code>aiplatform. monitoredAgents. enable</code></li>
<li><code>aiplatform.monitoredAgents.get</code></li>
<li><code>aiplatform. monitoredAgents. list</code></li>
</ul>
<p><code>aiplatform.nasJobs.*</code></p>
<ul>
<li><code>aiplatform.nasJobs.cancel</code></li>
<li><code>aiplatform.nasJobs.create</code></li>
<li><code>aiplatform.nasJobs.delete</code></li>
<li><code>aiplatform.nasJobs.get</code></li>
<li><code>aiplatform.nasJobs.list</code></li>
</ul>
<p><code>aiplatform.nasTrialDetails.*</code></p>
<ul>
<li><code>aiplatform.nasTrialDetails.get</code></li>
<li><code>aiplatform. nasTrialDetails. list</code></li>
</ul>
<p><code>aiplatform. notebookExecutionJobs.*</code></p>
<ul>
<li><code>aiplatform. notebookExecutionJobs. create</code></li>
<li><code>aiplatform. notebookExecutionJobs. delete</code></li>
<li><code>aiplatform. notebookExecutionJobs. get</code></li>
<li><code>aiplatform. notebookExecutionJobs. list</code></li>
</ul>
<p><code>aiplatform. notebookRuntimeTemplates. apply</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. create</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. delete</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. get</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. getIamPolicy</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. list</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. setDefault</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. update</code></p>
<p><code>aiplatform.notebookRuntimes.*</code></p>
<ul>
<li><code>aiplatform. notebookRuntimes. assign</code></li>
<li><code>aiplatform. notebookRuntimes. delete</code></li>
<li><code>aiplatform. notebookRuntimes. get</code></li>
<li><code>aiplatform. notebookRuntimes. list</code></li>
<li><code>aiplatform. notebookRuntimes. start</code></li>
<li><code>aiplatform. notebookRuntimes. update</code></li>
<li><code>aiplatform. notebookRuntimes. upgrade</code></li>
</ul>
<p><code>aiplatform.onlineEvaluators.*</code></p>
<ul>
<li><code>aiplatform. onlineEvaluators. create</code></li>
<li><code>aiplatform. onlineEvaluators. delete</code></li>
<li><code>aiplatform. onlineEvaluators. get</code></li>
<li><code>aiplatform. onlineEvaluators. list</code></li>
<li><code>aiplatform. onlineEvaluators. update</code></li>
</ul>
<p><code>aiplatform.operations.list</code></p>
<p><code>aiplatform. persistentResources.*</code></p>
<ul>
<li><code>aiplatform. persistentResources. create</code></li>
<li><code>aiplatform. persistentResources. delete</code></li>
<li><code>aiplatform. persistentResources. get</code></li>
<li><code>aiplatform. persistentResources. list</code></li>
</ul>
<p><code>aiplatform.pipelineJobs.*</code></p>
<ul>
<li><code>aiplatform.pipelineJobs.cancel</code></li>
<li><code>aiplatform.pipelineJobs.create</code></li>
<li><code>aiplatform.pipelineJobs.delete</code></li>
<li><code>aiplatform.pipelineJobs.get</code></li>
<li><code>aiplatform.pipelineJobs.list</code></li>
</ul>
<p><code>aiplatform. provisionedThroughputRevisions.*</code></p>
<ul>
<li><code>aiplatform. provisionedThroughputRevisions. get</code></li>
<li><code>aiplatform. provisionedThroughputRevisions. list</code></li>
</ul>
<p><code>aiplatform. provisionedThroughputs.*</code></p>
<ul>
<li><code>aiplatform. provisionedThroughputs. cancel</code></li>
<li><code>aiplatform. provisionedThroughputs. changeScope</code></li>
<li><code>aiplatform. provisionedThroughputs. create</code></li>
<li><code>aiplatform. provisionedThroughputs. get</code></li>
<li><code>aiplatform. provisionedThroughputs. list</code></li>
<li><code>aiplatform. provisionedThroughputs. split</code></li>
<li><code>aiplatform. provisionedThroughputs. update</code></li>
</ul>
<p><code>aiplatform.ragCorpora.*</code></p>
<ul>
<li><code>aiplatform.ragCorpora.create</code></li>
<li><code>aiplatform.ragCorpora.delete</code></li>
<li><code>aiplatform.ragCorpora.get</code></li>
<li><code>aiplatform.ragCorpora.list</code></li>
<li><code>aiplatform.ragCorpora.query</code></li>
<li><code>aiplatform.ragCorpora.update</code></li>
</ul>
<p><code>aiplatform.ragEngineConfigs.*</code></p>
<ul>
<li><code>aiplatform. ragEngineConfigs. get</code></li>
<li><code>aiplatform. ragEngineConfigs. update</code></li>
</ul>
<p><code>aiplatform.ragFiles.*</code></p>
<ul>
<li><code>aiplatform.ragFiles.delete</code></li>
<li><code>aiplatform.ragFiles.get</code></li>
<li><code>aiplatform.ragFiles.import</code></li>
<li><code>aiplatform.ragFiles.list</code></li>
<li><code>aiplatform.ragFiles.upload</code></li>
</ul>
<p><code>aiplatform. reasoningEngineRuntimeRevisions.*</code></p>
<ul>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. delete</code></li>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. get</code></li>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. list</code></li>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. query</code></li>
</ul>
<p><code>aiplatform. reasoningEngines. create</code></p>
<p><code>aiplatform. reasoningEngines. delete</code></p>
<p><code>aiplatform. reasoningEngines. get</code></p>
<p><code>aiplatform. reasoningEngines. getIamPolicy</code></p>
<p><code>aiplatform. reasoningEngines. list</code></p>
<p><code>aiplatform. reasoningEngines. query</code></p>
<p><code>aiplatform. reasoningEngines. update</code></p>
<p><code>aiplatform.responses.*</code></p>
<ul>
<li><code>aiplatform.responses.delete</code></li>
<li><code>aiplatform.responses.get</code></li>
</ul>
<p><code>aiplatform. sandboxEnvironments.*</code></p>
<ul>
<li><code>aiplatform. sandboxEnvironments. create</code></li>
<li><code>aiplatform. sandboxEnvironments. delete</code></li>
<li><code>aiplatform. sandboxEnvironments. execute</code></li>
<li><code>aiplatform. sandboxEnvironments. get</code></li>
<li><code>aiplatform. sandboxEnvironments. list</code></li>
</ul>
<p><code>aiplatform.schedules.*</code></p>
<ul>
<li><code>aiplatform.schedules.create</code></li>
<li><code>aiplatform.schedules.delete</code></li>
<li><code>aiplatform.schedules.get</code></li>
<li><code>aiplatform.schedules.list</code></li>
<li><code>aiplatform.schedules.update</code></li>
</ul>
<p><code>aiplatform. semanticGovernancePolicies.*</code></p>
<ul>
<li><code>aiplatform. semanticGovernancePolicies. create</code></li>
<li><code>aiplatform. semanticGovernancePolicies. delete</code></li>
<li><code>aiplatform. semanticGovernancePolicies. get</code></li>
<li><code>aiplatform. semanticGovernancePolicies. list</code></li>
<li><code>aiplatform. semanticGovernancePolicies. update</code></li>
</ul>
<p><code>aiplatform. semanticGovernancePolicyEngine.*</code></p>
<ul>
<li><code>aiplatform. semanticGovernancePolicyEngine. get</code></li>
<li><code>aiplatform. semanticGovernancePolicyEngine. update</code></li>
</ul>
<p><code>aiplatform.sessionEvents.*</code></p>
<ul>
<li><code>aiplatform. sessionEvents. append</code></li>
<li><code>aiplatform.sessionEvents.list</code></li>
</ul>
<p><code>aiplatform.sessions.*</code></p>
<ul>
<li><code>aiplatform.sessions.create</code></li>
<li><code>aiplatform.sessions.delete</code></li>
<li><code>aiplatform.sessions.get</code></li>
<li><code>aiplatform.sessions.list</code></li>
<li><code>aiplatform.sessions.run</code></li>
<li><code>aiplatform.sessions.update</code></li>
</ul>
<p><code>aiplatform.specialistPools.*</code></p>
<ul>
<li><code>aiplatform. specialistPools. create</code></li>
<li><code>aiplatform. specialistPools. delete</code></li>
<li><code>aiplatform.specialistPools.get</code></li>
<li><code>aiplatform. specialistPools. list</code></li>
<li><code>aiplatform. specialistPools. update</code></li>
</ul>
<p><code>aiplatform.studies.*</code></p>
<ul>
<li><code>aiplatform.studies.create</code></li>
<li><code>aiplatform.studies.delete</code></li>
<li><code>aiplatform.studies.get</code></li>
<li><code>aiplatform.studies.list</code></li>
<li><code>aiplatform.studies.update</code></li>
</ul>
<p><code>aiplatform. tensorboardExperiments.*</code></p>
<ul>
<li><code>aiplatform. tensorboardExperiments. create</code></li>
<li><code>aiplatform. tensorboardExperiments. delete</code></li>
<li><code>aiplatform. tensorboardExperiments. get</code></li>
<li><code>aiplatform. tensorboardExperiments. list</code></li>
<li><code>aiplatform. tensorboardExperiments. update</code></li>
<li><code>aiplatform. tensorboardExperiments. write</code></li>
</ul>
<p><code>aiplatform.tensorboardRuns.*</code></p>
<ul>
<li><code>aiplatform. tensorboardRuns. batchCreate</code></li>
<li><code>aiplatform. tensorboardRuns. create</code></li>
<li><code>aiplatform. tensorboardRuns. delete</code></li>
<li><code>aiplatform.tensorboardRuns.get</code></li>
<li><code>aiplatform. tensorboardRuns. list</code></li>
<li><code>aiplatform. tensorboardRuns. update</code></li>
<li><code>aiplatform. tensorboardRuns. write</code></li>
</ul>
<p><code>aiplatform. tensorboardTimeSeries.*</code></p>
<ul>
<li><code>aiplatform. tensorboardTimeSeries. batchCreate</code></li>
<li><code>aiplatform. tensorboardTimeSeries. batchRead</code></li>
<li><code>aiplatform. tensorboardTimeSeries. create</code></li>
<li><code>aiplatform. tensorboardTimeSeries. delete</code></li>
<li><code>aiplatform. tensorboardTimeSeries. get</code></li>
<li><code>aiplatform. tensorboardTimeSeries. list</code></li>
<li><code>aiplatform. tensorboardTimeSeries. read</code></li>
<li><code>aiplatform. tensorboardTimeSeries. update</code></li>
</ul>
<p><code>aiplatform.tensorboards.create</code></p>
<p><code>aiplatform.tensorboards.delete</code></p>
<p><code>aiplatform.tensorboards.get</code></p>
<p><code>aiplatform.tensorboards.list</code></p>
<p><code>aiplatform.tensorboards.update</code></p>
<p><code>aiplatform.trainingPipelines.*</code></p>
<ul>
<li><code>aiplatform. trainingPipelines. cancel</code></li>
<li><code>aiplatform. trainingPipelines. create</code></li>
<li><code>aiplatform. trainingPipelines. delete</code></li>
<li><code>aiplatform. trainingPipelines. get</code></li>
<li><code>aiplatform. trainingPipelines. list</code></li>
</ul>
<p><code>aiplatform.trials.*</code></p>
<ul>
<li><code>aiplatform.trials.create</code></li>
<li><code>aiplatform.trials.delete</code></li>
<li><code>aiplatform.trials.get</code></li>
<li><code>aiplatform.trials.list</code></li>
<li><code>aiplatform.trials.update</code></li>
</ul>
<p><code>aiplatform.tuningJobs.*</code></p>
<ul>
<li><code>aiplatform.tuningJobs.cancel</code></li>
<li><code>aiplatform.tuningJobs.create</code></li>
<li><code>aiplatform.tuningJobs.delete</code></li>
<li><code>aiplatform.tuningJobs.get</code></li>
<li><code>aiplatform.tuningJobs.list</code></li>
<li><code>aiplatform. tuningJobs. optimizePrompt</code></li>
<li><code>aiplatform. tuningJobs. validateReinforcementTuningReward</code></li>
<li><code>aiplatform. tuningJobs. vertexTune</code></li>
</ul>
<p><code>aiplatform.voices.*</code></p>
<ul>
<li><code>aiplatform.voices.create</code></li>
<li><code>aiplatform.voices.delete</code></li>
<li><code>aiplatform.voices.get</code></li>
<li><code>aiplatform.voices.list</code></li>
</ul>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p></td>
</tr>
<tr class="odd">
<td>Agent Platform Express User <sup>Beta</sup>
<p>( <code>roles/ aiplatform.expressUser</code> )</p>
<p>Grants user access to Agent Platform Express.</p></td>
<td><p><code>aiplatform.datasetVersions.*</code></p>
<ul>
<li><code>aiplatform. datasetVersions. create</code></li>
<li><code>aiplatform. datasetVersions. delete</code></li>
<li><code>aiplatform.datasetVersions.get</code></li>
<li><code>aiplatform. datasetVersions. list</code></li>
<li><code>aiplatform. datasetVersions. restore</code></li>
</ul>
<p><code>aiplatform.datasets.create</code></p>
<p><code>aiplatform.datasets.delete</code></p>
<p><code>aiplatform.datasets.get</code></p>
<p><code>aiplatform.datasets.list</code></p>
<p><code>aiplatform.datasets.update</code></p>
<p><code>aiplatform.endpoints.predict</code></p>
<p><code>aiplatform. locations. evaluateInstances</code></p>
<p><code>aiplatform.memories.*</code></p>
<ul>
<li><code>aiplatform.memories.create</code></li>
<li><code>aiplatform.memories.delete</code></li>
<li><code>aiplatform.memories.generate</code></li>
<li><code>aiplatform.memories.get</code></li>
<li><code>aiplatform.memories.list</code></li>
<li><code>aiplatform.memories.retrieve</code></li>
<li><code>aiplatform.memories.update</code></li>
</ul>
<p><code>aiplatform.memoryBanks.*</code></p>
<ul>
<li><code>aiplatform.memoryBanks.create</code></li>
<li><code>aiplatform.memoryBanks.delete</code></li>
<li><code>aiplatform.memoryBanks.get</code></li>
<li><code>aiplatform.memoryBanks.list</code></li>
<li><code>aiplatform.memoryBanks.update</code></li>
</ul>
<p><code>aiplatform.operations.list</code></p>
<p><code>aiplatform. reasoningEngines. create</code></p>
<p><code>aiplatform. reasoningEngines. delete</code></p>
<p><code>aiplatform. reasoningEngines. get</code></p>
<p><code>aiplatform. reasoningEngines. list</code></p>
<p><code>aiplatform. reasoningEngines. query</code></p>
<p><code>aiplatform. reasoningEngines. update</code></p>
<p><code>aiplatform.responses.*</code></p>
<ul>
<li><code>aiplatform.responses.delete</code></li>
<li><code>aiplatform.responses.get</code></li>
</ul>
<p><code>aiplatform. sandboxEnvironments.*</code></p>
<ul>
<li><code>aiplatform. sandboxEnvironments. create</code></li>
<li><code>aiplatform. sandboxEnvironments. delete</code></li>
<li><code>aiplatform. sandboxEnvironments. execute</code></li>
<li><code>aiplatform. sandboxEnvironments. get</code></li>
<li><code>aiplatform. sandboxEnvironments. list</code></li>
</ul>
<p><code>aiplatform.sessionEvents.*</code></p>
<ul>
<li><code>aiplatform. sessionEvents. append</code></li>
<li><code>aiplatform.sessionEvents.list</code></li>
</ul>
<p><code>aiplatform.sessions.create</code></p>
<p><code>aiplatform.sessions.delete</code></p>
<p><code>aiplatform.sessions.get</code></p>
<p><code>aiplatform.sessions.list</code></p>
<p><code>aiplatform.sessions.update</code></p></td>
</tr>
<tr class="even">
<td>Agent Platform User
<p>( <code>roles/ aiplatform.user</code> )</p>
<p>Grants access to use all resource in Agent Platform.</p></td>
<td><p><code>aiplatform. agentAnomalyDetectionScopes.*</code></p>
<ul>
<li><code>aiplatform. agentAnomalyDetectionScopes. create</code></li>
<li><code>aiplatform. agentAnomalyDetectionScopes. delete</code></li>
<li><code>aiplatform. agentAnomalyDetectionScopes. get</code></li>
<li><code>aiplatform. agentAnomalyDetectionScopes. list</code></li>
</ul>
<p><code>aiplatform.agentExamples.*</code></p>
<ul>
<li><code>aiplatform. agentExamples. create</code></li>
<li><code>aiplatform. agentExamples. delete</code></li>
<li><code>aiplatform.agentExamples.get</code></li>
<li><code>aiplatform.agentExamples.list</code></li>
<li><code>aiplatform. agentExamples. update</code></li>
</ul>
<p><code>aiplatform.agents.create</code></p>
<p><code>aiplatform.agents.search</code></p>
<p><code>aiplatform. analyzedInvocations.*</code></p>
<ul>
<li><code>aiplatform. analyzedInvocations. get</code></li>
<li><code>aiplatform. analyzedInvocations. list</code></li>
</ul>
<p><code>aiplatform.analyzedSessions.*</code></p>
<ul>
<li><code>aiplatform. analyzedSessions. aggregate</code></li>
<li><code>aiplatform. analyzedSessions. get</code></li>
<li><code>aiplatform. analyzedSessions. list</code></li>
</ul>
<p><code>aiplatform.annotationSpecs.*</code></p>
<ul>
<li><code>aiplatform. annotationSpecs. create</code></li>
<li><code>aiplatform. annotationSpecs. delete</code></li>
<li><code>aiplatform.annotationSpecs.get</code></li>
<li><code>aiplatform. annotationSpecs. list</code></li>
<li><code>aiplatform. annotationSpecs. update</code></li>
</ul>
<p><code>aiplatform.annotations.*</code></p>
<ul>
<li><code>aiplatform.annotations.create</code></li>
<li><code>aiplatform.annotations.delete</code></li>
<li><code>aiplatform.annotations.get</code></li>
<li><code>aiplatform.annotations.list</code></li>
<li><code>aiplatform.annotations.update</code></li>
</ul>
<p><code>aiplatform.apps.*</code></p>
<ul>
<li><code>aiplatform.apps.create</code></li>
<li><code>aiplatform.apps.delete</code></li>
<li><code>aiplatform.apps.get</code></li>
<li><code>aiplatform.apps.list</code></li>
<li><code>aiplatform.apps.update</code></li>
</ul>
<p><code>aiplatform.artifacts.*</code></p>
<ul>
<li><code>aiplatform.artifacts.create</code></li>
<li><code>aiplatform.artifacts.delete</code></li>
<li><code>aiplatform.artifacts.get</code></li>
<li><code>aiplatform.artifacts.list</code></li>
<li><code>aiplatform.artifacts.update</code></li>
</ul>
<p><code>aiplatform.backtests.*</code></p>
<ul>
<li><code>aiplatform.backtests.create</code></li>
<li><code>aiplatform.backtests.get</code></li>
<li><code>aiplatform.backtests.list</code></li>
</ul>
<p><code>aiplatform. batchPredictionJobs.*</code></p>
<ul>
<li><code>aiplatform. batchPredictionJobs. cancel</code></li>
<li><code>aiplatform. batchPredictionJobs. create</code></li>
<li><code>aiplatform. batchPredictionJobs. delete</code></li>
<li><code>aiplatform. batchPredictionJobs. get</code></li>
<li><code>aiplatform. batchPredictionJobs. list</code></li>
</ul>
<p><code>aiplatform.cacheConfigs.get</code></p>
<p><code>aiplatform.cachedContents.*</code></p>
<ul>
<li><code>aiplatform. cachedContents. create</code></li>
<li><code>aiplatform. cachedContents. delete</code></li>
<li><code>aiplatform.cachedContents.get</code></li>
<li><code>aiplatform.cachedContents.list</code></li>
<li><code>aiplatform. cachedContents. update</code></li>
</ul>
<p><code>aiplatform.claudeFiles.*</code></p>
<ul>
<li><code>aiplatform.claudeFiles.create</code></li>
<li><code>aiplatform.claudeFiles.delete</code></li>
<li><code>aiplatform. claudeFiles. download</code></li>
<li><code>aiplatform.claudeFiles.get</code></li>
<li><code>aiplatform.claudeFiles.list</code></li>
</ul>
<p><code>aiplatform.consents.get</code></p>
<p><code>aiplatform.contexts.*</code></p>
<ul>
<li><code>aiplatform. contexts. addContextArtifactsAndExecutions</code></li>
<li><code>aiplatform. contexts. addContextChildren</code></li>
<li><code>aiplatform.contexts.create</code></li>
<li><code>aiplatform.contexts.delete</code></li>
<li><code>aiplatform.contexts.get</code></li>
<li><code>aiplatform.contexts.list</code></li>
<li><code>aiplatform. contexts. queryContextLineageSubgraph</code></li>
<li><code>aiplatform.contexts.update</code></li>
</ul>
<p><code>aiplatform.customJobs.*</code></p>
<ul>
<li><code>aiplatform.customJobs.cancel</code></li>
<li><code>aiplatform.customJobs.create</code></li>
<li><code>aiplatform.customJobs.delete</code></li>
<li><code>aiplatform.customJobs.get</code></li>
<li><code>aiplatform.customJobs.list</code></li>
</ul>
<p><code>aiplatform.dataItems.*</code></p>
<ul>
<li><code>aiplatform.dataItems.create</code></li>
<li><code>aiplatform.dataItems.delete</code></li>
<li><code>aiplatform.dataItems.get</code></li>
<li><code>aiplatform.dataItems.list</code></li>
<li><code>aiplatform.dataItems.update</code></li>
</ul>
<p><code>aiplatform.dataLabelingJobs.*</code></p>
<ul>
<li><code>aiplatform. dataLabelingJobs. cancel</code></li>
<li><code>aiplatform. dataLabelingJobs. create</code></li>
<li><code>aiplatform. dataLabelingJobs. delete</code></li>
<li><code>aiplatform. dataLabelingJobs. get</code></li>
<li><code>aiplatform. dataLabelingJobs. list</code></li>
</ul>
<p><code>aiplatform.datasetVersions.*</code></p>
<ul>
<li><code>aiplatform. datasetVersions. create</code></li>
<li><code>aiplatform. datasetVersions. delete</code></li>
<li><code>aiplatform.datasetVersions.get</code></li>
<li><code>aiplatform. datasetVersions. list</code></li>
<li><code>aiplatform. datasetVersions. restore</code></li>
</ul>
<p><code>aiplatform.datasets.*</code></p>
<ul>
<li><code>aiplatform.datasets.create</code></li>
<li><code>aiplatform.datasets.delete</code></li>
<li><code>aiplatform.datasets.export</code></li>
<li><code>aiplatform.datasets.get</code></li>
<li><code>aiplatform.datasets.import</code></li>
<li><code>aiplatform.datasets.list</code></li>
<li><code>aiplatform.datasets.update</code></li>
</ul>
<p><code>aiplatform. deploymentResourcePools.*</code></p>
<ul>
<li><code>aiplatform. deploymentResourcePools. create</code></li>
<li><code>aiplatform. deploymentResourcePools. delete</code></li>
<li><code>aiplatform. deploymentResourcePools. get</code></li>
<li><code>aiplatform. deploymentResourcePools. list</code></li>
<li><code>aiplatform. deploymentResourcePools. queryDeployedModels</code></li>
<li><code>aiplatform. deploymentResourcePools. update</code></li>
</ul>
<p><code>aiplatform.detectors.*</code></p>
<ul>
<li><code>aiplatform.detectors.create</code></li>
<li><code>aiplatform.detectors.delete</code></li>
<li><code>aiplatform.detectors.disable</code></li>
<li><code>aiplatform.detectors.enable</code></li>
<li><code>aiplatform.detectors.get</code></li>
<li><code>aiplatform.detectors.list</code></li>
<li><code>aiplatform.detectors.update</code></li>
</ul>
<p><code>aiplatform. edgeDeploymentJobs.*</code></p>
<ul>
<li><code>aiplatform. edgeDeploymentJobs. create</code></li>
<li><code>aiplatform. edgeDeploymentJobs. delete</code></li>
<li><code>aiplatform. edgeDeploymentJobs. get</code></li>
<li><code>aiplatform. edgeDeploymentJobs. list</code></li>
</ul>
<p><code>aiplatform. edgeDeviceDebugInfo. get</code></p>
<p><code>aiplatform.edgeDevices.*</code></p>
<ul>
<li><code>aiplatform.edgeDevices.create</code></li>
<li><code>aiplatform.edgeDevices.delete</code></li>
<li><code>aiplatform.edgeDevices.get</code></li>
<li><code>aiplatform.edgeDevices.list</code></li>
<li><code>aiplatform.edgeDevices.update</code></li>
</ul>
<p><code>aiplatform.endpoints.create</code></p>
<p><code>aiplatform.endpoints.delete</code></p>
<p><code>aiplatform.endpoints.deploy</code></p>
<p><code>aiplatform.endpoints.explain</code></p>
<p><code>aiplatform. endpoints. fetchPublisherModelConfig</code></p>
<p><code>aiplatform.endpoints.get</code></p>
<p><code>aiplatform. endpoints. getIamPolicy</code></p>
<p><code>aiplatform.endpoints.list</code></p>
<p><code>aiplatform.endpoints.predict</code></p>
<p><code>aiplatform. endpoints. setPublisherModelConfig</code></p>
<p><code>aiplatform.endpoints.undeploy</code></p>
<p><code>aiplatform.endpoints.update</code></p>
<p><code>aiplatform.entityTypes.create</code></p>
<p><code>aiplatform.entityTypes.delete</code></p>
<p><code>aiplatform. entityTypes. deleteFeatureValues</code></p>
<p><code>aiplatform. entityTypes. exportFeatureValues</code></p>
<p><code>aiplatform.entityTypes.get</code></p>
<p><code>aiplatform. entityTypes. getIamPolicy</code></p>
<p><code>aiplatform. entityTypes. importFeatureValues</code></p>
<p><code>aiplatform.entityTypes.list</code></p>
<p><code>aiplatform. entityTypes. readFeatureValues</code></p>
<p><code>aiplatform. entityTypes. streamingReadFeatureValues</code></p>
<p><code>aiplatform.entityTypes.update</code></p>
<p><code>aiplatform. entityTypes. writeFeatureValues</code></p>
<p><code>aiplatform. evaluationExperiments.*</code></p>
<ul>
<li><code>aiplatform. evaluationExperiments. create</code></li>
<li><code>aiplatform. evaluationExperiments. delete</code></li>
<li><code>aiplatform. evaluationExperiments. get</code></li>
<li><code>aiplatform. evaluationExperiments. list</code></li>
<li><code>aiplatform. evaluationExperiments. update</code></li>
</ul>
<p><code>aiplatform. evaluationItemRevisions. get</code></p>
<p><code>aiplatform.evaluationItems.*</code></p>
<ul>
<li><code>aiplatform. evaluationItems. create</code></li>
<li><code>aiplatform. evaluationItems. delete</code></li>
<li><code>aiplatform.evaluationItems.get</code></li>
<li><code>aiplatform. evaluationItems. list</code></li>
<li><code>aiplatform. evaluationItems. update</code></li>
</ul>
<p><code>aiplatform.evaluationMetrics.*</code></p>
<ul>
<li><code>aiplatform. evaluationMetrics. create</code></li>
<li><code>aiplatform. evaluationMetrics. delete</code></li>
<li><code>aiplatform. evaluationMetrics. get</code></li>
<li><code>aiplatform. evaluationMetrics. list</code></li>
</ul>
<p><code>aiplatform.evaluationRuns.*</code></p>
<ul>
<li><code>aiplatform. evaluationRuns. cancel</code></li>
<li><code>aiplatform. evaluationRuns. create</code></li>
<li><code>aiplatform. evaluationRuns. delete</code></li>
<li><code>aiplatform. evaluationRuns. execute</code></li>
<li><code>aiplatform.evaluationRuns.get</code></li>
<li><code>aiplatform.evaluationRuns.list</code></li>
<li><code>aiplatform. evaluationRuns. update</code></li>
</ul>
<p><code>aiplatform. evaluationSetRevisions.*</code></p>
<ul>
<li><code>aiplatform. evaluationSetRevisions. delete</code></li>
<li><code>aiplatform. evaluationSetRevisions. get</code></li>
</ul>
<p><code>aiplatform.evaluationSets.*</code></p>
<ul>
<li><code>aiplatform. evaluationSets. create</code></li>
<li><code>aiplatform. evaluationSets. delete</code></li>
<li><code>aiplatform.evaluationSets.get</code></li>
<li><code>aiplatform. evaluationSets. import</code></li>
<li><code>aiplatform.evaluationSets.list</code></li>
<li><code>aiplatform. evaluationSets. update</code></li>
</ul>
<p><code>aiplatform.exampleStores.*</code></p>
<ul>
<li><code>aiplatform. exampleStores. create</code></li>
<li><code>aiplatform. exampleStores. delete</code></li>
<li><code>aiplatform.exampleStores.get</code></li>
<li><code>aiplatform.exampleStores.list</code></li>
<li><code>aiplatform. exampleStores. readExample</code></li>
<li><code>aiplatform. exampleStores. update</code></li>
<li><code>aiplatform. exampleStores. writeExample</code></li>
</ul>
<p><code>aiplatform.executions.*</code></p>
<ul>
<li><code>aiplatform. executions. addExecutionEvents</code></li>
<li><code>aiplatform.executions.create</code></li>
<li><code>aiplatform.executions.delete</code></li>
<li><code>aiplatform.executions.get</code></li>
<li><code>aiplatform.executions.list</code></li>
<li><code>aiplatform. executions. queryExecutionInputsAndOutputs</code></li>
<li><code>aiplatform.executions.update</code></li>
</ul>
<p><code>aiplatform.extensions.*</code></p>
<ul>
<li><code>aiplatform.extensions.delete</code></li>
<li><code>aiplatform.extensions.execute</code></li>
<li><code>aiplatform.extensions.get</code></li>
<li><code>aiplatform.extensions.import</code></li>
<li><code>aiplatform.extensions.list</code></li>
<li><code>aiplatform.extensions.update</code></li>
</ul>
<p><code>aiplatform. featureGroups. create</code></p>
<p><code>aiplatform. featureGroups. delete</code></p>
<p><code>aiplatform.featureGroups.get</code></p>
<p><code>aiplatform. featureGroups. getIamPolicy</code></p>
<p><code>aiplatform.featureGroups.list</code></p>
<p><code>aiplatform. featureGroups. update</code></p>
<p><code>aiplatform. featureMonitorJobs.*</code></p>
<ul>
<li><code>aiplatform. featureMonitorJobs. create</code></li>
<li><code>aiplatform. featureMonitorJobs. get</code></li>
<li><code>aiplatform. featureMonitorJobs. list</code></li>
</ul>
<p><code>aiplatform.featureMonitors.*</code></p>
<ul>
<li><code>aiplatform. featureMonitors. create</code></li>
<li><code>aiplatform. featureMonitors. delete</code></li>
<li><code>aiplatform.featureMonitors.get</code></li>
<li><code>aiplatform. featureMonitors. list</code></li>
<li><code>aiplatform. featureMonitors. update</code></li>
</ul>
<p><code>aiplatform. featureOnlineStores. create</code></p>
<p><code>aiplatform. featureOnlineStores. delete</code></p>
<p><code>aiplatform. featureOnlineStores. get</code></p>
<p><code>aiplatform. featureOnlineStores. getIamPolicy</code></p>
<p><code>aiplatform. featureOnlineStores. list</code></p>
<p><code>aiplatform. featureOnlineStores. update</code></p>
<p><code>aiplatform.featureViewSyncs.*</code></p>
<ul>
<li><code>aiplatform. featureViewSyncs. get</code></li>
<li><code>aiplatform. featureViewSyncs. list</code></li>
</ul>
<p><code>aiplatform.featureViews.create</code></p>
<p><code>aiplatform.featureViews.delete</code></p>
<p><code>aiplatform. featureViews. directWrite</code></p>
<p><code>aiplatform. featureViews. fetchFeatureValues</code></p>
<p><code>aiplatform.featureViews.get</code></p>
<p><code>aiplatform. featureViews. getIamPolicy</code></p>
<p><code>aiplatform.featureViews.list</code></p>
<p><code>aiplatform. featureViews. searchNearestEntities</code></p>
<p><code>aiplatform.featureViews.sync</code></p>
<p><code>aiplatform.featureViews.update</code></p>
<p><code>aiplatform.features.*</code></p>
<ul>
<li><code>aiplatform.features.create</code></li>
<li><code>aiplatform.features.delete</code></li>
<li><code>aiplatform.features.get</code></li>
<li><code>aiplatform.features.list</code></li>
<li><code>aiplatform.features.update</code></li>
</ul>
<p><code>aiplatform. featurestores. batchReadFeatureValues</code></p>
<p><code>aiplatform. featurestores. create</code></p>
<p><code>aiplatform. featurestores. delete</code></p>
<p><code>aiplatform. featurestores. exportFeatures</code></p>
<p><code>aiplatform.featurestores.get</code></p>
<p><code>aiplatform. featurestores. getIamPolicy</code></p>
<p><code>aiplatform. featurestores. importFeatures</code></p>
<p><code>aiplatform.featurestores.list</code></p>
<p><code>aiplatform. featurestores. readFeatures</code></p>
<p><code>aiplatform. featurestores. update</code></p>
<p><code>aiplatform. featurestores. writeFeatures</code></p>
<p><code>aiplatform.humanInTheLoops.*</code></p>
<ul>
<li><code>aiplatform. humanInTheLoops. cancel</code></li>
<li><code>aiplatform. humanInTheLoops. create</code></li>
<li><code>aiplatform. humanInTheLoops. delete</code></li>
<li><code>aiplatform.humanInTheLoops.get</code></li>
<li><code>aiplatform. humanInTheLoops. list</code></li>
<li><code>aiplatform. humanInTheLoops. queryAnnotationStats</code></li>
<li><code>aiplatform. humanInTheLoops. send</code></li>
<li><code>aiplatform. humanInTheLoops. update</code></li>
</ul>
<p><code>aiplatform. hyperparameterTuningJobs.*</code></p>
<ul>
<li><code>aiplatform. hyperparameterTuningJobs. cancel</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. create</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. delete</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. get</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. list</code></li>
</ul>
<p><code>aiplatform.indexEndpoints.*</code></p>
<ul>
<li><code>aiplatform. indexEndpoints. create</code></li>
<li><code>aiplatform. indexEndpoints. delete</code></li>
<li><code>aiplatform. indexEndpoints. deploy</code></li>
<li><code>aiplatform.indexEndpoints.get</code></li>
<li><code>aiplatform.indexEndpoints.list</code></li>
<li><code>aiplatform. indexEndpoints. queryVectors</code></li>
<li><code>aiplatform. indexEndpoints. undeploy</code></li>
<li><code>aiplatform. indexEndpoints. update</code></li>
</ul>
<p><code>aiplatform.indexes.*</code></p>
<ul>
<li><code>aiplatform.indexes.create</code></li>
<li><code>aiplatform.indexes.delete</code></li>
<li><code>aiplatform.indexes.get</code></li>
<li><code>aiplatform.indexes.list</code></li>
<li><code>aiplatform.indexes.update</code></li>
</ul>
<p><code>aiplatform.interactions.*</code></p>
<ul>
<li><code>aiplatform.interactions.cancel</code></li>
<li><code>aiplatform.interactions.create</code></li>
<li><code>aiplatform.interactions.delete</code></li>
<li><code>aiplatform.interactions.get</code></li>
<li><code>aiplatform.interactions.list</code></li>
</ul>
<p><code>aiplatform.locations.*</code></p>
<ul>
<li><code>aiplatform. locations. evaluateInstances</code></li>
<li><code>aiplatform.locations.get</code></li>
<li><code>aiplatform.locations.list</code></li>
</ul>
<p><code>aiplatform.memories.*</code></p>
<ul>
<li><code>aiplatform.memories.create</code></li>
<li><code>aiplatform.memories.delete</code></li>
<li><code>aiplatform.memories.generate</code></li>
<li><code>aiplatform.memories.get</code></li>
<li><code>aiplatform.memories.list</code></li>
<li><code>aiplatform.memories.retrieve</code></li>
<li><code>aiplatform.memories.update</code></li>
</ul>
<p><code>aiplatform.memoryBanks.*</code></p>
<ul>
<li><code>aiplatform.memoryBanks.create</code></li>
<li><code>aiplatform.memoryBanks.delete</code></li>
<li><code>aiplatform.memoryBanks.get</code></li>
<li><code>aiplatform.memoryBanks.list</code></li>
<li><code>aiplatform.memoryBanks.update</code></li>
</ul>
<p><code>aiplatform.memoryRevisions.*</code></p>
<ul>
<li><code>aiplatform.memoryRevisions.get</code></li>
<li><code>aiplatform. memoryRevisions. list</code></li>
<li><code>aiplatform. memoryRevisions. rollback</code></li>
</ul>
<p><code>aiplatform.metadataSchemas.*</code></p>
<ul>
<li><code>aiplatform. metadataSchemas. create</code></li>
<li><code>aiplatform. metadataSchemas. delete</code></li>
<li><code>aiplatform.metadataSchemas.get</code></li>
<li><code>aiplatform. metadataSchemas. list</code></li>
</ul>
<p><code>aiplatform.metadataStores.*</code></p>
<ul>
<li><code>aiplatform. metadataStores. create</code></li>
<li><code>aiplatform. metadataStores. delete</code></li>
<li><code>aiplatform.metadataStores.get</code></li>
<li><code>aiplatform.metadataStores.list</code></li>
</ul>
<p><code>aiplatform. migratableResources. search</code></p>
<p><code>aiplatform. modelDeploymentMonitoringJobs.*</code></p>
<ul>
<li><code>aiplatform. modelDeploymentMonitoringJobs. create</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. delete</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. get</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. list</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. pause</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. resume</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. searchStatsAnomalies</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. update</code></li>
</ul>
<p><code>aiplatform. modelEvaluationSlices.*</code></p>
<ul>
<li><code>aiplatform. modelEvaluationSlices. get</code></li>
<li><code>aiplatform. modelEvaluationSlices. import</code></li>
<li><code>aiplatform. modelEvaluationSlices. list</code></li>
</ul>
<p><code>aiplatform.modelEvaluations.*</code></p>
<ul>
<li><code>aiplatform. modelEvaluations. exportEvaluatedDataItems</code></li>
<li><code>aiplatform. modelEvaluations. get</code></li>
<li><code>aiplatform. modelEvaluations. import</code></li>
<li><code>aiplatform. modelEvaluations. list</code></li>
</ul>
<p><code>aiplatform. modelMonitoringJobs.*</code></p>
<ul>
<li><code>aiplatform. modelMonitoringJobs. create</code></li>
<li><code>aiplatform. modelMonitoringJobs. delete</code></li>
<li><code>aiplatform. modelMonitoringJobs. get</code></li>
<li><code>aiplatform. modelMonitoringJobs. list</code></li>
</ul>
<p><code>aiplatform.modelMonitors.*</code></p>
<ul>
<li><code>aiplatform. modelMonitors. create</code></li>
<li><code>aiplatform. modelMonitors. delete</code></li>
<li><code>aiplatform.modelMonitors.get</code></li>
<li><code>aiplatform.modelMonitors.list</code></li>
<li><code>aiplatform. modelMonitors. searchModelMonitoringAlerts</code></li>
<li><code>aiplatform. modelMonitors. searchModelMonitoringStats</code></li>
<li><code>aiplatform. modelMonitors. update</code></li>
</ul>
<p><code>aiplatform.models.*</code></p>
<ul>
<li><code>aiplatform.models.delete</code></li>
<li><code>aiplatform.models.export</code></li>
<li><code>aiplatform.models.get</code></li>
<li><code>aiplatform.models.list</code></li>
<li><code>aiplatform.models.update</code></li>
<li><code>aiplatform.models.upload</code></li>
</ul>
<p><code>aiplatform. monitoredAgents. disable</code></p>
<p><code>aiplatform. monitoredAgents. enable</code></p>
<p><code>aiplatform.monitoredAgents.get</code></p>
<p><code>aiplatform. monitoredAgents. list</code></p>
<p><code>aiplatform.nasJobs.*</code></p>
<ul>
<li><code>aiplatform.nasJobs.cancel</code></li>
<li><code>aiplatform.nasJobs.create</code></li>
<li><code>aiplatform.nasJobs.delete</code></li>
<li><code>aiplatform.nasJobs.get</code></li>
<li><code>aiplatform.nasJobs.list</code></li>
</ul>
<p><code>aiplatform.nasTrialDetails.*</code></p>
<ul>
<li><code>aiplatform.nasTrialDetails.get</code></li>
<li><code>aiplatform. nasTrialDetails. list</code></li>
</ul>
<p><code>aiplatform. notebookExecutionJobs.*</code></p>
<ul>
<li><code>aiplatform. notebookExecutionJobs. create</code></li>
<li><code>aiplatform. notebookExecutionJobs. delete</code></li>
<li><code>aiplatform. notebookExecutionJobs. get</code></li>
<li><code>aiplatform. notebookExecutionJobs. list</code></li>
</ul>
<p><code>aiplatform. notebookRuntimeTemplates. apply</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. create</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. delete</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. get</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. getIamPolicy</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. list</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. update</code></p>
<p><code>aiplatform.notebookRuntimes.*</code></p>
<ul>
<li><code>aiplatform. notebookRuntimes. assign</code></li>
<li><code>aiplatform. notebookRuntimes. delete</code></li>
<li><code>aiplatform. notebookRuntimes. get</code></li>
<li><code>aiplatform. notebookRuntimes. list</code></li>
<li><code>aiplatform. notebookRuntimes. start</code></li>
<li><code>aiplatform. notebookRuntimes. update</code></li>
<li><code>aiplatform. notebookRuntimes. upgrade</code></li>
</ul>
<p><code>aiplatform.onlineEvaluators.*</code></p>
<ul>
<li><code>aiplatform. onlineEvaluators. create</code></li>
<li><code>aiplatform. onlineEvaluators. delete</code></li>
<li><code>aiplatform. onlineEvaluators. get</code></li>
<li><code>aiplatform. onlineEvaluators. list</code></li>
<li><code>aiplatform. onlineEvaluators. update</code></li>
</ul>
<p><code>aiplatform.operations.list</code></p>
<p><code>aiplatform. persistentResources. get</code></p>
<p><code>aiplatform. persistentResources. list</code></p>
<p><code>aiplatform.pipelineJobs.*</code></p>
<ul>
<li><code>aiplatform.pipelineJobs.cancel</code></li>
<li><code>aiplatform.pipelineJobs.create</code></li>
<li><code>aiplatform.pipelineJobs.delete</code></li>
<li><code>aiplatform.pipelineJobs.get</code></li>
<li><code>aiplatform.pipelineJobs.list</code></li>
</ul>
<p><code>aiplatform. provisionedThroughputRevisions.*</code></p>
<ul>
<li><code>aiplatform. provisionedThroughputRevisions. get</code></li>
<li><code>aiplatform. provisionedThroughputRevisions. list</code></li>
</ul>
<p><code>aiplatform. provisionedThroughputs. get</code></p>
<p><code>aiplatform. provisionedThroughputs. list</code></p>
<p><code>aiplatform.ragCorpora.*</code></p>
<ul>
<li><code>aiplatform.ragCorpora.create</code></li>
<li><code>aiplatform.ragCorpora.delete</code></li>
<li><code>aiplatform.ragCorpora.get</code></li>
<li><code>aiplatform.ragCorpora.list</code></li>
<li><code>aiplatform.ragCorpora.query</code></li>
<li><code>aiplatform.ragCorpora.update</code></li>
</ul>
<p><code>aiplatform. ragEngineConfigs. get</code></p>
<p><code>aiplatform.ragFiles.*</code></p>
<ul>
<li><code>aiplatform.ragFiles.delete</code></li>
<li><code>aiplatform.ragFiles.get</code></li>
<li><code>aiplatform.ragFiles.import</code></li>
<li><code>aiplatform.ragFiles.list</code></li>
<li><code>aiplatform.ragFiles.upload</code></li>
</ul>
<p><code>aiplatform. reasoningEngineRuntimeRevisions.*</code></p>
<ul>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. delete</code></li>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. get</code></li>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. list</code></li>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. query</code></li>
</ul>
<p><code>aiplatform. reasoningEngines. create</code></p>
<p><code>aiplatform. reasoningEngines. delete</code></p>
<p><code>aiplatform. reasoningEngines. get</code></p>
<p><code>aiplatform. reasoningEngines. list</code></p>
<p><code>aiplatform. reasoningEngines. query</code></p>
<p><code>aiplatform. reasoningEngines. update</code></p>
<p><code>aiplatform.responses.*</code></p>
<ul>
<li><code>aiplatform.responses.delete</code></li>
<li><code>aiplatform.responses.get</code></li>
</ul>
<p><code>aiplatform. sandboxEnvironments.*</code></p>
<ul>
<li><code>aiplatform. sandboxEnvironments. create</code></li>
<li><code>aiplatform. sandboxEnvironments. delete</code></li>
<li><code>aiplatform. sandboxEnvironments. execute</code></li>
<li><code>aiplatform. sandboxEnvironments. get</code></li>
<li><code>aiplatform. sandboxEnvironments. list</code></li>
</ul>
<p><code>aiplatform.schedules.*</code></p>
<ul>
<li><code>aiplatform.schedules.create</code></li>
<li><code>aiplatform.schedules.delete</code></li>
<li><code>aiplatform.schedules.get</code></li>
<li><code>aiplatform.schedules.list</code></li>
<li><code>aiplatform.schedules.update</code></li>
</ul>
<p><code>aiplatform. semanticGovernancePolicies.*</code></p>
<ul>
<li><code>aiplatform. semanticGovernancePolicies. create</code></li>
<li><code>aiplatform. semanticGovernancePolicies. delete</code></li>
<li><code>aiplatform. semanticGovernancePolicies. get</code></li>
<li><code>aiplatform. semanticGovernancePolicies. list</code></li>
<li><code>aiplatform. semanticGovernancePolicies. update</code></li>
</ul>
<p><code>aiplatform. semanticGovernancePolicyEngine.*</code></p>
<ul>
<li><code>aiplatform. semanticGovernancePolicyEngine. get</code></li>
<li><code>aiplatform. semanticGovernancePolicyEngine. update</code></li>
</ul>
<p><code>aiplatform.sessionEvents.*</code></p>
<ul>
<li><code>aiplatform. sessionEvents. append</code></li>
<li><code>aiplatform.sessionEvents.list</code></li>
</ul>
<p><code>aiplatform.sessions.*</code></p>
<ul>
<li><code>aiplatform.sessions.create</code></li>
<li><code>aiplatform.sessions.delete</code></li>
<li><code>aiplatform.sessions.get</code></li>
<li><code>aiplatform.sessions.list</code></li>
<li><code>aiplatform.sessions.run</code></li>
<li><code>aiplatform.sessions.update</code></li>
</ul>
<p><code>aiplatform.specialistPools.*</code></p>
<ul>
<li><code>aiplatform. specialistPools. create</code></li>
<li><code>aiplatform. specialistPools. delete</code></li>
<li><code>aiplatform.specialistPools.get</code></li>
<li><code>aiplatform. specialistPools. list</code></li>
<li><code>aiplatform. specialistPools. update</code></li>
</ul>
<p><code>aiplatform.studies.*</code></p>
<ul>
<li><code>aiplatform.studies.create</code></li>
<li><code>aiplatform.studies.delete</code></li>
<li><code>aiplatform.studies.get</code></li>
<li><code>aiplatform.studies.list</code></li>
<li><code>aiplatform.studies.update</code></li>
</ul>
<p><code>aiplatform. tensorboardExperiments.*</code></p>
<ul>
<li><code>aiplatform. tensorboardExperiments. create</code></li>
<li><code>aiplatform. tensorboardExperiments. delete</code></li>
<li><code>aiplatform. tensorboardExperiments. get</code></li>
<li><code>aiplatform. tensorboardExperiments. list</code></li>
<li><code>aiplatform. tensorboardExperiments. update</code></li>
<li><code>aiplatform. tensorboardExperiments. write</code></li>
</ul>
<p><code>aiplatform.tensorboardRuns.*</code></p>
<ul>
<li><code>aiplatform. tensorboardRuns. batchCreate</code></li>
<li><code>aiplatform. tensorboardRuns. create</code></li>
<li><code>aiplatform. tensorboardRuns. delete</code></li>
<li><code>aiplatform.tensorboardRuns.get</code></li>
<li><code>aiplatform. tensorboardRuns. list</code></li>
<li><code>aiplatform. tensorboardRuns. update</code></li>
<li><code>aiplatform. tensorboardRuns. write</code></li>
</ul>
<p><code>aiplatform. tensorboardTimeSeries.*</code></p>
<ul>
<li><code>aiplatform. tensorboardTimeSeries. batchCreate</code></li>
<li><code>aiplatform. tensorboardTimeSeries. batchRead</code></li>
<li><code>aiplatform. tensorboardTimeSeries. create</code></li>
<li><code>aiplatform. tensorboardTimeSeries. delete</code></li>
<li><code>aiplatform. tensorboardTimeSeries. get</code></li>
<li><code>aiplatform. tensorboardTimeSeries. list</code></li>
<li><code>aiplatform. tensorboardTimeSeries. read</code></li>
<li><code>aiplatform. tensorboardTimeSeries. update</code></li>
</ul>
<p><code>aiplatform.tensorboards.create</code></p>
<p><code>aiplatform.tensorboards.delete</code></p>
<p><code>aiplatform.tensorboards.get</code></p>
<p><code>aiplatform.tensorboards.list</code></p>
<p><code>aiplatform.tensorboards.update</code></p>
<p><code>aiplatform.trainingPipelines.*</code></p>
<ul>
<li><code>aiplatform. trainingPipelines. cancel</code></li>
<li><code>aiplatform. trainingPipelines. create</code></li>
<li><code>aiplatform. trainingPipelines. delete</code></li>
<li><code>aiplatform. trainingPipelines. get</code></li>
<li><code>aiplatform. trainingPipelines. list</code></li>
</ul>
<p><code>aiplatform.trials.*</code></p>
<ul>
<li><code>aiplatform.trials.create</code></li>
<li><code>aiplatform.trials.delete</code></li>
<li><code>aiplatform.trials.get</code></li>
<li><code>aiplatform.trials.list</code></li>
<li><code>aiplatform.trials.update</code></li>
</ul>
<p><code>aiplatform.tuningJobs.*</code></p>
<ul>
<li><code>aiplatform.tuningJobs.cancel</code></li>
<li><code>aiplatform.tuningJobs.create</code></li>
<li><code>aiplatform.tuningJobs.delete</code></li>
<li><code>aiplatform.tuningJobs.get</code></li>
<li><code>aiplatform.tuningJobs.list</code></li>
<li><code>aiplatform. tuningJobs. optimizePrompt</code></li>
<li><code>aiplatform. tuningJobs. validateReinforcementTuningReward</code></li>
<li><code>aiplatform. tuningJobs. vertexTune</code></li>
</ul>
<p><code>aiplatform.voices.*</code></p>
<ul>
<li><code>aiplatform.voices.create</code></li>
<li><code>aiplatform.voices.delete</code></li>
<li><code>aiplatform.voices.get</code></li>
<li><code>aiplatform.voices.list</code></li>
</ul>
<p><code>cloudkms.keyHandles.*</code></p>
<ul>
<li><code>cloudkms.keyHandles.create</code></li>
<li><code>cloudkms.keyHandles.get</code></li>
<li><code>cloudkms.keyHandles.list</code></li>
</ul>
<p><code>cloudkms.operations.get</code></p>
<p><code>cloudkms. projects. showEffectiveAutokeyConfig</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p></td>
</tr>
<tr class="odd">
<td>Agent Platform Viewer
<p>( <code>roles/ aiplatform.viewer</code> )</p>
<p>Grants access to view all resource in Agent Platform.</p></td>
<td><p><code>aiplatform. agentAnomalyDetectionScopes. get</code></p>
<p><code>aiplatform. agentAnomalyDetectionScopes. list</code></p>
<p><code>aiplatform.agentExamples.get</code></p>
<p><code>aiplatform.agentExamples.list</code></p>
<p><code>aiplatform.agents.search</code></p>
<p><code>aiplatform. analyzedInvocations.*</code></p>
<ul>
<li><code>aiplatform. analyzedInvocations. get</code></li>
<li><code>aiplatform. analyzedInvocations. list</code></li>
</ul>
<p><code>aiplatform.analyzedSessions.*</code></p>
<ul>
<li><code>aiplatform. analyzedSessions. aggregate</code></li>
<li><code>aiplatform. analyzedSessions. get</code></li>
<li><code>aiplatform. analyzedSessions. list</code></li>
</ul>
<p><code>aiplatform.annotationSpecs.get</code></p>
<p><code>aiplatform. annotationSpecs. list</code></p>
<p><code>aiplatform.annotations.get</code></p>
<p><code>aiplatform.annotations.list</code></p>
<p><code>aiplatform.apps.get</code></p>
<p><code>aiplatform.apps.list</code></p>
<p><code>aiplatform.artifacts.get</code></p>
<p><code>aiplatform.artifacts.list</code></p>
<p><code>aiplatform.backtests.get</code></p>
<p><code>aiplatform.backtests.list</code></p>
<p><code>aiplatform. batchPredictionJobs. get</code></p>
<p><code>aiplatform. batchPredictionJobs. list</code></p>
<p><code>aiplatform.cacheConfigs.get</code></p>
<p><code>aiplatform.cachedContents.get</code></p>
<p><code>aiplatform.cachedContents.list</code></p>
<p><code>aiplatform. claudeFiles. download</code></p>
<p><code>aiplatform.claudeFiles.get</code></p>
<p><code>aiplatform.claudeFiles.list</code></p>
<p><code>aiplatform.consents.get</code></p>
<p><code>aiplatform.contexts.get</code></p>
<p><code>aiplatform.contexts.list</code></p>
<p><code>aiplatform. contexts. queryContextLineageSubgraph</code></p>
<p><code>aiplatform.customJobs.get</code></p>
<p><code>aiplatform.customJobs.list</code></p>
<p><code>aiplatform.dataItems.get</code></p>
<p><code>aiplatform.dataItems.list</code></p>
<p><code>aiplatform. dataLabelingJobs. get</code></p>
<p><code>aiplatform. dataLabelingJobs. list</code></p>
<p><code>aiplatform.datasetVersions.get</code></p>
<p><code>aiplatform. datasetVersions. list</code></p>
<p><code>aiplatform.datasets.get</code></p>
<p><code>aiplatform.datasets.list</code></p>
<p><code>aiplatform. deploymentResourcePools. get</code></p>
<p><code>aiplatform. deploymentResourcePools. list</code></p>
<p><code>aiplatform. deploymentResourcePools. queryDeployedModels</code></p>
<p><code>aiplatform.detectors.get</code></p>
<p><code>aiplatform.detectors.list</code></p>
<p><code>aiplatform. edgeDeploymentJobs. get</code></p>
<p><code>aiplatform. edgeDeploymentJobs. list</code></p>
<p><code>aiplatform. edgeDeviceDebugInfo. get</code></p>
<p><code>aiplatform.edgeDevices.get</code></p>
<p><code>aiplatform.edgeDevices.list</code></p>
<p><code>aiplatform.endpoints.explain</code></p>
<p><code>aiplatform. endpoints. fetchPublisherModelConfig</code></p>
<p><code>aiplatform.endpoints.get</code></p>
<p><code>aiplatform. endpoints. getIamPolicy</code></p>
<p><code>aiplatform.endpoints.list</code></p>
<p><code>aiplatform.entityTypes.get</code></p>
<p><code>aiplatform. entityTypes. getIamPolicy</code></p>
<p><code>aiplatform.entityTypes.list</code></p>
<p><code>aiplatform. entityTypes. readFeatureValues</code></p>
<p><code>aiplatform. entityTypes. streamingReadFeatureValues</code></p>
<p><code>aiplatform. evaluationExperiments. get</code></p>
<p><code>aiplatform. evaluationExperiments. list</code></p>
<p><code>aiplatform. evaluationItemRevisions. get</code></p>
<p><code>aiplatform.evaluationItems.get</code></p>
<p><code>aiplatform. evaluationItems. list</code></p>
<p><code>aiplatform. evaluationMetrics. get</code></p>
<p><code>aiplatform. evaluationMetrics. list</code></p>
<p><code>aiplatform.evaluationRuns.get</code></p>
<p><code>aiplatform.evaluationRuns.list</code></p>
<p><code>aiplatform. evaluationSetRevisions. get</code></p>
<p><code>aiplatform.evaluationSets.get</code></p>
<p><code>aiplatform.evaluationSets.list</code></p>
<p><code>aiplatform.exampleStores.get</code></p>
<p><code>aiplatform.exampleStores.list</code></p>
<p><code>aiplatform. exampleStores. readExample</code></p>
<p><code>aiplatform.executions.get</code></p>
<p><code>aiplatform.executions.list</code></p>
<p><code>aiplatform. executions. queryExecutionInputsAndOutputs</code></p>
<p><code>aiplatform.extensions.get</code></p>
<p><code>aiplatform.extensions.list</code></p>
<p><code>aiplatform.featureGroups.get</code></p>
<p><code>aiplatform. featureGroups. getIamPolicy</code></p>
<p><code>aiplatform.featureGroups.list</code></p>
<p><code>aiplatform. featureMonitorJobs. get</code></p>
<p><code>aiplatform. featureMonitorJobs. list</code></p>
<p><code>aiplatform.featureMonitors.get</code></p>
<p><code>aiplatform. featureMonitors. list</code></p>
<p><code>aiplatform. featureOnlineStores. get</code></p>
<p><code>aiplatform. featureOnlineStores. getIamPolicy</code></p>
<p><code>aiplatform. featureOnlineStores. list</code></p>
<p><code>aiplatform.featureViewSyncs.*</code></p>
<ul>
<li><code>aiplatform. featureViewSyncs. get</code></li>
<li><code>aiplatform. featureViewSyncs. list</code></li>
</ul>
<p><code>aiplatform. featureViews. fetchFeatureValues</code></p>
<p><code>aiplatform.featureViews.get</code></p>
<p><code>aiplatform. featureViews. getIamPolicy</code></p>
<p><code>aiplatform.featureViews.list</code></p>
<p><code>aiplatform. featureViews. searchNearestEntities</code></p>
<p><code>aiplatform.features.get</code></p>
<p><code>aiplatform.features.list</code></p>
<p><code>aiplatform.featurestores.get</code></p>
<p><code>aiplatform. featurestores. getIamPolicy</code></p>
<p><code>aiplatform.featurestores.list</code></p>
<p><code>aiplatform. featurestores. readFeatures</code></p>
<p><code>aiplatform.humanInTheLoops.get</code></p>
<p><code>aiplatform. humanInTheLoops. list</code></p>
<p><code>aiplatform. humanInTheLoops. queryAnnotationStats</code></p>
<p><code>aiplatform. hyperparameterTuningJobs. get</code></p>
<p><code>aiplatform. hyperparameterTuningJobs. list</code></p>
<p><code>aiplatform.indexEndpoints.get</code></p>
<p><code>aiplatform.indexEndpoints.list</code></p>
<p><code>aiplatform. indexEndpoints. queryVectors</code></p>
<p><code>aiplatform.indexes.get</code></p>
<p><code>aiplatform.indexes.list</code></p>
<p><code>aiplatform.interactions.get</code></p>
<p><code>aiplatform.interactions.list</code></p>
<p><code>aiplatform.locations.*</code></p>
<ul>
<li><code>aiplatform. locations. evaluateInstances</code></li>
<li><code>aiplatform.locations.get</code></li>
<li><code>aiplatform.locations.list</code></li>
</ul>
<p><code>aiplatform.memories.get</code></p>
<p><code>aiplatform.memories.list</code></p>
<p><code>aiplatform.memoryBanks.get</code></p>
<p><code>aiplatform.memoryBanks.list</code></p>
<p><code>aiplatform.memoryRevisions.get</code></p>
<p><code>aiplatform. memoryRevisions. list</code></p>
<p><code>aiplatform.metadataSchemas.get</code></p>
<p><code>aiplatform. metadataSchemas. list</code></p>
<p><code>aiplatform.metadataStores.get</code></p>
<p><code>aiplatform.metadataStores.list</code></p>
<p><code>aiplatform. migratableResources. search</code></p>
<p><code>aiplatform. modelDeploymentMonitoringJobs. get</code></p>
<p><code>aiplatform. modelDeploymentMonitoringJobs. list</code></p>
<p><code>aiplatform. modelDeploymentMonitoringJobs. searchStatsAnomalies</code></p>
<p><code>aiplatform. modelEvaluationSlices. get</code></p>
<p><code>aiplatform. modelEvaluationSlices. list</code></p>
<p><code>aiplatform. modelEvaluations. get</code></p>
<p><code>aiplatform. modelEvaluations. list</code></p>
<p><code>aiplatform. modelMonitoringJobs. get</code></p>
<p><code>aiplatform. modelMonitoringJobs. list</code></p>
<p><code>aiplatform.modelMonitors.get</code></p>
<p><code>aiplatform.modelMonitors.list</code></p>
<p><code>aiplatform. modelMonitors. searchModelMonitoringAlerts</code></p>
<p><code>aiplatform. modelMonitors. searchModelMonitoringStats</code></p>
<p><code>aiplatform.models.get</code></p>
<p><code>aiplatform.models.list</code></p>
<p><code>aiplatform.monitoredAgents.get</code></p>
<p><code>aiplatform. monitoredAgents. list</code></p>
<p><code>aiplatform.nasJobs.get</code></p>
<p><code>aiplatform.nasJobs.list</code></p>
<p><code>aiplatform.nasTrialDetails.*</code></p>
<ul>
<li><code>aiplatform.nasTrialDetails.get</code></li>
<li><code>aiplatform. nasTrialDetails. list</code></li>
</ul>
<p><code>aiplatform. notebookExecutionJobs. get</code></p>
<p><code>aiplatform. notebookExecutionJobs. list</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. apply</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. get</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. getIamPolicy</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. list</code></p>
<p><code>aiplatform. notebookRuntimes. get</code></p>
<p><code>aiplatform. notebookRuntimes. list</code></p>
<p><code>aiplatform. onlineEvaluators. get</code></p>
<p><code>aiplatform. onlineEvaluators. list</code></p>
<p><code>aiplatform.operations.list</code></p>
<p><code>aiplatform. persistentResources. get</code></p>
<p><code>aiplatform. persistentResources. list</code></p>
<p><code>aiplatform.pipelineJobs.get</code></p>
<p><code>aiplatform.pipelineJobs.list</code></p>
<p><code>aiplatform. provisionedThroughputRevisions.*</code></p>
<ul>
<li><code>aiplatform. provisionedThroughputRevisions. get</code></li>
<li><code>aiplatform. provisionedThroughputRevisions. list</code></li>
</ul>
<p><code>aiplatform. provisionedThroughputs. get</code></p>
<p><code>aiplatform. provisionedThroughputs. list</code></p>
<p><code>aiplatform.ragCorpora.get</code></p>
<p><code>aiplatform.ragCorpora.list</code></p>
<p><code>aiplatform.ragCorpora.query</code></p>
<p><code>aiplatform. ragEngineConfigs. get</code></p>
<p><code>aiplatform.ragFiles.get</code></p>
<p><code>aiplatform.ragFiles.list</code></p>
<p><code>aiplatform. reasoningEngineRuntimeRevisions. get</code></p>
<p><code>aiplatform. reasoningEngineRuntimeRevisions. list</code></p>
<p><code>aiplatform. reasoningEngines. get</code></p>
<p><code>aiplatform. reasoningEngines. list</code></p>
<p><code>aiplatform. reasoningEngines. query</code></p>
<p><code>aiplatform.responses.get</code></p>
<p><code>aiplatform. sandboxEnvironments. get</code></p>
<p><code>aiplatform. sandboxEnvironments. list</code></p>
<p><code>aiplatform.schedules.get</code></p>
<p><code>aiplatform.schedules.list</code></p>
<p><code>aiplatform. semanticGovernancePolicies. get</code></p>
<p><code>aiplatform. semanticGovernancePolicies. list</code></p>
<p><code>aiplatform. semanticGovernancePolicyEngine. get</code></p>
<p><code>aiplatform.sessionEvents.list</code></p>
<p><code>aiplatform.sessions.get</code></p>
<p><code>aiplatform.sessions.list</code></p>
<p><code>aiplatform.specialistPools.get</code></p>
<p><code>aiplatform. specialistPools. list</code></p>
<p><code>aiplatform. specialistPools. update</code></p>
<p><code>aiplatform.studies.get</code></p>
<p><code>aiplatform.studies.list</code></p>
<p><code>aiplatform. tensorboardExperiments. get</code></p>
<p><code>aiplatform. tensorboardExperiments. list</code></p>
<p><code>aiplatform.tensorboardRuns.get</code></p>
<p><code>aiplatform. tensorboardRuns. list</code></p>
<p><code>aiplatform. tensorboardTimeSeries. batchRead</code></p>
<p><code>aiplatform. tensorboardTimeSeries. get</code></p>
<p><code>aiplatform. tensorboardTimeSeries. list</code></p>
<p><code>aiplatform. tensorboardTimeSeries. read</code></p>
<p><code>aiplatform.tensorboards.get</code></p>
<p><code>aiplatform.tensorboards.list</code></p>
<p><code>aiplatform. trainingPipelines. get</code></p>
<p><code>aiplatform. trainingPipelines. list</code></p>
<p><code>aiplatform.trials.get</code></p>
<p><code>aiplatform.trials.list</code></p>
<p><code>aiplatform.tuningJobs.get</code></p>
<p><code>aiplatform.tuningJobs.list</code></p>
<p><code>aiplatform.voices.get</code></p>
<p><code>aiplatform.voices.list</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p></td>
</tr>
<tr class="even">
<td>Agent Platform Agents Admin Role <sup>Beta</sup>
<p>( <code>roles/ aiplatform.agentsAdmin</code> )</p>
<p>Grants full administrative access to Agent Platform agents and collaborative projects, including reading and managing their memories and their access control policies.</p></td>
<td><p><code>agentidentity. authProviders. get</code></p>
<p><code>agentidentity. authProviders. list</code></p>
<p><code>aiplatform.agentMemories.*</code></p>
<ul>
<li><code>aiplatform. agentMemories. delete</code></li>
<li><code>aiplatform.agentMemories.get</code></li>
<li><code>aiplatform.agentMemories.list</code></li>
<li><code>aiplatform. agentMemories. undelete</code></li>
<li><code>aiplatform. agentMemories. update</code></li>
</ul>
<p><code>aiplatform.agents.*</code></p>
<ul>
<li><code>aiplatform.agents.create</code></li>
<li><code>aiplatform.agents.delete</code></li>
<li><code>aiplatform.agents.get</code></li>
<li><code>aiplatform.agents.getIamPolicy</code></li>
<li><code>aiplatform.agents.list</code></li>
<li><code>aiplatform.agents.search</code></li>
<li><code>aiplatform.agents.suspend</code></li>
<li><code>aiplatform.agents.unsuspend</code></li>
<li><code>aiplatform.agents.update</code></li>
</ul>
<p><code>aiplatform.tasks.cancel</code></p>
<p><code>aiplatform.tasks.delete</code></p></td>
</tr>
<tr class="odd">
<td>Agent Platform Agents Creator Role <sup>Beta</sup>
<p>( <code>roles/ aiplatform.agentsCreator</code> )</p>
<p>Grants access to create and discover Agent Platform agents and their auth providers, and to create and list collaborative projects.</p></td>
<td><p><code>agentidentity. authProviders. get</code></p>
<p><code>agentidentity. authProviders. list</code></p>
<p><code>aiplatform.agents.create</code></p>
<p><code>aiplatform.agents.list</code></p>
<p><code>aiplatform.agents.search</code></p></td>
</tr>
<tr class="even">
<td>Agent Platform Agents User Role <sup>Beta</sup>
<p>( <code>roles/ aiplatform.agentsUser</code> )</p>
<p>Grants access to view agents and to create, update, cancel, and delete their tasks, and to work in collaborative projects and their memories.</p></td>
<td><p><code>aiplatform.agents.get</code></p>
<p><code>aiplatform.agents.list</code></p>
<p><code>aiplatform.agents.search</code></p>
<p><code>aiplatform.tasks.*</code></p>
<ul>
<li><code>aiplatform.tasks.cancel</code></li>
<li><code>aiplatform.tasks.create</code></li>
<li><code>aiplatform.tasks.delete</code></li>
<li><code>aiplatform.tasks.get</code></li>
<li><code>aiplatform.tasks.list</code></li>
<li><code>aiplatform.tasks.update</code></li>
</ul></td>
</tr>
<tr class="odd">
<td>Agent Platform Agents Viewer Role <sup>Beta</sup>
<p>( <code>roles/ aiplatform.agentsViewer</code> )</p>
<p>Grants read-only access to Agent Platform agents and collaborative projects, including project memories.</p></td>
<td><p><code>aiplatform.agents.get</code></p>
<p><code>aiplatform.agents.list</code></p>
<p><code>aiplatform.agents.search</code></p></td>
</tr>
<tr class="even">
<td>Colab Enterprise Admin
<p>( <code>roles/ aiplatform.colabEnterpriseAdmin</code> )</p>
<p>Admin role of using colab enterprise.</p></td>
<td><p><code>aiplatform.locations.get</code></p>
<p><code>aiplatform. notebookExecutionJobs.*</code></p>
<ul>
<li><code>aiplatform. notebookExecutionJobs. create</code></li>
<li><code>aiplatform. notebookExecutionJobs. delete</code></li>
<li><code>aiplatform. notebookExecutionJobs. get</code></li>
<li><code>aiplatform. notebookExecutionJobs. list</code></li>
</ul>
<p><code>aiplatform. notebookRuntimeTemplates.*</code></p>
<ul>
<li><code>aiplatform. notebookRuntimeTemplates. apply</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. create</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. delete</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. get</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. getIamPolicy</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. list</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. setDefault</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. setIamPolicy</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. update</code></li>
</ul>
<p><code>aiplatform.notebookRuntimes.*</code></p>
<ul>
<li><code>aiplatform. notebookRuntimes. assign</code></li>
<li><code>aiplatform. notebookRuntimes. delete</code></li>
<li><code>aiplatform. notebookRuntimes. get</code></li>
<li><code>aiplatform. notebookRuntimes. list</code></li>
<li><code>aiplatform. notebookRuntimes. start</code></li>
<li><code>aiplatform. notebookRuntimes. update</code></li>
<li><code>aiplatform. notebookRuntimes. upgrade</code></li>
</ul>
<p><code>aiplatform.operations.list</code></p>
<p><code>aiplatform.pipelineJobs.create</code></p>
<p><code>aiplatform.schedules.*</code></p>
<ul>
<li><code>aiplatform.schedules.create</code></li>
<li><code>aiplatform.schedules.delete</code></li>
<li><code>aiplatform.schedules.get</code></li>
<li><code>aiplatform.schedules.list</code></li>
<li><code>aiplatform.schedules.update</code></li>
</ul>
<p><code>cloudkms.keyHandles.*</code></p>
<ul>
<li><code>cloudkms.keyHandles.create</code></li>
<li><code>cloudkms.keyHandles.get</code></li>
<li><code>cloudkms.keyHandles.list</code></li>
</ul>
<p><code>cloudkms.operations.get</code></p>
<p><code>cloudkms. projects. showEffectiveAutokeyConfig</code></p>
<p><code>compute.reservations.get</code></p>
<p><code>compute.reservations.list</code></p>
<p><code>dataform.*</code></p>
<ul>
<li><code>dataform.commentThreads.create</code></li>
<li><code>dataform.commentThreads.delete</code></li>
<li><code>dataform.commentThreads.get</code></li>
<li><code>dataform.commentThreads.list</code></li>
<li><code>dataform.commentThreads.update</code></li>
<li><code>dataform.comments.create</code></li>
<li><code>dataform.comments.delete</code></li>
<li><code>dataform.comments.get</code></li>
<li><code>dataform.comments.list</code></li>
<li><code>dataform.comments.update</code></li>
<li><code>dataform. compilationResults. create</code></li>
<li><code>dataform. compilationResults. get</code></li>
<li><code>dataform. compilationResults. list</code></li>
<li><code>dataform. compilationResults. query</code></li>
<li><code>dataform.config.get</code></li>
<li><code>dataform.config.update</code></li>
<li><code>dataform.folders.addContents</code></li>
<li><code>dataform.folders.create</code></li>
<li><code>dataform.folders.delete</code></li>
<li><code>dataform.folders.deleteTree</code></li>
<li><code>dataform.folders.get</code></li>
<li><code>dataform.folders.getIamPolicy</code></li>
<li><code>dataform.folders.move</code></li>
<li><code>dataform.folders.queryContents</code></li>
<li><code>dataform.folders.setIamPolicy</code></li>
<li><code>dataform.folders.update</code></li>
<li><code>dataform.locations.get</code></li>
<li><code>dataform.locations.list</code></li>
<li><code>dataform.operations.cancel</code></li>
<li><code>dataform.operations.delete</code></li>
<li><code>dataform.operations.get</code></li>
<li><code>dataform.operations.list</code></li>
<li><code>dataform.releaseConfigs.create</code></li>
<li><code>dataform.releaseConfigs.delete</code></li>
<li><code>dataform.releaseConfigs.get</code></li>
<li><code>dataform.releaseConfigs.list</code></li>
<li><code>dataform.releaseConfigs.update</code></li>
<li><code>dataform.repositories.commit</code></li>
<li><code>dataform. repositories. computeAccessTokenStatus</code></li>
<li><code>dataform.repositories.create</code></li>
<li><code>dataform. repositories. createTagBinding</code></li>
<li><code>dataform.repositories.delete</code></li>
<li><code>dataform. repositories. deleteTagBinding</code></li>
<li><code>dataform. repositories. fetchHistory</code></li>
<li><code>dataform. repositories. fetchRemoteBranches</code></li>
<li><code>dataform.repositories.get</code></li>
<li><code>dataform. repositories. getIamPolicy</code></li>
<li><code>dataform.repositories.list</code></li>
<li><code>dataform. repositories. listEffectiveTags</code></li>
<li><code>dataform. repositories. listTagBindings</code></li>
<li><code>dataform.repositories.move</code></li>
<li><code>dataform. repositories. queryDirectoryContents</code></li>
<li><code>dataform.repositories.readFile</code></li>
<li><code>dataform. repositories. scheduleRelease</code></li>
<li><code>dataform. repositories. scheduleWorkflow</code></li>
<li><code>dataform. repositories. setIamPolicy</code></li>
<li><code>dataform.repositories.update</code></li>
<li><code>dataform.teamFolders.create</code></li>
<li><code>dataform.teamFolders.delete</code></li>
<li><code>dataform. teamFolders. deleteTree</code></li>
<li><code>dataform.teamFolders.get</code></li>
<li><code>dataform. teamFolders. getIamPolicy</code></li>
<li><code>dataform. teamFolders. setIamPolicy</code></li>
<li><code>dataform.teamFolders.update</code></li>
<li><code>dataform. workflowConfigs. create</code></li>
<li><code>dataform. workflowConfigs. delete</code></li>
<li><code>dataform.workflowConfigs.get</code></li>
<li><code>dataform.workflowConfigs.list</code></li>
<li><code>dataform. workflowConfigs. update</code></li>
<li><code>dataform. workflowInvocations. cancel</code></li>
<li><code>dataform. workflowInvocations. create</code></li>
<li><code>dataform. workflowInvocations. delete</code></li>
<li><code>dataform. workflowInvocations. get</code></li>
<li><code>dataform. workflowInvocations. list</code></li>
<li><code>dataform. workflowInvocations. query</code></li>
<li><code>dataform.workspaces.commit</code></li>
<li><code>dataform.workspaces.create</code></li>
<li><code>dataform.workspaces.delete</code></li>
<li><code>dataform. workspaces. fetchFileDiff</code></li>
<li><code>dataform. workspaces. fetchFileGitStatuses</code></li>
<li><code>dataform. workspaces. fetchGitAheadBehind</code></li>
<li><code>dataform.workspaces.get</code></li>
<li><code>dataform. workspaces. getIamPolicy</code></li>
<li><code>dataform. workspaces. installNpmPackages</code></li>
<li><code>dataform.workspaces.list</code></li>
<li><code>dataform. workspaces. makeDirectory</code></li>
<li><code>dataform. workspaces. moveDirectory</code></li>
<li><code>dataform.workspaces.moveFile</code></li>
<li><code>dataform.workspaces.pull</code></li>
<li><code>dataform.workspaces.push</code></li>
<li><code>dataform. workspaces. queryDirectoryContents</code></li>
<li><code>dataform.workspaces.readFile</code></li>
<li><code>dataform. workspaces. removeDirectory</code></li>
<li><code>dataform.workspaces.removeFile</code></li>
<li><code>dataform.workspaces.reset</code></li>
<li><code>dataform. workspaces. searchFiles</code></li>
<li><code>dataform. workspaces. setIamPolicy</code></li>
<li><code>dataform.workspaces.writeFile</code></li>
</ul>
<p><code>developerconnect. connections. constructGitHubAppManifest</code></p>
<p><code>developerconnect. connections. create</code></p>
<p><code>developerconnect. connections. delete</code></p>
<p><code>developerconnect. connections. fetchGitHubInstallations</code></p>
<p><code>developerconnect. connections. fetchLinkableGitRepositories</code></p>
<p><code>developerconnect. connections. generateGitHubStateToken</code></p>
<p><code>developerconnect. connections. get</code></p>
<p><code>developerconnect. connections. list</code></p>
<p><code>developerconnect. connections. processGitHubAppCreationCallback</code></p>
<p><code>developerconnect. connections. processGitHubOAuthCallback</code></p>
<p><code>developerconnect. connections. update</code></p>
<p><code>developerconnect. gitRepositoryLinks. create</code></p>
<p><code>developerconnect. gitRepositoryLinks. delete</code></p>
<p><code>developerconnect. gitRepositoryLinks. fetchGitRefs</code></p>
<p><code>developerconnect. gitRepositoryLinks. fetchReadToken</code></p>
<p><code>developerconnect. gitRepositoryLinks. fetchReadWriteToken</code></p>
<p><code>developerconnect. gitRepositoryLinks. get</code></p>
<p><code>developerconnect. gitRepositoryLinks. gitProxyRead</code></p>
<p><code>developerconnect. gitRepositoryLinks. gitProxyWrite</code></p>
<p><code>developerconnect. gitRepositoryLinks. list</code></p>
<p><code>developerconnect.locations.*</code></p>
<ul>
<li><code>developerconnect.locations.get</code></li>
<li><code>developerconnect. locations. list</code></li>
</ul>
<p><code>developerconnect.operations.*</code></p>
<ul>
<li><code>developerconnect. operations. cancel</code></li>
<li><code>developerconnect. operations. delete</code></li>
<li><code>developerconnect. operations. get</code></li>
<li><code>developerconnect. operations. list</code></li>
</ul>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p></td>
</tr>
<tr class="odd">
<td>Colab Enterprise User
<p>( <code>roles/ aiplatform.colabEnterpriseUser</code> )</p>
<p>User role of using colab enterprise.</p></td>
<td><p><code>aiplatform.locations.get</code></p>
<p><code>aiplatform. notebookExecutionJobs.*</code></p>
<ul>
<li><code>aiplatform. notebookExecutionJobs. create</code></li>
<li><code>aiplatform. notebookExecutionJobs. delete</code></li>
<li><code>aiplatform. notebookExecutionJobs. get</code></li>
<li><code>aiplatform. notebookExecutionJobs. list</code></li>
</ul>
<p><code>aiplatform. notebookRuntimeTemplates. apply</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. get</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. getIamPolicy</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. list</code></p>
<p><code>aiplatform. notebookRuntimes. assign</code></p>
<p><code>aiplatform. notebookRuntimes. get</code></p>
<p><code>aiplatform. notebookRuntimes. list</code></p>
<p><code>aiplatform.operations.list</code></p>
<p><code>aiplatform.pipelineJobs.create</code></p>
<p><code>aiplatform.schedules.*</code></p>
<ul>
<li><code>aiplatform.schedules.create</code></li>
<li><code>aiplatform.schedules.delete</code></li>
<li><code>aiplatform.schedules.get</code></li>
<li><code>aiplatform.schedules.list</code></li>
<li><code>aiplatform.schedules.update</code></li>
</ul>
<p><code>dataform.commentThreads.get</code></p>
<p><code>dataform.commentThreads.list</code></p>
<p><code>dataform.comments.get</code></p>
<p><code>dataform.comments.list</code></p>
<p><code>dataform.folders.create</code></p>
<p><code>dataform.locations.*</code></p>
<ul>
<li><code>dataform.locations.get</code></li>
<li><code>dataform.locations.list</code></li>
</ul>
<p><code>dataform.repositories.create</code></p>
<p><code>dataform.repositories.list</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p></td>
</tr>
<tr class="even">
<td>Agent Platform Feature Store EntityType owner
<p>( <code>roles/ aiplatform.entityTypeOwner</code> )</p>
<p>Provides full access to all permissions for a particular entity type resource.</p>
<p>Lowest-level resources where you can grant this role:</p>
<ul>
<li>Entity type</li>
</ul></td>
<td><p><code>aiplatform.entityTypes.delete</code></p>
<p><code>aiplatform. entityTypes. deleteFeatureValues</code></p>
<p><code>aiplatform. entityTypes. exportFeatureValues</code></p>
<p><code>aiplatform.entityTypes.get</code></p>
<p><code>aiplatform. entityTypes. getIamPolicy</code></p>
<p><code>aiplatform. entityTypes. importFeatureValues</code></p>
<p><code>aiplatform. entityTypes. readFeatureValues</code></p>
<p><code>aiplatform. entityTypes. setIamPolicy</code></p>
<p><code>aiplatform. entityTypes. streamingReadFeatureValues</code></p>
<p><code>aiplatform.entityTypes.update</code></p>
<p><code>aiplatform. entityTypes. writeFeatureValues</code></p>
<p><code>aiplatform.featureGroups.get</code></p>
<p><code>aiplatform.featureGroups.list</code></p>
<p><code>aiplatform. featureMonitorJobs. get</code></p>
<p><code>aiplatform. featureMonitorJobs. list</code></p>
<p><code>aiplatform.featureMonitors.get</code></p>
<p><code>aiplatform. featureMonitors. list</code></p>
<p><code>aiplatform. featureOnlineStores. get</code></p>
<p><code>aiplatform. featureOnlineStores. list</code></p>
<p><code>aiplatform.featureViewSyncs.*</code></p>
<ul>
<li><code>aiplatform. featureViewSyncs. get</code></li>
<li><code>aiplatform. featureViewSyncs. list</code></li>
</ul>
<p><code>aiplatform. featureViews. fetchFeatureValues</code></p>
<p><code>aiplatform.featureViews.get</code></p>
<p><code>aiplatform.featureViews.list</code></p>
<p><code>aiplatform. featureViews. searchNearestEntities</code></p>
<p><code>aiplatform.features.*</code></p>
<ul>
<li><code>aiplatform.features.create</code></li>
<li><code>aiplatform.features.delete</code></li>
<li><code>aiplatform.features.get</code></li>
<li><code>aiplatform.features.list</code></li>
<li><code>aiplatform.features.update</code></li>
</ul>
<p><code>aiplatform. featurestores. batchReadFeatureValues</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p></td>
</tr>
<tr class="odd">
<td>Agent Platform Express Admin <sup>Beta</sup>
<p>( <code>roles/ aiplatform.expressAdmin</code> )</p>
<p>Grants admin access to Agent Platform Express.</p></td>
<td><p><code>aiplatform. batchPredictionJobs.*</code></p>
<ul>
<li><code>aiplatform. batchPredictionJobs. cancel</code></li>
<li><code>aiplatform. batchPredictionJobs. create</code></li>
<li><code>aiplatform. batchPredictionJobs. delete</code></li>
<li><code>aiplatform. batchPredictionJobs. get</code></li>
<li><code>aiplatform. batchPredictionJobs. list</code></li>
</ul>
<p><code>aiplatform.datasetVersions.*</code></p>
<ul>
<li><code>aiplatform. datasetVersions. create</code></li>
<li><code>aiplatform. datasetVersions. delete</code></li>
<li><code>aiplatform.datasetVersions.get</code></li>
<li><code>aiplatform. datasetVersions. list</code></li>
<li><code>aiplatform. datasetVersions. restore</code></li>
</ul>
<p><code>aiplatform.datasets.create</code></p>
<p><code>aiplatform.datasets.delete</code></p>
<p><code>aiplatform.datasets.get</code></p>
<p><code>aiplatform.datasets.list</code></p>
<p><code>aiplatform.datasets.update</code></p>
<p><code>aiplatform.endpoints.predict</code></p>
<p><code>aiplatform. locations. evaluateInstances</code></p>
<p><code>aiplatform.memories.*</code></p>
<ul>
<li><code>aiplatform.memories.create</code></li>
<li><code>aiplatform.memories.delete</code></li>
<li><code>aiplatform.memories.generate</code></li>
<li><code>aiplatform.memories.get</code></li>
<li><code>aiplatform.memories.list</code></li>
<li><code>aiplatform.memories.retrieve</code></li>
<li><code>aiplatform.memories.update</code></li>
</ul>
<p><code>aiplatform.memoryBanks.*</code></p>
<ul>
<li><code>aiplatform.memoryBanks.create</code></li>
<li><code>aiplatform.memoryBanks.delete</code></li>
<li><code>aiplatform.memoryBanks.get</code></li>
<li><code>aiplatform.memoryBanks.list</code></li>
<li><code>aiplatform.memoryBanks.update</code></li>
</ul>
<p><code>aiplatform.operations.list</code></p>
<p><code>aiplatform. reasoningEngines. create</code></p>
<p><code>aiplatform. reasoningEngines. delete</code></p>
<p><code>aiplatform. reasoningEngines. get</code></p>
<p><code>aiplatform. reasoningEngines. list</code></p>
<p><code>aiplatform. reasoningEngines. query</code></p>
<p><code>aiplatform. reasoningEngines. update</code></p>
<p><code>aiplatform.responses.*</code></p>
<ul>
<li><code>aiplatform.responses.delete</code></li>
<li><code>aiplatform.responses.get</code></li>
</ul>
<p><code>aiplatform. sandboxEnvironments.*</code></p>
<ul>
<li><code>aiplatform. sandboxEnvironments. create</code></li>
<li><code>aiplatform. sandboxEnvironments. delete</code></li>
<li><code>aiplatform. sandboxEnvironments. execute</code></li>
<li><code>aiplatform. sandboxEnvironments. get</code></li>
<li><code>aiplatform. sandboxEnvironments. list</code></li>
</ul>
<p><code>aiplatform.sessionEvents.*</code></p>
<ul>
<li><code>aiplatform. sessionEvents. append</code></li>
<li><code>aiplatform.sessionEvents.list</code></li>
</ul>
<p><code>aiplatform.sessions.create</code></p>
<p><code>aiplatform.sessions.delete</code></p>
<p><code>aiplatform.sessions.get</code></p>
<p><code>aiplatform.sessions.list</code></p>
<p><code>aiplatform.sessions.update</code></p></td>
</tr>
<tr class="even">
<td>Agent Platform Feature Store Admin
<p>( <code>roles/ aiplatform.featurestoreAdmin</code> )</p>
<p>Grants full access to all resources in Agent Platform Feature Store.</p>
<p>Lowest-level resources where you can grant this role:</p>
<ul>
<li>Entity type</li>
</ul></td>
<td><p><code>aiplatform.entityTypes.*</code></p>
<ul>
<li><code>aiplatform.entityTypes.create</code></li>
<li><code>aiplatform.entityTypes.delete</code></li>
<li><code>aiplatform. entityTypes. deleteFeatureValues</code></li>
<li><code>aiplatform. entityTypes. exportFeatureValues</code></li>
<li><code>aiplatform.entityTypes.get</code></li>
<li><code>aiplatform. entityTypes. getIamPolicy</code></li>
<li><code>aiplatform. entityTypes. importFeatureValues</code></li>
<li><code>aiplatform.entityTypes.list</code></li>
<li><code>aiplatform. entityTypes. readFeatureValues</code></li>
<li><code>aiplatform. entityTypes. setIamPolicy</code></li>
<li><code>aiplatform. entityTypes. streamingReadFeatureValues</code></li>
<li><code>aiplatform.entityTypes.update</code></li>
<li><code>aiplatform. entityTypes. writeFeatureValues</code></li>
</ul>
<p><code>aiplatform.featureGroups.*</code></p>
<ul>
<li><code>aiplatform. featureGroups. create</code></li>
<li><code>aiplatform. featureGroups. delete</code></li>
<li><code>aiplatform.featureGroups.get</code></li>
<li><code>aiplatform. featureGroups. getIamPolicy</code></li>
<li><code>aiplatform.featureGroups.list</code></li>
<li><code>aiplatform. featureGroups. setIamPolicy</code></li>
<li><code>aiplatform. featureGroups. update</code></li>
</ul>
<p><code>aiplatform. featureMonitorJobs.*</code></p>
<ul>
<li><code>aiplatform. featureMonitorJobs. create</code></li>
<li><code>aiplatform. featureMonitorJobs. get</code></li>
<li><code>aiplatform. featureMonitorJobs. list</code></li>
</ul>
<p><code>aiplatform.featureMonitors.*</code></p>
<ul>
<li><code>aiplatform. featureMonitors. create</code></li>
<li><code>aiplatform. featureMonitors. delete</code></li>
<li><code>aiplatform.featureMonitors.get</code></li>
<li><code>aiplatform. featureMonitors. list</code></li>
<li><code>aiplatform. featureMonitors. update</code></li>
</ul>
<p><code>aiplatform. featureOnlineStores.*</code></p>
<ul>
<li><code>aiplatform. featureOnlineStores. create</code></li>
<li><code>aiplatform. featureOnlineStores. delete</code></li>
<li><code>aiplatform. featureOnlineStores. get</code></li>
<li><code>aiplatform. featureOnlineStores. getIamPolicy</code></li>
<li><code>aiplatform. featureOnlineStores. list</code></li>
<li><code>aiplatform. featureOnlineStores. setIamPolicy</code></li>
<li><code>aiplatform. featureOnlineStores. update</code></li>
</ul>
<p><code>aiplatform.featureViewSyncs.*</code></p>
<ul>
<li><code>aiplatform. featureViewSyncs. get</code></li>
<li><code>aiplatform. featureViewSyncs. list</code></li>
</ul>
<p><code>aiplatform.featureViews.*</code></p>
<ul>
<li><code>aiplatform.featureViews.create</code></li>
<li><code>aiplatform.featureViews.delete</code></li>
<li><code>aiplatform. featureViews. directWrite</code></li>
<li><code>aiplatform. featureViews. fetchFeatureValues</code></li>
<li><code>aiplatform.featureViews.get</code></li>
<li><code>aiplatform. featureViews. getIamPolicy</code></li>
<li><code>aiplatform.featureViews.list</code></li>
<li><code>aiplatform. featureViews. searchNearestEntities</code></li>
<li><code>aiplatform. featureViews. setIamPolicy</code></li>
<li><code>aiplatform.featureViews.sync</code></li>
<li><code>aiplatform.featureViews.update</code></li>
</ul>
<p><code>aiplatform.features.*</code></p>
<ul>
<li><code>aiplatform.features.create</code></li>
<li><code>aiplatform.features.delete</code></li>
<li><code>aiplatform.features.get</code></li>
<li><code>aiplatform.features.list</code></li>
<li><code>aiplatform.features.update</code></li>
</ul>
<p><code>aiplatform.featurestores.*</code></p>
<ul>
<li><code>aiplatform. featurestores. batchReadFeatureValues</code></li>
<li><code>aiplatform. featurestores. create</code></li>
<li><code>aiplatform. featurestores. delete</code></li>
<li><code>aiplatform. featurestores. exportFeatures</code></li>
<li><code>aiplatform.featurestores.get</code></li>
<li><code>aiplatform. featurestores. getIamPolicy</code></li>
<li><code>aiplatform. featurestores. importFeatures</code></li>
<li><code>aiplatform.featurestores.list</code></li>
<li><code>aiplatform. featurestores. readFeatures</code></li>
<li><code>aiplatform. featurestores. setIamPolicy</code></li>
<li><code>aiplatform. featurestores. update</code></li>
<li><code>aiplatform. featurestores. writeFeatures</code></li>
</ul>
<p><code>aiplatform.operations.list</code></p>
<p><code>cloudkms.keyHandles.*</code></p>
<ul>
<li><code>cloudkms.keyHandles.create</code></li>
<li><code>cloudkms.keyHandles.get</code></li>
<li><code>cloudkms.keyHandles.list</code></li>
</ul>
<p><code>cloudkms.operations.get</code></p>
<p><code>cloudkms. projects. showEffectiveAutokeyConfig</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p></td>
</tr>
<tr class="odd">
<td>Agent Platform Feature Store Data Viewer
<p>( <code>roles/ aiplatform.featurestoreDataViewer</code> )</p>
<p>This role provides permissions to read Feature data.</p>
<p>Lowest-level resources where you can grant this role:</p>
<ul>
<li>Entity type</li>
</ul></td>
<td><p><code>aiplatform. entityTypes. exportFeatureValues</code></p>
<p><code>aiplatform.entityTypes.get</code></p>
<p><code>aiplatform. entityTypes. readFeatureValues</code></p>
<p><code>aiplatform. entityTypes. streamingReadFeatureValues</code></p>
<p><code>aiplatform.featureGroups.get</code></p>
<p><code>aiplatform.featureGroups.list</code></p>
<p><code>aiplatform. featureMonitorJobs. get</code></p>
<p><code>aiplatform. featureMonitorJobs. list</code></p>
<p><code>aiplatform.featureMonitors.get</code></p>
<p><code>aiplatform. featureMonitors. list</code></p>
<p><code>aiplatform. featureOnlineStores. get</code></p>
<p><code>aiplatform. featureOnlineStores. list</code></p>
<p><code>aiplatform.featureViewSyncs.*</code></p>
<ul>
<li><code>aiplatform. featureViewSyncs. get</code></li>
<li><code>aiplatform. featureViewSyncs. list</code></li>
</ul>
<p><code>aiplatform. featureViews. fetchFeatureValues</code></p>
<p><code>aiplatform.featureViews.get</code></p>
<p><code>aiplatform.featureViews.list</code></p>
<p><code>aiplatform. featureViews. searchNearestEntities</code></p>
<p><code>aiplatform.features.get</code></p>
<p><code>aiplatform.features.list</code></p>
<p><code>aiplatform. featurestores. batchReadFeatureValues</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p></td>
</tr>
<tr class="even">
<td>Agent Platform Feature Store Data Writer
<p>( <code>roles/ aiplatform.featurestoreDataWriter</code> )</p>
<p>This role provides permissions to read and write Feature data.</p>
<p>Lowest-level resources where you can grant this role:</p>
<ul>
<li>Entity type</li>
</ul></td>
<td><p><code>aiplatform. entityTypes. deleteFeatureValues</code></p>
<p><code>aiplatform. entityTypes. exportFeatureValues</code></p>
<p><code>aiplatform.entityTypes.get</code></p>
<p><code>aiplatform. entityTypes. importFeatureValues</code></p>
<p><code>aiplatform. entityTypes. readFeatureValues</code></p>
<p><code>aiplatform. entityTypes. streamingReadFeatureValues</code></p>
<p><code>aiplatform. entityTypes. writeFeatureValues</code></p>
<p><code>aiplatform.featureGroups.get</code></p>
<p><code>aiplatform.featureGroups.list</code></p>
<p><code>aiplatform. featureMonitorJobs. get</code></p>
<p><code>aiplatform. featureMonitorJobs. list</code></p>
<p><code>aiplatform.featureMonitors.get</code></p>
<p><code>aiplatform. featureMonitors. list</code></p>
<p><code>aiplatform. featureOnlineStores. get</code></p>
<p><code>aiplatform. featureOnlineStores. list</code></p>
<p><code>aiplatform.featureViewSyncs.*</code></p>
<ul>
<li><code>aiplatform. featureViewSyncs. get</code></li>
<li><code>aiplatform. featureViewSyncs. list</code></li>
</ul>
<p><code>aiplatform. featureViews. fetchFeatureValues</code></p>
<p><code>aiplatform.featureViews.get</code></p>
<p><code>aiplatform.featureViews.list</code></p>
<p><code>aiplatform. featureViews. searchNearestEntities</code></p>
<p><code>aiplatform.features.get</code></p>
<p><code>aiplatform.features.list</code></p>
<p><code>aiplatform. featurestores. batchReadFeatureValues</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p></td>
</tr>
<tr class="odd">
<td>Agent Platform Feature Store Instance Creator
<p>( <code>roles/ aiplatform.featurestoreInstanceCreator</code> )</p>
<p>Administrator of Featurestore resources, but not the child resources under Featurestores.</p>
<p>Lowest-level resources where you can grant this role:</p>
<ul>
<li>Featurestore</li>
</ul></td>
<td><p><code>aiplatform. featurestores. create</code></p>
<p><code>aiplatform. featurestores. delete</code></p>
<p><code>aiplatform.featurestores.get</code></p>
<p><code>aiplatform.featurestores.list</code></p>
<p><code>aiplatform. featurestores. update</code></p>
<p><code>cloudkms.keyHandles.*</code></p>
<ul>
<li><code>cloudkms.keyHandles.create</code></li>
<li><code>cloudkms.keyHandles.get</code></li>
<li><code>cloudkms.keyHandles.list</code></li>
</ul>
<p><code>cloudkms.operations.get</code></p>
<p><code>cloudkms. projects. showEffectiveAutokeyConfig</code></p></td>
</tr>
<tr class="even">
<td>Agent Platform Feature Store Resource Viewer
<p>( <code>roles/ aiplatform.featurestoreResourceViewer</code> )</p>
<p>Viewer of all resources in Agent Platform Feature Store but cannot make changes.</p>
<p>Lowest-level resources where you can grant this role:</p>
<ul>
<li>Entity type</li>
</ul></td>
<td><p><code>aiplatform.entityTypes.get</code></p>
<p><code>aiplatform.entityTypes.list</code></p>
<p><code>aiplatform.featureGroups.get</code></p>
<p><code>aiplatform.featureGroups.list</code></p>
<p><code>aiplatform. featureMonitorJobs. get</code></p>
<p><code>aiplatform. featureMonitorJobs. list</code></p>
<p><code>aiplatform.featureMonitors.get</code></p>
<p><code>aiplatform. featureMonitors. list</code></p>
<p><code>aiplatform. featureOnlineStores. get</code></p>
<p><code>aiplatform. featureOnlineStores. list</code></p>
<p><code>aiplatform.featureViewSyncs.*</code></p>
<ul>
<li><code>aiplatform. featureViewSyncs. get</code></li>
<li><code>aiplatform. featureViewSyncs. list</code></li>
</ul>
<p><code>aiplatform.featureViews.get</code></p>
<p><code>aiplatform.featureViews.list</code></p>
<p><code>aiplatform.features.get</code></p>
<p><code>aiplatform.features.list</code></p>
<p><code>aiplatform.featurestores.get</code></p>
<p><code>aiplatform.featurestores.list</code></p>
<p><code>aiplatform.operations.list</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p></td>
</tr>
<tr class="odd">
<td>Agent Platform Feature Store User <sup>Beta</sup>
<p>( <code>roles/ aiplatform.featurestoreUser</code> )</p>
<p>Deprecated. Use featurestoreAdmin instead.</p></td>
<td><p><code>aiplatform.entityTypes.*</code></p>
<ul>
<li><code>aiplatform.entityTypes.create</code></li>
<li><code>aiplatform.entityTypes.delete</code></li>
<li><code>aiplatform. entityTypes. deleteFeatureValues</code></li>
<li><code>aiplatform. entityTypes. exportFeatureValues</code></li>
<li><code>aiplatform.entityTypes.get</code></li>
<li><code>aiplatform. entityTypes. getIamPolicy</code></li>
<li><code>aiplatform. entityTypes. importFeatureValues</code></li>
<li><code>aiplatform.entityTypes.list</code></li>
<li><code>aiplatform. entityTypes. readFeatureValues</code></li>
<li><code>aiplatform. entityTypes. setIamPolicy</code></li>
<li><code>aiplatform. entityTypes. streamingReadFeatureValues</code></li>
<li><code>aiplatform.entityTypes.update</code></li>
<li><code>aiplatform. entityTypes. writeFeatureValues</code></li>
</ul>
<p><code>aiplatform.features.*</code></p>
<ul>
<li><code>aiplatform.features.create</code></li>
<li><code>aiplatform.features.delete</code></li>
<li><code>aiplatform.features.get</code></li>
<li><code>aiplatform.features.list</code></li>
<li><code>aiplatform.features.update</code></li>
</ul>
<p><code>aiplatform.featurestores.*</code></p>
<ul>
<li><code>aiplatform. featurestores. batchReadFeatureValues</code></li>
<li><code>aiplatform. featurestores. create</code></li>
<li><code>aiplatform. featurestores. delete</code></li>
<li><code>aiplatform. featurestores. exportFeatures</code></li>
<li><code>aiplatform.featurestores.get</code></li>
<li><code>aiplatform. featurestores. getIamPolicy</code></li>
<li><code>aiplatform. featurestores. importFeatures</code></li>
<li><code>aiplatform.featurestores.list</code></li>
<li><code>aiplatform. featurestores. readFeatures</code></li>
<li><code>aiplatform. featurestores. setIamPolicy</code></li>
<li><code>aiplatform. featurestores. update</code></li>
<li><code>aiplatform. featurestores. writeFeatures</code></li>
</ul>
<p><code>aiplatform.operations.list</code></p>
<p><code>cloudkms.keyHandles.*</code></p>
<ul>
<li><code>cloudkms.keyHandles.create</code></li>
<li><code>cloudkms.keyHandles.get</code></li>
<li><code>cloudkms.keyHandles.list</code></li>
</ul>
<p><code>cloudkms.operations.get</code></p>
<p><code>cloudkms. projects. showEffectiveAutokeyConfig</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p></td>
</tr>
<tr class="even">
<td>Agent Platform Memory Bank Editor Role
<p>( <code>roles/ aiplatform.memoryEditor</code> )</p>
<p>Grants edit access to Agent Platform Memory Bank.</p></td>
<td><p><code>aiplatform.memories.create</code></p>
<p><code>aiplatform.memories.delete</code></p>
<p><code>aiplatform.memories.generate</code></p>
<p><code>aiplatform.memories.update</code></p>
<p><code>aiplatform. memoryRevisions. rollback</code></p></td>
</tr>
<tr class="odd">
<td>Agent Platform Memory Bank User Role
<p>( <code>roles/ aiplatform.memoryUser</code> )</p>
<p>Grants full user access to Agent Platform Memory Bank.</p></td>
<td><p><code>aiplatform.memories.*</code></p>
<ul>
<li><code>aiplatform.memories.create</code></li>
<li><code>aiplatform.memories.delete</code></li>
<li><code>aiplatform.memories.generate</code></li>
<li><code>aiplatform.memories.get</code></li>
<li><code>aiplatform.memories.list</code></li>
<li><code>aiplatform.memories.retrieve</code></li>
<li><code>aiplatform.memories.update</code></li>
</ul>
<p><code>aiplatform.memoryRevisions.*</code></p>
<ul>
<li><code>aiplatform.memoryRevisions.get</code></li>
<li><code>aiplatform. memoryRevisions. list</code></li>
<li><code>aiplatform. memoryRevisions. rollback</code></li>
</ul></td>
</tr>
<tr class="even">
<td>Agent Platform Memory Bank Viewer Role
<p>( <code>roles/ aiplatform.memoryViewer</code> )</p>
<p>Grants viewer access to Agent Platform Memory Bank.</p></td>
<td><p><code>aiplatform.memories.get</code></p>
<p><code>aiplatform.memories.list</code></p>
<p><code>aiplatform.memories.retrieve</code></p>
<p><code>aiplatform.memoryRevisions.get</code></p>
<p><code>aiplatform. memoryRevisions. list</code></p></td>
</tr>
<tr class="odd">
<td>Agent Platform Migration Service User
<p>( <code>roles/ aiplatform.migrator</code> )</p>
<p>Grants access to use migration service in Agent Platform</p></td>
<td><p><code>aiplatform. migratableResources.*</code></p>
<ul>
<li><code>aiplatform. migratableResources. migrate</code></li>
<li><code>aiplatform. migratableResources. search</code></li>
</ul></td>
</tr>
<tr class="even">
<td>Notebook Executor User <sup>Beta</sup>
<p>( <code>roles/ aiplatform.notebookExecutorUser</code> )</p>
<p>Grants users full access to schedules and notebook execution jobs.</p></td>
<td><p><code>aiplatform. notebookExecutionJobs.*</code></p>
<ul>
<li><code>aiplatform. notebookExecutionJobs. create</code></li>
<li><code>aiplatform. notebookExecutionJobs. delete</code></li>
<li><code>aiplatform. notebookExecutionJobs. get</code></li>
<li><code>aiplatform. notebookExecutionJobs. list</code></li>
</ul>
<p><code>aiplatform.operations.list</code></p>
<p><code>aiplatform.pipelineJobs.create</code></p>
<p><code>aiplatform.schedules.*</code></p>
<ul>
<li><code>aiplatform.schedules.create</code></li>
<li><code>aiplatform.schedules.delete</code></li>
<li><code>aiplatform.schedules.get</code></li>
<li><code>aiplatform.schedules.list</code></li>
<li><code>aiplatform.schedules.update</code></li>
</ul></td>
</tr>
<tr class="odd">
<td>Notebook Runtime Admin
<p>( <code>roles/ aiplatform.notebookRuntimeAdmin</code> )</p>
<p>Grants full access to all runtime templates and runtimes in Notebook Service.</p></td>
<td><p><code>aiplatform.locations.get</code></p>
<p><code>aiplatform. notebookRuntimeTemplates.*</code></p>
<ul>
<li><code>aiplatform. notebookRuntimeTemplates. apply</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. create</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. delete</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. get</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. getIamPolicy</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. list</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. setDefault</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. setIamPolicy</code></li>
<li><code>aiplatform. notebookRuntimeTemplates. update</code></li>
</ul>
<p><code>aiplatform.notebookRuntimes.*</code></p>
<ul>
<li><code>aiplatform. notebookRuntimes. assign</code></li>
<li><code>aiplatform. notebookRuntimes. delete</code></li>
<li><code>aiplatform. notebookRuntimes. get</code></li>
<li><code>aiplatform. notebookRuntimes. list</code></li>
<li><code>aiplatform. notebookRuntimes. start</code></li>
<li><code>aiplatform. notebookRuntimes. update</code></li>
<li><code>aiplatform. notebookRuntimes. upgrade</code></li>
</ul>
<p><code>aiplatform.operations.list</code></p>
<p><code>cloudkms.keyHandles.*</code></p>
<ul>
<li><code>cloudkms.keyHandles.create</code></li>
<li><code>cloudkms.keyHandles.get</code></li>
<li><code>cloudkms.keyHandles.list</code></li>
</ul>
<p><code>cloudkms.operations.get</code></p>
<p><code>cloudkms. projects. showEffectiveAutokeyConfig</code></p>
<p><code>compute.reservations.get</code></p>
<p><code>compute.reservations.list</code></p></td>
</tr>
<tr class="even">
<td>Notebook Runtime User
<p>( <code>roles/ aiplatform.notebookRuntimeUser</code> )</p>
<p>Grants users permissions to create runtime resources using a runtime template and manage the runtime resources they created.</p></td>
<td><p><code>aiplatform.locations.get</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. apply</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. get</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. getIamPolicy</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. list</code></p>
<p><code>aiplatform. notebookRuntimes. assign</code></p>
<p><code>aiplatform. notebookRuntimes. get</code></p>
<p><code>aiplatform. notebookRuntimes. list</code></p>
<p><code>aiplatform.operations.list</code></p></td>
</tr>
<tr class="odd">
<td>Vertex AI Platform Provisioned Throughput Admin <sup>Beta</sup>
<p>( <code>roles/ aiplatform.provisionedThroughputAdmin</code> )</p>
<p>Grants access to use all resources related to Vertex AI Provisioned Throughput</p></td>
<td><p><code>aiplatform. provisionedThroughputRevisions.*</code></p>
<ul>
<li><code>aiplatform. provisionedThroughputRevisions. get</code></li>
<li><code>aiplatform. provisionedThroughputRevisions. list</code></li>
</ul>
<p><code>aiplatform. provisionedThroughputs.*</code></p>
<ul>
<li><code>aiplatform. provisionedThroughputs. cancel</code></li>
<li><code>aiplatform. provisionedThroughputs. changeScope</code></li>
<li><code>aiplatform. provisionedThroughputs. create</code></li>
<li><code>aiplatform. provisionedThroughputs. get</code></li>
<li><code>aiplatform. provisionedThroughputs. list</code></li>
<li><code>aiplatform. provisionedThroughputs. split</code></li>
<li><code>aiplatform. provisionedThroughputs. update</code></li>
</ul></td>
</tr>
<tr class="even">
<td>Vertex AI Platform Publisher Provisioned Throughput Admin <sup>Beta</sup>
<p>( <code>roles/ aiplatform.publisherProvisionedThroughputAdmin</code> )</p>
<p>Grants Publisher access to use all resources related to Vertex AI Provisioned Throughput Orders</p></td>
<td></td>
</tr>
<tr class="odd">
<td>Vertex AI Platform Publisher Provisioned Throughput Viewer <sup>Beta</sup>
<p>( <code>roles/ aiplatform.publisherProvisionedThroughputViewer</code> )</p>
<p>Grants Publisher access to view all resources related to Vertex AI Provisioned Throughput Orders</p></td>
<td></td>
</tr>
<tr class="even">
<td>Agent Platform Sessions Editor Role
<p>( <code>roles/ aiplatform.sessionEditor</code> )</p>
<p>Grants edit access to Agent Platform Sessions.</p></td>
<td><p><code>aiplatform. sessionEvents. append</code></p>
<p><code>aiplatform.sessions.create</code></p>
<p><code>aiplatform.sessions.delete</code></p>
<p><code>aiplatform.sessions.update</code></p></td>
</tr>
<tr class="odd">
<td>Agent Platform Sessions User Role
<p>( <code>roles/ aiplatform.sessionUser</code> )</p>
<p>Grants full user access to Agent Platform Sessions.</p></td>
<td><p><code>aiplatform.sessionEvents.*</code></p>
<ul>
<li><code>aiplatform. sessionEvents. append</code></li>
<li><code>aiplatform.sessionEvents.list</code></li>
</ul>
<p><code>aiplatform.sessions.create</code></p>
<p><code>aiplatform.sessions.delete</code></p>
<p><code>aiplatform.sessions.get</code></p>
<p><code>aiplatform.sessions.list</code></p>
<p><code>aiplatform.sessions.update</code></p></td>
</tr>
<tr class="even">
<td>Agent Platform Sessions Viewer Role
<p>( <code>roles/ aiplatform.sessionViewer</code> )</p>
<p>Grants viewer access to Agent Platform Sessions</p></td>
<td><p><code>aiplatform.sessionEvents.list</code></p>
<p><code>aiplatform.sessions.get</code></p>
<p><code>aiplatform.sessions.list</code></p></td>
</tr>
<tr class="odd">
<td>Agent Platform Tensorboard Web App User <sup>Beta</sup>
<p>( <code>roles/ aiplatform.tensorboardWebAppUser</code> )</p>
<p>Grants access to the Vertex AI TensorBoard web app.</p></td>
<td><p><code>aiplatform. tensorboards. recordAccess</code></p></td>
</tr>
</tbody>
</table>

### Service agent roles

Service agent roles should only be granted to [service agents](https://docs.cloud.google.com/iam/docs/service-agents) .

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr class="header">
<th>Role</th>
<th>Permissions</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Vertex AI Agent Sandbox Service Agent
<p>( <code>roles/ aiplatform.agentSandboxServiceAgent</code> )</p>
<p>Vertex AI Service Agent used to access Agent Sandbox managed resources in consumer project with restricted permissions.</p>
<blockquote>
<strong>Warning:</strong> Do not grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote></td>
<td><p><code>artifactregistry. repositories. downloadArtifacts</code></p>
<p><code>logging.logEntries.create</code></p>
<p><code>logging.logEntries.route</code></p>
<p><code>serviceusage.services.use</code></p>
<p><code>storage.objects.create</code></p>
<p><code>storage.objects.delete</code></p>
<p><code>storage.objects.get</code></p>
<p><code>storage.objects.list</code></p></td>
</tr>
<tr class="even">
<td>Vertex AI Batch Prediction Service Agent
<p>( <code>roles/ aiplatform.batchPredictionServiceAgent</code> )</p>
<p>Vertex AI Batch Prediction Service Agent for serving batch prediction requests.</p>
<blockquote>
<strong>Warning:</strong> Do not grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote></td>
<td><p><code>bigquery.datasets.create</code></p>
<p><code>bigquery.datasets.get</code></p>
<p><code>bigquery.jobs.create</code></p>
<p><code>bigquery.jobs.get</code></p>
<p><code>bigquery.models.create</code></p>
<p><code>bigquery.models.export</code></p>
<p><code>bigquery.models.getData</code></p>
<p><code>bigquery.readsessions.create</code></p>
<p><code>bigquery.readsessions.getData</code></p>
<p><code>bigquery.tables.create</code></p>
<p><code>bigquery.tables.createSnapshot</code></p>
<p><code>bigquery.tables.deleteSnapshot</code></p>
<p><code>bigquery.tables.export</code></p>
<p><code>bigquery.tables.get</code></p>
<p><code>bigquery.tables.getData</code></p>
<p><code>bigquery. tables. restoreSnapshot</code></p>
<p><code>bigquery.tables.update</code></p>
<p><code>bigquery.tables.updateData</code></p>
<p><code>storage.buckets.create</code></p>
<p><code>storage.buckets.delete</code></p>
<p><code>storage.buckets.get</code></p>
<p><code>storage.buckets.list</code></p>
<p><code>storage.buckets.update</code></p>
<p><code>storage.objects.create</code></p>
<p><code>storage.objects.delete</code></p>
<p><code>storage.objects.get</code></p>
<p><code>storage.objects.list</code></p>
<p><code>storage.objects.update</code></p></td>
</tr>
<tr class="odd">
<td>Vertex AI Colab Service Agent
<p>( <code>roles/ aiplatform.colabServiceAgent</code> )</p>
<p>Gives Vertex AI Colab the proper permissions to function.</p>
<blockquote>
<strong>Warning:</strong> Do not grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote></td>
<td><p><code>aiplatform. notebookExecutionJobs. create</code></p>
<p><code>compute.addresses.get</code></p>
<p><code>compute.addresses.list</code></p>
<p><code>compute.addresses.use</code></p>
<p><code>compute.addresses.useInternal</code></p>
<p><code>compute.disks.create</code></p>
<p><code>compute.disks.createSnapshot</code></p>
<p><code>compute.disks.createTagBinding</code></p>
<p><code>compute.disks.delete</code></p>
<p><code>compute.disks.get</code></p>
<p><code>compute.disks.setLabels</code></p>
<p><code>compute.disks.use</code></p>
<p><code>compute.disks.useReadOnly</code></p>
<p><code>compute.globalOperations.get</code></p>
<p><code>compute.instances.attachDisk</code></p>
<p><code>compute.instances.create</code></p>
<p><code>compute. instances. createTagBinding</code></p>
<p><code>compute.instances.delete</code></p>
<p><code>compute.instances.detachDisk</code></p>
<p><code>compute.instances.get</code></p>
<p><code>compute. instances. getGuestAttributes</code></p>
<p><code>compute.instances.reset</code></p>
<p><code>compute.instances.setLabels</code></p>
<p><code>compute.instances.setMetadata</code></p>
<p><code>compute. instances. setServiceAccount</code></p>
<p><code>compute.instances.setTags</code></p>
<p><code>compute.instances.start</code></p>
<p><code>compute.instances.stop</code></p>
<p><code>compute.instances.useReadOnly</code></p>
<p><code>compute.networks.get</code></p>
<p><code>compute.networks.use</code></p>
<p><code>compute.networks.useExternalIp</code></p>
<p><code>compute.snapshots.create</code></p>
<p><code>compute.snapshots.delete</code></p>
<p><code>compute.snapshots.useReadOnly</code></p>
<p><code>compute.subnetworks.get</code></p>
<p><code>compute.subnetworks.list</code></p>
<p><code>compute.subnetworks.use</code></p>
<p><code>compute. subnetworks. useExternalIp</code></p>
<p><code>compute.zoneOperations.get</code></p>
<p><code>compute.zoneOperations.list</code></p>
<p><code>iam.serviceAccounts.actAs</code></p>
<p><code>notebooks.instances.create</code></p>
<p><code>notebooks.instances.delete</code></p>
<p><code>notebooks.instances.get</code></p></td>
</tr>
<tr class="even">
<td>Vertex AI Custom Code Service Agent
<p>( <code>roles/ aiplatform.customCodeServiceAgent</code> )</p>
<p>Gives Vertex AI Custom Code the proper permissions. The aiplatform.customJobs.create IAM permission is highly privileged. Through Vertex AI Custom Training jobs, it effectively grants editor-level access to other services activated for the consumer project, such as GCS and BigQuery.</p>
<blockquote>
<strong>Warning:</strong> Do not grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote></td>
<td><p><code>aiplatform. agentAnomalyDetectionScopes.*</code></p>
<ul>
<li><code>aiplatform. agentAnomalyDetectionScopes. create</code></li>
<li><code>aiplatform. agentAnomalyDetectionScopes. delete</code></li>
<li><code>aiplatform. agentAnomalyDetectionScopes. get</code></li>
<li><code>aiplatform. agentAnomalyDetectionScopes. list</code></li>
</ul>
<p><code>aiplatform.agentExamples.*</code></p>
<ul>
<li><code>aiplatform. agentExamples. create</code></li>
<li><code>aiplatform. agentExamples. delete</code></li>
<li><code>aiplatform.agentExamples.get</code></li>
<li><code>aiplatform.agentExamples.list</code></li>
<li><code>aiplatform. agentExamples. update</code></li>
</ul>
<p><code>aiplatform.agents.create</code></p>
<p><code>aiplatform.agents.search</code></p>
<p><code>aiplatform. analyzedInvocations.*</code></p>
<ul>
<li><code>aiplatform. analyzedInvocations. get</code></li>
<li><code>aiplatform. analyzedInvocations. list</code></li>
</ul>
<p><code>aiplatform.analyzedSessions.*</code></p>
<ul>
<li><code>aiplatform. analyzedSessions. aggregate</code></li>
<li><code>aiplatform. analyzedSessions. get</code></li>
<li><code>aiplatform. analyzedSessions. list</code></li>
</ul>
<p><code>aiplatform.annotationSpecs.*</code></p>
<ul>
<li><code>aiplatform. annotationSpecs. create</code></li>
<li><code>aiplatform. annotationSpecs. delete</code></li>
<li><code>aiplatform.annotationSpecs.get</code></li>
<li><code>aiplatform. annotationSpecs. list</code></li>
<li><code>aiplatform. annotationSpecs. update</code></li>
</ul>
<p><code>aiplatform.annotations.*</code></p>
<ul>
<li><code>aiplatform.annotations.create</code></li>
<li><code>aiplatform.annotations.delete</code></li>
<li><code>aiplatform.annotations.get</code></li>
<li><code>aiplatform.annotations.list</code></li>
<li><code>aiplatform.annotations.update</code></li>
</ul>
<p><code>aiplatform.apps.*</code></p>
<ul>
<li><code>aiplatform.apps.create</code></li>
<li><code>aiplatform.apps.delete</code></li>
<li><code>aiplatform.apps.get</code></li>
<li><code>aiplatform.apps.list</code></li>
<li><code>aiplatform.apps.update</code></li>
</ul>
<p><code>aiplatform.artifacts.*</code></p>
<ul>
<li><code>aiplatform.artifacts.create</code></li>
<li><code>aiplatform.artifacts.delete</code></li>
<li><code>aiplatform.artifacts.get</code></li>
<li><code>aiplatform.artifacts.list</code></li>
<li><code>aiplatform.artifacts.update</code></li>
</ul>
<p><code>aiplatform.backtests.*</code></p>
<ul>
<li><code>aiplatform.backtests.create</code></li>
<li><code>aiplatform.backtests.get</code></li>
<li><code>aiplatform.backtests.list</code></li>
</ul>
<p><code>aiplatform. batchPredictionJobs.*</code></p>
<ul>
<li><code>aiplatform. batchPredictionJobs. cancel</code></li>
<li><code>aiplatform. batchPredictionJobs. create</code></li>
<li><code>aiplatform. batchPredictionJobs. delete</code></li>
<li><code>aiplatform. batchPredictionJobs. get</code></li>
<li><code>aiplatform. batchPredictionJobs. list</code></li>
</ul>
<p><code>aiplatform.cacheConfigs.get</code></p>
<p><code>aiplatform.cachedContents.*</code></p>
<ul>
<li><code>aiplatform. cachedContents. create</code></li>
<li><code>aiplatform. cachedContents. delete</code></li>
<li><code>aiplatform.cachedContents.get</code></li>
<li><code>aiplatform.cachedContents.list</code></li>
<li><code>aiplatform. cachedContents. update</code></li>
</ul>
<p><code>aiplatform.claudeFiles.*</code></p>
<ul>
<li><code>aiplatform.claudeFiles.create</code></li>
<li><code>aiplatform.claudeFiles.delete</code></li>
<li><code>aiplatform. claudeFiles. download</code></li>
<li><code>aiplatform.claudeFiles.get</code></li>
<li><code>aiplatform.claudeFiles.list</code></li>
</ul>
<p><code>aiplatform.consents.get</code></p>
<p><code>aiplatform.contexts.*</code></p>
<ul>
<li><code>aiplatform. contexts. addContextArtifactsAndExecutions</code></li>
<li><code>aiplatform. contexts. addContextChildren</code></li>
<li><code>aiplatform.contexts.create</code></li>
<li><code>aiplatform.contexts.delete</code></li>
<li><code>aiplatform.contexts.get</code></li>
<li><code>aiplatform.contexts.list</code></li>
<li><code>aiplatform. contexts. queryContextLineageSubgraph</code></li>
<li><code>aiplatform.contexts.update</code></li>
</ul>
<p><code>aiplatform.customJobs.*</code></p>
<ul>
<li><code>aiplatform.customJobs.cancel</code></li>
<li><code>aiplatform.customJobs.create</code></li>
<li><code>aiplatform.customJobs.delete</code></li>
<li><code>aiplatform.customJobs.get</code></li>
<li><code>aiplatform.customJobs.list</code></li>
</ul>
<p><code>aiplatform.dataItems.*</code></p>
<ul>
<li><code>aiplatform.dataItems.create</code></li>
<li><code>aiplatform.dataItems.delete</code></li>
<li><code>aiplatform.dataItems.get</code></li>
<li><code>aiplatform.dataItems.list</code></li>
<li><code>aiplatform.dataItems.update</code></li>
</ul>
<p><code>aiplatform.dataLabelingJobs.*</code></p>
<ul>
<li><code>aiplatform. dataLabelingJobs. cancel</code></li>
<li><code>aiplatform. dataLabelingJobs. create</code></li>
<li><code>aiplatform. dataLabelingJobs. delete</code></li>
<li><code>aiplatform. dataLabelingJobs. get</code></li>
<li><code>aiplatform. dataLabelingJobs. list</code></li>
</ul>
<p><code>aiplatform.datasetVersions.*</code></p>
<ul>
<li><code>aiplatform. datasetVersions. create</code></li>
<li><code>aiplatform. datasetVersions. delete</code></li>
<li><code>aiplatform.datasetVersions.get</code></li>
<li><code>aiplatform. datasetVersions. list</code></li>
<li><code>aiplatform. datasetVersions. restore</code></li>
</ul>
<p><code>aiplatform.datasets.*</code></p>
<ul>
<li><code>aiplatform.datasets.create</code></li>
<li><code>aiplatform.datasets.delete</code></li>
<li><code>aiplatform.datasets.export</code></li>
<li><code>aiplatform.datasets.get</code></li>
<li><code>aiplatform.datasets.import</code></li>
<li><code>aiplatform.datasets.list</code></li>
<li><code>aiplatform.datasets.update</code></li>
</ul>
<p><code>aiplatform. deploymentResourcePools.*</code></p>
<ul>
<li><code>aiplatform. deploymentResourcePools. create</code></li>
<li><code>aiplatform. deploymentResourcePools. delete</code></li>
<li><code>aiplatform. deploymentResourcePools. get</code></li>
<li><code>aiplatform. deploymentResourcePools. list</code></li>
<li><code>aiplatform. deploymentResourcePools. queryDeployedModels</code></li>
<li><code>aiplatform. deploymentResourcePools. update</code></li>
</ul>
<p><code>aiplatform.detectors.*</code></p>
<ul>
<li><code>aiplatform.detectors.create</code></li>
<li><code>aiplatform.detectors.delete</code></li>
<li><code>aiplatform.detectors.disable</code></li>
<li><code>aiplatform.detectors.enable</code></li>
<li><code>aiplatform.detectors.get</code></li>
<li><code>aiplatform.detectors.list</code></li>
<li><code>aiplatform.detectors.update</code></li>
</ul>
<p><code>aiplatform. edgeDeploymentJobs.*</code></p>
<ul>
<li><code>aiplatform. edgeDeploymentJobs. create</code></li>
<li><code>aiplatform. edgeDeploymentJobs. delete</code></li>
<li><code>aiplatform. edgeDeploymentJobs. get</code></li>
<li><code>aiplatform. edgeDeploymentJobs. list</code></li>
</ul>
<p><code>aiplatform. edgeDeviceDebugInfo. get</code></p>
<p><code>aiplatform.edgeDevices.*</code></p>
<ul>
<li><code>aiplatform.edgeDevices.create</code></li>
<li><code>aiplatform.edgeDevices.delete</code></li>
<li><code>aiplatform.edgeDevices.get</code></li>
<li><code>aiplatform.edgeDevices.list</code></li>
<li><code>aiplatform.edgeDevices.update</code></li>
</ul>
<p><code>aiplatform.endpoints.create</code></p>
<p><code>aiplatform.endpoints.delete</code></p>
<p><code>aiplatform.endpoints.deploy</code></p>
<p><code>aiplatform.endpoints.explain</code></p>
<p><code>aiplatform. endpoints. fetchPublisherModelConfig</code></p>
<p><code>aiplatform.endpoints.get</code></p>
<p><code>aiplatform. endpoints. getIamPolicy</code></p>
<p><code>aiplatform.endpoints.list</code></p>
<p><code>aiplatform.endpoints.predict</code></p>
<p><code>aiplatform. endpoints. setPublisherModelConfig</code></p>
<p><code>aiplatform.endpoints.undeploy</code></p>
<p><code>aiplatform.endpoints.update</code></p>
<p><code>aiplatform.entityTypes.create</code></p>
<p><code>aiplatform.entityTypes.delete</code></p>
<p><code>aiplatform. entityTypes. deleteFeatureValues</code></p>
<p><code>aiplatform. entityTypes. exportFeatureValues</code></p>
<p><code>aiplatform.entityTypes.get</code></p>
<p><code>aiplatform. entityTypes. getIamPolicy</code></p>
<p><code>aiplatform. entityTypes. importFeatureValues</code></p>
<p><code>aiplatform.entityTypes.list</code></p>
<p><code>aiplatform. entityTypes. readFeatureValues</code></p>
<p><code>aiplatform. entityTypes. streamingReadFeatureValues</code></p>
<p><code>aiplatform.entityTypes.update</code></p>
<p><code>aiplatform. entityTypes. writeFeatureValues</code></p>
<p><code>aiplatform. evaluationExperiments.*</code></p>
<ul>
<li><code>aiplatform. evaluationExperiments. create</code></li>
<li><code>aiplatform. evaluationExperiments. delete</code></li>
<li><code>aiplatform. evaluationExperiments. get</code></li>
<li><code>aiplatform. evaluationExperiments. list</code></li>
<li><code>aiplatform. evaluationExperiments. update</code></li>
</ul>
<p><code>aiplatform. evaluationItemRevisions. get</code></p>
<p><code>aiplatform.evaluationItems.*</code></p>
<ul>
<li><code>aiplatform. evaluationItems. create</code></li>
<li><code>aiplatform. evaluationItems. delete</code></li>
<li><code>aiplatform.evaluationItems.get</code></li>
<li><code>aiplatform. evaluationItems. list</code></li>
<li><code>aiplatform. evaluationItems. update</code></li>
</ul>
<p><code>aiplatform.evaluationMetrics.*</code></p>
<ul>
<li><code>aiplatform. evaluationMetrics. create</code></li>
<li><code>aiplatform. evaluationMetrics. delete</code></li>
<li><code>aiplatform. evaluationMetrics. get</code></li>
<li><code>aiplatform. evaluationMetrics. list</code></li>
</ul>
<p><code>aiplatform.evaluationRuns.*</code></p>
<ul>
<li><code>aiplatform. evaluationRuns. cancel</code></li>
<li><code>aiplatform. evaluationRuns. create</code></li>
<li><code>aiplatform. evaluationRuns. delete</code></li>
<li><code>aiplatform. evaluationRuns. execute</code></li>
<li><code>aiplatform.evaluationRuns.get</code></li>
<li><code>aiplatform.evaluationRuns.list</code></li>
<li><code>aiplatform. evaluationRuns. update</code></li>
</ul>
<p><code>aiplatform. evaluationSetRevisions.*</code></p>
<ul>
<li><code>aiplatform. evaluationSetRevisions. delete</code></li>
<li><code>aiplatform. evaluationSetRevisions. get</code></li>
</ul>
<p><code>aiplatform.evaluationSets.*</code></p>
<ul>
<li><code>aiplatform. evaluationSets. create</code></li>
<li><code>aiplatform. evaluationSets. delete</code></li>
<li><code>aiplatform.evaluationSets.get</code></li>
<li><code>aiplatform. evaluationSets. import</code></li>
<li><code>aiplatform.evaluationSets.list</code></li>
<li><code>aiplatform. evaluationSets. update</code></li>
</ul>
<p><code>aiplatform.exampleStores.*</code></p>
<ul>
<li><code>aiplatform. exampleStores. create</code></li>
<li><code>aiplatform. exampleStores. delete</code></li>
<li><code>aiplatform.exampleStores.get</code></li>
<li><code>aiplatform.exampleStores.list</code></li>
<li><code>aiplatform. exampleStores. readExample</code></li>
<li><code>aiplatform. exampleStores. update</code></li>
<li><code>aiplatform. exampleStores. writeExample</code></li>
</ul>
<p><code>aiplatform.executions.*</code></p>
<ul>
<li><code>aiplatform. executions. addExecutionEvents</code></li>
<li><code>aiplatform.executions.create</code></li>
<li><code>aiplatform.executions.delete</code></li>
<li><code>aiplatform.executions.get</code></li>
<li><code>aiplatform.executions.list</code></li>
<li><code>aiplatform. executions. queryExecutionInputsAndOutputs</code></li>
<li><code>aiplatform.executions.update</code></li>
</ul>
<p><code>aiplatform.extensions.*</code></p>
<ul>
<li><code>aiplatform.extensions.delete</code></li>
<li><code>aiplatform.extensions.execute</code></li>
<li><code>aiplatform.extensions.get</code></li>
<li><code>aiplatform.extensions.import</code></li>
<li><code>aiplatform.extensions.list</code></li>
<li><code>aiplatform.extensions.update</code></li>
</ul>
<p><code>aiplatform. featureGroups. create</code></p>
<p><code>aiplatform. featureGroups. delete</code></p>
<p><code>aiplatform.featureGroups.get</code></p>
<p><code>aiplatform. featureGroups. getIamPolicy</code></p>
<p><code>aiplatform.featureGroups.list</code></p>
<p><code>aiplatform. featureGroups. update</code></p>
<p><code>aiplatform. featureMonitorJobs.*</code></p>
<ul>
<li><code>aiplatform. featureMonitorJobs. create</code></li>
<li><code>aiplatform. featureMonitorJobs. get</code></li>
<li><code>aiplatform. featureMonitorJobs. list</code></li>
</ul>
<p><code>aiplatform.featureMonitors.*</code></p>
<ul>
<li><code>aiplatform. featureMonitors. create</code></li>
<li><code>aiplatform. featureMonitors. delete</code></li>
<li><code>aiplatform.featureMonitors.get</code></li>
<li><code>aiplatform. featureMonitors. list</code></li>
<li><code>aiplatform. featureMonitors. update</code></li>
</ul>
<p><code>aiplatform. featureOnlineStores. create</code></p>
<p><code>aiplatform. featureOnlineStores. delete</code></p>
<p><code>aiplatform. featureOnlineStores. get</code></p>
<p><code>aiplatform. featureOnlineStores. getIamPolicy</code></p>
<p><code>aiplatform. featureOnlineStores. list</code></p>
<p><code>aiplatform. featureOnlineStores. update</code></p>
<p><code>aiplatform.featureViewSyncs.*</code></p>
<ul>
<li><code>aiplatform. featureViewSyncs. get</code></li>
<li><code>aiplatform. featureViewSyncs. list</code></li>
</ul>
<p><code>aiplatform.featureViews.create</code></p>
<p><code>aiplatform.featureViews.delete</code></p>
<p><code>aiplatform. featureViews. directWrite</code></p>
<p><code>aiplatform. featureViews. fetchFeatureValues</code></p>
<p><code>aiplatform.featureViews.get</code></p>
<p><code>aiplatform. featureViews. getIamPolicy</code></p>
<p><code>aiplatform.featureViews.list</code></p>
<p><code>aiplatform. featureViews. searchNearestEntities</code></p>
<p><code>aiplatform.featureViews.sync</code></p>
<p><code>aiplatform.featureViews.update</code></p>
<p><code>aiplatform.features.*</code></p>
<ul>
<li><code>aiplatform.features.create</code></li>
<li><code>aiplatform.features.delete</code></li>
<li><code>aiplatform.features.get</code></li>
<li><code>aiplatform.features.list</code></li>
<li><code>aiplatform.features.update</code></li>
</ul>
<p><code>aiplatform. featurestores. batchReadFeatureValues</code></p>
<p><code>aiplatform. featurestores. create</code></p>
<p><code>aiplatform. featurestores. delete</code></p>
<p><code>aiplatform. featurestores. exportFeatures</code></p>
<p><code>aiplatform.featurestores.get</code></p>
<p><code>aiplatform. featurestores. getIamPolicy</code></p>
<p><code>aiplatform. featurestores. importFeatures</code></p>
<p><code>aiplatform.featurestores.list</code></p>
<p><code>aiplatform. featurestores. readFeatures</code></p>
<p><code>aiplatform. featurestores. update</code></p>
<p><code>aiplatform. featurestores. writeFeatures</code></p>
<p><code>aiplatform.humanInTheLoops.*</code></p>
<ul>
<li><code>aiplatform. humanInTheLoops. cancel</code></li>
<li><code>aiplatform. humanInTheLoops. create</code></li>
<li><code>aiplatform. humanInTheLoops. delete</code></li>
<li><code>aiplatform.humanInTheLoops.get</code></li>
<li><code>aiplatform. humanInTheLoops. list</code></li>
<li><code>aiplatform. humanInTheLoops. queryAnnotationStats</code></li>
<li><code>aiplatform. humanInTheLoops. send</code></li>
<li><code>aiplatform. humanInTheLoops. update</code></li>
</ul>
<p><code>aiplatform. hyperparameterTuningJobs.*</code></p>
<ul>
<li><code>aiplatform. hyperparameterTuningJobs. cancel</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. create</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. delete</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. get</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. list</code></li>
</ul>
<p><code>aiplatform.indexEndpoints.*</code></p>
<ul>
<li><code>aiplatform. indexEndpoints. create</code></li>
<li><code>aiplatform. indexEndpoints. delete</code></li>
<li><code>aiplatform. indexEndpoints. deploy</code></li>
<li><code>aiplatform.indexEndpoints.get</code></li>
<li><code>aiplatform.indexEndpoints.list</code></li>
<li><code>aiplatform. indexEndpoints. queryVectors</code></li>
<li><code>aiplatform. indexEndpoints. undeploy</code></li>
<li><code>aiplatform. indexEndpoints. update</code></li>
</ul>
<p><code>aiplatform.indexes.*</code></p>
<ul>
<li><code>aiplatform.indexes.create</code></li>
<li><code>aiplatform.indexes.delete</code></li>
<li><code>aiplatform.indexes.get</code></li>
<li><code>aiplatform.indexes.list</code></li>
<li><code>aiplatform.indexes.update</code></li>
</ul>
<p><code>aiplatform.interactions.*</code></p>
<ul>
<li><code>aiplatform.interactions.cancel</code></li>
<li><code>aiplatform.interactions.create</code></li>
<li><code>aiplatform.interactions.delete</code></li>
<li><code>aiplatform.interactions.get</code></li>
<li><code>aiplatform.interactions.list</code></li>
</ul>
<p><code>aiplatform.locations.*</code></p>
<ul>
<li><code>aiplatform. locations. evaluateInstances</code></li>
<li><code>aiplatform.locations.get</code></li>
<li><code>aiplatform.locations.list</code></li>
</ul>
<p><code>aiplatform.memories.*</code></p>
<ul>
<li><code>aiplatform.memories.create</code></li>
<li><code>aiplatform.memories.delete</code></li>
<li><code>aiplatform.memories.generate</code></li>
<li><code>aiplatform.memories.get</code></li>
<li><code>aiplatform.memories.list</code></li>
<li><code>aiplatform.memories.retrieve</code></li>
<li><code>aiplatform.memories.update</code></li>
</ul>
<p><code>aiplatform.memoryBanks.*</code></p>
<ul>
<li><code>aiplatform.memoryBanks.create</code></li>
<li><code>aiplatform.memoryBanks.delete</code></li>
<li><code>aiplatform.memoryBanks.get</code></li>
<li><code>aiplatform.memoryBanks.list</code></li>
<li><code>aiplatform.memoryBanks.update</code></li>
</ul>
<p><code>aiplatform.memoryRevisions.*</code></p>
<ul>
<li><code>aiplatform.memoryRevisions.get</code></li>
<li><code>aiplatform. memoryRevisions. list</code></li>
<li><code>aiplatform. memoryRevisions. rollback</code></li>
</ul>
<p><code>aiplatform.metadataSchemas.*</code></p>
<ul>
<li><code>aiplatform. metadataSchemas. create</code></li>
<li><code>aiplatform. metadataSchemas. delete</code></li>
<li><code>aiplatform.metadataSchemas.get</code></li>
<li><code>aiplatform. metadataSchemas. list</code></li>
</ul>
<p><code>aiplatform.metadataStores.*</code></p>
<ul>
<li><code>aiplatform. metadataStores. create</code></li>
<li><code>aiplatform. metadataStores. delete</code></li>
<li><code>aiplatform.metadataStores.get</code></li>
<li><code>aiplatform.metadataStores.list</code></li>
</ul>
<p><code>aiplatform. migratableResources. search</code></p>
<p><code>aiplatform. modelDeploymentMonitoringJobs.*</code></p>
<ul>
<li><code>aiplatform. modelDeploymentMonitoringJobs. create</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. delete</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. get</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. list</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. pause</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. resume</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. searchStatsAnomalies</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. update</code></li>
</ul>
<p><code>aiplatform. modelEvaluationSlices.*</code></p>
<ul>
<li><code>aiplatform. modelEvaluationSlices. get</code></li>
<li><code>aiplatform. modelEvaluationSlices. import</code></li>
<li><code>aiplatform. modelEvaluationSlices. list</code></li>
</ul>
<p><code>aiplatform.modelEvaluations.*</code></p>
<ul>
<li><code>aiplatform. modelEvaluations. exportEvaluatedDataItems</code></li>
<li><code>aiplatform. modelEvaluations. get</code></li>
<li><code>aiplatform. modelEvaluations. import</code></li>
<li><code>aiplatform. modelEvaluations. list</code></li>
</ul>
<p><code>aiplatform. modelMonitoringJobs.*</code></p>
<ul>
<li><code>aiplatform. modelMonitoringJobs. create</code></li>
<li><code>aiplatform. modelMonitoringJobs. delete</code></li>
<li><code>aiplatform. modelMonitoringJobs. get</code></li>
<li><code>aiplatform. modelMonitoringJobs. list</code></li>
</ul>
<p><code>aiplatform.modelMonitors.*</code></p>
<ul>
<li><code>aiplatform. modelMonitors. create</code></li>
<li><code>aiplatform. modelMonitors. delete</code></li>
<li><code>aiplatform.modelMonitors.get</code></li>
<li><code>aiplatform.modelMonitors.list</code></li>
<li><code>aiplatform. modelMonitors. searchModelMonitoringAlerts</code></li>
<li><code>aiplatform. modelMonitors. searchModelMonitoringStats</code></li>
<li><code>aiplatform. modelMonitors. update</code></li>
</ul>
<p><code>aiplatform.models.*</code></p>
<ul>
<li><code>aiplatform.models.delete</code></li>
<li><code>aiplatform.models.export</code></li>
<li><code>aiplatform.models.get</code></li>
<li><code>aiplatform.models.list</code></li>
<li><code>aiplatform.models.update</code></li>
<li><code>aiplatform.models.upload</code></li>
</ul>
<p><code>aiplatform. monitoredAgents. disable</code></p>
<p><code>aiplatform. monitoredAgents. enable</code></p>
<p><code>aiplatform.monitoredAgents.get</code></p>
<p><code>aiplatform. monitoredAgents. list</code></p>
<p><code>aiplatform.nasJobs.*</code></p>
<ul>
<li><code>aiplatform.nasJobs.cancel</code></li>
<li><code>aiplatform.nasJobs.create</code></li>
<li><code>aiplatform.nasJobs.delete</code></li>
<li><code>aiplatform.nasJobs.get</code></li>
<li><code>aiplatform.nasJobs.list</code></li>
</ul>
<p><code>aiplatform.nasTrialDetails.*</code></p>
<ul>
<li><code>aiplatform.nasTrialDetails.get</code></li>
<li><code>aiplatform. nasTrialDetails. list</code></li>
</ul>
<p><code>aiplatform. notebookExecutionJobs.*</code></p>
<ul>
<li><code>aiplatform. notebookExecutionJobs. create</code></li>
<li><code>aiplatform. notebookExecutionJobs. delete</code></li>
<li><code>aiplatform. notebookExecutionJobs. get</code></li>
<li><code>aiplatform. notebookExecutionJobs. list</code></li>
</ul>
<p><code>aiplatform. notebookRuntimeTemplates. apply</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. create</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. delete</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. get</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. getIamPolicy</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. list</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. update</code></p>
<p><code>aiplatform.notebookRuntimes.*</code></p>
<ul>
<li><code>aiplatform. notebookRuntimes. assign</code></li>
<li><code>aiplatform. notebookRuntimes. delete</code></li>
<li><code>aiplatform. notebookRuntimes. get</code></li>
<li><code>aiplatform. notebookRuntimes. list</code></li>
<li><code>aiplatform. notebookRuntimes. start</code></li>
<li><code>aiplatform. notebookRuntimes. update</code></li>
<li><code>aiplatform. notebookRuntimes. upgrade</code></li>
</ul>
<p><code>aiplatform.onlineEvaluators.*</code></p>
<ul>
<li><code>aiplatform. onlineEvaluators. create</code></li>
<li><code>aiplatform. onlineEvaluators. delete</code></li>
<li><code>aiplatform. onlineEvaluators. get</code></li>
<li><code>aiplatform. onlineEvaluators. list</code></li>
<li><code>aiplatform. onlineEvaluators. update</code></li>
</ul>
<p><code>aiplatform.operations.list</code></p>
<p><code>aiplatform. persistentResources. get</code></p>
<p><code>aiplatform. persistentResources. list</code></p>
<p><code>aiplatform.pipelineJobs.*</code></p>
<ul>
<li><code>aiplatform.pipelineJobs.cancel</code></li>
<li><code>aiplatform.pipelineJobs.create</code></li>
<li><code>aiplatform.pipelineJobs.delete</code></li>
<li><code>aiplatform.pipelineJobs.get</code></li>
<li><code>aiplatform.pipelineJobs.list</code></li>
</ul>
<p><code>aiplatform. provisionedThroughputRevisions.*</code></p>
<ul>
<li><code>aiplatform. provisionedThroughputRevisions. get</code></li>
<li><code>aiplatform. provisionedThroughputRevisions. list</code></li>
</ul>
<p><code>aiplatform. provisionedThroughputs. get</code></p>
<p><code>aiplatform. provisionedThroughputs. list</code></p>
<p><code>aiplatform.ragCorpora.*</code></p>
<ul>
<li><code>aiplatform.ragCorpora.create</code></li>
<li><code>aiplatform.ragCorpora.delete</code></li>
<li><code>aiplatform.ragCorpora.get</code></li>
<li><code>aiplatform.ragCorpora.list</code></li>
<li><code>aiplatform.ragCorpora.query</code></li>
<li><code>aiplatform.ragCorpora.update</code></li>
</ul>
<p><code>aiplatform. ragEngineConfigs. get</code></p>
<p><code>aiplatform.ragFiles.*</code></p>
<ul>
<li><code>aiplatform.ragFiles.delete</code></li>
<li><code>aiplatform.ragFiles.get</code></li>
<li><code>aiplatform.ragFiles.import</code></li>
<li><code>aiplatform.ragFiles.list</code></li>
<li><code>aiplatform.ragFiles.upload</code></li>
</ul>
<p><code>aiplatform. reasoningEngineRuntimeRevisions.*</code></p>
<ul>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. delete</code></li>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. get</code></li>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. list</code></li>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. query</code></li>
</ul>
<p><code>aiplatform. reasoningEngines. create</code></p>
<p><code>aiplatform. reasoningEngines. delete</code></p>
<p><code>aiplatform. reasoningEngines. get</code></p>
<p><code>aiplatform. reasoningEngines. list</code></p>
<p><code>aiplatform. reasoningEngines. query</code></p>
<p><code>aiplatform. reasoningEngines. update</code></p>
<p><code>aiplatform.responses.*</code></p>
<ul>
<li><code>aiplatform.responses.delete</code></li>
<li><code>aiplatform.responses.get</code></li>
</ul>
<p><code>aiplatform. sandboxEnvironments.*</code></p>
<ul>
<li><code>aiplatform. sandboxEnvironments. create</code></li>
<li><code>aiplatform. sandboxEnvironments. delete</code></li>
<li><code>aiplatform. sandboxEnvironments. execute</code></li>
<li><code>aiplatform. sandboxEnvironments. get</code></li>
<li><code>aiplatform. sandboxEnvironments. list</code></li>
</ul>
<p><code>aiplatform.schedules.*</code></p>
<ul>
<li><code>aiplatform.schedules.create</code></li>
<li><code>aiplatform.schedules.delete</code></li>
<li><code>aiplatform.schedules.get</code></li>
<li><code>aiplatform.schedules.list</code></li>
<li><code>aiplatform.schedules.update</code></li>
</ul>
<p><code>aiplatform. semanticGovernancePolicies.*</code></p>
<ul>
<li><code>aiplatform. semanticGovernancePolicies. create</code></li>
<li><code>aiplatform. semanticGovernancePolicies. delete</code></li>
<li><code>aiplatform. semanticGovernancePolicies. get</code></li>
<li><code>aiplatform. semanticGovernancePolicies. list</code></li>
<li><code>aiplatform. semanticGovernancePolicies. update</code></li>
</ul>
<p><code>aiplatform. semanticGovernancePolicyEngine.*</code></p>
<ul>
<li><code>aiplatform. semanticGovernancePolicyEngine. get</code></li>
<li><code>aiplatform. semanticGovernancePolicyEngine. update</code></li>
</ul>
<p><code>aiplatform.sessionEvents.*</code></p>
<ul>
<li><code>aiplatform. sessionEvents. append</code></li>
<li><code>aiplatform.sessionEvents.list</code></li>
</ul>
<p><code>aiplatform.sessions.*</code></p>
<ul>
<li><code>aiplatform.sessions.create</code></li>
<li><code>aiplatform.sessions.delete</code></li>
<li><code>aiplatform.sessions.get</code></li>
<li><code>aiplatform.sessions.list</code></li>
<li><code>aiplatform.sessions.run</code></li>
<li><code>aiplatform.sessions.update</code></li>
</ul>
<p><code>aiplatform.specialistPools.*</code></p>
<ul>
<li><code>aiplatform. specialistPools. create</code></li>
<li><code>aiplatform. specialistPools. delete</code></li>
<li><code>aiplatform.specialistPools.get</code></li>
<li><code>aiplatform. specialistPools. list</code></li>
<li><code>aiplatform. specialistPools. update</code></li>
</ul>
<p><code>aiplatform.studies.*</code></p>
<ul>
<li><code>aiplatform.studies.create</code></li>
<li><code>aiplatform.studies.delete</code></li>
<li><code>aiplatform.studies.get</code></li>
<li><code>aiplatform.studies.list</code></li>
<li><code>aiplatform.studies.update</code></li>
</ul>
<p><code>aiplatform. tensorboardExperiments.*</code></p>
<ul>
<li><code>aiplatform. tensorboardExperiments. create</code></li>
<li><code>aiplatform. tensorboardExperiments. delete</code></li>
<li><code>aiplatform. tensorboardExperiments. get</code></li>
<li><code>aiplatform. tensorboardExperiments. list</code></li>
<li><code>aiplatform. tensorboardExperiments. update</code></li>
<li><code>aiplatform. tensorboardExperiments. write</code></li>
</ul>
<p><code>aiplatform.tensorboardRuns.*</code></p>
<ul>
<li><code>aiplatform. tensorboardRuns. batchCreate</code></li>
<li><code>aiplatform. tensorboardRuns. create</code></li>
<li><code>aiplatform. tensorboardRuns. delete</code></li>
<li><code>aiplatform.tensorboardRuns.get</code></li>
<li><code>aiplatform. tensorboardRuns. list</code></li>
<li><code>aiplatform. tensorboardRuns. update</code></li>
<li><code>aiplatform. tensorboardRuns. write</code></li>
</ul>
<p><code>aiplatform. tensorboardTimeSeries.*</code></p>
<ul>
<li><code>aiplatform. tensorboardTimeSeries. batchCreate</code></li>
<li><code>aiplatform. tensorboardTimeSeries. batchRead</code></li>
<li><code>aiplatform. tensorboardTimeSeries. create</code></li>
<li><code>aiplatform. tensorboardTimeSeries. delete</code></li>
<li><code>aiplatform. tensorboardTimeSeries. get</code></li>
<li><code>aiplatform. tensorboardTimeSeries. list</code></li>
<li><code>aiplatform. tensorboardTimeSeries. read</code></li>
<li><code>aiplatform. tensorboardTimeSeries. update</code></li>
</ul>
<p><code>aiplatform.tensorboards.create</code></p>
<p><code>aiplatform.tensorboards.delete</code></p>
<p><code>aiplatform.tensorboards.get</code></p>
<p><code>aiplatform.tensorboards.list</code></p>
<p><code>aiplatform.tensorboards.update</code></p>
<p><code>aiplatform.trainingPipelines.*</code></p>
<ul>
<li><code>aiplatform. trainingPipelines. cancel</code></li>
<li><code>aiplatform. trainingPipelines. create</code></li>
<li><code>aiplatform. trainingPipelines. delete</code></li>
<li><code>aiplatform. trainingPipelines. get</code></li>
<li><code>aiplatform. trainingPipelines. list</code></li>
</ul>
<p><code>aiplatform.trials.*</code></p>
<ul>
<li><code>aiplatform.trials.create</code></li>
<li><code>aiplatform.trials.delete</code></li>
<li><code>aiplatform.trials.get</code></li>
<li><code>aiplatform.trials.list</code></li>
<li><code>aiplatform.trials.update</code></li>
</ul>
<p><code>aiplatform.tuningJobs.*</code></p>
<ul>
<li><code>aiplatform.tuningJobs.cancel</code></li>
<li><code>aiplatform.tuningJobs.create</code></li>
<li><code>aiplatform.tuningJobs.delete</code></li>
<li><code>aiplatform.tuningJobs.get</code></li>
<li><code>aiplatform.tuningJobs.list</code></li>
<li><code>aiplatform. tuningJobs. optimizePrompt</code></li>
<li><code>aiplatform. tuningJobs. validateReinforcementTuningReward</code></li>
<li><code>aiplatform. tuningJobs. vertexTune</code></li>
</ul>
<p><code>aiplatform.voices.*</code></p>
<ul>
<li><code>aiplatform.voices.create</code></li>
<li><code>aiplatform.voices.delete</code></li>
<li><code>aiplatform.voices.get</code></li>
<li><code>aiplatform.voices.list</code></li>
</ul>
<p><code>artifactregistry. repositories. downloadArtifacts</code></p>
<p><code>artifactregistry. repositories. get</code></p>
<p><code>artifactregistry. repositories. list</code></p>
<p><code>artifactregistry.tags.get</code></p>
<p><code>artifactregistry.versions.get</code></p>
<p><code>bigquery.datasets.create</code></p>
<p><code>bigquery.datasets.get</code></p>
<p><code>bigquery.jobs.create</code></p>
<p><code>bigquery.jobs.get</code></p>
<p><code>bigquery.readsessions.create</code></p>
<p><code>bigquery.readsessions.getData</code></p>
<p><code>bigquery.tables.create</code></p>
<p><code>bigquery.tables.export</code></p>
<p><code>bigquery.tables.get</code></p>
<p><code>bigquery.tables.getData</code></p>
<p><code>bigquery.tables.update</code></p>
<p><code>bigquery.tables.updateData</code></p>
<p><code>cloudtrace.traces.list</code></p>
<p><code>iam.serviceAccounts.get</code></p>
<p><code>iam.serviceAccounts.list</code></p>
<p><code>logging.logEntries.create</code></p>
<p><code>logging.logEntries.route</code></p>
<p><code>logging.views.access</code></p>
<p><code>logging.views.get</code></p>
<p><code>monitoring. metricDescriptors. create</code></p>
<p><code>monitoring. metricDescriptors. get</code></p>
<p><code>monitoring. metricDescriptors. list</code></p>
<p><code>monitoring. monitoredResourceDescriptors.*</code></p>
<ul>
<li><code>monitoring. monitoredResourceDescriptors. get</code></li>
<li><code>monitoring. monitoredResourceDescriptors. list</code></li>
</ul>
<p><code>monitoring.timeSeries.create</code></p>
<p><code>observability.views.access</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p>
<p><code>servicemanagement. services. report</code></p>
<p><code>serviceusage.services.use</code></p>
<p><code>storage.buckets.create</code></p>
<p><code>storage.buckets.delete</code></p>
<p><code>storage.buckets.get</code></p>
<p><code>storage.buckets.list</code></p>
<p><code>storage.objects.create</code></p>
<p><code>storage.objects.delete</code></p>
<p><code>storage.objects.get</code></p>
<p><code>storage.objects.list</code></p>
<p><code>storage.objects.update</code></p></td>
</tr>
<tr class="odd">
<td>Vertex AI Extension Custom Code Service Agent
<p>( <code>roles/ aiplatform.extensionCustomCodeServiceAgent</code> )</p>
<p>Gives Vertex AI Extension that executes custom code the permissions it needs to function.</p>
<blockquote>
<strong>Warning:</strong> Do not grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote></td>
<td><p><code>logging.logEntries.create</code></p>
<p><code>logging.logEntries.route</code></p>
<p><code>monitoring.timeSeries.create</code></p>
<p><code>orgpolicy.policy.get</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p>
<p><code>storage.folders.*</code></p>
<ul>
<li><code>storage.folders.create</code></li>
<li><code>storage.folders.delete</code></li>
<li><code>storage.folders.get</code></li>
<li><code>storage.folders.list</code></li>
<li><code>storage.folders.rename</code></li>
</ul>
<p><code>storage.managedFolders.create</code></p>
<p><code>storage.managedFolders.delete</code></p>
<p><code>storage.managedFolders.get</code></p>
<p><code>storage.managedFolders.list</code></p>
<p><code>storage.managedFolders.update</code></p>
<p><code>storage.multipartUploads.*</code></p>
<ul>
<li><code>storage.multipartUploads.abort</code></li>
<li><code>storage. multipartUploads. create</code></li>
<li><code>storage.multipartUploads.list</code></li>
<li><code>storage. multipartUploads. listParts</code></li>
</ul>
<p><code>storage.objects.*</code></p>
<ul>
<li><code>storage.objects.create</code></li>
<li><code>storage.objects.createContext</code></li>
<li><code>storage.objects.delete</code></li>
<li><code>storage.objects.deleteContext</code></li>
<li><code>storage.objects.get</code></li>
<li><code>storage.objects.getIamPolicy</code></li>
<li><code>storage.objects.list</code></li>
<li><code>storage.objects.move</code></li>
<li><code>storage. objects. overrideUnlockedRetention</code></li>
<li><code>storage.objects.restore</code></li>
<li><code>storage.objects.setIamPolicy</code></li>
<li><code>storage.objects.setRetention</code></li>
<li><code>storage.objects.update</code></li>
<li><code>storage.objects.updateContext</code></li>
</ul></td>
</tr>
<tr class="even">
<td>Vertex AI Extension Service Agent
<p>( <code>roles/ aiplatform.extensionServiceAgent</code> )</p>
<p>Gives Vertex AI Extension the permissions it needs to function.</p>
<blockquote>
<strong>Warning:</strong> Do not grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote></td>
<td><p><code>aiplatform.endpoints.predict</code></p>
<p><code>aiplatform.locations.get</code></p>
<p><code>aiplatform.ragCorpora.query</code></p>
<p><code>discoveryengine. servingConfigs. search</code></p>
<p><code>iam. serviceAccounts. getAccessToken</code></p>
<p><code>iam. serviceAccounts. getOpenIdToken</code></p>
<p><code>logging.logEntries.create</code></p>
<p><code>logging.logEntries.route</code></p>
<p><code>serviceusage.services.use</code></p>
<p><code>storage.objects.get</code></p></td>
</tr>
<tr class="odd">
<td>Vertex AI Model Monitoring Service Agent
<p>( <code>roles/ aiplatform.modelMonitoringServiceAgent</code> )</p>
<p>Gives Vertex AI Model Monitoring the permissions it needs to function.</p>
<blockquote>
<strong>Warning:</strong> Do not grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote></td>
<td><p><code>aiplatform. batchPredictionJobs. create</code></p>
<p><code>aiplatform. batchPredictionJobs. get</code></p>
<p><code>aiplatform. batchPredictionJobs. list</code></p>
<p><code>aiplatform. locations. evaluateInstances</code></p>
<p><code>bigquery.datasets.create</code></p>
<p><code>bigquery.datasets.get</code></p>
<p><code>bigquery.jobs.create</code></p>
<p><code>bigquery.jobs.get</code></p>
<p><code>bigquery.tables.create</code></p>
<p><code>bigquery.tables.export</code></p>
<p><code>bigquery.tables.get</code></p>
<p><code>bigquery.tables.getData</code></p>
<p><code>bigquery.tables.update</code></p>
<p><code>bigquery.tables.updateData</code></p>
<p><code>monitoring. notificationChannels. get</code></p>
<p><code>serviceusage.services.use</code></p>
<p><code>storage.buckets.create</code></p>
<p><code>storage.buckets.delete</code></p>
<p><code>storage.buckets.get</code></p>
<p><code>storage.buckets.list</code></p>
<p><code>storage.buckets.update</code></p>
<p><code>storage.objects.create</code></p>
<p><code>storage.objects.delete</code></p>
<p><code>storage.objects.get</code></p>
<p><code>storage.objects.list</code></p>
<p><code>storage.objects.update</code></p></td>
</tr>
<tr class="even">
<td>Vertex AI Notebook Service Agent
<p>( <code>roles/ aiplatform.notebookServiceAgent</code> )</p>
<p>Vertex AI Service Agent used to run Notebook managed resources in user project with restricted permissions.</p>
<blockquote>
<strong>Warning:</strong> Do not grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote></td>
<td><p><code>logging.logEntries.create</code></p>
<p><code>logging.logEntries.route</code></p>
<p><code>monitoring. metricDescriptors. create</code></p>
<p><code>monitoring. metricDescriptors. get</code></p>
<p><code>monitoring. metricDescriptors. list</code></p>
<p><code>monitoring. monitoredResourceDescriptors.*</code></p>
<ul>
<li><code>monitoring. monitoredResourceDescriptors. get</code></li>
<li><code>monitoring. monitoredResourceDescriptors. list</code></li>
</ul>
<p><code>monitoring.timeSeries.create</code></p></td>
</tr>
<tr class="odd">
<td>Vertex AI Online Prediction Service Agent
<p>( <code>roles/ aiplatform.onlinePredictionServiceAgent</code> )</p>
<p>Gives Vertex AI Online Prediction the permissions it needs to function.</p>
<blockquote>
<strong>Warning:</strong> Do not grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote></td>
<td><p><code>gkehub.features.get</code></p>
<p><code>gkehub.features.getIamPolicy</code></p>
<p><code>gkehub.features.list</code></p>
<p><code>gkehub.fleet.get</code></p>
<p><code>gkehub.gateway.delete</code></p>
<p><code>gkehub. gateway. generateCredentials</code></p>
<p><code>gkehub.gateway.get</code></p>
<p><code>gkehub.gateway.patch</code></p>
<p><code>gkehub.gateway.post</code></p>
<p><code>gkehub.gateway.put</code></p>
<p><code>gkehub.locations.*</code></p>
<ul>
<li><code>gkehub.locations.get</code></li>
<li><code>gkehub.locations.list</code></li>
</ul>
<p><code>gkehub.memberships.get</code></p>
<p><code>gkehub. memberships. getIamPolicy</code></p>
<p><code>gkehub.memberships.list</code></p>
<p><code>serviceusage. catalogs. listMembers</code></p>
<p><code>serviceusage. consumerpolicy. analyze</code></p>
<p><code>serviceusage. consumerpolicy. get</code></p>
<p><code>serviceusage. effectivepolicy. get</code></p>
<p><code>serviceusage.groups.*</code></p>
<ul>
<li><code>serviceusage.groups.list</code></li>
<li><code>serviceusage. groups. listExpandedMembers</code></li>
<li><code>serviceusage. groups. listMembers</code></li>
</ul>
<p><code>serviceusage.services.get</code></p>
<p><code>serviceusage.services.listApis</code></p>
<p><code>serviceusage. services. listDependentServices</code></p>
<p><code>serviceusage.values.test</code></p></td>
</tr>
<tr class="even">
<td>Vertex AI RAG Data Service Agent
<p>( <code>roles/ aiplatform.ragServiceAgent</code> )</p>
<p>Vertex AI Service Agent used by Vertex RAG to access user imported data, Vertex AI, Document AI processors, and Vector Search in the project</p>
<blockquote>
<strong>Warning:</strong> Do not grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote></td>
<td><p><code>aiplatform.endpoints.get</code></p>
<p><code>aiplatform.endpoints.predict</code></p>
<p><code>aiplatform.featureViews.get</code></p>
<p><code>aiplatform.featureViews.list</code></p>
<p><code>aiplatform.featureViews.sync</code></p>
<p><code>aiplatform.featureViews.update</code></p>
<p><code>aiplatform.indexEndpoints.*</code></p>
<ul>
<li><code>aiplatform. indexEndpoints. create</code></li>
<li><code>aiplatform. indexEndpoints. delete</code></li>
<li><code>aiplatform. indexEndpoints. deploy</code></li>
<li><code>aiplatform.indexEndpoints.get</code></li>
<li><code>aiplatform.indexEndpoints.list</code></li>
<li><code>aiplatform. indexEndpoints. queryVectors</code></li>
<li><code>aiplatform. indexEndpoints. undeploy</code></li>
<li><code>aiplatform. indexEndpoints. update</code></li>
</ul>
<p><code>aiplatform.indexes.*</code></p>
<ul>
<li><code>aiplatform.indexes.create</code></li>
<li><code>aiplatform.indexes.delete</code></li>
<li><code>aiplatform.indexes.get</code></li>
<li><code>aiplatform.indexes.list</code></li>
<li><code>aiplatform.indexes.update</code></li>
</ul>
<p><code>aiplatform.models.get</code></p>
<p><code>aiplatform.ragCorpora.get</code></p>
<p><code>aiplatform.ragCorpora.list</code></p>
<p><code>aiplatform.ragCorpora.query</code></p>
<p><code>aiplatform.ragFiles.get</code></p>
<p><code>aiplatform.ragFiles.list</code></p>
<p><code>bigquery.datasets.create</code></p>
<p><code>bigquery.datasets.get</code></p>
<p><code>bigquery.jobs.create</code></p>
<p><code>bigquery.jobs.get</code></p>
<p><code>bigquery.readsessions.create</code></p>
<p><code>bigquery.readsessions.getData</code></p>
<p><code>bigquery.tables.create</code></p>
<p><code>bigquery.tables.createSnapshot</code></p>
<p><code>bigquery.tables.deleteSnapshot</code></p>
<p><code>bigquery.tables.export</code></p>
<p><code>bigquery.tables.get</code></p>
<p><code>bigquery.tables.getData</code></p>
<p><code>bigquery. tables. restoreSnapshot</code></p>
<p><code>bigquery.tables.update</code></p>
<p><code>bigquery.tables.updateData</code></p>
<p><code>documentai. processorVersions. processOnline</code></p>
<p><code>documentai.processors.get</code></p>
<p><code>documentai. processors. processOnline</code></p>
<p><code>logging.logEntries.create</code></p>
<p><code>logging.logEntries.route</code></p>
<p><code>storage.buckets.get</code></p>
<p><code>storage.buckets.list</code></p>
<p><code>storage.objects.get</code></p>
<p><code>storage.objects.list</code></p>
<p><code>vectorsearch.collections.*</code></p>
<ul>
<li><code>vectorsearch. collections. create</code></li>
<li><code>vectorsearch. collections. delete</code></li>
<li><code>vectorsearch.collections.get</code></li>
<li><code>vectorsearch.collections.list</code></li>
<li><code>vectorsearch. collections. update</code></li>
</ul>
<p><code>vectorsearch. dataObjects. create</code></p>
<p><code>vectorsearch. dataObjects. delete</code></p>
<p><code>vectorsearch.dataObjects.get</code></p>
<p><code>vectorsearch. dataObjects. import</code></p>
<p><code>vectorsearch.dataObjects.query</code></p>
<p><code>vectorsearch. dataObjects. search</code></p>
<p><code>vectorsearch. dataObjects. update</code></p>
<p><code>vectorsearch.indexes.create</code></p>
<p><code>vectorsearch.indexes.delete</code></p>
<p><code>vectorsearch.indexes.get</code></p>
<p><code>vectorsearch.indexes.list</code></p>
<p><code>vectorsearch.operations.get</code></p>
<p><code>vectorsearch.operations.list</code></p></td>
</tr>
<tr class="odd">
<td>Vertex AI Rapid Eval Service Agent
<p>( <code>roles/ aiplatform.rapidevalServiceAgent</code> )</p>
<p>Vertex AI Service Agent used by GenAI Rapid Evaluation Service to access publisher model endpoints in the user project</p>
<blockquote>
<strong>Warning:</strong> Do not grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote></td>
<td><p><code>aiplatform.endpoints.predict</code></p></td>
</tr>
<tr class="even">
<td>Vertex AI Reasoning Engine Service Agent
<p>( <code>roles/ aiplatform.reasoningEngineServiceAgent</code> )</p>
<p>Gives Vertex AI Reasoning Engine the proper permissions to function. The aiplatform.reasoningEngines.create IAM permission implies read access to the GCS objects of the consumer project through this service agent.</p>
<blockquote>
<strong>Warning:</strong> Do not grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote></td>
<td><p><code>aiplatform.endpoints.create</code></p>
<p><code>aiplatform.endpoints.delete</code></p>
<p><code>aiplatform.endpoints.deploy</code></p>
<p><code>aiplatform.endpoints.explain</code></p>
<p><code>aiplatform.endpoints.get</code></p>
<p><code>aiplatform.endpoints.list</code></p>
<p><code>aiplatform.endpoints.predict</code></p>
<p><code>aiplatform.endpoints.undeploy</code></p>
<p><code>aiplatform.endpoints.update</code></p>
<p><code>aiplatform.memories.*</code></p>
<ul>
<li><code>aiplatform.memories.create</code></li>
<li><code>aiplatform.memories.delete</code></li>
<li><code>aiplatform.memories.generate</code></li>
<li><code>aiplatform.memories.get</code></li>
<li><code>aiplatform.memories.list</code></li>
<li><code>aiplatform.memories.retrieve</code></li>
<li><code>aiplatform.memories.update</code></li>
</ul>
<p><code>aiplatform.sessionEvents.*</code></p>
<ul>
<li><code>aiplatform. sessionEvents. append</code></li>
<li><code>aiplatform.sessionEvents.list</code></li>
</ul>
<p><code>aiplatform.sessions.create</code></p>
<p><code>aiplatform.sessions.delete</code></p>
<p><code>aiplatform.sessions.get</code></p>
<p><code>aiplatform.sessions.list</code></p>
<p><code>aiplatform.sessions.update</code></p>
<p><code>cloudapiregistry.*</code></p>
<ul>
<li><code>cloudapiregistry.locations.get</code></li>
<li><code>cloudapiregistry. locations. list</code></li>
<li><code>cloudapiregistry. mcpServers. get</code></li>
<li><code>cloudapiregistry. mcpServers. list</code></li>
<li><code>cloudapiregistry.mcpTools.get</code></li>
<li><code>cloudapiregistry.mcpTools.list</code></li>
</ul>
<p><code>cloudtrace.traces.patch</code></p>
<p><code>developerconnect. connections. get</code></p>
<p><code>developerconnect. gitRepositoryLinks. fetchReadToken</code></p>
<p><code>developerconnect. gitRepositoryLinks. get</code></p>
<p><code>logging.logEntries.create</code></p>
<p><code>logging.logEntries.route</code></p>
<p><code>modelarmor.callouts.invoke</code></p>
<p><code>modelarmor.locations.*</code></p>
<ul>
<li><code>modelarmor.locations.get</code></li>
<li><code>modelarmor.locations.list</code></li>
</ul>
<p><code>modelarmor. templates. useToSanitizeInput</code></p>
<p><code>modelarmor. templates. useToSanitizeModelResponse</code></p>
<p><code>modelarmor. templates. useToSanitizeOutput</code></p>
<p><code>modelarmor. templates. useToSanitizeUserPrompt</code></p>
<p><code>monitoring. metricDescriptors. create</code></p>
<p><code>monitoring. metricDescriptors. get</code></p>
<p><code>monitoring. metricDescriptors. list</code></p>
<p><code>monitoring. monitoredResourceDescriptors.*</code></p>
<ul>
<li><code>monitoring. monitoredResourceDescriptors. get</code></li>
<li><code>monitoring. monitoredResourceDescriptors. list</code></li>
</ul>
<p><code>monitoring.timeSeries.create</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p>
<p><code>serviceusage.services.use</code></p>
<p><code>storage.buckets.get</code></p>
<p><code>storage.buckets.list</code></p>
<p><code>storage.objects.get</code></p>
<p><code>storage.objects.list</code></p>
<p><code>telemetry.traces.write</code></p></td>
</tr>
<tr class="odd">
<td>Vertex AI Service Agent
<p>( <code>roles/ aiplatform.serviceAgent</code> )</p>
<p>Gives Vertex AI the permissions it needs to function.</p>
<blockquote>
<strong>Warning:</strong> Do not grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote></td>
<td><p><code>agentregistry.agents.get</code></p>
<p><code>agentregistry.agents.list</code></p>
<p><code>agentregistry. aiApplications. get</code></p>
<p><code>agentregistry. aiApplications. list</code></p>
<p><code>agentregistry. bindings. fetchAvailable</code></p>
<p><code>agentregistry.bindings.get</code></p>
<p><code>agentregistry.bindings.list</code></p>
<p><code>agentregistry.endpoints.*</code></p>
<ul>
<li><code>agentregistry.endpoints.get</code></li>
<li><code>agentregistry.endpoints.list</code></li>
</ul>
<p><code>agentregistry.mcpServers.get</code></p>
<p><code>agentregistry.mcpServers.list</code></p>
<p><code>agentregistry.operations.*</code></p>
<ul>
<li><code>agentregistry. operations. cancel</code></li>
<li><code>agentregistry. operations. delete</code></li>
<li><code>agentregistry.operations.get</code></li>
<li><code>agentregistry.operations.list</code></li>
</ul>
<p><code>agentregistry.services.create</code></p>
<p><code>agentregistry.services.delete</code></p>
<p><code>agentregistry.services.get</code></p>
<p><code>agentregistry.services.update</code></p>
<p><code>agentregistry.skills.create</code></p>
<p><code>agentregistry.skills.delete</code></p>
<p><code>agentregistry.skills.get</code></p>
<p><code>agentregistry.skills.list</code></p>
<p><code>aiplatform. agentAnomalyDetectionScopes.*</code></p>
<ul>
<li><code>aiplatform. agentAnomalyDetectionScopes. create</code></li>
<li><code>aiplatform. agentAnomalyDetectionScopes. delete</code></li>
<li><code>aiplatform. agentAnomalyDetectionScopes. get</code></li>
<li><code>aiplatform. agentAnomalyDetectionScopes. list</code></li>
</ul>
<p><code>aiplatform.agentExamples.*</code></p>
<ul>
<li><code>aiplatform. agentExamples. create</code></li>
<li><code>aiplatform. agentExamples. delete</code></li>
<li><code>aiplatform.agentExamples.get</code></li>
<li><code>aiplatform.agentExamples.list</code></li>
<li><code>aiplatform. agentExamples. update</code></li>
</ul>
<p><code>aiplatform.agents.create</code></p>
<p><code>aiplatform.agents.search</code></p>
<p><code>aiplatform. analyzedInvocations.*</code></p>
<ul>
<li><code>aiplatform. analyzedInvocations. get</code></li>
<li><code>aiplatform. analyzedInvocations. list</code></li>
</ul>
<p><code>aiplatform.analyzedSessions.*</code></p>
<ul>
<li><code>aiplatform. analyzedSessions. aggregate</code></li>
<li><code>aiplatform. analyzedSessions. get</code></li>
<li><code>aiplatform. analyzedSessions. list</code></li>
</ul>
<p><code>aiplatform.annotationSpecs.*</code></p>
<ul>
<li><code>aiplatform. annotationSpecs. create</code></li>
<li><code>aiplatform. annotationSpecs. delete</code></li>
<li><code>aiplatform.annotationSpecs.get</code></li>
<li><code>aiplatform. annotationSpecs. list</code></li>
<li><code>aiplatform. annotationSpecs. update</code></li>
</ul>
<p><code>aiplatform.annotations.*</code></p>
<ul>
<li><code>aiplatform.annotations.create</code></li>
<li><code>aiplatform.annotations.delete</code></li>
<li><code>aiplatform.annotations.get</code></li>
<li><code>aiplatform.annotations.list</code></li>
<li><code>aiplatform.annotations.update</code></li>
</ul>
<p><code>aiplatform.apps.*</code></p>
<ul>
<li><code>aiplatform.apps.create</code></li>
<li><code>aiplatform.apps.delete</code></li>
<li><code>aiplatform.apps.get</code></li>
<li><code>aiplatform.apps.list</code></li>
<li><code>aiplatform.apps.update</code></li>
</ul>
<p><code>aiplatform.artifacts.*</code></p>
<ul>
<li><code>aiplatform.artifacts.create</code></li>
<li><code>aiplatform.artifacts.delete</code></li>
<li><code>aiplatform.artifacts.get</code></li>
<li><code>aiplatform.artifacts.list</code></li>
<li><code>aiplatform.artifacts.update</code></li>
</ul>
<p><code>aiplatform.backtests.*</code></p>
<ul>
<li><code>aiplatform.backtests.create</code></li>
<li><code>aiplatform.backtests.get</code></li>
<li><code>aiplatform.backtests.list</code></li>
</ul>
<p><code>aiplatform. batchPredictionJobs.*</code></p>
<ul>
<li><code>aiplatform. batchPredictionJobs. cancel</code></li>
<li><code>aiplatform. batchPredictionJobs. create</code></li>
<li><code>aiplatform. batchPredictionJobs. delete</code></li>
<li><code>aiplatform. batchPredictionJobs. get</code></li>
<li><code>aiplatform. batchPredictionJobs. list</code></li>
</ul>
<p><code>aiplatform.cacheConfigs.get</code></p>
<p><code>aiplatform.cachedContents.*</code></p>
<ul>
<li><code>aiplatform. cachedContents. create</code></li>
<li><code>aiplatform. cachedContents. delete</code></li>
<li><code>aiplatform.cachedContents.get</code></li>
<li><code>aiplatform.cachedContents.list</code></li>
<li><code>aiplatform. cachedContents. update</code></li>
</ul>
<p><code>aiplatform.claudeFiles.*</code></p>
<ul>
<li><code>aiplatform.claudeFiles.create</code></li>
<li><code>aiplatform.claudeFiles.delete</code></li>
<li><code>aiplatform. claudeFiles. download</code></li>
<li><code>aiplatform.claudeFiles.get</code></li>
<li><code>aiplatform.claudeFiles.list</code></li>
</ul>
<p><code>aiplatform.consents.get</code></p>
<p><code>aiplatform.contexts.*</code></p>
<ul>
<li><code>aiplatform. contexts. addContextArtifactsAndExecutions</code></li>
<li><code>aiplatform. contexts. addContextChildren</code></li>
<li><code>aiplatform.contexts.create</code></li>
<li><code>aiplatform.contexts.delete</code></li>
<li><code>aiplatform.contexts.get</code></li>
<li><code>aiplatform.contexts.list</code></li>
<li><code>aiplatform. contexts. queryContextLineageSubgraph</code></li>
<li><code>aiplatform.contexts.update</code></li>
</ul>
<p><code>aiplatform.customJobs.*</code></p>
<ul>
<li><code>aiplatform.customJobs.cancel</code></li>
<li><code>aiplatform.customJobs.create</code></li>
<li><code>aiplatform.customJobs.delete</code></li>
<li><code>aiplatform.customJobs.get</code></li>
<li><code>aiplatform.customJobs.list</code></li>
</ul>
<p><code>aiplatform.dataItems.*</code></p>
<ul>
<li><code>aiplatform.dataItems.create</code></li>
<li><code>aiplatform.dataItems.delete</code></li>
<li><code>aiplatform.dataItems.get</code></li>
<li><code>aiplatform.dataItems.list</code></li>
<li><code>aiplatform.dataItems.update</code></li>
</ul>
<p><code>aiplatform.dataLabelingJobs.*</code></p>
<ul>
<li><code>aiplatform. dataLabelingJobs. cancel</code></li>
<li><code>aiplatform. dataLabelingJobs. create</code></li>
<li><code>aiplatform. dataLabelingJobs. delete</code></li>
<li><code>aiplatform. dataLabelingJobs. get</code></li>
<li><code>aiplatform. dataLabelingJobs. list</code></li>
</ul>
<p><code>aiplatform.datasetVersions.*</code></p>
<ul>
<li><code>aiplatform. datasetVersions. create</code></li>
<li><code>aiplatform. datasetVersions. delete</code></li>
<li><code>aiplatform.datasetVersions.get</code></li>
<li><code>aiplatform. datasetVersions. list</code></li>
<li><code>aiplatform. datasetVersions. restore</code></li>
</ul>
<p><code>aiplatform.datasets.*</code></p>
<ul>
<li><code>aiplatform.datasets.create</code></li>
<li><code>aiplatform.datasets.delete</code></li>
<li><code>aiplatform.datasets.export</code></li>
<li><code>aiplatform.datasets.get</code></li>
<li><code>aiplatform.datasets.import</code></li>
<li><code>aiplatform.datasets.list</code></li>
<li><code>aiplatform.datasets.update</code></li>
</ul>
<p><code>aiplatform. deploymentResourcePools.*</code></p>
<ul>
<li><code>aiplatform. deploymentResourcePools. create</code></li>
<li><code>aiplatform. deploymentResourcePools. delete</code></li>
<li><code>aiplatform. deploymentResourcePools. get</code></li>
<li><code>aiplatform. deploymentResourcePools. list</code></li>
<li><code>aiplatform. deploymentResourcePools. queryDeployedModels</code></li>
<li><code>aiplatform. deploymentResourcePools. update</code></li>
</ul>
<p><code>aiplatform.detectors.*</code></p>
<ul>
<li><code>aiplatform.detectors.create</code></li>
<li><code>aiplatform.detectors.delete</code></li>
<li><code>aiplatform.detectors.disable</code></li>
<li><code>aiplatform.detectors.enable</code></li>
<li><code>aiplatform.detectors.get</code></li>
<li><code>aiplatform.detectors.list</code></li>
<li><code>aiplatform.detectors.update</code></li>
</ul>
<p><code>aiplatform. edgeDeploymentJobs.*</code></p>
<ul>
<li><code>aiplatform. edgeDeploymentJobs. create</code></li>
<li><code>aiplatform. edgeDeploymentJobs. delete</code></li>
<li><code>aiplatform. edgeDeploymentJobs. get</code></li>
<li><code>aiplatform. edgeDeploymentJobs. list</code></li>
</ul>
<p><code>aiplatform. edgeDeviceDebugInfo. get</code></p>
<p><code>aiplatform.edgeDevices.*</code></p>
<ul>
<li><code>aiplatform.edgeDevices.create</code></li>
<li><code>aiplatform.edgeDevices.delete</code></li>
<li><code>aiplatform.edgeDevices.get</code></li>
<li><code>aiplatform.edgeDevices.list</code></li>
<li><code>aiplatform.edgeDevices.update</code></li>
</ul>
<p><code>aiplatform.endpoints.create</code></p>
<p><code>aiplatform.endpoints.delete</code></p>
<p><code>aiplatform.endpoints.deploy</code></p>
<p><code>aiplatform.endpoints.explain</code></p>
<p><code>aiplatform. endpoints. fetchPublisherModelConfig</code></p>
<p><code>aiplatform.endpoints.get</code></p>
<p><code>aiplatform. endpoints. getIamPolicy</code></p>
<p><code>aiplatform.endpoints.list</code></p>
<p><code>aiplatform.endpoints.predict</code></p>
<p><code>aiplatform. endpoints. setPublisherModelConfig</code></p>
<p><code>aiplatform.endpoints.undeploy</code></p>
<p><code>aiplatform.endpoints.update</code></p>
<p><code>aiplatform.entityTypes.create</code></p>
<p><code>aiplatform.entityTypes.delete</code></p>
<p><code>aiplatform. entityTypes. deleteFeatureValues</code></p>
<p><code>aiplatform. entityTypes. exportFeatureValues</code></p>
<p><code>aiplatform.entityTypes.get</code></p>
<p><code>aiplatform. entityTypes. getIamPolicy</code></p>
<p><code>aiplatform. entityTypes. importFeatureValues</code></p>
<p><code>aiplatform.entityTypes.list</code></p>
<p><code>aiplatform. entityTypes. readFeatureValues</code></p>
<p><code>aiplatform. entityTypes. streamingReadFeatureValues</code></p>
<p><code>aiplatform.entityTypes.update</code></p>
<p><code>aiplatform. entityTypes. writeFeatureValues</code></p>
<p><code>aiplatform. evaluationExperiments.*</code></p>
<ul>
<li><code>aiplatform. evaluationExperiments. create</code></li>
<li><code>aiplatform. evaluationExperiments. delete</code></li>
<li><code>aiplatform. evaluationExperiments. get</code></li>
<li><code>aiplatform. evaluationExperiments. list</code></li>
<li><code>aiplatform. evaluationExperiments. update</code></li>
</ul>
<p><code>aiplatform. evaluationItemRevisions. get</code></p>
<p><code>aiplatform.evaluationItems.*</code></p>
<ul>
<li><code>aiplatform. evaluationItems. create</code></li>
<li><code>aiplatform. evaluationItems. delete</code></li>
<li><code>aiplatform.evaluationItems.get</code></li>
<li><code>aiplatform. evaluationItems. list</code></li>
<li><code>aiplatform. evaluationItems. update</code></li>
</ul>
<p><code>aiplatform.evaluationMetrics.*</code></p>
<ul>
<li><code>aiplatform. evaluationMetrics. create</code></li>
<li><code>aiplatform. evaluationMetrics. delete</code></li>
<li><code>aiplatform. evaluationMetrics. get</code></li>
<li><code>aiplatform. evaluationMetrics. list</code></li>
</ul>
<p><code>aiplatform.evaluationRuns.*</code></p>
<ul>
<li><code>aiplatform. evaluationRuns. cancel</code></li>
<li><code>aiplatform. evaluationRuns. create</code></li>
<li><code>aiplatform. evaluationRuns. delete</code></li>
<li><code>aiplatform. evaluationRuns. execute</code></li>
<li><code>aiplatform.evaluationRuns.get</code></li>
<li><code>aiplatform.evaluationRuns.list</code></li>
<li><code>aiplatform. evaluationRuns. update</code></li>
</ul>
<p><code>aiplatform. evaluationSetRevisions.*</code></p>
<ul>
<li><code>aiplatform. evaluationSetRevisions. delete</code></li>
<li><code>aiplatform. evaluationSetRevisions. get</code></li>
</ul>
<p><code>aiplatform.evaluationSets.*</code></p>
<ul>
<li><code>aiplatform. evaluationSets. create</code></li>
<li><code>aiplatform. evaluationSets. delete</code></li>
<li><code>aiplatform.evaluationSets.get</code></li>
<li><code>aiplatform. evaluationSets. import</code></li>
<li><code>aiplatform.evaluationSets.list</code></li>
<li><code>aiplatform. evaluationSets. update</code></li>
</ul>
<p><code>aiplatform.exampleStores.*</code></p>
<ul>
<li><code>aiplatform. exampleStores. create</code></li>
<li><code>aiplatform. exampleStores. delete</code></li>
<li><code>aiplatform.exampleStores.get</code></li>
<li><code>aiplatform.exampleStores.list</code></li>
<li><code>aiplatform. exampleStores. readExample</code></li>
<li><code>aiplatform. exampleStores. update</code></li>
<li><code>aiplatform. exampleStores. writeExample</code></li>
</ul>
<p><code>aiplatform.executions.*</code></p>
<ul>
<li><code>aiplatform. executions. addExecutionEvents</code></li>
<li><code>aiplatform.executions.create</code></li>
<li><code>aiplatform.executions.delete</code></li>
<li><code>aiplatform.executions.get</code></li>
<li><code>aiplatform.executions.list</code></li>
<li><code>aiplatform. executions. queryExecutionInputsAndOutputs</code></li>
<li><code>aiplatform.executions.update</code></li>
</ul>
<p><code>aiplatform.extensions.*</code></p>
<ul>
<li><code>aiplatform.extensions.delete</code></li>
<li><code>aiplatform.extensions.execute</code></li>
<li><code>aiplatform.extensions.get</code></li>
<li><code>aiplatform.extensions.import</code></li>
<li><code>aiplatform.extensions.list</code></li>
<li><code>aiplatform.extensions.update</code></li>
</ul>
<p><code>aiplatform. featureGroups. create</code></p>
<p><code>aiplatform. featureGroups. delete</code></p>
<p><code>aiplatform.featureGroups.get</code></p>
<p><code>aiplatform. featureGroups. getIamPolicy</code></p>
<p><code>aiplatform.featureGroups.list</code></p>
<p><code>aiplatform. featureGroups. update</code></p>
<p><code>aiplatform. featureMonitorJobs.*</code></p>
<ul>
<li><code>aiplatform. featureMonitorJobs. create</code></li>
<li><code>aiplatform. featureMonitorJobs. get</code></li>
<li><code>aiplatform. featureMonitorJobs. list</code></li>
</ul>
<p><code>aiplatform.featureMonitors.*</code></p>
<ul>
<li><code>aiplatform. featureMonitors. create</code></li>
<li><code>aiplatform. featureMonitors. delete</code></li>
<li><code>aiplatform.featureMonitors.get</code></li>
<li><code>aiplatform. featureMonitors. list</code></li>
<li><code>aiplatform. featureMonitors. update</code></li>
</ul>
<p><code>aiplatform. featureOnlineStores. create</code></p>
<p><code>aiplatform. featureOnlineStores. delete</code></p>
<p><code>aiplatform. featureOnlineStores. get</code></p>
<p><code>aiplatform. featureOnlineStores. getIamPolicy</code></p>
<p><code>aiplatform. featureOnlineStores. list</code></p>
<p><code>aiplatform. featureOnlineStores. update</code></p>
<p><code>aiplatform.featureViewSyncs.*</code></p>
<ul>
<li><code>aiplatform. featureViewSyncs. get</code></li>
<li><code>aiplatform. featureViewSyncs. list</code></li>
</ul>
<p><code>aiplatform.featureViews.create</code></p>
<p><code>aiplatform.featureViews.delete</code></p>
<p><code>aiplatform. featureViews. directWrite</code></p>
<p><code>aiplatform. featureViews. fetchFeatureValues</code></p>
<p><code>aiplatform.featureViews.get</code></p>
<p><code>aiplatform. featureViews. getIamPolicy</code></p>
<p><code>aiplatform.featureViews.list</code></p>
<p><code>aiplatform. featureViews. searchNearestEntities</code></p>
<p><code>aiplatform.featureViews.sync</code></p>
<p><code>aiplatform.featureViews.update</code></p>
<p><code>aiplatform.features.*</code></p>
<ul>
<li><code>aiplatform.features.create</code></li>
<li><code>aiplatform.features.delete</code></li>
<li><code>aiplatform.features.get</code></li>
<li><code>aiplatform.features.list</code></li>
<li><code>aiplatform.features.update</code></li>
</ul>
<p><code>aiplatform. featurestores. batchReadFeatureValues</code></p>
<p><code>aiplatform. featurestores. create</code></p>
<p><code>aiplatform. featurestores. delete</code></p>
<p><code>aiplatform. featurestores. exportFeatures</code></p>
<p><code>aiplatform.featurestores.get</code></p>
<p><code>aiplatform. featurestores. getIamPolicy</code></p>
<p><code>aiplatform. featurestores. importFeatures</code></p>
<p><code>aiplatform.featurestores.list</code></p>
<p><code>aiplatform. featurestores. readFeatures</code></p>
<p><code>aiplatform. featurestores. update</code></p>
<p><code>aiplatform. featurestores. writeFeatures</code></p>
<p><code>aiplatform.humanInTheLoops.*</code></p>
<ul>
<li><code>aiplatform. humanInTheLoops. cancel</code></li>
<li><code>aiplatform. humanInTheLoops. create</code></li>
<li><code>aiplatform. humanInTheLoops. delete</code></li>
<li><code>aiplatform.humanInTheLoops.get</code></li>
<li><code>aiplatform. humanInTheLoops. list</code></li>
<li><code>aiplatform. humanInTheLoops. queryAnnotationStats</code></li>
<li><code>aiplatform. humanInTheLoops. send</code></li>
<li><code>aiplatform. humanInTheLoops. update</code></li>
</ul>
<p><code>aiplatform. hyperparameterTuningJobs.*</code></p>
<ul>
<li><code>aiplatform. hyperparameterTuningJobs. cancel</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. create</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. delete</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. get</code></li>
<li><code>aiplatform. hyperparameterTuningJobs. list</code></li>
</ul>
<p><code>aiplatform.indexEndpoints.*</code></p>
<ul>
<li><code>aiplatform. indexEndpoints. create</code></li>
<li><code>aiplatform. indexEndpoints. delete</code></li>
<li><code>aiplatform. indexEndpoints. deploy</code></li>
<li><code>aiplatform.indexEndpoints.get</code></li>
<li><code>aiplatform.indexEndpoints.list</code></li>
<li><code>aiplatform. indexEndpoints. queryVectors</code></li>
<li><code>aiplatform. indexEndpoints. undeploy</code></li>
<li><code>aiplatform. indexEndpoints. update</code></li>
</ul>
<p><code>aiplatform.indexes.*</code></p>
<ul>
<li><code>aiplatform.indexes.create</code></li>
<li><code>aiplatform.indexes.delete</code></li>
<li><code>aiplatform.indexes.get</code></li>
<li><code>aiplatform.indexes.list</code></li>
<li><code>aiplatform.indexes.update</code></li>
</ul>
<p><code>aiplatform.interactions.*</code></p>
<ul>
<li><code>aiplatform.interactions.cancel</code></li>
<li><code>aiplatform.interactions.create</code></li>
<li><code>aiplatform.interactions.delete</code></li>
<li><code>aiplatform.interactions.get</code></li>
<li><code>aiplatform.interactions.list</code></li>
</ul>
<p><code>aiplatform.locations.*</code></p>
<ul>
<li><code>aiplatform. locations. evaluateInstances</code></li>
<li><code>aiplatform.locations.get</code></li>
<li><code>aiplatform.locations.list</code></li>
</ul>
<p><code>aiplatform.memories.*</code></p>
<ul>
<li><code>aiplatform.memories.create</code></li>
<li><code>aiplatform.memories.delete</code></li>
<li><code>aiplatform.memories.generate</code></li>
<li><code>aiplatform.memories.get</code></li>
<li><code>aiplatform.memories.list</code></li>
<li><code>aiplatform.memories.retrieve</code></li>
<li><code>aiplatform.memories.update</code></li>
</ul>
<p><code>aiplatform.memoryBanks.*</code></p>
<ul>
<li><code>aiplatform.memoryBanks.create</code></li>
<li><code>aiplatform.memoryBanks.delete</code></li>
<li><code>aiplatform.memoryBanks.get</code></li>
<li><code>aiplatform.memoryBanks.list</code></li>
<li><code>aiplatform.memoryBanks.update</code></li>
</ul>
<p><code>aiplatform.memoryRevisions.*</code></p>
<ul>
<li><code>aiplatform.memoryRevisions.get</code></li>
<li><code>aiplatform. memoryRevisions. list</code></li>
<li><code>aiplatform. memoryRevisions. rollback</code></li>
</ul>
<p><code>aiplatform.metadataSchemas.*</code></p>
<ul>
<li><code>aiplatform. metadataSchemas. create</code></li>
<li><code>aiplatform. metadataSchemas. delete</code></li>
<li><code>aiplatform.metadataSchemas.get</code></li>
<li><code>aiplatform. metadataSchemas. list</code></li>
</ul>
<p><code>aiplatform.metadataStores.*</code></p>
<ul>
<li><code>aiplatform. metadataStores. create</code></li>
<li><code>aiplatform. metadataStores. delete</code></li>
<li><code>aiplatform.metadataStores.get</code></li>
<li><code>aiplatform.metadataStores.list</code></li>
</ul>
<p><code>aiplatform. migratableResources. search</code></p>
<p><code>aiplatform. modelDeploymentMonitoringJobs.*</code></p>
<ul>
<li><code>aiplatform. modelDeploymentMonitoringJobs. create</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. delete</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. get</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. list</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. pause</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. resume</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. searchStatsAnomalies</code></li>
<li><code>aiplatform. modelDeploymentMonitoringJobs. update</code></li>
</ul>
<p><code>aiplatform. modelEvaluationSlices.*</code></p>
<ul>
<li><code>aiplatform. modelEvaluationSlices. get</code></li>
<li><code>aiplatform. modelEvaluationSlices. import</code></li>
<li><code>aiplatform. modelEvaluationSlices. list</code></li>
</ul>
<p><code>aiplatform.modelEvaluations.*</code></p>
<ul>
<li><code>aiplatform. modelEvaluations. exportEvaluatedDataItems</code></li>
<li><code>aiplatform. modelEvaluations. get</code></li>
<li><code>aiplatform. modelEvaluations. import</code></li>
<li><code>aiplatform. modelEvaluations. list</code></li>
</ul>
<p><code>aiplatform. modelMonitoringJobs.*</code></p>
<ul>
<li><code>aiplatform. modelMonitoringJobs. create</code></li>
<li><code>aiplatform. modelMonitoringJobs. delete</code></li>
<li><code>aiplatform. modelMonitoringJobs. get</code></li>
<li><code>aiplatform. modelMonitoringJobs. list</code></li>
</ul>
<p><code>aiplatform.modelMonitors.*</code></p>
<ul>
<li><code>aiplatform. modelMonitors. create</code></li>
<li><code>aiplatform. modelMonitors. delete</code></li>
<li><code>aiplatform.modelMonitors.get</code></li>
<li><code>aiplatform.modelMonitors.list</code></li>
<li><code>aiplatform. modelMonitors. searchModelMonitoringAlerts</code></li>
<li><code>aiplatform. modelMonitors. searchModelMonitoringStats</code></li>
<li><code>aiplatform. modelMonitors. update</code></li>
</ul>
<p><code>aiplatform.models.*</code></p>
<ul>
<li><code>aiplatform.models.delete</code></li>
<li><code>aiplatform.models.export</code></li>
<li><code>aiplatform.models.get</code></li>
<li><code>aiplatform.models.list</code></li>
<li><code>aiplatform.models.update</code></li>
<li><code>aiplatform.models.upload</code></li>
</ul>
<p><code>aiplatform. monitoredAgents. disable</code></p>
<p><code>aiplatform. monitoredAgents. enable</code></p>
<p><code>aiplatform.monitoredAgents.get</code></p>
<p><code>aiplatform. monitoredAgents. list</code></p>
<p><code>aiplatform.nasJobs.*</code></p>
<ul>
<li><code>aiplatform.nasJobs.cancel</code></li>
<li><code>aiplatform.nasJobs.create</code></li>
<li><code>aiplatform.nasJobs.delete</code></li>
<li><code>aiplatform.nasJobs.get</code></li>
<li><code>aiplatform.nasJobs.list</code></li>
</ul>
<p><code>aiplatform.nasTrialDetails.*</code></p>
<ul>
<li><code>aiplatform.nasTrialDetails.get</code></li>
<li><code>aiplatform. nasTrialDetails. list</code></li>
</ul>
<p><code>aiplatform. notebookExecutionJobs.*</code></p>
<ul>
<li><code>aiplatform. notebookExecutionJobs. create</code></li>
<li><code>aiplatform. notebookExecutionJobs. delete</code></li>
<li><code>aiplatform. notebookExecutionJobs. get</code></li>
<li><code>aiplatform. notebookExecutionJobs. list</code></li>
</ul>
<p><code>aiplatform. notebookRuntimeTemplates. apply</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. create</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. delete</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. get</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. getIamPolicy</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. list</code></p>
<p><code>aiplatform. notebookRuntimeTemplates. update</code></p>
<p><code>aiplatform.notebookRuntimes.*</code></p>
<ul>
<li><code>aiplatform. notebookRuntimes. assign</code></li>
<li><code>aiplatform. notebookRuntimes. delete</code></li>
<li><code>aiplatform. notebookRuntimes. get</code></li>
<li><code>aiplatform. notebookRuntimes. list</code></li>
<li><code>aiplatform. notebookRuntimes. start</code></li>
<li><code>aiplatform. notebookRuntimes. update</code></li>
<li><code>aiplatform. notebookRuntimes. upgrade</code></li>
</ul>
<p><code>aiplatform.onlineEvaluators.*</code></p>
<ul>
<li><code>aiplatform. onlineEvaluators. create</code></li>
<li><code>aiplatform. onlineEvaluators. delete</code></li>
<li><code>aiplatform. onlineEvaluators. get</code></li>
<li><code>aiplatform. onlineEvaluators. list</code></li>
<li><code>aiplatform. onlineEvaluators. update</code></li>
</ul>
<p><code>aiplatform.operations.list</code></p>
<p><code>aiplatform. persistentResources. get</code></p>
<p><code>aiplatform. persistentResources. list</code></p>
<p><code>aiplatform.pipelineJobs.*</code></p>
<ul>
<li><code>aiplatform.pipelineJobs.cancel</code></li>
<li><code>aiplatform.pipelineJobs.create</code></li>
<li><code>aiplatform.pipelineJobs.delete</code></li>
<li><code>aiplatform.pipelineJobs.get</code></li>
<li><code>aiplatform.pipelineJobs.list</code></li>
</ul>
<p><code>aiplatform. provisionedThroughputRevisions.*</code></p>
<ul>
<li><code>aiplatform. provisionedThroughputRevisions. get</code></li>
<li><code>aiplatform. provisionedThroughputRevisions. list</code></li>
</ul>
<p><code>aiplatform. provisionedThroughputs. get</code></p>
<p><code>aiplatform. provisionedThroughputs. list</code></p>
<p><code>aiplatform.ragCorpora.*</code></p>
<ul>
<li><code>aiplatform.ragCorpora.create</code></li>
<li><code>aiplatform.ragCorpora.delete</code></li>
<li><code>aiplatform.ragCorpora.get</code></li>
<li><code>aiplatform.ragCorpora.list</code></li>
<li><code>aiplatform.ragCorpora.query</code></li>
<li><code>aiplatform.ragCorpora.update</code></li>
</ul>
<p><code>aiplatform. ragEngineConfigs. get</code></p>
<p><code>aiplatform.ragFiles.*</code></p>
<ul>
<li><code>aiplatform.ragFiles.delete</code></li>
<li><code>aiplatform.ragFiles.get</code></li>
<li><code>aiplatform.ragFiles.import</code></li>
<li><code>aiplatform.ragFiles.list</code></li>
<li><code>aiplatform.ragFiles.upload</code></li>
</ul>
<p><code>aiplatform. reasoningEngineRuntimeRevisions.*</code></p>
<ul>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. delete</code></li>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. get</code></li>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. list</code></li>
<li><code>aiplatform. reasoningEngineRuntimeRevisions. query</code></li>
</ul>
<p><code>aiplatform. reasoningEngines. create</code></p>
<p><code>aiplatform. reasoningEngines. delete</code></p>
<p><code>aiplatform. reasoningEngines. get</code></p>
<p><code>aiplatform. reasoningEngines. list</code></p>
<p><code>aiplatform. reasoningEngines. query</code></p>
<p><code>aiplatform. reasoningEngines. update</code></p>
<p><code>aiplatform.responses.*</code></p>
<ul>
<li><code>aiplatform.responses.delete</code></li>
<li><code>aiplatform.responses.get</code></li>
</ul>
<p><code>aiplatform. sandboxEnvironments.*</code></p>
<ul>
<li><code>aiplatform. sandboxEnvironments. create</code></li>
<li><code>aiplatform. sandboxEnvironments. delete</code></li>
<li><code>aiplatform. sandboxEnvironments. execute</code></li>
<li><code>aiplatform. sandboxEnvironments. get</code></li>
<li><code>aiplatform. sandboxEnvironments. list</code></li>
</ul>
<p><code>aiplatform.schedules.*</code></p>
<ul>
<li><code>aiplatform.schedules.create</code></li>
<li><code>aiplatform.schedules.delete</code></li>
<li><code>aiplatform.schedules.get</code></li>
<li><code>aiplatform.schedules.list</code></li>
<li><code>aiplatform.schedules.update</code></li>
</ul>
<p><code>aiplatform. semanticGovernancePolicies.*</code></p>
<ul>
<li><code>aiplatform. semanticGovernancePolicies. create</code></li>
<li><code>aiplatform. semanticGovernancePolicies. delete</code></li>
<li><code>aiplatform. semanticGovernancePolicies. get</code></li>
<li><code>aiplatform. semanticGovernancePolicies. list</code></li>
<li><code>aiplatform. semanticGovernancePolicies. update</code></li>
</ul>
<p><code>aiplatform. semanticGovernancePolicyEngine.*</code></p>
<ul>
<li><code>aiplatform. semanticGovernancePolicyEngine. get</code></li>
<li><code>aiplatform. semanticGovernancePolicyEngine. update</code></li>
</ul>
<p><code>aiplatform.sessionEvents.*</code></p>
<ul>
<li><code>aiplatform. sessionEvents. append</code></li>
<li><code>aiplatform.sessionEvents.list</code></li>
</ul>
<p><code>aiplatform.sessions.*</code></p>
<ul>
<li><code>aiplatform.sessions.create</code></li>
<li><code>aiplatform.sessions.delete</code></li>
<li><code>aiplatform.sessions.get</code></li>
<li><code>aiplatform.sessions.list</code></li>
<li><code>aiplatform.sessions.run</code></li>
<li><code>aiplatform.sessions.update</code></li>
</ul>
<p><code>aiplatform.specialistPools.*</code></p>
<ul>
<li><code>aiplatform. specialistPools. create</code></li>
<li><code>aiplatform. specialistPools. delete</code></li>
<li><code>aiplatform.specialistPools.get</code></li>
<li><code>aiplatform. specialistPools. list</code></li>
<li><code>aiplatform. specialistPools. update</code></li>
</ul>
<p><code>aiplatform.studies.*</code></p>
<ul>
<li><code>aiplatform.studies.create</code></li>
<li><code>aiplatform.studies.delete</code></li>
<li><code>aiplatform.studies.get</code></li>
<li><code>aiplatform.studies.list</code></li>
<li><code>aiplatform.studies.update</code></li>
</ul>
<p><code>aiplatform. tensorboardExperiments.*</code></p>
<ul>
<li><code>aiplatform. tensorboardExperiments. create</code></li>
<li><code>aiplatform. tensorboardExperiments. delete</code></li>
<li><code>aiplatform. tensorboardExperiments. get</code></li>
<li><code>aiplatform. tensorboardExperiments. list</code></li>
<li><code>aiplatform. tensorboardExperiments. update</code></li>
<li><code>aiplatform. tensorboardExperiments. write</code></li>
</ul>
<p><code>aiplatform.tensorboardRuns.*</code></p>
<ul>
<li><code>aiplatform. tensorboardRuns. batchCreate</code></li>
<li><code>aiplatform. tensorboardRuns. create</code></li>
<li><code>aiplatform. tensorboardRuns. delete</code></li>
<li><code>aiplatform.tensorboardRuns.get</code></li>
<li><code>aiplatform. tensorboardRuns. list</code></li>
<li><code>aiplatform. tensorboardRuns. update</code></li>
<li><code>aiplatform. tensorboardRuns. write</code></li>
</ul>
<p><code>aiplatform. tensorboardTimeSeries.*</code></p>
<ul>
<li><code>aiplatform. tensorboardTimeSeries. batchCreate</code></li>
<li><code>aiplatform. tensorboardTimeSeries. batchRead</code></li>
<li><code>aiplatform. tensorboardTimeSeries. create</code></li>
<li><code>aiplatform. tensorboardTimeSeries. delete</code></li>
<li><code>aiplatform. tensorboardTimeSeries. get</code></li>
<li><code>aiplatform. tensorboardTimeSeries. list</code></li>
<li><code>aiplatform. tensorboardTimeSeries. read</code></li>
<li><code>aiplatform. tensorboardTimeSeries. update</code></li>
</ul>
<p><code>aiplatform.tensorboards.create</code></p>
<p><code>aiplatform.tensorboards.delete</code></p>
<p><code>aiplatform.tensorboards.get</code></p>
<p><code>aiplatform.tensorboards.list</code></p>
<p><code>aiplatform.tensorboards.update</code></p>
<p><code>aiplatform.trainingPipelines.*</code></p>
<ul>
<li><code>aiplatform. trainingPipelines. cancel</code></li>
<li><code>aiplatform. trainingPipelines. create</code></li>
<li><code>aiplatform. trainingPipelines. delete</code></li>
<li><code>aiplatform. trainingPipelines. get</code></li>
<li><code>aiplatform. trainingPipelines. list</code></li>
</ul>
<p><code>aiplatform.trials.*</code></p>
<ul>
<li><code>aiplatform.trials.create</code></li>
<li><code>aiplatform.trials.delete</code></li>
<li><code>aiplatform.trials.get</code></li>
<li><code>aiplatform.trials.list</code></li>
<li><code>aiplatform.trials.update</code></li>
</ul>
<p><code>aiplatform.tuningJobs.*</code></p>
<ul>
<li><code>aiplatform.tuningJobs.cancel</code></li>
<li><code>aiplatform.tuningJobs.create</code></li>
<li><code>aiplatform.tuningJobs.delete</code></li>
<li><code>aiplatform.tuningJobs.get</code></li>
<li><code>aiplatform.tuningJobs.list</code></li>
<li><code>aiplatform. tuningJobs. optimizePrompt</code></li>
<li><code>aiplatform. tuningJobs. validateReinforcementTuningReward</code></li>
<li><code>aiplatform. tuningJobs. vertexTune</code></li>
</ul>
<p><code>aiplatform.voices.*</code></p>
<ul>
<li><code>aiplatform.voices.create</code></li>
<li><code>aiplatform.voices.delete</code></li>
<li><code>aiplatform.voices.get</code></li>
<li><code>aiplatform.voices.list</code></li>
</ul>
<p><code>artifactregistry. repositories. create</code></p>
<p><code>artifactregistry. repositories. downloadArtifacts</code></p>
<p><code>artifactregistry. repositories. get</code></p>
<p><code>artifactregistry. repositories. list</code></p>
<p><code>artifactregistry. repositories. uploadArtifacts</code></p>
<p><code>artifactregistry.tags.get</code></p>
<p><code>artifactregistry.versions.get</code></p>
<p><code>automl.datasets.export</code></p>
<p><code>automl.datasets.get</code></p>
<p><code>automl.datasets.list</code></p>
<p><code>automl.modelEvaluations.list</code></p>
<p><code>automl.models.get</code></p>
<p><code>automl.models.list</code></p>
<p><code>automl.operations.get</code></p>
<p><code>automl.tableSpecs.get</code></p>
<p><code>bigquery.datasets.create</code></p>
<p><code>bigquery.datasets.get</code></p>
<p><code>bigquery.jobs.create</code></p>
<p><code>bigquery.jobs.get</code></p>
<p><code>bigquery.models.create</code></p>
<p><code>bigquery.models.export</code></p>
<p><code>bigquery.models.getData</code></p>
<p><code>bigquery.objectRefs.read</code></p>
<p><code>bigquery.readsessions.create</code></p>
<p><code>bigquery.readsessions.getData</code></p>
<p><code>bigquery.tables.create</code></p>
<p><code>bigquery.tables.export</code></p>
<p><code>bigquery.tables.get</code></p>
<p><code>bigquery.tables.getData</code></p>
<p><code>bigquery.tables.list</code></p>
<p><code>bigquery.tables.update</code></p>
<p><code>bigquery.tables.updateData</code></p>
<p><code>bigtable.tables.get</code></p>
<p><code>bigtable.tables.list</code></p>
<p><code>bigtable.tables.readRows</code></p>
<p><code>binaryauthorization. policy. evaluatePolicy</code></p>
<p><code>cloudtrace.traces.get</code></p>
<p><code>cloudtrace.traces.list</code></p>
<p><code>compute.addresses.get</code></p>
<p><code>compute.addresses.list</code></p>
<p><code>compute.addresses.use</code></p>
<p><code>compute.addresses.useInternal</code></p>
<p><code>compute.disks.create</code></p>
<p><code>compute.disks.createSnapshot</code></p>
<p><code>compute.disks.createTagBinding</code></p>
<p><code>compute.disks.delete</code></p>
<p><code>compute.disks.get</code></p>
<p><code>compute.disks.setLabels</code></p>
<p><code>compute.disks.use</code></p>
<p><code>compute.disks.useReadOnly</code></p>
<p><code>compute.globalOperations.get</code></p>
<p><code>compute. instanceGroupManagers. update</code></p>
<p><code>compute.instances.attachDisk</code></p>
<p><code>compute.instances.create</code></p>
<p><code>compute. instances. createTagBinding</code></p>
<p><code>compute.instances.delete</code></p>
<p><code>compute. instances. deleteTagBinding</code></p>
<p><code>compute.instances.detachDisk</code></p>
<p><code>compute.instances.get</code></p>
<p><code>compute. instances. getGuestAttributes</code></p>
<p><code>compute.instances.list</code></p>
<p><code>compute.instances.setLabels</code></p>
<p><code>compute.instances.setMetadata</code></p>
<p><code>compute. instances. setServiceAccount</code></p>
<p><code>compute.instances.setTags</code></p>
<p><code>compute.instances.start</code></p>
<p><code>compute.instances.stop</code></p>
<p><code>compute.instances.update</code></p>
<p><code>compute.instances.useReadOnly</code></p>
<p><code>compute.machineTypes.get</code></p>
<p><code>compute.networks.get</code></p>
<p><code>compute.networks.use</code></p>
<p><code>compute.networks.useExternalIp</code></p>
<p><code>compute.snapshots.create</code></p>
<p><code>compute.snapshots.delete</code></p>
<p><code>compute.snapshots.useReadOnly</code></p>
<p><code>compute.subnetworks.get</code></p>
<p><code>compute.subnetworks.list</code></p>
<p><code>compute.subnetworks.use</code></p>
<p><code>compute. subnetworks. useExternalIp</code></p>
<p><code>compute.zoneOperations.get</code></p>
<p><code>dataflow.jobs.cancel</code></p>
<p><code>dataflow.jobs.create</code></p>
<p><code>dataflow.jobs.get</code></p>
<p><code>dataflow.jobs.list</code></p>
<p><code>dataflow.jobs.snapshot</code></p>
<p><code>dataflow.jobs.updateContents</code></p>
<p><code>dataflow.messages.list</code></p>
<p><code>dataflow.metrics.get</code></p>
<p><code>dataflow.snapshots.delete</code></p>
<p><code>dataflow.snapshots.get</code></p>
<p><code>dataflow.snapshots.list</code></p>
<p><code>datalabeling. annotateddatasets. get</code></p>
<p><code>datalabeling.datasets.export</code></p>
<p><code>datalabeling.datasets.get</code></p>
<p><code>datalabeling.datasets.list</code></p>
<p><code>datalabeling.operations.get</code></p>
<p><code>hypercomputecluster.clusters.*</code></p>
<ul>
<li><code>hypercomputecluster. clusters. create</code></li>
<li><code>hypercomputecluster. clusters. delete</code></li>
<li><code>hypercomputecluster. clusters. get</code></li>
<li><code>hypercomputecluster. clusters. list</code></li>
<li><code>hypercomputecluster. clusters. update</code></li>
</ul>
<p><code>hypercomputecluster. locations.*</code></p>
<ul>
<li><code>hypercomputecluster. locations. get</code></li>
<li><code>hypercomputecluster. locations. list</code></li>
</ul>
<p><code>hypercomputecluster. operations.*</code></p>
<ul>
<li><code>hypercomputecluster. operations. cancel</code></li>
<li><code>hypercomputecluster. operations. delete</code></li>
<li><code>hypercomputecluster. operations. get</code></li>
<li><code>hypercomputecluster. operations. list</code></li>
</ul>
<p><code>iam.serviceAccounts.actAs</code></p>
<p><code>iam. serviceAccounts. getAccessToken</code></p>
<p><code>iam. serviceAccounts. getOpenIdToken</code></p>
<p><code>logging.links.*</code></p>
<ul>
<li><code>logging.links.create</code></li>
<li><code>logging.links.delete</code></li>
<li><code>logging.links.get</code></li>
<li><code>logging.links.list</code></li>
</ul>
<p><code>logging.logEntries.create</code></p>
<p><code>logging.logEntries.route</code></p>
<p><code>logging.operations.get</code></p>
<p><code>logging.operations.list</code></p>
<p><code>logging.views.access</code></p>
<p><code>logging.views.get</code></p>
<p><code>ml.models.list</code></p>
<p><code>ml.operations.get</code></p>
<p><code>ml.versions.get</code></p>
<p><code>ml.versions.list</code></p>
<p><code>monitoring. metricDescriptors. create</code></p>
<p><code>monitoring. metricDescriptors. get</code></p>
<p><code>monitoring. metricDescriptors. list</code></p>
<p><code>monitoring. monitoredResourceDescriptors.*</code></p>
<ul>
<li><code>monitoring. monitoredResourceDescriptors. get</code></li>
<li><code>monitoring. monitoredResourceDescriptors. list</code></li>
</ul>
<p><code>monitoring. notificationChannels. get</code></p>
<p><code>monitoring.timeSeries.create</code></p>
<p><code>networkservices. agentGateways. get</code></p>
<p><code>networkservices. agentGateways. use</code></p>
<p><code>networkservices. extensionBindings.*</code></p>
<ul>
<li><code>networkservices. extensionBindings. create</code></li>
<li><code>networkservices. extensionBindings. delete</code></li>
<li><code>networkservices. extensionBindings. get</code></li>
<li><code>networkservices. extensionBindings. list</code></li>
<li><code>networkservices. extensionBindings. update</code></li>
</ul>
<p><code>networkservices.operations.get</code></p>
<p><code>notebooks.instances.create</code></p>
<p><code>notebooks.instances.delete</code></p>
<p><code>notebooks.instances.get</code></p>
<p><code>observability.links.create</code></p>
<p><code>observability.links.delete</code></p>
<p><code>observability.links.get</code></p>
<p><code>observability.links.list</code></p>
<p><code>observability.operations.get</code></p>
<p><code>observability.operations.list</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>resourcemanager.projects.list</code></p>
<p><code>resourcemanager.tagKeys.get</code></p>
<p><code>resourcemanager. tagValueBindings.*</code></p>
<ul>
<li><code>resourcemanager. tagValueBindings. create</code></li>
<li><code>resourcemanager. tagValueBindings. delete</code></li>
</ul>
<p><code>resourcemanager.tagValues.get</code></p>
<p><code>run.executions.delete</code></p>
<p><code>run.executions.get</code></p>
<p><code>run.jobs.create</code></p>
<p><code>run.jobs.delete</code></p>
<p><code>run.jobs.get</code></p>
<p><code>run.jobs.run</code></p>
<p><code>run.jobs.update</code></p>
<p><code>run.operations.delete</code></p>
<p><code>run.operations.get</code></p>
<p><code>run.routes.invoke</code></p>
<p><code>run.services.create</code></p>
<p><code>run.services.delete</code></p>
<p><code>run.services.get</code></p>
<p><code>servicemanagement. services. report</code></p>
<p><code>serviceusage. catalogs. listMembers</code></p>
<p><code>serviceusage. consumerpolicy. analyze</code></p>
<p><code>serviceusage. consumerpolicy. get</code></p>
<p><code>serviceusage. effectivepolicy. get</code></p>
<p><code>serviceusage.groups.*</code></p>
<ul>
<li><code>serviceusage.groups.list</code></li>
<li><code>serviceusage. groups. listExpandedMembers</code></li>
<li><code>serviceusage. groups. listMembers</code></li>
</ul>
<p><code>serviceusage.services.list</code></p>
<p><code>serviceusage.services.listApis</code></p>
<p><code>serviceusage. services. listDependentServices</code></p>
<p><code>serviceusage.services.use</code></p>
<p><code>serviceusage.values.test</code></p>
<p><code>storage.buckets.create</code></p>
<p><code>storage.buckets.delete</code></p>
<p><code>storage.buckets.get</code></p>
<p><code>storage.buckets.list</code></p>
<p><code>storage.folders.create</code></p>
<p><code>storage.folders.delete</code></p>
<p><code>storage.folders.get</code></p>
<p><code>storage.folders.list</code></p>
<p><code>storage.objects.create</code></p>
<p><code>storage.objects.delete</code></p>
<p><code>storage.objects.get</code></p>
<p><code>storage.objects.list</code></p>
<p><code>storage.objects.update</code></p></td>
</tr>
<tr class="even">
<td>Vertex AI Telemetry Service Agent
<p>( <code>roles/ aiplatform.telemetryServiceAgent</code> )</p>
<p>Allows Vertex AI Telemetry Service Agent to access telemetry data.</p>
<blockquote>
<strong>Warning:</strong> Do not grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote></td>
<td><p><code>logging.logEntries.create</code></p>
<p><code>logging.logEntries.list</code></p>
<p><code>logging.logEntries.route</code></p>
<p><code>monitoring. metricDescriptors. create</code></p>
<p><code>monitoring. metricDescriptors. get</code></p>
<p><code>monitoring. metricDescriptors. list</code></p>
<p><code>monitoring. monitoredResourceDescriptors.*</code></p>
<ul>
<li><code>monitoring. monitoredResourceDescriptors. get</code></li>
<li><code>monitoring. monitoredResourceDescriptors. list</code></li>
</ul>
<p><code>monitoring.timeSeries.*</code></p>
<ul>
<li><code>monitoring.timeSeries.create</code></li>
<li><code>monitoring.timeSeries.list</code></li>
</ul>
<p><code>servicemanagement. services. report</code></p></td>
</tr>
<tr class="odd">
<td>Vertex AI Tuning Service Agent
<p>( <code>roles/ aiplatform.tuningServiceAgent</code> )</p>
<p>Vertex AI Service Agent used for tuning in user project.</p>
<blockquote>
<strong>Warning:</strong> Do not grant service agent roles to any principals except <a href="https://docs.cloud.google.com/iam/docs/service-agents">service agents</a> .
</blockquote></td>
<td><p><code>aiplatform.artifacts.*</code></p>
<ul>
<li><code>aiplatform.artifacts.create</code></li>
<li><code>aiplatform.artifacts.delete</code></li>
<li><code>aiplatform.artifacts.get</code></li>
<li><code>aiplatform.artifacts.list</code></li>
<li><code>aiplatform.artifacts.update</code></li>
</ul>
<p><code>aiplatform. batchPredictionJobs. cancel</code></p>
<p><code>aiplatform. batchPredictionJobs. create</code></p>
<p><code>aiplatform. batchPredictionJobs. get</code></p>
<p><code>aiplatform.contexts.*</code></p>
<ul>
<li><code>aiplatform. contexts. addContextArtifactsAndExecutions</code></li>
<li><code>aiplatform. contexts. addContextChildren</code></li>
<li><code>aiplatform.contexts.create</code></li>
<li><code>aiplatform.contexts.delete</code></li>
<li><code>aiplatform.contexts.get</code></li>
<li><code>aiplatform.contexts.list</code></li>
<li><code>aiplatform. contexts. queryContextLineageSubgraph</code></li>
<li><code>aiplatform.contexts.update</code></li>
</ul>
<p><code>aiplatform.endpoints.create</code></p>
<p><code>aiplatform.endpoints.deploy</code></p>
<p><code>aiplatform.endpoints.get</code></p>
<p><code>aiplatform.endpoints.predict</code></p>
<p><code>aiplatform. evaluationRuns. create</code></p>
<p><code>aiplatform.evaluationRuns.get</code></p>
<p><code>aiplatform. locations. evaluateInstances</code></p>
<p><code>aiplatform.locations.get</code></p>
<p><code>aiplatform.metadataSchemas.*</code></p>
<ul>
<li><code>aiplatform. metadataSchemas. create</code></li>
<li><code>aiplatform. metadataSchemas. delete</code></li>
<li><code>aiplatform.metadataSchemas.get</code></li>
<li><code>aiplatform. metadataSchemas. list</code></li>
</ul>
<p><code>aiplatform.metadataStores.*</code></p>
<ul>
<li><code>aiplatform. metadataStores. create</code></li>
<li><code>aiplatform. metadataStores. delete</code></li>
<li><code>aiplatform.metadataStores.get</code></li>
<li><code>aiplatform.metadataStores.list</code></li>
</ul>
<p><code>aiplatform.models.get</code></p>
<p><code>aiplatform.models.update</code></p>
<p><code>aiplatform.models.upload</code></p>
<p><code>aiplatform.operations.list</code></p>
<p><code>aiplatform.pipelineJobs.get</code></p>
<p><code>aiplatform.pipelineJobs.list</code></p>
<p><code>aiplatform. tensorboardExperiments.*</code></p>
<ul>
<li><code>aiplatform. tensorboardExperiments. create</code></li>
<li><code>aiplatform. tensorboardExperiments. delete</code></li>
<li><code>aiplatform. tensorboardExperiments. get</code></li>
<li><code>aiplatform. tensorboardExperiments. list</code></li>
<li><code>aiplatform. tensorboardExperiments. update</code></li>
<li><code>aiplatform. tensorboardExperiments. write</code></li>
</ul>
<p><code>aiplatform.tensorboardRuns.*</code></p>
<ul>
<li><code>aiplatform. tensorboardRuns. batchCreate</code></li>
<li><code>aiplatform. tensorboardRuns. create</code></li>
<li><code>aiplatform. tensorboardRuns. delete</code></li>
<li><code>aiplatform.tensorboardRuns.get</code></li>
<li><code>aiplatform. tensorboardRuns. list</code></li>
<li><code>aiplatform. tensorboardRuns. update</code></li>
<li><code>aiplatform. tensorboardRuns. write</code></li>
</ul>
<p><code>aiplatform. tensorboardTimeSeries.*</code></p>
<ul>
<li><code>aiplatform. tensorboardTimeSeries. batchCreate</code></li>
<li><code>aiplatform. tensorboardTimeSeries. batchRead</code></li>
<li><code>aiplatform. tensorboardTimeSeries. create</code></li>
<li><code>aiplatform. tensorboardTimeSeries. delete</code></li>
<li><code>aiplatform. tensorboardTimeSeries. get</code></li>
<li><code>aiplatform. tensorboardTimeSeries. list</code></li>
<li><code>aiplatform. tensorboardTimeSeries. read</code></li>
<li><code>aiplatform. tensorboardTimeSeries. update</code></li>
</ul>
<p><code>aiplatform.tensorboards.create</code></p>
<p><code>aiplatform.tensorboards.delete</code></p>
<p><code>aiplatform.tensorboards.get</code></p>
<p><code>aiplatform.tensorboards.list</code></p>
<p><code>aiplatform.tensorboards.update</code></p>
<p><code>aiplatform.tuningJobs.cancel</code></p>
<p><code>aiplatform.tuningJobs.create</code></p>
<p><code>aiplatform.tuningJobs.delete</code></p>
<p><code>aiplatform.tuningJobs.get</code></p>
<p><code>aiplatform.tuningJobs.list</code></p>
<p><code>aiplatform. tuningJobs. vertexTune</code></p>
<p><code>bigquery.datasets.create</code></p>
<p><code>bigquery.datasets.get</code></p>
<p><code>bigquery.jobs.create</code></p>
<p><code>bigquery.jobs.get</code></p>
<p><code>bigquery.tables.create</code></p>
<p><code>bigquery.tables.delete</code></p>
<p><code>bigquery.tables.get</code></p>
<p><code>bigquery.tables.getData</code></p>
<p><code>bigquery.tables.list</code></p>
<p><code>bigquery.tables.update</code></p>
<p><code>bigquery.tables.updateData</code></p>
<p><code>resourcemanager.projects.get</code></p>
<p><code>serviceusage.services.use</code></p>
<p><code>storage.buckets.create</code></p>
<p><code>storage.buckets.get</code></p>
<p><code>storage.buckets.getIamPolicy</code></p>
<p><code>storage.buckets.list</code></p>
<p><code>storage.buckets.update</code></p>
<p><code>storage.objects.create</code></p>
<p><code>storage.objects.delete</code></p>
<p><code>storage.objects.get</code></p>
<p><code>storage.objects.getIamPolicy</code></p>
<p><code>storage.objects.list</code></p>
<p><code>storage.objects.update</code></p></td>
</tr>
</tbody>
</table>

### Basic roles

The older Google Cloud [basic roles](https://docs.cloud.google.com/iam/docs/roles-overview#basic) are common to all Google Cloud services. These roles are Owner, Editor, and Viewer.

> Basic roles include thousands of permissions across all Google Cloud services. In production environments, don't grant basic roles unless there is no alternative. Instead, grant the most limited [predefined roles](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#predefined-roles) or [custom roles](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#custom-roles) that meet your needs.

## Project-level versus resource-level access

You can manage access at the project level or resource level. You might also have the ability to manage access at a folder or organization level.

For most Gemini platform resources, access can only be controlled by the project, folder, and organization. Access to individual resources can be granted only for specific resource types, for example, a featurestore.

Users share control of all resources they can access. For example, if a user registers a model, all other authorized users in the project can access, change, and delete the model.

To grant access to resources at the project level, assign one or more [roles](https://docs.cloud.google.com/iam/docs/roles-overview) to a principal (user, group, or [service account](https://docs.cloud.google.com/iam/docs/service-account-overview) ).

For Gemini platform resources that let you grant access at the resource level, you set an IAM policy on that resource. The policy defines which roles are assigned to which principals.

Setting a [policy](https://docs.cloud.google.com/iam/docs/allow-policies#structure) at the resource level doesn't affect project-level policies. A resource inherits all policies from its ancestry. You can use these two levels of granularity to customize permissions. For example, you can grant users read permissions at the project level so that they can read all resources in the project, and then you can grant users write permissions per resource (at the resource level).

Not all Gemini platform predefined roles and resources support resource-level policies. To identify which roles can be used on which resources, see the [Predefined roles table](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#predefined-roles) .

### Supported resources

Gemini platform supports Vertex AI Feature Store featurestore, entity type, and Model Registry resources. For more information, see [Control access to Vertex AI Feature Store resources](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/featurestore/latest/control-access) . Model Registry access is managed at the Gemini platform level.

After granting or revoking access to a resource, those changes take time to propagate. For more information, see [Access change propagation](https://docs.cloud.google.com/iam/docs/access-change-propagation) .

## Resources, service accounts, and service agents

Gemini platform services often manage long-running resources that perform actions, such as running a training job that reads training data, or serving a machine learning (ML) model that reads model weight. Such standalone resources have their own resource identity when performing actions. This identity is distinct from the identity of the principal that created the resource. Permissions granted to the resource identity define which data and other resources that the resource identity can access, not the permissions of the principal that created the resource.

By default, Gemini platform resources use service accounts managed by Gemini platform as a resource identity. These service accounts are called Gemini platform service agents, and they are attached to the project where the resource is created. Users with specific Gemini platform permissions can create resources that use Gemini platform service agents. For some services, you can specify a service account to attach to the resource. The resource uses this service account to access other resources and services. To learn more about service accounts, see [service accounts](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#service-accounts) .

Gemini platform uses different service agents depending on the APIs being called. Each service agent has specific IAM permissions on the project to which they are tied. These permissions are used by the resource identity to perform actions, and the permissions can include read-only access to all Cloud Storage resources and BigQuery data in the project.

### Service accounts

A [service account](https://docs.cloud.google.com/iam/docs/service-account-overview) is a special account used by an application or a virtual machine (VM) instance, not a person. You can create and assign permissions to service accounts to provide specific permissions to a resource or application.

For information about using a service account to customize the permissions available to a custom training container or a container that serves online predictions for a custom-trained model, read [Use a custom service account](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/custom-service-account) .

Service accounts are identified by an email address.

### Service agents

[Service agents](https://docs.cloud.google.com/iam/docs/service-agents) are automatically provided; they enable a service to access resources on your behalf.

> **Note:** Don't remove default roles and permissions of service agents unless you are sure that they are unnecessary.

When a service agent is created, the service agent is granted a predefined role for your project. The following table lists Gemini platform service agents, their email addresses, and their respective roles:

| Name                                        | Used for                                                                                                | Email address                                                                 | Role                                                                                                                                                                                  |
|---------------------------------------------|---------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Agent Platform Service Agent                | Gemini platform capabilities                                                                            | `service- `` PROJECT_NUMBER `` @gcp-sa-aiplatform.iam.gserviceaccount.com`    | [`roles/aiplatform.serviceAgent`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#aiplatform.serviceAgent)                     |
| Gemini platform RAG Data Service Agent      | Gemini platform RAG accesses user-imported data, Gemini platform, Document AI processors in the project | `service- `` PROJECT_NUMBER `` @gcp-sa-vertex-rag.iam.gserviceaccount.com`    | [`roles/ aiplatform.ragServiceAgent`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#aiplatform.ragServiceAgent)              |
| Gemini platform Custom Code Service Agent   | Custom training code Ray on Gemini platform application code                                            | `service- `` PROJECT_NUMBER `` @gcp-sa-aiplatform-cc.iam.gserviceaccount.com` | [`roles/aiplatform.customCodeServiceAgent`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#aiplatform.customCodeServiceAgent) |
| Gemini platform Extension Service Agent     | Vertex Extensions                                                                                       | `service- `` PROJECT_NUMBER `` @gcp-sa-vertex-ex.iam.gserviceaccount.com`     | [`roles/aiplatform.extensionServiceAgent`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#aiplatform.extensionServiceAgent)   |
| Cloud AI Platform Notebooks Service Account | Agent Platform Workbench capabilities                                                                   | `service- `` PROJECT_NUMBER `` @gcp-sa-notebooks.iam.gserviceaccount.com`     | [`roles/notebooks.serviceAgent`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#notebooks.serviceAgent)                       |

The Gemini platform Custom Code Service Agent is created only if you run custom training code to train a custom-trained model.

> For Gemini platform to perform tasks like training a model using data from a Cloud Storage bucket, it needs permission to read that data. To handle this securely, Gemini platform uses a Google-managed service account called a [Service Agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#service-agents) to access your resources. When you use the Agent Platform API, this Service Agent is automatically granted IAM roles (like [Storage Object Viewer](https://docs.cloud.google.com/storage/docs/access-control/iam-roles) ) on your project. This is expected and necessary for the service to function. This mechanism allows Gemini platform to access the data it needs for tasks you initiate, while your data remains under your project's access control policies.

#### Service agent roles and permissions

See the following roles and permissions that are granted to [Gemini platform service agents](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#service-agents) .

Role

Permissions

Vertex AI Service Agent

( `roles/ aiplatform.serviceAgent` )

Gives Vertex AI the permissions it needs to function.

> **Warning:** Do not grant service agent roles to any principals except [service agents](https://docs.cloud.google.com/iam/docs/service-agents) .

`agentregistry.agents.get`

`agentregistry.agents.list`

`agentregistry. aiApplications. get`

`agentregistry. aiApplications. list`

`agentregistry. bindings. fetchAvailable`

`agentregistry.bindings.get`

`agentregistry.bindings.list`

`agentregistry.endpoints.*`

- `agentregistry.endpoints.get`
- `agentregistry.endpoints.list`

`agentregistry.mcpServers.get`

`agentregistry.mcpServers.list`

`agentregistry.operations.*`

- `agentregistry. operations. cancel`
- `agentregistry. operations. delete`
- `agentregistry.operations.get`
- `agentregistry.operations.list`

`agentregistry.services.create`

`agentregistry.services.delete`

`agentregistry.services.get`

`agentregistry.services.update`

`agentregistry.skills.create`

`agentregistry.skills.delete`

`agentregistry.skills.get`

`agentregistry.skills.list`

`aiplatform. agentAnomalyDetectionScopes.*`

- `aiplatform. agentAnomalyDetectionScopes. create`
- `aiplatform. agentAnomalyDetectionScopes. delete`
- `aiplatform. agentAnomalyDetectionScopes. get`
- `aiplatform. agentAnomalyDetectionScopes. list`

`aiplatform.agentExamples.*`

- `aiplatform. agentExamples. create`
- `aiplatform. agentExamples. delete`
- `aiplatform.agentExamples.get`
- `aiplatform.agentExamples.list`
- `aiplatform. agentExamples. update`

`aiplatform.agents.create`

`aiplatform.agents.search`

`aiplatform. analyzedInvocations.*`

- `aiplatform. analyzedInvocations. get`
- `aiplatform. analyzedInvocations. list`

`aiplatform.analyzedSessions.*`

- `aiplatform. analyzedSessions. aggregate`
- `aiplatform. analyzedSessions. get`
- `aiplatform. analyzedSessions. list`

`aiplatform.annotationSpecs.*`

- `aiplatform. annotationSpecs. create`
- `aiplatform. annotationSpecs. delete`
- `aiplatform.annotationSpecs.get`
- `aiplatform. annotationSpecs. list`
- `aiplatform. annotationSpecs. update`

`aiplatform.annotations.*`

- `aiplatform.annotations.create`
- `aiplatform.annotations.delete`
- `aiplatform.annotations.get`
- `aiplatform.annotations.list`
- `aiplatform.annotations.update`

`aiplatform.apps.*`

- `aiplatform.apps.create`
- `aiplatform.apps.delete`
- `aiplatform.apps.get`
- `aiplatform.apps.list`
- `aiplatform.apps.update`

`aiplatform.artifacts.*`

- `aiplatform.artifacts.create`
- `aiplatform.artifacts.delete`
- `aiplatform.artifacts.get`
- `aiplatform.artifacts.list`
- `aiplatform.artifacts.update`

`aiplatform.backtests.*`

- `aiplatform.backtests.create`
- `aiplatform.backtests.get`
- `aiplatform.backtests.list`

`aiplatform. batchPredictionJobs.*`

- `aiplatform. batchPredictionJobs. cancel`
- `aiplatform. batchPredictionJobs. create`
- `aiplatform. batchPredictionJobs. delete`
- `aiplatform. batchPredictionJobs. get`
- `aiplatform. batchPredictionJobs. list`

`aiplatform.cacheConfigs.get`

`aiplatform.cachedContents.*`

- `aiplatform. cachedContents. create`
- `aiplatform. cachedContents. delete`
- `aiplatform.cachedContents.get`
- `aiplatform.cachedContents.list`
- `aiplatform. cachedContents. update`

`aiplatform.claudeFiles.*`

- `aiplatform.claudeFiles.create`
- `aiplatform.claudeFiles.delete`
- `aiplatform. claudeFiles. download`
- `aiplatform.claudeFiles.get`
- `aiplatform.claudeFiles.list`

`aiplatform.consents.get`

`aiplatform.contexts.*`

- `aiplatform. contexts. addContextArtifactsAndExecutions`
- `aiplatform. contexts. addContextChildren`
- `aiplatform.contexts.create`
- `aiplatform.contexts.delete`
- `aiplatform.contexts.get`
- `aiplatform.contexts.list`
- `aiplatform. contexts. queryContextLineageSubgraph`
- `aiplatform.contexts.update`

`aiplatform.customJobs.*`

- `aiplatform.customJobs.cancel`
- `aiplatform.customJobs.create`
- `aiplatform.customJobs.delete`
- `aiplatform.customJobs.get`
- `aiplatform.customJobs.list`

`aiplatform.dataItems.*`

- `aiplatform.dataItems.create`
- `aiplatform.dataItems.delete`
- `aiplatform.dataItems.get`
- `aiplatform.dataItems.list`
- `aiplatform.dataItems.update`

`aiplatform.dataLabelingJobs.*`

- `aiplatform. dataLabelingJobs. cancel`
- `aiplatform. dataLabelingJobs. create`
- `aiplatform. dataLabelingJobs. delete`
- `aiplatform. dataLabelingJobs. get`
- `aiplatform. dataLabelingJobs. list`

`aiplatform.datasetVersions.*`

- `aiplatform. datasetVersions. create`
- `aiplatform. datasetVersions. delete`
- `aiplatform.datasetVersions.get`
- `aiplatform. datasetVersions. list`
- `aiplatform. datasetVersions. restore`

`aiplatform.datasets.*`

- `aiplatform.datasets.create`
- `aiplatform.datasets.delete`
- `aiplatform.datasets.export`
- `aiplatform.datasets.get`
- `aiplatform.datasets.import`
- `aiplatform.datasets.list`
- `aiplatform.datasets.update`

`aiplatform. deploymentResourcePools.*`

- `aiplatform. deploymentResourcePools. create`
- `aiplatform. deploymentResourcePools. delete`
- `aiplatform. deploymentResourcePools. get`
- `aiplatform. deploymentResourcePools. list`
- `aiplatform. deploymentResourcePools. queryDeployedModels`
- `aiplatform. deploymentResourcePools. update`

`aiplatform.detectors.*`

- `aiplatform.detectors.create`
- `aiplatform.detectors.delete`
- `aiplatform.detectors.disable`
- `aiplatform.detectors.enable`
- `aiplatform.detectors.get`
- `aiplatform.detectors.list`
- `aiplatform.detectors.update`

`aiplatform. edgeDeploymentJobs.*`

- `aiplatform. edgeDeploymentJobs. create`
- `aiplatform. edgeDeploymentJobs. delete`
- `aiplatform. edgeDeploymentJobs. get`
- `aiplatform. edgeDeploymentJobs. list`

`aiplatform. edgeDeviceDebugInfo. get`

`aiplatform.edgeDevices.*`

- `aiplatform.edgeDevices.create`
- `aiplatform.edgeDevices.delete`
- `aiplatform.edgeDevices.get`
- `aiplatform.edgeDevices.list`
- `aiplatform.edgeDevices.update`

`aiplatform.endpoints.create`

`aiplatform.endpoints.delete`

`aiplatform.endpoints.deploy`

`aiplatform.endpoints.explain`

`aiplatform. endpoints. fetchPublisherModelConfig`

`aiplatform.endpoints.get`

`aiplatform. endpoints. getIamPolicy`

`aiplatform.endpoints.list`

`aiplatform.endpoints.predict`

`aiplatform. endpoints. setPublisherModelConfig`

`aiplatform.endpoints.undeploy`

`aiplatform.endpoints.update`

`aiplatform.entityTypes.create`

`aiplatform.entityTypes.delete`

`aiplatform. entityTypes. deleteFeatureValues`

`aiplatform. entityTypes. exportFeatureValues`

`aiplatform.entityTypes.get`

`aiplatform. entityTypes. getIamPolicy`

`aiplatform. entityTypes. importFeatureValues`

`aiplatform.entityTypes.list`

`aiplatform. entityTypes. readFeatureValues`

`aiplatform. entityTypes. streamingReadFeatureValues`

`aiplatform.entityTypes.update`

`aiplatform. entityTypes. writeFeatureValues`

`aiplatform. evaluationExperiments.*`

- `aiplatform. evaluationExperiments. create`
- `aiplatform. evaluationExperiments. delete`
- `aiplatform. evaluationExperiments. get`
- `aiplatform. evaluationExperiments. list`
- `aiplatform. evaluationExperiments. update`

`aiplatform. evaluationItemRevisions. get`

`aiplatform.evaluationItems.*`

- `aiplatform. evaluationItems. create`
- `aiplatform. evaluationItems. delete`
- `aiplatform.evaluationItems.get`
- `aiplatform. evaluationItems. list`
- `aiplatform. evaluationItems. update`

`aiplatform.evaluationMetrics.*`

- `aiplatform. evaluationMetrics. create`
- `aiplatform. evaluationMetrics. delete`
- `aiplatform. evaluationMetrics. get`
- `aiplatform. evaluationMetrics. list`

`aiplatform.evaluationRuns.*`

- `aiplatform. evaluationRuns. cancel`
- `aiplatform. evaluationRuns. create`
- `aiplatform. evaluationRuns. delete`
- `aiplatform. evaluationRuns. execute`
- `aiplatform.evaluationRuns.get`
- `aiplatform.evaluationRuns.list`
- `aiplatform. evaluationRuns. update`

`aiplatform. evaluationSetRevisions.*`

- `aiplatform. evaluationSetRevisions. delete`
- `aiplatform. evaluationSetRevisions. get`

`aiplatform.evaluationSets.*`

- `aiplatform. evaluationSets. create`
- `aiplatform. evaluationSets. delete`
- `aiplatform.evaluationSets.get`
- `aiplatform. evaluationSets. import`
- `aiplatform.evaluationSets.list`
- `aiplatform. evaluationSets. update`

`aiplatform.exampleStores.*`

- `aiplatform. exampleStores. create`
- `aiplatform. exampleStores. delete`
- `aiplatform.exampleStores.get`
- `aiplatform.exampleStores.list`
- `aiplatform. exampleStores. readExample`
- `aiplatform. exampleStores. update`
- `aiplatform. exampleStores. writeExample`

`aiplatform.executions.*`

- `aiplatform. executions. addExecutionEvents`
- `aiplatform.executions.create`
- `aiplatform.executions.delete`
- `aiplatform.executions.get`
- `aiplatform.executions.list`
- `aiplatform. executions. queryExecutionInputsAndOutputs`
- `aiplatform.executions.update`

`aiplatform.extensions.*`

- `aiplatform.extensions.delete`
- `aiplatform.extensions.execute`
- `aiplatform.extensions.get`
- `aiplatform.extensions.import`
- `aiplatform.extensions.list`
- `aiplatform.extensions.update`

`aiplatform. featureGroups. create`

`aiplatform. featureGroups. delete`

`aiplatform.featureGroups.get`

`aiplatform. featureGroups. getIamPolicy`

`aiplatform.featureGroups.list`

`aiplatform. featureGroups. update`

`aiplatform. featureMonitorJobs.*`

- `aiplatform. featureMonitorJobs. create`
- `aiplatform. featureMonitorJobs. get`
- `aiplatform. featureMonitorJobs. list`

`aiplatform.featureMonitors.*`

- `aiplatform. featureMonitors. create`
- `aiplatform. featureMonitors. delete`
- `aiplatform.featureMonitors.get`
- `aiplatform. featureMonitors. list`
- `aiplatform. featureMonitors. update`

`aiplatform. featureOnlineStores. create`

`aiplatform. featureOnlineStores. delete`

`aiplatform. featureOnlineStores. get`

`aiplatform. featureOnlineStores. getIamPolicy`

`aiplatform. featureOnlineStores. list`

`aiplatform. featureOnlineStores. update`

`aiplatform.featureViewSyncs.*`

- `aiplatform. featureViewSyncs. get`
- `aiplatform. featureViewSyncs. list`

`aiplatform.featureViews.create`

`aiplatform.featureViews.delete`

`aiplatform. featureViews. directWrite`

`aiplatform. featureViews. fetchFeatureValues`

`aiplatform.featureViews.get`

`aiplatform. featureViews. getIamPolicy`

`aiplatform.featureViews.list`

`aiplatform. featureViews. searchNearestEntities`

`aiplatform.featureViews.sync`

`aiplatform.featureViews.update`

`aiplatform.features.*`

- `aiplatform.features.create`
- `aiplatform.features.delete`
- `aiplatform.features.get`
- `aiplatform.features.list`
- `aiplatform.features.update`

`aiplatform. featurestores. batchReadFeatureValues`

`aiplatform. featurestores. create`

`aiplatform. featurestores. delete`

`aiplatform. featurestores. exportFeatures`

`aiplatform.featurestores.get`

`aiplatform. featurestores. getIamPolicy`

`aiplatform. featurestores. importFeatures`

`aiplatform.featurestores.list`

`aiplatform. featurestores. readFeatures`

`aiplatform. featurestores. update`

`aiplatform. featurestores. writeFeatures`

`aiplatform.humanInTheLoops.*`

- `aiplatform. humanInTheLoops. cancel`
- `aiplatform. humanInTheLoops. create`
- `aiplatform. humanInTheLoops. delete`
- `aiplatform.humanInTheLoops.get`
- `aiplatform. humanInTheLoops. list`
- `aiplatform. humanInTheLoops. queryAnnotationStats`
- `aiplatform. humanInTheLoops. send`
- `aiplatform. humanInTheLoops. update`

`aiplatform. hyperparameterTuningJobs.*`

- `aiplatform. hyperparameterTuningJobs. cancel`
- `aiplatform. hyperparameterTuningJobs. create`
- `aiplatform. hyperparameterTuningJobs. delete`
- `aiplatform. hyperparameterTuningJobs. get`
- `aiplatform. hyperparameterTuningJobs. list`

`aiplatform.indexEndpoints.*`

- `aiplatform. indexEndpoints. create`
- `aiplatform. indexEndpoints. delete`
- `aiplatform. indexEndpoints. deploy`
- `aiplatform.indexEndpoints.get`
- `aiplatform.indexEndpoints.list`
- `aiplatform. indexEndpoints. queryVectors`
- `aiplatform. indexEndpoints. undeploy`
- `aiplatform. indexEndpoints. update`

`aiplatform.indexes.*`

- `aiplatform.indexes.create`
- `aiplatform.indexes.delete`
- `aiplatform.indexes.get`
- `aiplatform.indexes.list`
- `aiplatform.indexes.update`

`aiplatform.interactions.*`

- `aiplatform.interactions.cancel`
- `aiplatform.interactions.create`
- `aiplatform.interactions.delete`
- `aiplatform.interactions.get`
- `aiplatform.interactions.list`

`aiplatform.locations.*`

- `aiplatform. locations. evaluateInstances`
- `aiplatform.locations.get`
- `aiplatform.locations.list`

`aiplatform.memories.*`

- `aiplatform.memories.create`
- `aiplatform.memories.delete`
- `aiplatform.memories.generate`
- `aiplatform.memories.get`
- `aiplatform.memories.list`
- `aiplatform.memories.retrieve`
- `aiplatform.memories.update`

`aiplatform.memoryBanks.*`

- `aiplatform.memoryBanks.create`
- `aiplatform.memoryBanks.delete`
- `aiplatform.memoryBanks.get`
- `aiplatform.memoryBanks.list`
- `aiplatform.memoryBanks.update`

`aiplatform.memoryRevisions.*`

- `aiplatform.memoryRevisions.get`
- `aiplatform. memoryRevisions. list`
- `aiplatform. memoryRevisions. rollback`

`aiplatform.metadataSchemas.*`

- `aiplatform. metadataSchemas. create`
- `aiplatform. metadataSchemas. delete`
- `aiplatform.metadataSchemas.get`
- `aiplatform. metadataSchemas. list`

`aiplatform.metadataStores.*`

- `aiplatform. metadataStores. create`
- `aiplatform. metadataStores. delete`
- `aiplatform.metadataStores.get`
- `aiplatform.metadataStores.list`

`aiplatform. migratableResources. search`

`aiplatform. modelDeploymentMonitoringJobs.*`

- `aiplatform. modelDeploymentMonitoringJobs. create`
- `aiplatform. modelDeploymentMonitoringJobs. delete`
- `aiplatform. modelDeploymentMonitoringJobs. get`
- `aiplatform. modelDeploymentMonitoringJobs. list`
- `aiplatform. modelDeploymentMonitoringJobs. pause`
- `aiplatform. modelDeploymentMonitoringJobs. resume`
- `aiplatform. modelDeploymentMonitoringJobs. searchStatsAnomalies`
- `aiplatform. modelDeploymentMonitoringJobs. update`

`aiplatform. modelEvaluationSlices.*`

- `aiplatform. modelEvaluationSlices. get`
- `aiplatform. modelEvaluationSlices. import`
- `aiplatform. modelEvaluationSlices. list`

`aiplatform.modelEvaluations.*`

- `aiplatform. modelEvaluations. exportEvaluatedDataItems`
- `aiplatform. modelEvaluations. get`
- `aiplatform. modelEvaluations. import`
- `aiplatform. modelEvaluations. list`

`aiplatform. modelMonitoringJobs.*`

- `aiplatform. modelMonitoringJobs. create`
- `aiplatform. modelMonitoringJobs. delete`
- `aiplatform. modelMonitoringJobs. get`
- `aiplatform. modelMonitoringJobs. list`

`aiplatform.modelMonitors.*`

- `aiplatform. modelMonitors. create`
- `aiplatform. modelMonitors. delete`
- `aiplatform.modelMonitors.get`
- `aiplatform.modelMonitors.list`
- `aiplatform. modelMonitors. searchModelMonitoringAlerts`
- `aiplatform. modelMonitors. searchModelMonitoringStats`
- `aiplatform. modelMonitors. update`

`aiplatform.models.*`

- `aiplatform.models.delete`
- `aiplatform.models.export`
- `aiplatform.models.get`
- `aiplatform.models.list`
- `aiplatform.models.update`
- `aiplatform.models.upload`

`aiplatform. monitoredAgents. disable`

`aiplatform. monitoredAgents. enable`

`aiplatform.monitoredAgents.get`

`aiplatform. monitoredAgents. list`

`aiplatform.nasJobs.*`

- `aiplatform.nasJobs.cancel`
- `aiplatform.nasJobs.create`
- `aiplatform.nasJobs.delete`
- `aiplatform.nasJobs.get`
- `aiplatform.nasJobs.list`

`aiplatform.nasTrialDetails.*`

- `aiplatform.nasTrialDetails.get`
- `aiplatform. nasTrialDetails. list`

`aiplatform. notebookExecutionJobs.*`

- `aiplatform. notebookExecutionJobs. create`
- `aiplatform. notebookExecutionJobs. delete`
- `aiplatform. notebookExecutionJobs. get`
- `aiplatform. notebookExecutionJobs. list`

`aiplatform. notebookRuntimeTemplates. apply`

`aiplatform. notebookRuntimeTemplates. create`

`aiplatform. notebookRuntimeTemplates. delete`

`aiplatform. notebookRuntimeTemplates. get`

`aiplatform. notebookRuntimeTemplates. getIamPolicy`

`aiplatform. notebookRuntimeTemplates. list`

`aiplatform. notebookRuntimeTemplates. update`

`aiplatform.notebookRuntimes.*`

- `aiplatform. notebookRuntimes. assign`
- `aiplatform. notebookRuntimes. delete`
- `aiplatform. notebookRuntimes. get`
- `aiplatform. notebookRuntimes. list`
- `aiplatform. notebookRuntimes. start`
- `aiplatform. notebookRuntimes. update`
- `aiplatform. notebookRuntimes. upgrade`

`aiplatform.onlineEvaluators.*`

- `aiplatform. onlineEvaluators. create`
- `aiplatform. onlineEvaluators. delete`
- `aiplatform. onlineEvaluators. get`
- `aiplatform. onlineEvaluators. list`
- `aiplatform. onlineEvaluators. update`

`aiplatform.operations.list`

`aiplatform. persistentResources. get`

`aiplatform. persistentResources. list`

`aiplatform.pipelineJobs.*`

- `aiplatform.pipelineJobs.cancel`
- `aiplatform.pipelineJobs.create`
- `aiplatform.pipelineJobs.delete`
- `aiplatform.pipelineJobs.get`
- `aiplatform.pipelineJobs.list`

`aiplatform. provisionedThroughputRevisions.*`

- `aiplatform. provisionedThroughputRevisions. get`
- `aiplatform. provisionedThroughputRevisions. list`

`aiplatform. provisionedThroughputs. get`

`aiplatform. provisionedThroughputs. list`

`aiplatform.ragCorpora.*`

- `aiplatform.ragCorpora.create`
- `aiplatform.ragCorpora.delete`
- `aiplatform.ragCorpora.get`
- `aiplatform.ragCorpora.list`
- `aiplatform.ragCorpora.query`
- `aiplatform.ragCorpora.update`

`aiplatform. ragEngineConfigs. get`

`aiplatform.ragFiles.*`

- `aiplatform.ragFiles.delete`
- `aiplatform.ragFiles.get`
- `aiplatform.ragFiles.import`
- `aiplatform.ragFiles.list`
- `aiplatform.ragFiles.upload`

`aiplatform. reasoningEngineRuntimeRevisions.*`

- `aiplatform. reasoningEngineRuntimeRevisions. delete`
- `aiplatform. reasoningEngineRuntimeRevisions. get`
- `aiplatform. reasoningEngineRuntimeRevisions. list`
- `aiplatform. reasoningEngineRuntimeRevisions. query`

`aiplatform. reasoningEngines. create`

`aiplatform. reasoningEngines. delete`

`aiplatform. reasoningEngines. get`

`aiplatform. reasoningEngines. list`

`aiplatform. reasoningEngines. query`

`aiplatform. reasoningEngines. update`

`aiplatform.responses.*`

- `aiplatform.responses.delete`
- `aiplatform.responses.get`

`aiplatform. sandboxEnvironments.*`

- `aiplatform. sandboxEnvironments. create`
- `aiplatform. sandboxEnvironments. delete`
- `aiplatform. sandboxEnvironments. execute`
- `aiplatform. sandboxEnvironments. get`
- `aiplatform. sandboxEnvironments. list`

`aiplatform.schedules.*`

- `aiplatform.schedules.create`
- `aiplatform.schedules.delete`
- `aiplatform.schedules.get`
- `aiplatform.schedules.list`
- `aiplatform.schedules.update`

`aiplatform. semanticGovernancePolicies.*`

- `aiplatform. semanticGovernancePolicies. create`
- `aiplatform. semanticGovernancePolicies. delete`
- `aiplatform. semanticGovernancePolicies. get`
- `aiplatform. semanticGovernancePolicies. list`
- `aiplatform. semanticGovernancePolicies. update`

`aiplatform. semanticGovernancePolicyEngine.*`

- `aiplatform. semanticGovernancePolicyEngine. get`
- `aiplatform. semanticGovernancePolicyEngine. update`

`aiplatform.sessionEvents.*`

- `aiplatform. sessionEvents. append`
- `aiplatform.sessionEvents.list`

`aiplatform.sessions.*`

- `aiplatform.sessions.create`
- `aiplatform.sessions.delete`
- `aiplatform.sessions.get`
- `aiplatform.sessions.list`
- `aiplatform.sessions.run`
- `aiplatform.sessions.update`

`aiplatform.specialistPools.*`

- `aiplatform. specialistPools. create`
- `aiplatform. specialistPools. delete`
- `aiplatform.specialistPools.get`
- `aiplatform. specialistPools. list`
- `aiplatform. specialistPools. update`

`aiplatform.studies.*`

- `aiplatform.studies.create`
- `aiplatform.studies.delete`
- `aiplatform.studies.get`
- `aiplatform.studies.list`
- `aiplatform.studies.update`

`aiplatform. tensorboardExperiments.*`

- `aiplatform. tensorboardExperiments. create`
- `aiplatform. tensorboardExperiments. delete`
- `aiplatform. tensorboardExperiments. get`
- `aiplatform. tensorboardExperiments. list`
- `aiplatform. tensorboardExperiments. update`
- `aiplatform. tensorboardExperiments. write`

`aiplatform.tensorboardRuns.*`

- `aiplatform. tensorboardRuns. batchCreate`
- `aiplatform. tensorboardRuns. create`
- `aiplatform. tensorboardRuns. delete`
- `aiplatform.tensorboardRuns.get`
- `aiplatform. tensorboardRuns. list`
- `aiplatform. tensorboardRuns. update`
- `aiplatform. tensorboardRuns. write`

`aiplatform. tensorboardTimeSeries.*`

- `aiplatform. tensorboardTimeSeries. batchCreate`
- `aiplatform. tensorboardTimeSeries. batchRead`
- `aiplatform. tensorboardTimeSeries. create`
- `aiplatform. tensorboardTimeSeries. delete`
- `aiplatform. tensorboardTimeSeries. get`
- `aiplatform. tensorboardTimeSeries. list`
- `aiplatform. tensorboardTimeSeries. read`
- `aiplatform. tensorboardTimeSeries. update`

`aiplatform.tensorboards.create`

`aiplatform.tensorboards.delete`

`aiplatform.tensorboards.get`

`aiplatform.tensorboards.list`

`aiplatform.tensorboards.update`

`aiplatform.trainingPipelines.*`

- `aiplatform. trainingPipelines. cancel`
- `aiplatform. trainingPipelines. create`
- `aiplatform. trainingPipelines. delete`
- `aiplatform. trainingPipelines. get`
- `aiplatform. trainingPipelines. list`

`aiplatform.trials.*`

- `aiplatform.trials.create`
- `aiplatform.trials.delete`
- `aiplatform.trials.get`
- `aiplatform.trials.list`
- `aiplatform.trials.update`

`aiplatform.tuningJobs.*`

- `aiplatform.tuningJobs.cancel`
- `aiplatform.tuningJobs.create`
- `aiplatform.tuningJobs.delete`
- `aiplatform.tuningJobs.get`
- `aiplatform.tuningJobs.list`
- `aiplatform. tuningJobs. optimizePrompt`
- `aiplatform. tuningJobs. validateReinforcementTuningReward`
- `aiplatform. tuningJobs. vertexTune`

`aiplatform.voices.*`

- `aiplatform.voices.create`
- `aiplatform.voices.delete`
- `aiplatform.voices.get`
- `aiplatform.voices.list`

`artifactregistry. repositories. create`

`artifactregistry. repositories. downloadArtifacts`

`artifactregistry. repositories. get`

`artifactregistry. repositories. list`

`artifactregistry. repositories. uploadArtifacts`

`artifactregistry.tags.get`

`artifactregistry.versions.get`

`automl.datasets.export`

`automl.datasets.get`

`automl.datasets.list`

`automl.modelEvaluations.list`

`automl.models.get`

`automl.models.list`

`automl.operations.get`

`automl.tableSpecs.get`

`bigquery.datasets.create`

`bigquery.datasets.get`

`bigquery.jobs.create`

`bigquery.jobs.get`

`bigquery.models.create`

`bigquery.models.export`

`bigquery.models.getData`

`bigquery.objectRefs.read`

`bigquery.readsessions.create`

`bigquery.readsessions.getData`

`bigquery.tables.create`

`bigquery.tables.export`

`bigquery.tables.get`

`bigquery.tables.getData`

`bigquery.tables.list`

`bigquery.tables.update`

`bigquery.tables.updateData`

`bigtable.tables.get`

`bigtable.tables.list`

`bigtable.tables.readRows`

`binaryauthorization. policy. evaluatePolicy`

`cloudtrace.traces.get`

`cloudtrace.traces.list`

`compute.addresses.get`

`compute.addresses.list`

`compute.addresses.use`

`compute.addresses.useInternal`

`compute.disks.create`

`compute.disks.createSnapshot`

`compute.disks.createTagBinding`

`compute.disks.delete`

`compute.disks.get`

`compute.disks.setLabels`

`compute.disks.use`

`compute.disks.useReadOnly`

`compute.globalOperations.get`

`compute. instanceGroupManagers. update`

`compute.instances.attachDisk`

`compute.instances.create`

`compute. instances. createTagBinding`

`compute.instances.delete`

`compute. instances. deleteTagBinding`

`compute.instances.detachDisk`

`compute.instances.get`

`compute. instances. getGuestAttributes`

`compute.instances.list`

`compute.instances.setLabels`

`compute.instances.setMetadata`

`compute. instances. setServiceAccount`

`compute.instances.setTags`

`compute.instances.start`

`compute.instances.stop`

`compute.instances.update`

`compute.instances.useReadOnly`

`compute.machineTypes.get`

`compute.networks.get`

`compute.networks.use`

`compute.networks.useExternalIp`

`compute.snapshots.create`

`compute.snapshots.delete`

`compute.snapshots.useReadOnly`

`compute.subnetworks.get`

`compute.subnetworks.list`

`compute.subnetworks.use`

`compute. subnetworks. useExternalIp`

`compute.zoneOperations.get`

`dataflow.jobs.cancel`

`dataflow.jobs.create`

`dataflow.jobs.get`

`dataflow.jobs.list`

`dataflow.jobs.snapshot`

`dataflow.jobs.updateContents`

`dataflow.messages.list`

`dataflow.metrics.get`

`dataflow.snapshots.delete`

`dataflow.snapshots.get`

`dataflow.snapshots.list`

`datalabeling. annotateddatasets. get`

`datalabeling.datasets.export`

`datalabeling.datasets.get`

`datalabeling.datasets.list`

`datalabeling.operations.get`

`hypercomputecluster.clusters.*`

- `hypercomputecluster. clusters. create`
- `hypercomputecluster. clusters. delete`
- `hypercomputecluster. clusters. get`
- `hypercomputecluster. clusters. list`
- `hypercomputecluster. clusters. update`

`hypercomputecluster. locations.*`

- `hypercomputecluster. locations. get`
- `hypercomputecluster. locations. list`

`hypercomputecluster. operations.*`

- `hypercomputecluster. operations. cancel`
- `hypercomputecluster. operations. delete`
- `hypercomputecluster. operations. get`
- `hypercomputecluster. operations. list`

`iam.serviceAccounts.actAs`

`iam. serviceAccounts. getAccessToken`

`iam. serviceAccounts. getOpenIdToken`

`logging.links.*`

- `logging.links.create`
- `logging.links.delete`
- `logging.links.get`
- `logging.links.list`

`logging.logEntries.create`

`logging.logEntries.route`

`logging.operations.get`

`logging.operations.list`

`logging.views.access`

`logging.views.get`

`ml.models.list`

`ml.operations.get`

`ml.versions.get`

`ml.versions.list`

`monitoring. metricDescriptors. create`

`monitoring. metricDescriptors. get`

`monitoring. metricDescriptors. list`

`monitoring. monitoredResourceDescriptors.*`

- `monitoring. monitoredResourceDescriptors. get`
- `monitoring. monitoredResourceDescriptors. list`

`monitoring. notificationChannels. get`

`monitoring.timeSeries.create`

`networkservices. agentGateways. get`

`networkservices. agentGateways. use`

`networkservices. extensionBindings.*`

- `networkservices. extensionBindings. create`
- `networkservices. extensionBindings. delete`
- `networkservices. extensionBindings. get`
- `networkservices. extensionBindings. list`
- `networkservices. extensionBindings. update`

`networkservices.operations.get`

`notebooks.instances.create`

`notebooks.instances.delete`

`notebooks.instances.get`

`observability.links.create`

`observability.links.delete`

`observability.links.get`

`observability.links.list`

`observability.operations.get`

`observability.operations.list`

`resourcemanager.projects.get`

`resourcemanager.projects.list`

`resourcemanager.tagKeys.get`

`resourcemanager. tagValueBindings.*`

- `resourcemanager. tagValueBindings. create`
- `resourcemanager. tagValueBindings. delete`

`resourcemanager.tagValues.get`

`run.executions.delete`

`run.executions.get`

`run.jobs.create`

`run.jobs.delete`

`run.jobs.get`

`run.jobs.run`

`run.jobs.update`

`run.operations.delete`

`run.operations.get`

`run.routes.invoke`

`run.services.create`

`run.services.delete`

`run.services.get`

`servicemanagement. services. report`

`serviceusage. catalogs. listMembers`

`serviceusage. consumerpolicy. analyze`

`serviceusage. consumerpolicy. get`

`serviceusage. effectivepolicy. get`

`serviceusage.groups.*`

- `serviceusage.groups.list`
- `serviceusage. groups. listExpandedMembers`
- `serviceusage. groups. listMembers`

`serviceusage.services.list`

`serviceusage.services.listApis`

`serviceusage. services. listDependentServices`

`serviceusage.services.use`

`serviceusage.values.test`

`storage.buckets.create`

`storage.buckets.delete`

`storage.buckets.get`

`storage.buckets.list`

`storage.folders.create`

`storage.folders.delete`

`storage.folders.get`

`storage.folders.list`

`storage.objects.create`

`storage.objects.delete`

`storage.objects.get`

`storage.objects.list`

`storage.objects.update`

Vertex AI RAG Data Service Agent

( `roles/ aiplatform.ragServiceAgent` )

Vertex AI Service Agent used by Vertex RAG to access user imported data, Vertex AI, Document AI processors, and Vector Search in the project

> **Warning:** Do not grant service agent roles to any principals except [service agents](https://docs.cloud.google.com/iam/docs/service-agents) .

`aiplatform.endpoints.get`

`aiplatform.endpoints.predict`

`aiplatform.featureViews.get`

`aiplatform.featureViews.list`

`aiplatform.featureViews.sync`

`aiplatform.featureViews.update`

`aiplatform.indexEndpoints.*`

- `aiplatform. indexEndpoints. create`
- `aiplatform. indexEndpoints. delete`
- `aiplatform. indexEndpoints. deploy`
- `aiplatform.indexEndpoints.get`
- `aiplatform.indexEndpoints.list`
- `aiplatform. indexEndpoints. queryVectors`
- `aiplatform. indexEndpoints. undeploy`
- `aiplatform. indexEndpoints. update`

`aiplatform.indexes.*`

- `aiplatform.indexes.create`
- `aiplatform.indexes.delete`
- `aiplatform.indexes.get`
- `aiplatform.indexes.list`
- `aiplatform.indexes.update`

`aiplatform.models.get`

`aiplatform.ragCorpora.get`

`aiplatform.ragCorpora.list`

`aiplatform.ragCorpora.query`

`aiplatform.ragFiles.get`

`aiplatform.ragFiles.list`

`bigquery.datasets.create`

`bigquery.datasets.get`

`bigquery.jobs.create`

`bigquery.jobs.get`

`bigquery.readsessions.create`

`bigquery.readsessions.getData`

`bigquery.tables.create`

`bigquery.tables.createSnapshot`

`bigquery.tables.deleteSnapshot`

`bigquery.tables.export`

`bigquery.tables.get`

`bigquery.tables.getData`

`bigquery. tables. restoreSnapshot`

`bigquery.tables.update`

`bigquery.tables.updateData`

`documentai. processorVersions. processOnline`

`documentai.processors.get`

`documentai. processors. processOnline`

`logging.logEntries.create`

`logging.logEntries.route`

`storage.buckets.get`

`storage.buckets.list`

`storage.objects.get`

`storage.objects.list`

`vectorsearch.collections.*`

- `vectorsearch. collections. create`
- `vectorsearch. collections. delete`
- `vectorsearch.collections.get`
- `vectorsearch.collections.list`
- `vectorsearch. collections. update`

`vectorsearch. dataObjects. create`

`vectorsearch. dataObjects. delete`

`vectorsearch.dataObjects.get`

`vectorsearch. dataObjects. import`

`vectorsearch.dataObjects.query`

`vectorsearch. dataObjects. search`

`vectorsearch. dataObjects. update`

`vectorsearch.indexes.create`

`vectorsearch.indexes.delete`

`vectorsearch.indexes.get`

`vectorsearch.indexes.list`

`vectorsearch.operations.get`

`vectorsearch.operations.list`

Vertex AI Custom Code Service Agent

( `roles/ aiplatform.customCodeServiceAgent` )

Gives Vertex AI Custom Code the proper permissions. The aiplatform.customJobs.create IAM permission is highly privileged. Through Vertex AI Custom Training jobs, it effectively grants editor-level access to other services activated for the consumer project, such as GCS and BigQuery.

> **Warning:** Do not grant service agent roles to any principals except [service agents](https://docs.cloud.google.com/iam/docs/service-agents) .

`aiplatform. agentAnomalyDetectionScopes.*`

- `aiplatform. agentAnomalyDetectionScopes. create`
- `aiplatform. agentAnomalyDetectionScopes. delete`
- `aiplatform. agentAnomalyDetectionScopes. get`
- `aiplatform. agentAnomalyDetectionScopes. list`

`aiplatform.agentExamples.*`

- `aiplatform. agentExamples. create`
- `aiplatform. agentExamples. delete`
- `aiplatform.agentExamples.get`
- `aiplatform.agentExamples.list`
- `aiplatform. agentExamples. update`

`aiplatform.agents.create`

`aiplatform.agents.search`

`aiplatform. analyzedInvocations.*`

- `aiplatform. analyzedInvocations. get`
- `aiplatform. analyzedInvocations. list`

`aiplatform.analyzedSessions.*`

- `aiplatform. analyzedSessions. aggregate`
- `aiplatform. analyzedSessions. get`
- `aiplatform. analyzedSessions. list`

`aiplatform.annotationSpecs.*`

- `aiplatform. annotationSpecs. create`
- `aiplatform. annotationSpecs. delete`
- `aiplatform.annotationSpecs.get`
- `aiplatform. annotationSpecs. list`
- `aiplatform. annotationSpecs. update`

`aiplatform.annotations.*`

- `aiplatform.annotations.create`
- `aiplatform.annotations.delete`
- `aiplatform.annotations.get`
- `aiplatform.annotations.list`
- `aiplatform.annotations.update`

`aiplatform.apps.*`

- `aiplatform.apps.create`
- `aiplatform.apps.delete`
- `aiplatform.apps.get`
- `aiplatform.apps.list`
- `aiplatform.apps.update`

`aiplatform.artifacts.*`

- `aiplatform.artifacts.create`
- `aiplatform.artifacts.delete`
- `aiplatform.artifacts.get`
- `aiplatform.artifacts.list`
- `aiplatform.artifacts.update`

`aiplatform.backtests.*`

- `aiplatform.backtests.create`
- `aiplatform.backtests.get`
- `aiplatform.backtests.list`

`aiplatform. batchPredictionJobs.*`

- `aiplatform. batchPredictionJobs. cancel`
- `aiplatform. batchPredictionJobs. create`
- `aiplatform. batchPredictionJobs. delete`
- `aiplatform. batchPredictionJobs. get`
- `aiplatform. batchPredictionJobs. list`

`aiplatform.cacheConfigs.get`

`aiplatform.cachedContents.*`

- `aiplatform. cachedContents. create`
- `aiplatform. cachedContents. delete`
- `aiplatform.cachedContents.get`
- `aiplatform.cachedContents.list`
- `aiplatform. cachedContents. update`

`aiplatform.claudeFiles.*`

- `aiplatform.claudeFiles.create`
- `aiplatform.claudeFiles.delete`
- `aiplatform. claudeFiles. download`
- `aiplatform.claudeFiles.get`
- `aiplatform.claudeFiles.list`

`aiplatform.consents.get`

`aiplatform.contexts.*`

- `aiplatform. contexts. addContextArtifactsAndExecutions`
- `aiplatform. contexts. addContextChildren`
- `aiplatform.contexts.create`
- `aiplatform.contexts.delete`
- `aiplatform.contexts.get`
- `aiplatform.contexts.list`
- `aiplatform. contexts. queryContextLineageSubgraph`
- `aiplatform.contexts.update`

`aiplatform.customJobs.*`

- `aiplatform.customJobs.cancel`
- `aiplatform.customJobs.create`
- `aiplatform.customJobs.delete`
- `aiplatform.customJobs.get`
- `aiplatform.customJobs.list`

`aiplatform.dataItems.*`

- `aiplatform.dataItems.create`
- `aiplatform.dataItems.delete`
- `aiplatform.dataItems.get`
- `aiplatform.dataItems.list`
- `aiplatform.dataItems.update`

`aiplatform.dataLabelingJobs.*`

- `aiplatform. dataLabelingJobs. cancel`
- `aiplatform. dataLabelingJobs. create`
- `aiplatform. dataLabelingJobs. delete`
- `aiplatform. dataLabelingJobs. get`
- `aiplatform. dataLabelingJobs. list`

`aiplatform.datasetVersions.*`

- `aiplatform. datasetVersions. create`
- `aiplatform. datasetVersions. delete`
- `aiplatform.datasetVersions.get`
- `aiplatform. datasetVersions. list`
- `aiplatform. datasetVersions. restore`

`aiplatform.datasets.*`

- `aiplatform.datasets.create`
- `aiplatform.datasets.delete`
- `aiplatform.datasets.export`
- `aiplatform.datasets.get`
- `aiplatform.datasets.import`
- `aiplatform.datasets.list`
- `aiplatform.datasets.update`

`aiplatform. deploymentResourcePools.*`

- `aiplatform. deploymentResourcePools. create`
- `aiplatform. deploymentResourcePools. delete`
- `aiplatform. deploymentResourcePools. get`
- `aiplatform. deploymentResourcePools. list`
- `aiplatform. deploymentResourcePools. queryDeployedModels`
- `aiplatform. deploymentResourcePools. update`

`aiplatform.detectors.*`

- `aiplatform.detectors.create`
- `aiplatform.detectors.delete`
- `aiplatform.detectors.disable`
- `aiplatform.detectors.enable`
- `aiplatform.detectors.get`
- `aiplatform.detectors.list`
- `aiplatform.detectors.update`

`aiplatform. edgeDeploymentJobs.*`

- `aiplatform. edgeDeploymentJobs. create`
- `aiplatform. edgeDeploymentJobs. delete`
- `aiplatform. edgeDeploymentJobs. get`
- `aiplatform. edgeDeploymentJobs. list`

`aiplatform. edgeDeviceDebugInfo. get`

`aiplatform.edgeDevices.*`

- `aiplatform.edgeDevices.create`
- `aiplatform.edgeDevices.delete`
- `aiplatform.edgeDevices.get`
- `aiplatform.edgeDevices.list`
- `aiplatform.edgeDevices.update`

`aiplatform.endpoints.create`

`aiplatform.endpoints.delete`

`aiplatform.endpoints.deploy`

`aiplatform.endpoints.explain`

`aiplatform. endpoints. fetchPublisherModelConfig`

`aiplatform.endpoints.get`

`aiplatform. endpoints. getIamPolicy`

`aiplatform.endpoints.list`

`aiplatform.endpoints.predict`

`aiplatform. endpoints. setPublisherModelConfig`

`aiplatform.endpoints.undeploy`

`aiplatform.endpoints.update`

`aiplatform.entityTypes.create`

`aiplatform.entityTypes.delete`

`aiplatform. entityTypes. deleteFeatureValues`

`aiplatform. entityTypes. exportFeatureValues`

`aiplatform.entityTypes.get`

`aiplatform. entityTypes. getIamPolicy`

`aiplatform. entityTypes. importFeatureValues`

`aiplatform.entityTypes.list`

`aiplatform. entityTypes. readFeatureValues`

`aiplatform. entityTypes. streamingReadFeatureValues`

`aiplatform.entityTypes.update`

`aiplatform. entityTypes. writeFeatureValues`

`aiplatform. evaluationExperiments.*`

- `aiplatform. evaluationExperiments. create`
- `aiplatform. evaluationExperiments. delete`
- `aiplatform. evaluationExperiments. get`
- `aiplatform. evaluationExperiments. list`
- `aiplatform. evaluationExperiments. update`

`aiplatform. evaluationItemRevisions. get`

`aiplatform.evaluationItems.*`

- `aiplatform. evaluationItems. create`
- `aiplatform. evaluationItems. delete`
- `aiplatform.evaluationItems.get`
- `aiplatform. evaluationItems. list`
- `aiplatform. evaluationItems. update`

`aiplatform.evaluationMetrics.*`

- `aiplatform. evaluationMetrics. create`
- `aiplatform. evaluationMetrics. delete`
- `aiplatform. evaluationMetrics. get`
- `aiplatform. evaluationMetrics. list`

`aiplatform.evaluationRuns.*`

- `aiplatform. evaluationRuns. cancel`
- `aiplatform. evaluationRuns. create`
- `aiplatform. evaluationRuns. delete`
- `aiplatform. evaluationRuns. execute`
- `aiplatform.evaluationRuns.get`
- `aiplatform.evaluationRuns.list`
- `aiplatform. evaluationRuns. update`

`aiplatform. evaluationSetRevisions.*`

- `aiplatform. evaluationSetRevisions. delete`
- `aiplatform. evaluationSetRevisions. get`

`aiplatform.evaluationSets.*`

- `aiplatform. evaluationSets. create`
- `aiplatform. evaluationSets. delete`
- `aiplatform.evaluationSets.get`
- `aiplatform. evaluationSets. import`
- `aiplatform.evaluationSets.list`
- `aiplatform. evaluationSets. update`

`aiplatform.exampleStores.*`

- `aiplatform. exampleStores. create`
- `aiplatform. exampleStores. delete`
- `aiplatform.exampleStores.get`
- `aiplatform.exampleStores.list`
- `aiplatform. exampleStores. readExample`
- `aiplatform. exampleStores. update`
- `aiplatform. exampleStores. writeExample`

`aiplatform.executions.*`

- `aiplatform. executions. addExecutionEvents`
- `aiplatform.executions.create`
- `aiplatform.executions.delete`
- `aiplatform.executions.get`
- `aiplatform.executions.list`
- `aiplatform. executions. queryExecutionInputsAndOutputs`
- `aiplatform.executions.update`

`aiplatform.extensions.*`

- `aiplatform.extensions.delete`
- `aiplatform.extensions.execute`
- `aiplatform.extensions.get`
- `aiplatform.extensions.import`
- `aiplatform.extensions.list`
- `aiplatform.extensions.update`

`aiplatform. featureGroups. create`

`aiplatform. featureGroups. delete`

`aiplatform.featureGroups.get`

`aiplatform. featureGroups. getIamPolicy`

`aiplatform.featureGroups.list`

`aiplatform. featureGroups. update`

`aiplatform. featureMonitorJobs.*`

- `aiplatform. featureMonitorJobs. create`
- `aiplatform. featureMonitorJobs. get`
- `aiplatform. featureMonitorJobs. list`

`aiplatform.featureMonitors.*`

- `aiplatform. featureMonitors. create`
- `aiplatform. featureMonitors. delete`
- `aiplatform.featureMonitors.get`
- `aiplatform. featureMonitors. list`
- `aiplatform. featureMonitors. update`

`aiplatform. featureOnlineStores. create`

`aiplatform. featureOnlineStores. delete`

`aiplatform. featureOnlineStores. get`

`aiplatform. featureOnlineStores. getIamPolicy`

`aiplatform. featureOnlineStores. list`

`aiplatform. featureOnlineStores. update`

`aiplatform.featureViewSyncs.*`

- `aiplatform. featureViewSyncs. get`
- `aiplatform. featureViewSyncs. list`

`aiplatform.featureViews.create`

`aiplatform.featureViews.delete`

`aiplatform. featureViews. directWrite`

`aiplatform. featureViews. fetchFeatureValues`

`aiplatform.featureViews.get`

`aiplatform. featureViews. getIamPolicy`

`aiplatform.featureViews.list`

`aiplatform. featureViews. searchNearestEntities`

`aiplatform.featureViews.sync`

`aiplatform.featureViews.update`

`aiplatform.features.*`

- `aiplatform.features.create`
- `aiplatform.features.delete`
- `aiplatform.features.get`
- `aiplatform.features.list`
- `aiplatform.features.update`

`aiplatform. featurestores. batchReadFeatureValues`

`aiplatform. featurestores. create`

`aiplatform. featurestores. delete`

`aiplatform. featurestores. exportFeatures`

`aiplatform.featurestores.get`

`aiplatform. featurestores. getIamPolicy`

`aiplatform. featurestores. importFeatures`

`aiplatform.featurestores.list`

`aiplatform. featurestores. readFeatures`

`aiplatform. featurestores. update`

`aiplatform. featurestores. writeFeatures`

`aiplatform.humanInTheLoops.*`

- `aiplatform. humanInTheLoops. cancel`
- `aiplatform. humanInTheLoops. create`
- `aiplatform. humanInTheLoops. delete`
- `aiplatform.humanInTheLoops.get`
- `aiplatform. humanInTheLoops. list`
- `aiplatform. humanInTheLoops. queryAnnotationStats`
- `aiplatform. humanInTheLoops. send`
- `aiplatform. humanInTheLoops. update`

`aiplatform. hyperparameterTuningJobs.*`

- `aiplatform. hyperparameterTuningJobs. cancel`
- `aiplatform. hyperparameterTuningJobs. create`
- `aiplatform. hyperparameterTuningJobs. delete`
- `aiplatform. hyperparameterTuningJobs. get`
- `aiplatform. hyperparameterTuningJobs. list`

`aiplatform.indexEndpoints.*`

- `aiplatform. indexEndpoints. create`
- `aiplatform. indexEndpoints. delete`
- `aiplatform. indexEndpoints. deploy`
- `aiplatform.indexEndpoints.get`
- `aiplatform.indexEndpoints.list`
- `aiplatform. indexEndpoints. queryVectors`
- `aiplatform. indexEndpoints. undeploy`
- `aiplatform. indexEndpoints. update`

`aiplatform.indexes.*`

- `aiplatform.indexes.create`
- `aiplatform.indexes.delete`
- `aiplatform.indexes.get`
- `aiplatform.indexes.list`
- `aiplatform.indexes.update`

`aiplatform.interactions.*`

- `aiplatform.interactions.cancel`
- `aiplatform.interactions.create`
- `aiplatform.interactions.delete`
- `aiplatform.interactions.get`
- `aiplatform.interactions.list`

`aiplatform.locations.*`

- `aiplatform. locations. evaluateInstances`
- `aiplatform.locations.get`
- `aiplatform.locations.list`

`aiplatform.memories.*`

- `aiplatform.memories.create`
- `aiplatform.memories.delete`
- `aiplatform.memories.generate`
- `aiplatform.memories.get`
- `aiplatform.memories.list`
- `aiplatform.memories.retrieve`
- `aiplatform.memories.update`

`aiplatform.memoryBanks.*`

- `aiplatform.memoryBanks.create`
- `aiplatform.memoryBanks.delete`
- `aiplatform.memoryBanks.get`
- `aiplatform.memoryBanks.list`
- `aiplatform.memoryBanks.update`

`aiplatform.memoryRevisions.*`

- `aiplatform.memoryRevisions.get`
- `aiplatform. memoryRevisions. list`
- `aiplatform. memoryRevisions. rollback`

`aiplatform.metadataSchemas.*`

- `aiplatform. metadataSchemas. create`
- `aiplatform. metadataSchemas. delete`
- `aiplatform.metadataSchemas.get`
- `aiplatform. metadataSchemas. list`

`aiplatform.metadataStores.*`

- `aiplatform. metadataStores. create`
- `aiplatform. metadataStores. delete`
- `aiplatform.metadataStores.get`
- `aiplatform.metadataStores.list`

`aiplatform. migratableResources. search`

`aiplatform. modelDeploymentMonitoringJobs.*`

- `aiplatform. modelDeploymentMonitoringJobs. create`
- `aiplatform. modelDeploymentMonitoringJobs. delete`
- `aiplatform. modelDeploymentMonitoringJobs. get`
- `aiplatform. modelDeploymentMonitoringJobs. list`
- `aiplatform. modelDeploymentMonitoringJobs. pause`
- `aiplatform. modelDeploymentMonitoringJobs. resume`
- `aiplatform. modelDeploymentMonitoringJobs. searchStatsAnomalies`
- `aiplatform. modelDeploymentMonitoringJobs. update`

`aiplatform. modelEvaluationSlices.*`

- `aiplatform. modelEvaluationSlices. get`
- `aiplatform. modelEvaluationSlices. import`
- `aiplatform. modelEvaluationSlices. list`

`aiplatform.modelEvaluations.*`

- `aiplatform. modelEvaluations. exportEvaluatedDataItems`
- `aiplatform. modelEvaluations. get`
- `aiplatform. modelEvaluations. import`
- `aiplatform. modelEvaluations. list`

`aiplatform. modelMonitoringJobs.*`

- `aiplatform. modelMonitoringJobs. create`
- `aiplatform. modelMonitoringJobs. delete`
- `aiplatform. modelMonitoringJobs. get`
- `aiplatform. modelMonitoringJobs. list`

`aiplatform.modelMonitors.*`

- `aiplatform. modelMonitors. create`
- `aiplatform. modelMonitors. delete`
- `aiplatform.modelMonitors.get`
- `aiplatform.modelMonitors.list`
- `aiplatform. modelMonitors. searchModelMonitoringAlerts`
- `aiplatform. modelMonitors. searchModelMonitoringStats`
- `aiplatform. modelMonitors. update`

`aiplatform.models.*`

- `aiplatform.models.delete`
- `aiplatform.models.export`
- `aiplatform.models.get`
- `aiplatform.models.list`
- `aiplatform.models.update`
- `aiplatform.models.upload`

`aiplatform. monitoredAgents. disable`

`aiplatform. monitoredAgents. enable`

`aiplatform.monitoredAgents.get`

`aiplatform. monitoredAgents. list`

`aiplatform.nasJobs.*`

- `aiplatform.nasJobs.cancel`
- `aiplatform.nasJobs.create`
- `aiplatform.nasJobs.delete`
- `aiplatform.nasJobs.get`
- `aiplatform.nasJobs.list`

`aiplatform.nasTrialDetails.*`

- `aiplatform.nasTrialDetails.get`
- `aiplatform. nasTrialDetails. list`

`aiplatform. notebookExecutionJobs.*`

- `aiplatform. notebookExecutionJobs. create`
- `aiplatform. notebookExecutionJobs. delete`
- `aiplatform. notebookExecutionJobs. get`
- `aiplatform. notebookExecutionJobs. list`

`aiplatform. notebookRuntimeTemplates. apply`

`aiplatform. notebookRuntimeTemplates. create`

`aiplatform. notebookRuntimeTemplates. delete`

`aiplatform. notebookRuntimeTemplates. get`

`aiplatform. notebookRuntimeTemplates. getIamPolicy`

`aiplatform. notebookRuntimeTemplates. list`

`aiplatform. notebookRuntimeTemplates. update`

`aiplatform.notebookRuntimes.*`

- `aiplatform. notebookRuntimes. assign`
- `aiplatform. notebookRuntimes. delete`
- `aiplatform. notebookRuntimes. get`
- `aiplatform. notebookRuntimes. list`
- `aiplatform. notebookRuntimes. start`
- `aiplatform. notebookRuntimes. update`
- `aiplatform. notebookRuntimes. upgrade`

`aiplatform.onlineEvaluators.*`

- `aiplatform. onlineEvaluators. create`
- `aiplatform. onlineEvaluators. delete`
- `aiplatform. onlineEvaluators. get`
- `aiplatform. onlineEvaluators. list`
- `aiplatform. onlineEvaluators. update`

`aiplatform.operations.list`

`aiplatform. persistentResources. get`

`aiplatform. persistentResources. list`

`aiplatform.pipelineJobs.*`

- `aiplatform.pipelineJobs.cancel`
- `aiplatform.pipelineJobs.create`
- `aiplatform.pipelineJobs.delete`
- `aiplatform.pipelineJobs.get`
- `aiplatform.pipelineJobs.list`

`aiplatform. provisionedThroughputRevisions.*`

- `aiplatform. provisionedThroughputRevisions. get`
- `aiplatform. provisionedThroughputRevisions. list`

`aiplatform. provisionedThroughputs. get`

`aiplatform. provisionedThroughputs. list`

`aiplatform.ragCorpora.*`

- `aiplatform.ragCorpora.create`
- `aiplatform.ragCorpora.delete`
- `aiplatform.ragCorpora.get`
- `aiplatform.ragCorpora.list`
- `aiplatform.ragCorpora.query`
- `aiplatform.ragCorpora.update`

`aiplatform. ragEngineConfigs. get`

`aiplatform.ragFiles.*`

- `aiplatform.ragFiles.delete`
- `aiplatform.ragFiles.get`
- `aiplatform.ragFiles.import`
- `aiplatform.ragFiles.list`
- `aiplatform.ragFiles.upload`

`aiplatform. reasoningEngineRuntimeRevisions.*`

- `aiplatform. reasoningEngineRuntimeRevisions. delete`
- `aiplatform. reasoningEngineRuntimeRevisions. get`
- `aiplatform. reasoningEngineRuntimeRevisions. list`
- `aiplatform. reasoningEngineRuntimeRevisions. query`

`aiplatform. reasoningEngines. create`

`aiplatform. reasoningEngines. delete`

`aiplatform. reasoningEngines. get`

`aiplatform. reasoningEngines. list`

`aiplatform. reasoningEngines. query`

`aiplatform. reasoningEngines. update`

`aiplatform.responses.*`

- `aiplatform.responses.delete`
- `aiplatform.responses.get`

`aiplatform. sandboxEnvironments.*`

- `aiplatform. sandboxEnvironments. create`
- `aiplatform. sandboxEnvironments. delete`
- `aiplatform. sandboxEnvironments. execute`
- `aiplatform. sandboxEnvironments. get`
- `aiplatform. sandboxEnvironments. list`

`aiplatform.schedules.*`

- `aiplatform.schedules.create`
- `aiplatform.schedules.delete`
- `aiplatform.schedules.get`
- `aiplatform.schedules.list`
- `aiplatform.schedules.update`

`aiplatform. semanticGovernancePolicies.*`

- `aiplatform. semanticGovernancePolicies. create`
- `aiplatform. semanticGovernancePolicies. delete`
- `aiplatform. semanticGovernancePolicies. get`
- `aiplatform. semanticGovernancePolicies. list`
- `aiplatform. semanticGovernancePolicies. update`

`aiplatform. semanticGovernancePolicyEngine.*`

- `aiplatform. semanticGovernancePolicyEngine. get`
- `aiplatform. semanticGovernancePolicyEngine. update`

`aiplatform.sessionEvents.*`

- `aiplatform. sessionEvents. append`
- `aiplatform.sessionEvents.list`

`aiplatform.sessions.*`

- `aiplatform.sessions.create`
- `aiplatform.sessions.delete`
- `aiplatform.sessions.get`
- `aiplatform.sessions.list`
- `aiplatform.sessions.run`
- `aiplatform.sessions.update`

`aiplatform.specialistPools.*`

- `aiplatform. specialistPools. create`
- `aiplatform. specialistPools. delete`
- `aiplatform.specialistPools.get`
- `aiplatform. specialistPools. list`
- `aiplatform. specialistPools. update`

`aiplatform.studies.*`

- `aiplatform.studies.create`
- `aiplatform.studies.delete`
- `aiplatform.studies.get`
- `aiplatform.studies.list`
- `aiplatform.studies.update`

`aiplatform. tensorboardExperiments.*`

- `aiplatform. tensorboardExperiments. create`
- `aiplatform. tensorboardExperiments. delete`
- `aiplatform. tensorboardExperiments. get`
- `aiplatform. tensorboardExperiments. list`
- `aiplatform. tensorboardExperiments. update`
- `aiplatform. tensorboardExperiments. write`

`aiplatform.tensorboardRuns.*`

- `aiplatform. tensorboardRuns. batchCreate`
- `aiplatform. tensorboardRuns. create`
- `aiplatform. tensorboardRuns. delete`
- `aiplatform.tensorboardRuns.get`
- `aiplatform. tensorboardRuns. list`
- `aiplatform. tensorboardRuns. update`
- `aiplatform. tensorboardRuns. write`

`aiplatform. tensorboardTimeSeries.*`

- `aiplatform. tensorboardTimeSeries. batchCreate`
- `aiplatform. tensorboardTimeSeries. batchRead`
- `aiplatform. tensorboardTimeSeries. create`
- `aiplatform. tensorboardTimeSeries. delete`
- `aiplatform. tensorboardTimeSeries. get`
- `aiplatform. tensorboardTimeSeries. list`
- `aiplatform. tensorboardTimeSeries. read`
- `aiplatform. tensorboardTimeSeries. update`

`aiplatform.tensorboards.create`

`aiplatform.tensorboards.delete`

`aiplatform.tensorboards.get`

`aiplatform.tensorboards.list`

`aiplatform.tensorboards.update`

`aiplatform.trainingPipelines.*`

- `aiplatform. trainingPipelines. cancel`
- `aiplatform. trainingPipelines. create`
- `aiplatform. trainingPipelines. delete`
- `aiplatform. trainingPipelines. get`
- `aiplatform. trainingPipelines. list`

`aiplatform.trials.*`

- `aiplatform.trials.create`
- `aiplatform.trials.delete`
- `aiplatform.trials.get`
- `aiplatform.trials.list`
- `aiplatform.trials.update`

`aiplatform.tuningJobs.*`

- `aiplatform.tuningJobs.cancel`
- `aiplatform.tuningJobs.create`
- `aiplatform.tuningJobs.delete`
- `aiplatform.tuningJobs.get`
- `aiplatform.tuningJobs.list`
- `aiplatform. tuningJobs. optimizePrompt`
- `aiplatform. tuningJobs. validateReinforcementTuningReward`
- `aiplatform. tuningJobs. vertexTune`

`aiplatform.voices.*`

- `aiplatform.voices.create`
- `aiplatform.voices.delete`
- `aiplatform.voices.get`
- `aiplatform.voices.list`

`artifactregistry. repositories. downloadArtifacts`

`artifactregistry. repositories. get`

`artifactregistry. repositories. list`

`artifactregistry.tags.get`

`artifactregistry.versions.get`

`bigquery.datasets.create`

`bigquery.datasets.get`

`bigquery.jobs.create`

`bigquery.jobs.get`

`bigquery.readsessions.create`

`bigquery.readsessions.getData`

`bigquery.tables.create`

`bigquery.tables.export`

`bigquery.tables.get`

`bigquery.tables.getData`

`bigquery.tables.update`

`bigquery.tables.updateData`

`cloudtrace.traces.list`

`iam.serviceAccounts.get`

`iam.serviceAccounts.list`

`logging.logEntries.create`

`logging.logEntries.route`

`logging.views.access`

`logging.views.get`

`monitoring. metricDescriptors. create`

`monitoring. metricDescriptors. get`

`monitoring. metricDescriptors. list`

`monitoring. monitoredResourceDescriptors.*`

- `monitoring. monitoredResourceDescriptors. get`
- `monitoring. monitoredResourceDescriptors. list`

`monitoring.timeSeries.create`

`observability.views.access`

`resourcemanager.projects.get`

`resourcemanager.projects.list`

`servicemanagement. services. report`

`serviceusage.services.use`

`storage.buckets.create`

`storage.buckets.delete`

`storage.buckets.get`

`storage.buckets.list`

`storage.objects.create`

`storage.objects.delete`

`storage.objects.get`

`storage.objects.list`

`storage.objects.update`

Vertex AI Extension Service Agent

( `roles/ aiplatform.extensionServiceAgent` )

Gives Vertex AI Extension the permissions it needs to function.

> **Warning:** Do not grant service agent roles to any principals except [service agents](https://docs.cloud.google.com/iam/docs/service-agents) .

`aiplatform.endpoints.predict`

`aiplatform.locations.get`

`aiplatform.ragCorpora.query`

`discoveryengine. servingConfigs. search`

`iam. serviceAccounts. getAccessToken`

`iam. serviceAccounts. getOpenIdToken`

`logging.logEntries.create`

`logging.logEntries.route`

`serviceusage.services.use`

`storage.objects.get`

AI Platform Notebooks Service Agent

( `roles/ notebooks.serviceAgent` )

Provide access for notebooks service agent to manage notebook instances in user projects

> **Warning:** Do not grant service agent roles to any principals except [service agents](https://docs.cloud.google.com/iam/docs/service-agents) .

`aiplatform.customJobs.cancel`

`aiplatform.customJobs.create`

`aiplatform.customJobs.get`

`aiplatform.customJobs.list`

`aiplatform. notebookExecutionJobs.*`

- `aiplatform. notebookExecutionJobs. create`
- `aiplatform. notebookExecutionJobs. delete`
- `aiplatform. notebookExecutionJobs. get`
- `aiplatform. notebookExecutionJobs. list`

`aiplatform. notebookRuntimes. get`

`aiplatform.operations.list`

`aiplatform.pipelineJobs.create`

`aiplatform.schedules.*`

- `aiplatform.schedules.create`
- `aiplatform.schedules.delete`
- `aiplatform.schedules.get`
- `aiplatform.schedules.list`
- `aiplatform.schedules.update`

`backupdr. backupPlanAssociations. createForComputeDisk`

`backupdr. backupPlanAssociations. createForComputeInstance`

`backupdr. backupPlanAssociations. deleteForComputeDisk`

`backupdr. backupPlanAssociations. deleteForComputeInstance`

`backupdr. backupPlanAssociations. fetchForComputeDisk`

`backupdr. backupPlanAssociations. getForComputeDisk`

`backupdr. backupPlanAssociations. list`

`backupdr. backupPlanAssociations. triggerBackupForComputeDisk`

`backupdr. backupPlanAssociations. triggerBackupForComputeInstance`

`backupdr. backupPlanAssociations. updateForComputeDisk`

`backupdr. backupPlanAssociations. updateForComputeInstance`

`backupdr.backupPlans.get`

`backupdr.backupPlans.list`

`backupdr. backupPlans. useForComputeDisk`

`backupdr. backupPlans. useForComputeInstance`

`backupdr.backupVaults.get`

`backupdr.backupVaults.list`

`backupdr.locations.list`

`backupdr.operations.get`

`backupdr.operations.list`

`backupdr. serviceConfig. initialize`

`compute. acceleratorInterconnectMemberInstances. list`

`compute. acceleratorInterconnects. get`

`compute. acceleratorInterconnects. list`

`compute. acceleratorInterconnects. queryFormability`

`compute. acceleratorPodControllers. get`

`compute. acceleratorPodControllers. list`

`compute.acceleratorTypes.*`

- `compute.acceleratorTypes.get`
- `compute.acceleratorTypes.list`

`compute. addresses. createInternal`

`compute. addresses. deleteInternal`

`compute.addresses.get`

`compute.addresses.list`

`compute. addresses. listEffectiveTags`

`compute. addresses. listTagBindings`

`compute.addresses.use`

`compute.addresses.useInternal`

`compute.advice.capacity`

`compute.advice.capacityHistory`

`compute.autoscalers.*`

- `compute.autoscalers.create`
- `compute.autoscalers.delete`
- `compute.autoscalers.get`
- `compute.autoscalers.list`
- `compute.autoscalers.update`

`compute.backendBuckets.get`

`compute. backendBuckets. getIamPolicy`

`compute.backendBuckets.list`

`compute. backendBuckets. listEffectiveTags`

`compute. backendBuckets. listTagBindings`

`compute.backendServices.get`

`compute. backendServices. getIamPolicy`

`compute.backendServices.list`

`compute. backendServices. listEffectiveTags`

`compute. backendServices. listTagBindings`

`compute.commitments.get`

`compute.commitments.list`

`compute. commitments. listEffectiveTags`

`compute. commitments. listTagBindings`

`compute.crossSiteNetworks.get`

`compute.crossSiteNetworks.list`

`compute.dhcpOptionsConfigs.get`

`compute. dhcpOptionsConfigs. list`

`compute.diskSettings.get`

`compute.diskTypes.*`

- `compute.diskTypes.get`
- `compute.diskTypes.list`

`compute.disks.*`

- `compute. disks. addResourcePolicies`
- `compute.disks.create`
- `compute.disks.createSnapshot`
- `compute.disks.createTagBinding`
- `compute.disks.delete`
- `compute.disks.deleteTagBinding`
- `compute.disks.get`
- `compute.disks.getIamPolicy`
- `compute.disks.list`
- `compute. disks. listEffectiveTags`
- `compute.disks.listTagBindings`
- `compute. disks. removeResourcePolicies`
- `compute.disks.resize`
- `compute.disks.setIamPolicy`
- `compute.disks.setLabels`
- `compute. disks. startAsyncReplication`
- `compute. disks. stopAsyncReplication`
- `compute. disks. stopGroupAsyncReplication`
- `compute.disks.update`
- `compute.disks.updateKmsKey`
- `compute.disks.use`
- `compute.disks.useReadOnly`

`compute. externalVpnGateways. get`

`compute. externalVpnGateways. list`

`compute. externalVpnGateways. listEffectiveTags`

`compute. externalVpnGateways. listTagBindings`

`compute.firewallPolicies.get`

`compute. firewallPolicies. getIamPolicy`

`compute.firewallPolicies.list`

`compute. firewallPolicies. listEffectiveTags`

`compute. firewallPolicies. listTagBindings`

`compute.firewalls.get`

`compute.firewalls.list`

`compute. firewalls. listEffectiveTags`

`compute. firewalls. listTagBindings`

`compute.folderRolloutPlans.get`

`compute. folderRolloutPlans. list`

`compute.folderRollouts.get`

`compute.folderRollouts.list`

`compute. folderVmExtensionPolicies. get`

`compute. folderVmExtensionPolicies. list`

`compute.folderVmExtensions.*`

- `compute.folderVmExtensions.get`
- `compute. folderVmExtensions. list`

`compute.forwardingRules.get`

`compute.forwardingRules.list`

`compute. forwardingRules. listEffectiveTags`

`compute. forwardingRules. listTagBindings`

`compute.futureReservations.get`

`compute. futureReservations. getIamPolicy`

`compute. futureReservations. list`

`compute. futureReservations. listEffectiveTags`

`compute. futureReservations. listTagBindings`

`compute.globalAddresses.get`

`compute.globalAddresses.list`

`compute. globalAddresses. listEffectiveTags`

`compute. globalAddresses. listTagBindings`

`compute.globalAddresses.use`

`compute. globalForwardingRules. get`

`compute. globalForwardingRules. list`

`compute. globalForwardingRules. listEffectiveTags`

`compute. globalForwardingRules. listTagBindings`

`compute. globalFrontendSettings. get`

`compute. globalNetworkEndpointGroups.*`

- `compute. globalNetworkEndpointGroups. attachNetworkEndpoints`
- `compute. globalNetworkEndpointGroups. create`
- `compute. globalNetworkEndpointGroups. createTagBinding`
- `compute. globalNetworkEndpointGroups. delete`
- `compute. globalNetworkEndpointGroups. deleteTagBinding`
- `compute. globalNetworkEndpointGroups. detachNetworkEndpoints`
- `compute. globalNetworkEndpointGroups. get`
- `compute. globalNetworkEndpointGroups. list`
- `compute. globalNetworkEndpointGroups. listEffectiveTags`
- `compute. globalNetworkEndpointGroups. listTagBindings`
- `compute. globalNetworkEndpointGroups. use`

`compute.globalOperations.get`

`compute. globalOperations. getIamPolicy`

`compute.globalOperations.list`

`compute. globalPublicDelegatedPrefixes. get`

`compute. globalPublicDelegatedPrefixes. list`

`compute.healthChecks.get`

`compute.healthChecks.list`

`compute. healthChecks. listEffectiveTags`

`compute. healthChecks. listTagBindings`

`compute.hosts.*`

- `compute.hosts.get`
- `compute.hosts.getVersion`
- `compute.hosts.list`

`compute.httpHealthChecks.get`

`compute.httpHealthChecks.list`

`compute. httpHealthChecks. listEffectiveTags`

`compute. httpHealthChecks. listTagBindings`

`compute.httpsHealthChecks.get`

`compute.httpsHealthChecks.list`

`compute. httpsHealthChecks. listEffectiveTags`

`compute. httpsHealthChecks. listTagBindings`

`compute.images.*`

- `compute.images.create`
- `compute. images. createTagBinding`
- `compute.images.delete`
- `compute. images. deleteTagBinding`
- `compute.images.deprecate`
- `compute.images.get`
- `compute.images.getFromFamily`
- `compute.images.getIamPolicy`
- `compute.images.list`
- `compute. images. listEffectiveTags`
- `compute.images.listTagBindings`
- `compute.images.setIamPolicy`
- `compute.images.setLabels`
- `compute.images.update`
- `compute.images.useReadOnly`

`compute. instanceGroupManagers.*`

- `compute. instanceGroupManagers. create`
- `compute. instanceGroupManagers. createTagBinding`
- `compute. instanceGroupManagers. delete`
- `compute. instanceGroupManagers. deleteTagBinding`
- `compute. instanceGroupManagers. get`
- `compute. instanceGroupManagers. list`
- `compute. instanceGroupManagers. listEffectiveTags`
- `compute. instanceGroupManagers. listTagBindings`
- `compute. instanceGroupManagers. update`
- `compute. instanceGroupManagers. use`

`compute.instanceGroups.*`

- `compute.instanceGroups.create`
- `compute. instanceGroups. createTagBinding`
- `compute.instanceGroups.delete`
- `compute. instanceGroups. deleteTagBinding`
- `compute.instanceGroups.get`
- `compute.instanceGroups.list`
- `compute. instanceGroups. listEffectiveTags`
- `compute. instanceGroups. listTagBindings`
- `compute.instanceGroups.update`
- `compute.instanceGroups.use`

`compute.instanceSettings.*`

- `compute.instanceSettings.get`
- `compute. instanceSettings. update`

`compute.instanceTemplates.*`

- `compute. instanceTemplates. create`
- `compute. instanceTemplates. delete`
- `compute.instanceTemplates.get`
- `compute. instanceTemplates. getIamPolicy`
- `compute.instanceTemplates.list`
- `compute. instanceTemplates. setIamPolicy`
- `compute. instanceTemplates. useReadOnly`

`compute.instances.*`

- `compute. instances. addAccessConfig`
- `compute. instances. addNetworkInterface`
- `compute. instances. addResourcePolicies`
- `compute.instances.attachDisk`
- `compute.instances.create`
- `compute. instances. createTagBinding`
- `compute.instances.delete`
- `compute. instances. deleteAccessConfig`
- `compute. instances. deleteNetworkInterface`
- `compute. instances. deleteTagBinding`
- `compute.instances.detachDisk`
- `compute.instances.get`
- `compute. instances. getEffectiveFirewalls`
- `compute. instances. getGuestAttributes`
- `compute.instances.getIamPolicy`
- `compute. instances. getScreenshot`
- `compute. instances. getSerialPortOutput`
- `compute. instances. getShieldedInstanceIdentity`
- `compute. instances. getShieldedVmIdentity`
- `compute. instances. getVmExtensionState`
- `compute.instances.list`
- `compute. instances. listEffectiveTags`
- `compute. instances. listReferrers`
- `compute. instances. listTagBindings`
- `compute. instances. listVmExtensionStates`
- `compute.instances.osAdminLogin`
- `compute.instances.osLogin`
- `compute. instances. performMaintenance`
- `compute. instances. pscInterfaceCreate`
- `compute. instances. removeResourcePolicies`
- `compute.instances.reset`
- `compute.instances.resume`
- `compute. instances. sendDiagnosticInterrupt`
- `compute. instances. setDeletionProtection`
- `compute. instances. setDiskAutoDelete`
- `compute.instances.setIamPolicy`
- `compute.instances.setLabels`
- `compute. instances. setMachineResources`
- `compute. instances. setMachineType`
- `compute.instances.setMetadata`
- `compute. instances. setMinCpuPlatform`
- `compute.instances.setName`
- `compute. instances. setScheduling`
- `compute. instances. setSecurityPolicy`
- `compute. instances. setServiceAccount`
- `compute. instances. setShieldedInstanceIntegrityPolicy`
- `compute. instances. setShieldedVmIntegrityPolicy`
- `compute.instances.setTags`
- `compute. instances. simulateMaintenanceEvent`
- `compute.instances.start`
- `compute. instances. startWithEncryptionKey`
- `compute.instances.stop`
- `compute.instances.suspend`
- `compute.instances.troubleshoot`
- `compute.instances.update`
- `compute. instances. updateAccessConfig`
- `compute. instances. updateDisplayDevice`
- `compute. instances. updateNetworkInterface`
- `compute. instances. updateSecurity`
- `compute. instances. updateShieldedInstanceConfig`
- `compute. instances. updateShieldedVmConfig`
- `compute.instances.use`
- `compute.instances.useReadOnly`

`compute. instantSnapshotGroups.*`

- `compute. instantSnapshotGroups. create`
- `compute. instantSnapshotGroups. delete`
- `compute. instantSnapshotGroups. get`
- `compute. instantSnapshotGroups. getIamPolicy`
- `compute. instantSnapshotGroups. list`
- `compute. instantSnapshotGroups. setIamPolicy`
- `compute. instantSnapshotGroups. useReadOnly`

`compute. instantSnapshots. create`

`compute. instantSnapshots. delete`

`compute. instantSnapshots. export`

`compute.instantSnapshots.get`

`compute. instantSnapshots. getIamPolicy`

`compute.instantSnapshots.list`

`compute. instantSnapshots. listEffectiveTags`

`compute. instantSnapshots. listTagBindings`

`compute. instantSnapshots. setIamPolicy`

`compute. instantSnapshots. setLabels`

`compute. instantSnapshots. useReadOnly`

`compute. interconnectAttachmentGroups. get`

`compute. interconnectAttachmentGroups. list`

`compute. interconnectAttachments. get`

`compute. interconnectAttachments. list`

`compute. interconnectAttachments. listEffectiveTags`

`compute. interconnectAttachments. listTagBindings`

`compute.interconnectGroups.get`

`compute. interconnectGroups. list`

`compute. interconnectLocations.*`

- `compute. interconnectLocations. get`
- `compute. interconnectLocations. list`

`compute. interconnectRemoteLocations.*`

- `compute. interconnectRemoteLocations. get`
- `compute. interconnectRemoteLocations. list`

`compute.interconnects.get`

`compute.interconnects.list`

`compute. interconnects. listEffectiveTags`

`compute. interconnects. listTagBindings`

`compute.licenseCodes.*`

- `compute.licenseCodes.get`
- `compute. licenseCodes. getIamPolicy`
- `compute.licenseCodes.list`
- `compute. licenseCodes. setIamPolicy`

`compute.licenses.create`

`compute.licenses.delete`

`compute.licenses.get`

`compute.licenses.getIamPolicy`

`compute.licenses.list`

`compute. licenses. listEffectiveTags`

`compute. licenses. listTagBindings`

`compute.licenses.setIamPolicy`

`compute.licenses.update`

`compute.machineImages.create`

`compute.machineImages.delete`

`compute.machineImages.get`

`compute. machineImages. getIamPolicy`

`compute.machineImages.list`

`compute. machineImages. listEffectiveTags`

`compute. machineImages. listTagBindings`

`compute. machineImages. setIamPolicy`

`compute. machineImages. setLabels`

`compute. machineImages. useReadOnly`

`compute.machineTypes.*`

- `compute.machineTypes.get`
- `compute.machineTypes.list`

`compute.managedRulesets.*`

- `compute.managedRulesets.get`
- `compute.managedRulesets.list`

`compute.multiMig.*`

- `compute.multiMig.create`
- `compute.multiMig.delete`
- `compute.multiMig.get`
- `compute.multiMig.list`

`compute.multiMigMembers.*`

- `compute.multiMigMembers.get`
- `compute.multiMigMembers.list`

`compute.networkAttachments.get`

`compute. networkAttachments. getIamPolicy`

`compute. networkAttachments. list`

`compute. networkAttachments. listEffectiveTags`

`compute. networkAttachments. listTagBindings`

`compute. networkEdgeSecurityServices. get`

`compute. networkEdgeSecurityServices. list`

`compute. networkEdgeSecurityServices. listEffectiveTags`

`compute. networkEdgeSecurityServices. listTagBindings`

`compute. networkEndpointGroups.*`

- `compute. networkEndpointGroups. attachNetworkEndpoints`
- `compute. networkEndpointGroups. create`
- `compute. networkEndpointGroups. createTagBinding`
- `compute. networkEndpointGroups. delete`
- `compute. networkEndpointGroups. deleteTagBinding`
- `compute. networkEndpointGroups. detachNetworkEndpoints`
- `compute. networkEndpointGroups. get`
- `compute. networkEndpointGroups. list`
- `compute. networkEndpointGroups. listEffectiveTags`
- `compute. networkEndpointGroups. listTagBindings`
- `compute. networkEndpointGroups. use`

`compute. networkLocationBindings.*`

- `compute. networkLocationBindings. get`
- `compute. networkLocationBindings. list`

`compute.networkProfiles.*`

- `compute.networkProfiles.get`
- `compute.networkProfiles.list`

`compute.networks.get`

`compute. networks. getEffectiveFirewalls`

`compute. networks. getRegionEffectiveFirewalls`

`compute.networks.list`

`compute. networks. listEffectiveTags`

`compute. networks. listPeeringRoutes`

`compute. networks. listTagBindings`

`compute.networks.use`

`compute.networks.useExternalIp`

`compute.nodeGroups.get`

`compute. nodeGroups. getIamPolicy`

`compute.nodeGroups.list`

`compute.nodeTemplates.get`

`compute. nodeTemplates. getIamPolicy`

`compute.nodeTemplates.list`

`compute.nodeTypes.*`

- `compute.nodeTypes.get`
- `compute.nodeTypes.list`

`compute.orgRolloutPlans.get`

`compute.orgRolloutPlans.list`

`compute.orgRollouts.get`

`compute.orgRollouts.list`

`compute. orgVmExtensionPolicies. get`

`compute. orgVmExtensionPolicies. list`

`compute.orgVmExtensions.*`

- `compute.orgVmExtensions.get`
- `compute.orgVmExtensions.list`

`compute. organizations. listAssociations`

`compute.packetMirrorings.get`

`compute.packetMirrorings.list`

`compute. packetMirrorings. listEffectiveTags`

`compute. packetMirrorings. listTagBindings`

`compute.previewFeatures.get`

`compute.previewFeatures.list`

`compute.projects.get`

`compute. projects. setCommonInstanceMetadata`

`compute. publicAdvertisedPrefixes. get`

`compute. publicAdvertisedPrefixes. list`

`compute. publicDelegatedPrefixes. get`

`compute. publicDelegatedPrefixes. list`

`compute. publicDelegatedPrefixes. listEffectiveTags`

`compute. publicDelegatedPrefixes. listTagBindings`

`compute.recoverableSnapshots.*`

- `compute. recoverableSnapshots. delete`
- `compute. recoverableSnapshots. get`
- `compute. recoverableSnapshots. getIamPolicy`
- `compute. recoverableSnapshots. list`
- `compute. recoverableSnapshots. recover`
- `compute. recoverableSnapshots. setIamPolicy`

`compute. regionBackendBuckets. get`

`compute. regionBackendBuckets. getIamPolicy`

`compute. regionBackendBuckets. list`

`compute. regionBackendBuckets. listEffectiveTags`

`compute. regionBackendBuckets. listTagBindings`

`compute. regionBackendServices. get`

`compute. regionBackendServices. getIamPolicy`

`compute. regionBackendServices. list`

`compute. regionBackendServices. listEffectiveTags`

`compute. regionBackendServices. listTagBindings`

`compute. regionCompositeHealthChecks. get`

`compute. regionCompositeHealthChecks. list`

`compute. regionFirewallPolicies. get`

`compute. regionFirewallPolicies. getIamPolicy`

`compute. regionFirewallPolicies. list`

`compute. regionFirewallPolicies. listEffectiveTags`

`compute. regionFirewallPolicies. listTagBindings`

`compute. regionHealthAggregationPolicies. get`

`compute. regionHealthAggregationPolicies. list`

`compute. regionHealthCheckServices. get`

`compute. regionHealthCheckServices. list`

`compute.regionHealthChecks.get`

`compute. regionHealthChecks. list`

`compute. regionHealthChecks. listEffectiveTags`

`compute. regionHealthChecks. listTagBindings`

`compute. regionHealthSources. get`

`compute. regionHealthSources. list`

`compute. regionNetworkEndpointGroups.*`

- `compute. regionNetworkEndpointGroups. attachNetworkEndpoints`
- `compute. regionNetworkEndpointGroups. create`
- `compute. regionNetworkEndpointGroups. createTagBinding`
- `compute. regionNetworkEndpointGroups. delete`
- `compute. regionNetworkEndpointGroups. deleteTagBinding`
- `compute. regionNetworkEndpointGroups. detachNetworkEndpoints`
- `compute. regionNetworkEndpointGroups. get`
- `compute. regionNetworkEndpointGroups. list`
- `compute. regionNetworkEndpointGroups. listEffectiveTags`
- `compute. regionNetworkEndpointGroups. listTagBindings`
- `compute. regionNetworkEndpointGroups. use`

`compute. regionNetworkPolicies. get`

`compute. regionNetworkPolicies. list`

`compute. regionNotificationEndpoints. get`

`compute. regionNotificationEndpoints. list`

`compute.regionOperations.get`

`compute. regionOperations. getIamPolicy`

`compute.regionOperations.list`

`compute. regionSecurityPolicies. get`

`compute. regionSecurityPolicies. list`

`compute. regionSecurityPolicies. listEffectiveTags`

`compute. regionSecurityPolicies. listTagBindings`

`compute. regionSslCertificates. get`

`compute. regionSslCertificates. list`

`compute. regionSslCertificates. listEffectiveTags`

`compute. regionSslCertificates. listTagBindings`

`compute.regionSslPolicies.get`

`compute. regionSslPolicies. getIamPolicy`

`compute.regionSslPolicies.list`

`compute. regionSslPolicies. listAvailableFeatures`

`compute. regionSslPolicies. listEffectiveTags`

`compute. regionSslPolicies. listTagBindings`

`compute. regionTargetHttpProxies. get`

`compute. regionTargetHttpProxies. list`

`compute. regionTargetHttpProxies. listEffectiveTags`

`compute. regionTargetHttpProxies. listTagBindings`

`compute. regionTargetHttpsProxies. get`

`compute. regionTargetHttpsProxies. list`

`compute. regionTargetHttpsProxies. listEffectiveTags`

`compute. regionTargetHttpsProxies. listTagBindings`

`compute. regionTargetTcpProxies. get`

`compute. regionTargetTcpProxies. list`

`compute. regionTargetTcpProxies. listEffectiveTags`

`compute. regionTargetTcpProxies. listTagBindings`

`compute.regionUrlMaps.get`

`compute.regionUrlMaps.list`

`compute. regionUrlMaps. listEffectiveTags`

`compute. regionUrlMaps. listTagBindings`

`compute.regionUrlMaps.validate`

`compute.regions.*`

- `compute.regions.get`
- `compute.regions.list`

`compute.reliabilityRisks.*`

- `compute.reliabilityRisks.get`
- `compute.reliabilityRisks.list`

`compute.reservationBlocks.get`

`compute.reservationBlocks.list`

`compute. reservationConsumedInstances. list`

`compute.reservationSlots.*`

- `compute.reservationSlots.get`
- `compute.reservationSlots.list`
- `compute. reservationSlots. update`

`compute. reservationSubBlocks. get`

`compute. reservationSubBlocks. list`

`compute.reservations.get`

`compute.reservations.list`

`compute. reservations. listEffectiveTags`

`compute. reservations. listTagBindings`

`compute.resourcePolicies.*`

- `compute. resourcePolicies. create`
- `compute. resourcePolicies. delete`
- `compute.resourcePolicies.get`
- `compute. resourcePolicies. getIamPolicy`
- `compute.resourcePolicies.list`
- `compute. resourcePolicies. setIamPolicy`
- `compute. resourcePolicies. update`
- `compute.resourcePolicies.use`
- `compute. resourcePolicies. useReadOnly`

`compute.rolloutPlans.get`

`compute.rolloutPlans.list`

`compute.rollouts.get`

`compute.rollouts.list`

`compute.routers.get`

`compute.routers.getRoutePolicy`

`compute.routers.list`

`compute.routers.listBgpRoutes`

`compute. routers. listEffectiveTags`

`compute. routers. listRoutePolicies`

`compute. routers. listTagBindings`

`compute.routes.get`

`compute.routes.list`

`compute. routes. listEffectiveTags`

`compute.routes.listTagBindings`

`compute.securityPolicies.get`

`compute.securityPolicies.list`

`compute. securityPolicies. listEffectiveTags`

`compute. securityPolicies. listTagBindings`

`compute.serviceAttachments.get`

`compute. serviceAttachments. getIamPolicy`

`compute. serviceAttachments. list`

`compute. serviceAttachments. listEffectiveTags`

`compute. serviceAttachments. listTagBindings`

`compute.snapshotGroups.*`

- `compute.snapshotGroups.create`
- `compute.snapshotGroups.delete`
- `compute.snapshotGroups.get`
- `compute. snapshotGroups. getIamPolicy`
- `compute.snapshotGroups.list`
- `compute. snapshotGroups. setIamPolicy`
- `compute. snapshotGroups. useReadOnly`

`compute. snapshotRecycleBinPolicy. get`

`compute.snapshotSettings.get`

`compute.snapshots.*`

- `compute.snapshots.create`
- `compute. snapshots. createTagBinding`
- `compute.snapshots.delete`
- `compute. snapshots. deleteTagBinding`
- `compute.snapshots.get`
- `compute. snapshots. getEffectiveRecycleBinRule`
- `compute.snapshots.getIamPolicy`
- `compute.snapshots.list`
- `compute. snapshots. listEffectiveTags`
- `compute. snapshots. listTagBindings`
- `compute.snapshots.setIamPolicy`
- `compute.snapshots.setLabels`
- `compute.snapshots.updateKmsKey`
- `compute.snapshots.useReadOnly`

`compute.spotAssistants.get`

`compute.sslCertificates.get`

`compute.sslCertificates.list`

`compute. sslCertificates. listEffectiveTags`

`compute. sslCertificates. listTagBindings`

`compute.sslPolicies.get`

`compute. sslPolicies. getIamPolicy`

`compute.sslPolicies.list`

`compute. sslPolicies. listAvailableFeatures`

`compute. sslPolicies. listEffectiveTags`

`compute. sslPolicies. listTagBindings`

`compute.storagePools.get`

`compute. storagePools. getIamPolicy`

`compute.storagePools.list`

`compute. storagePools. listEffectiveTags`

`compute. storagePools. listTagBindings`

`compute.storagePools.use`

`compute.subnetworks.get`

`compute. subnetworks. getIamPolicy`

`compute.subnetworks.list`

`compute. subnetworks. listEffectiveTags`

`compute. subnetworks. listTagBindings`

`compute.subnetworks.use`

`compute. subnetworks. useExternalIp`

`compute.targetGrpcProxies.get`

`compute.targetGrpcProxies.list`

`compute. targetGrpcProxies. listEffectiveTags`

`compute. targetGrpcProxies. listTagBindings`

`compute.targetHttpProxies.get`

`compute.targetHttpProxies.list`

`compute. targetHttpProxies. listEffectiveTags`

`compute. targetHttpProxies. listTagBindings`

`compute.targetHttpsProxies.get`

`compute. targetHttpsProxies. list`

`compute. targetHttpsProxies. listEffectiveTags`

`compute. targetHttpsProxies. listTagBindings`

`compute.targetInstances.get`

`compute.targetInstances.list`

`compute. targetInstances. listEffectiveTags`

`compute. targetInstances. listTagBindings`

`compute.targetPools.get`

`compute.targetPools.list`

`compute. targetPools. listEffectiveTags`

`compute. targetPools. listTagBindings`

`compute.targetSslProxies.get`

`compute.targetSslProxies.list`

`compute. targetSslProxies. listEffectiveTags`

`compute. targetSslProxies. listTagBindings`

`compute.targetTcpProxies.get`

`compute.targetTcpProxies.list`

`compute. targetTcpProxies. listEffectiveTags`

`compute. targetTcpProxies. listTagBindings`

`compute.targetVpnGateways.get`

`compute.targetVpnGateways.list`

`compute. targetVpnGateways. listEffectiveTags`

`compute. targetVpnGateways. listTagBindings`

`compute.urlMaps.get`

`compute.urlMaps.list`

`compute. urlMaps. listEffectiveTags`

`compute. urlMaps. listTagBindings`

`compute.urlMaps.validate`

`compute. vmExtensionPolicies. get`

`compute. vmExtensionPolicies. list`

`compute.vmExtensions.*`

- `compute.vmExtensions.get`
- `compute.vmExtensions.list`

`compute.vpnGateways.get`

`compute.vpnGateways.list`

`compute. vpnGateways. listEffectiveTags`

`compute. vpnGateways. listTagBindings`

`compute.vpnTunnels.get`

`compute.vpnTunnels.list`

`compute. vpnTunnels. listEffectiveTags`

`compute. vpnTunnels. listTagBindings`

`compute.wireGroups.get`

`compute.wireGroups.list`

`compute.zoneOperations.get`

`compute. zoneOperations. getIamPolicy`

`compute.zoneOperations.list`

`compute.zones.*`

- `compute.zones.get`
- `compute.zones.list`

`dataproc.clusters.get`

`dataproc.clusters.use`

`dataproc.jobs.cancel`

`dataproc.jobs.create`

`dataproc.jobs.delete`

`dataproc.jobs.get`

`dataproc.jobs.list`

`dataproc.jobs.update`

`iam.serviceAccounts.actAs`

`iam.serviceAccounts.get`

`iam. serviceAccounts. getAccessToken`

`iam.serviceAccounts.list`

`ml.jobs.create`

`ml.jobs.get`

`ml.jobs.list`

`notebooks.environments.*`

- `notebooks.environments.create`
- `notebooks.environments.delete`
- `notebooks.environments.get`
- `notebooks. environments. getIamPolicy`
- `notebooks.environments.list`
- `notebooks. environments. setIamPolicy`

`notebooks.executions.*`

- `notebooks.executions.create`
- `notebooks.executions.delete`
- `notebooks.executions.get`
- `notebooks. executions. getIamPolicy`
- `notebooks.executions.list`
- `notebooks. executions. setIamPolicy`

`notebooks. instances. checkUpgradability`

`notebooks.instances.create`

`notebooks.instances.delete`

`notebooks.instances.diagnose`

`notebooks.instances.get`

`notebooks.instances.getHealth`

`notebooks. instances. getIamPolicy`

`notebooks.instances.list`

`notebooks. instances. listEffectiveTags`

`notebooks. instances. listTagBindings`

`notebooks.instances.reset`

`notebooks. instances. setAccelerator`

`notebooks. instances. setIamPolicy`

`notebooks.instances.setLabels`

`notebooks. instances. setMachineType`

`notebooks.instances.start`

`notebooks.instances.stop`

`notebooks.instances.update`

`notebooks. instances. updateConfig`

`notebooks. instances. updateShieldInstanceConfig`

`notebooks.instances.upgrade`

`notebooks.instances.use`

`notebooks.locations.*`

- `notebooks.locations.get`
- `notebooks.locations.list`

`notebooks.operations.*`

- `notebooks.operations.cancel`
- `notebooks.operations.delete`
- `notebooks.operations.get`
- `notebooks.operations.list`

`notebooks.schedules.*`

- `notebooks.schedules.create`
- `notebooks.schedules.delete`
- `notebooks.schedules.get`
- `notebooks. schedules. getIamPolicy`
- `notebooks.schedules.list`
- `notebooks. schedules. setIamPolicy`

`resourcemanager.projects.get`

`resourcemanager.projects.list`

`serviceusage. catalogs. listMembers`

`serviceusage. consumerpolicy. analyze`

`serviceusage. consumerpolicy. get`

`serviceusage. effectivepolicy. get`

`serviceusage.groups.*`

- `serviceusage.groups.list`
- `serviceusage. groups. listExpandedMembers`
- `serviceusage. groups. listMembers`

`serviceusage.quotas.get`

`serviceusage.services.get`

`serviceusage.services.list`

`serviceusage.services.listApis`

`serviceusage. services. listDependentServices`

`serviceusage.values.test`

## Grant Gemini platform service agents access to other resources

Sometimes you need to grant additional roles to an Gemini platform service agent. For example, if you need Gemini platform to access a Cloud Storage bucket in a different project, you'll need to grant one or more additional roles to the service agent.

> **Note:** If you want your custom training code to obtain an OAuth 2.0 access token with the `https://www.googleapis.com/auth/cloud-platform` scope, then you must use a [custom service account](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/custom-service-account) for training. You can't give this level of access to the Gemini platform Custom Code Service Agent.

### Role addition requirements for BigQuery

The following table describes the required additional roles needed to be added to the Agent Platform Service Agent for BigQuery tables or view in a different project or backed by an external data source.

The term *home project* refers to the project where the Gemini platform dataset or model is located. The term *different project* refers to any other project.

| Table type                                                                                                                  | Table project     | Data source project | Role addition required                                                                                                                                                                                                                                                                                                                                           |
|-----------------------------------------------------------------------------------------------------------------------------|-------------------|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Native BigQuery table](https://docs.cloud.google.com/bigquery/docs/tables-intro)                                           | Home project      | N/A                 | None.                                                                                                                                                                                                                                                                                                                                                            |
| [Native BigQuery table](https://docs.cloud.google.com/bigquery/docs/tables-intro)                                           | Different project | N/A                 | `BigQuery Data Viewer` for different project. [Learn more](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#different-project) .                                                                                                                                                                           |
| [BigQuery view](https://docs.cloud.google.com/bigquery/docs/views)                                                          | Home project      | N/A                 | None.                                                                                                                                                                                                                                                                                                                                                            |
| [BigQuery view](https://docs.cloud.google.com/bigquery/docs/views)                                                          | Different project | N/A                 | `BigQuery Data Viewer` for different project. [Learn more](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#different-project) .                                                                                                                                                                           |
| [External BigQuery data source backed by Bigtable](https://docs.cloud.google.com/bigquery/external-data-bigtable)           | Home project      | Home project        | `Bigtable Reader` for home project. [Learn more](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#home-project) .                                                                                                                                                                                          |
| [External BigQuery data source backed by Bigtable](https://docs.cloud.google.com/bigquery/external-data-bigtable)           | Home project      | Different project   | `Bigtable Reader` for different project. [Learn more](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#different-project) .                                                                                                                                                                                |
| [External BigQuery data source backed by Bigtable](https://docs.cloud.google.com/bigquery/external-data-bigtable)           | Different project | Different project   | `BigQuery Reader` and `Bigtable Reader` for different project. [Learn more](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#different-project) .                                                                                                                                                          |
| [External BigQuery data source backed by Cloud Storage](https://docs.cloud.google.com/bigquery/external-data-cloud-storage) | Home project      | Home project        | None.                                                                                                                                                                                                                                                                                                                                                            |
| [External BigQuery data source backed by Cloud Storage](https://docs.cloud.google.com/bigquery/external-data-cloud-storage) | Home project      | Different project   | `Storage Object Viewer` for different project. [Learn more](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#different-project) .                                                                                                                                                                          |
| [External BigQuery data source backed by Cloud Storage](https://docs.cloud.google.com/bigquery/external-data-cloud-storage) | Different project | Different project   | `Storage Object Viewer` and `BigQuery Data Viewer` for different project. [Learn more](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#different-project) .                                                                                                                                               |
| [External BigQuery data source backed by Google Sheets](https://docs.cloud.google.com/bigquery/external-data-drive)         | Home project      | N/A                 | Share your Sheets file with the Gemini platform service account. [Learn more](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#share-sheets) .                                                                                                                                                             |
| [External BigQuery data source backed by Sheets](https://docs.cloud.google.com/bigquery/external-data-drive)                | Different project | N/A                 | [`BigQuery Reader` for different project](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#different-project) and [share your Sheets file with the Gemini platform service account](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#share-sheets) . |

### Role addition requirements for Cloud Storage

If you are accessing data in a Cloud Storage bucket in a different project, you must give the `Storage > Storage Object Viewer` role to Gemini platform in that project. [Learn more](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#different-project) .

If you are using a Cloud Storage bucket to receive data from your local computer for an import operation, and the bucket is in a different project than Google Cloud project, you must give the `Storage > Storage Object Creator` role to Gemini platform in that project. [Learn more](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#different-project) .

### Grant access to Gemini platform to resources in your home project

To grant additional roles to a service agent for Gemini platform in your home project:

1.  Go to the **IAM** page of the Google Cloud console for your home project.

2.  Select the **Include Google-provided role grants** checkbox.

3.  Determine the [service agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#service-agents) you want to grant the permissions to and click the pencil icon.

    You can filter for **Principal:@gcp-sa-aiplatform-cc.iam.gserviceaccount.com** to find the Gemini platform service agents.

4.  Grant the required roles to the service agent and save your changes.

### Grant access to Gemini platform to resources in a different project

When you use data sources or destinations in a different project, you must give the Gemini platform service agent permissions in that project. The Gemini platform service agent is created after you start the first asynchronous job (for example, creating an endpoint). You can also explicitly create the Gemini platform service agent. For more information, see [gcloud beta services identity create](https://cloud.google.com/sdk/gcloud/reference/beta/services/identity/create) . This Google Cloud CLI command creates the primary service agent and the custom code service agent. However, only the primary service agent is returned in the response.

To add permissions to Gemini platform in a different project:

1.  Go to the **IAM** page of the Google Cloud console for your home project (the project where you are using Gemini platform).

2.  Select the **Include Google-provided role grants** checkbox.

3.  Determine the [service agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/access-control#service-agents) you want to grant the permissions to and copy its email address (listed under **Principal** ).

    You can filter for **Principal:@gcp-sa-aiplatform-cc.iam.gserviceaccount.com** to find the Gemini platform service agents.

4.  Change projects to the project where you need to grant the permissions.

5.  Click **Add** , and enter the email address in **New principals** .

6.  Add all required roles and click **Save** .

### Provide access to Sheets

If you use an external BigQuery data source backed by Sheets, you must share your sheet with the Gemini platform service account. The Gemini platform service account is created after you start the first asynchronous job (for example, creating an endpoint). You can also explicitly create the Gemini platform service account by using gcloud CLI by following [this instruction](https://cloud.google.com/sdk/gcloud/reference/beta/services/identity/create) .

To authorize Gemini platform to access your Sheets file:

1.  Go to the **IAM** page of the Google Cloud console.

2.  Look for the service account with the name `Agent Platform Service Agent` and copy its email address (listed under **Principal** ).

3.  Open your Sheets file and share it with that address.

## What's next

- [Learn more about IAM](https://docs.cloud.google.com/iam/docs) .
- [Learn about specific IAM permissions and the operations they support](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/iam-permissions) .
- To learn about recommended ways to set up a project for a team, see [Set up a project for a team](https://docs.cloud.google.com/gemini-enterprise-agent-platform/machine-learning/general/set-up-project) .
- [Get an overview of Gemini platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/overview) .
