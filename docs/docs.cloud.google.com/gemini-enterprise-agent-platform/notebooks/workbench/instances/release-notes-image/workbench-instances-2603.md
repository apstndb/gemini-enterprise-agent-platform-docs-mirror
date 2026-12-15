---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/release-notes-image/workbench-instances-2603
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/release-notes-image/workbench-instances-2603
title: 'Image release notes: workbench-instances-2603'
description: A single development environment for the entire data science workflow.
data_source: docs.cloud.google.com
---

This page documents image releases for the `workbench-instances-2603` image family (Debian 12) of Agent Platform Workbench. Each entry lists the image version that was released and the changes it contains.

For the versioning scheme and lifecycle dates, see [Image versioning and lifecycle](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/image-versioning) . For product-level updates that aren't specific to an image, see [Agent Platform Workbench release notes](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/release-notes) .

You can see the latest product updates for all of Google Cloud on the [Google Cloud](https://docs.cloud.google.com/release-notes) page, browse and filter all release notes in the [Google Cloud console](https://console.cloud.google.com/release-notes) , or programmatically access release notes in [BigQuery](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=google_cloud_release_notes&t=release_notes&page=table) .

## December 13, 2026

Change

### 20261213-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

Change

The base Python kernel now includes bigquery-magics, which provides the %%bigquery notebook cell magic.

Feature

Updated the pre-installed Antigravity CLI to v1.5.21.

Security

Updated Python packages in the Jupyter GPU runtime bundle to address reported security vulnerabilities.

Fixed

Fixed `import sklearn` failing in the default Python environment of Debian 12 instances; scikit-learn and joblib are now current versions.

Fixed

Instances with a pre-Turing GPU, such as NVIDIA V100, now install CUDA 12.6 and the CUDA 12 builds of PyTorch, torchvision, and CuPy at boot, because CUDA 13 doesn't support these GPUs. After a change to a Turing or newer GPU, the instance switches back to CUDA 13. These boots take longer and need internet access.

Security

Updated Docker to 29.10.1, Python packages (cryptography, pyOpenSSL, scheduler-jupyter-plugin, aiohttp, virtualenv, ensurepip), Ruby gems (net-imap, rexml), and PySpark JAR dependencies (bcprov, Netty, Jackson, commons-lang3, Log4j), and removed unused Docker rootless extras, Nsight EFA plugins, Ray Java JARs, and PySpark connect-repl.

Feature

Updated the pre-installed Antigravity CLI to v1.5.27.

Change

Removed the Antigravity Hub tile from the JupyterLab Launcher; use "Open Antigravity" in Cloud Console or /hub/ directly. The Antigravity CLI tile remains in JupyterLab.

Change

Updated the managed end-user credentials JupyterLab extension so the re-authentication page links to the instance's Google Cloud console.

Fixed

Fixed a startup error on instances with managed end-user credentials, where the SSH service shutdown failed and startup reported a failure.

Feature

Preinstalled google-cloud-spark-connect [interactive](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/release-notes-image/workbench-instances-2603/2.4.x) alongside dataproc-spark-connect to support Managed Spark Connect sessions with in-cell job monitoring.

Fixed

Instances with a pre-Turing GPU, such as NVIDIA V100, now retry the switch to CUDA 12 after the post-startup script, except instances that use end-user credentials. If the script installs the CA certificate of a TLS-inspecting proxy, the switch succeeds on the first boot.

Fixed

Fixed the gcs-jupyter-plugin so that notebooks created from the Launcher are created in your local file system when JupyterLab loads without the page in focus, such as in a background tab. Previously, clicking a Notebook tile at the home folder could show a Cloud Storage file system context message and create no notebook.

## November 30, 2026

Change

### 20261130-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

Change

The Dataproc JupyterLab plugin is now turned off on instances whose workbench-jurisdiction metadata is set to a value other than global, regardless of the disable-mixer metadata value.

Change

Updated the Antigravity CLI to version 1.5.14 (and Antigravity Hub on Debian 12 VMs).

Fixed

Idle shutdown no longer stops an instance while an Antigravity Hub agent task runs, for up to 24 hours.

Security

Removed the HAProxy binary bundled by the ray-haproxy wheel from the base environment to clear HAProxy CVE findings. Ray Serve's default Python proxy is unaffected; the opt-in HAProxy proxy (RAY_SERVE_ENABLE_HA_PROXY=1) now needs a user-provided haproxy binary on PATH or via RAY_SERVE_HAPROXY_BINARY_PATH.

Deprecated

Removed OpenCode from Workbench instances. After an upgrade, instances remove the OpenCode launcher tiles at the next start. Your OpenCode data in your home directory is not deleted.

Deprecated

Removed the legacy Gemini CLI and its JupyterLab launcher extension.

Fixed

Removed an unused uv.lock file from the Gemini CLI Vertex AI extension.

Change

Updated the Agent Platform Workbench JupyterLab extension.

## November 14, 2026

Change

### 20261114-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

Deprecated

Removed the deprecated open-source inverting proxy agent image (gcr.io/inverting-proxy/agent). Instances always run the current Agent Platform Workbench proxy agent, and the new-proxy-agent-enabled metadata key no longer has any effect.

Security

Updated the Java CA certificate store.

Fixed

Instances that change from a pre-Turing GPU, such as NVIDIA V100, to a Turing or newer GPU, such as NVIDIA T4, now switch back to CUDA 13 and the CUDA 13 builds of PyTorch, torchvision, and CuPy at boot. This boot takes longer and needs internet access.

## November 01, 2026

Change

### 20261101-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

Security

Updated the CA certificate configuration.

Fixed

Changes to the idle shutdown timeout now take effect on running instances without a restart. Previously, an instance could still be stopped after the old timeout until it was restarted.

Fixed

Fixed an issue where temporary metadata server errors could delay idle shutdown or stop it from working until the instance was restarted.

## October 25, 2026

Change

### 20261025-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

## October 11, 2026

Change

### 20261011-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

## October 04, 2026

Change

### 20261004-2157-rc0 Release

Change

Installed latest packages from upstream dependencies.

Fixed

Preinstall CUDA drivers for Pre-Turing GPUs such as V100s.

Change

The BigQuery JupyterLab plugin is now enabled independently of the Dataproc plugin: it is enabled by default and can be turned off with the new disable-bigquery instance metadata key, while disable-mixer now controls only the Dataproc plugin.

## September 27, 2026

Change

### 20260927-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

## September 18, 2026

Change

### 20260918-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

Feature

JupyterLab now forwards client-side logs (console errors, uncaught exceptions, unhandled promise rejections, and failed network requests) to the instance backend, where they surface in Cloud Logging for easier debugging.

## September 13, 2026

Change

### 20260913-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

Fixed

Fixed the %%bigquery notebook cell magic, which returned an error instead of query results in JupyterLab 4.

## August 30, 2026

Change

### 20260830-2154-rc1 Release

Change

Installed latest packages from upstream dependencies.

Fixed

Fixed an issue where a notebook's cells and their outputs could be unexpectedly erased. The automatic reload of an open notebook (which keeps it in sync with changes made to its file on disk) is now restricted to run only while the Gemini CLI is in use, so notebooks are no longer overwritten at other times.

Fixed

Cloud Storage buckets that you mount through the file browser are now automatically re-mounted after the instance is restarted or is stopped and started. Previously the mounted folder could be left behind as an empty, unusable directory that had to be manually removed and re-mounted.

Fixed

The terminal and file browser are now more responsive when working in a Cloud Storage bucket that is mounted through the file browser. Frequent background checks for non-existent files are now cached instead of repeatedly querying Cloud Storage, which previously could make actions such as listing files or running terminal commands take several seconds.

Change

Agent Platform Workbench instances internal agents now honor custom CA certificates installed on the host OS (e.g. via a custom VM image), fixing TLS certificate verification failures when Google API traffic is routed through a customer-managed proxy.

## August 23, 2026

Change

### 20260823-2130-rc0 Release

Fixed

Scheduled notebook executions now report their final status when the execution user's credentials stop working part way through a run, instead of continuing until the execution timeout.

Change

Installed latest packages from upstream dependencies.

## August 16, 2026

Change

### 20260816-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

## August 09, 2026

Change

### 20260809-2130-rc0 Release

Change

Updated the NVIDIA GPU driver on Workbench Debian 12 images from 580.65.06 to 580.126.20 for compatibility with the Debian 12 6.1.0-52 kernel.

Change

Installed latest packages from upstream dependencies.

Fixed

Fixed the Git panel's grayed out buttons which were disabled due to an issue with the Jupyter Lab's Git plugin introduced in version 0.54.0.

## July 30, 2026

Change

### 20260730-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

Fixed

Fixed issue with JupyterLab UI silently reverting file changes and interrupting kernels due to Gemini CLI's auto reload extension.

Change

The JupyterLab last-active and auto-reload extensions are now enabled only when Gemini CLI is configured, preventing them from affecting the native JupyterLab UI otherwise.

Fixed

Fixed the JupyterLab Git extension's Pull and Push buttons being disabled by pinning `jupyterlab-git` to 0.53.0.

Fixed

Fixed an error that could prevent creating new `micromamba` environments at runtime due to package cache permissions.

Fixed

Workbench internal agents now trust custom and enterprise CA certificates installed on the host operating system, fixing TLS certificate verification failures for connections routed through the instance proxy.

Fixed

Files created by the post-startup script are now owned by the `jupyter` user, and `git safe.directory` is configured so that root-owned repositories continue to work.

Change

The JupyterLab last-active and auto-reload extensions are now enabled only when Gemini CLI is configured, preventing them from affecting the native JupyterLab UI otherwise.

## July 13, 2026

Change

### 20260712-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

Fixed

Fixed broken cupy installation.

Feature

**Secure Boot is compatible with GPUs**

You can now enable Secure Boot on Agent Platform Workbench instances that have a GPU attached. Secure Boot with GPUs is supported on the `workbench-instances-2603` VM image and the `workbench-container-2606` custom container, which include a Secure Boot-signed NVIDIA GPU driver so the driver loads under Secure Boot. For more information, see [Create an instance](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/create) .

## July 06, 2026

Change

### 20260701-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

Fixed

Fixed a race condition that could cause JupyterLab to be unreachable (HTTP 524) on GPU instances.

Fixed

Fixed an issue where long-running requests (for example, streaming or long-poll connections) could be terminated after about 60 seconds.

## June 29, 2026

Change

### 20260628-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

Feature

Installed TensorFlow and PyTorch packages to the default kernel.

## June 24, 2026

Change

### 20260624-1604-rc0 Release

Change

Installed latest packages from upstream dependencies.

Fixed

Fixed an issue where notebook kernels could become unavailable if the Dataproc plugin failed to load.

## June 23, 2026

Change

### 20260622-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

Fixed

Fixed a duplicate "Python 3 (ipykernel)" kernel appearing in the launcher.

## June 01, 2026

Change

### 20260531-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

## May 25, 2026

Change

### 20260524-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

Fixed

Fixed a Python 3.12 compatibility issue in the JupyterLab server configuration.

Change

Hardened JupyterLab authentication configuration.

## May 11, 2026

Change

### 20260510-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

## May 04, 2026

Change

### 20260503-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

Change

Improved metadata server resolution reliability on Debian 12 by using the recommended metadata.google.internal name.

## April 27, 2026

Change

### 20260426-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

## April 20, 2026

Change

### 20260419-2130-rc0 Release

Change

Installed latest packages from upstream dependencies.

Fixed

Fixed intermittent connectivity failures caused by proxy TLS certificate rotation.

Change

The post-startup script now re-runs after an instance auto-upgrade.
