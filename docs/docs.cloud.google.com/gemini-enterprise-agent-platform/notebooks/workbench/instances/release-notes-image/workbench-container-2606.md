---
name: documents/docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/release-notes-image/workbench-container-2606
uri: https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/release-notes-image/workbench-container-2606
title: 'Image release notes: workbench-container-2606'
description: A single development environment for the entire data science workflow.
data_source: docs.cloud.google.com
---

This page documents image releases for the `workbench-container-2606` image family (Python 3.12) of Agent Platform Workbench. Each entry lists the image version that was released and the changes it contains.

For the versioning scheme and lifecycle dates, see [Image versioning and lifecycle](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/image-versioning) . For product-level updates that aren't specific to an image, see [Agent Platform Workbench release notes](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/release-notes) .

You can see the latest product updates for all of Google Cloud on the [Google Cloud](https://docs.cloud.google.com/release-notes) page, browse and filter all release notes in the [Google Cloud console](https://console.cloud.google.com/release-notes) , or programmatically access release notes in [BigQuery](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=google_cloud_release_notes&t=release_notes&page=table) .

## December 14, 2026

Change

### 20261213.00_p0 Release

Change

Installed latest packages from upstream dependencies.

Security

To address reported security vulnerabilities, the host image no longer includes a preloaded copy of the Container-Optimized OS toolbox (the toolbox command still works and downloads its image on first use), and the Workbench 2606 container image updates npm's bundled tar package to 8.1.6.

Security

Updated npm's bundled minimatch package to 11.0.12 to address a reported security vulnerability.

Feature

Updated the pre-installed Antigravity CLI to v1.5.27.

Change

The base Python kernel now includes bigquery-magics, which provides the %%bigquery notebook cell magic.

Change

Updated the managed end-user credentials JupyterLab extension so the re-authentication page links to the instance's Google Cloud console.

Fixed

Fixed the scheduler-jupyter-plugin server extension failing to load when aiohttp 3.10 or later is installed, which caused the Scheduled Jobs page to stay on Loading and the extension's routes to return 404.

Fixed

Fixed the gcs-jupyter-plugin so that notebooks created from the Launcher are created in your local file system when JupyterLab loads without the page in focus, such as in a background tab. Previously, clicking a Notebook tile at the home folder could show a Cloud Storage file system context message and create no notebook.

## December 02, 2026

Change

### 20261201.00_p0 Release

Change

Installed latest packages from upstream dependencies.

Change

Updated the Antigravity CLI to version 1.5.14 (and Antigravity Hub on Debian 12 VMs).

Feature

Updated the pre-installed Antigravity CLI to v1.5.21.

Breaking

To address reported security vulnerabilities, the image no longer includes Emacs, the operating system's pip, wheel, and setuptools packages for Python, or Ray's Java and cross-language worker support. pip in the preinstalled environments is unchanged. virtualenv no longer creates environments for Python 3.9 unless --no-seed is passed.

Deprecated

Removed the legacy Gemini CLI and its JupyterLab launcher extension.

Security

Removed the HAProxy binary bundled by the ray-haproxy wheel from the base environment to clear HAProxy CVE findings. Ray Serve's default Python proxy is unaffected; the opt-in HAProxy proxy (RAY_SERVE_ENABLE_HA_PROXY=1) now needs a user-provided haproxy binary on PATH or via RAY_SERVE_HAPROXY_BINARY_PATH.

Fixed

The system Python 3 is installed using the latest upstream pip release. The `pip` command on the default path is unchanged.

Security

Addressed reported security vulnerabilities in bundled packages.

Change

Updated the Agent Platform Workbench JupyterLab extension.

Change

The Dataproc JupyterLab plugin is now turned off on instances whose workbench-jurisdiction metadata is set to a value other than global, regardless of the disable-mixer metadata value.

## November 16, 2026

Change

### 20261115.00_p0 Release

Change

Installed latest packages from upstream dependencies.

Change

JupyterLab extension settings are now prepared when the image is built, so Workbench instances that use an unmodified container image with JupyterLab 4 (the default) restart faster.

## November 02, 2026

Change

### 20261101.00_p0 Release

Change

Installed latest packages from upstream dependencies.

Security

Upgraded the container host to the latest Container-Optimized OS LTS release, rebasing onto the newest operating system, Go, and containerd security fixes.

Security

Updated the CA certificate configuration.

## October 26, 2026

Change

### 20261025.00_p0 Release

Change

Installed latest packages from upstream dependencies.

Security

Addressed multiple reported security vulnerabilities in bundled packages.

Security

Updated certifi, pip, and conda ca-certificates to the latest versions.

## October 19, 2026

Change

### 20261018.00_p0 Release

Change

Installed latest packages from upstream dependencies.

Fixed

Fixed an issue where Jupyter Server terminal configuration could overwrite the Dataproc plugin server extension setting or fail to apply the terminal disable setting on container startup.

## October 12, 2026

Change

### 20261011.00_p0 Release

Change

Installed latest packages from upstream dependencies.

Fixed

Fixed an issue where gcloud and gsutil failed to load with an AttributeError in OpenSSL.crypto due to a version mismatch between pyOpenSSL and cryptography.

## October 05, 2026

Change

### 20261004.00_p0 Release

Change

Installed latest packages from upstream dependencies.

Change

The BigQuery JupyterLab plugin is now enabled independently of the Dataproc plugin: it is enabled by default and can be turned off with the new disable-bigquery instance metadata key, while disable-mixer now controls only the Dataproc plugin.

## September 28, 2026

Change

### 20260927.00_p0 Release

Change

Installed latest packages from upstream dependencies.

Security

Bulk security patch remediating Critical and High-severity CVEs in the Workbench custom container images.

## September 21, 2026

Change

### 20260920.00_p0 Release

Change

Installed latest packages from upstream dependencies.

Feature

JupyterLab now forwards client-side logs (console errors, uncaught exceptions, unhandled promise rejections, and failed network requests) to the instance backend, where they surface in Cloud Logging for easier debugging.

## September 13, 2026

Change

### 20260913.00_p0 Release

Change

Installed latest packages from upstream dependencies.

Fixed

Fixed the %%bigquery notebook cell magic, which returned an error instead of query results in JupyterLab 4.

## August 30, 2026

Change

### 20260831.01_p0 Release

Change

Installed latest packages from upstream dependencies.

Fixed

The terminal and file browser are now more responsive when working in a Cloud Storage bucket that is mounted through the file browser. Frequent background checks for non-existent files are now cached instead of repeatedly querying Cloud Storage, which previously could make actions such as listing files or running terminal commands take several seconds.

Fixed

Cloud Storage buckets that you mount through the file browser are now automatically re-mounted after the instance is restarted or is stopped and started. Previously the mounted folder could be left behind as an empty, unusable directory that had to be manually removed and re-mounted.

Change

The obsolete google-cloud-sdk transitional package is no longer installed. The Google Cloud CLI itself is unchanged; it was already provided by the google-cloud-cli package.

## August 23, 2026

Change

### 20260823-2330-rc0 Release

Change

Installed latest packages from upstream dependencies.

## August 16, 2026

Change

### 20260816-2330-rc0 Release

Change

Updated the CUDA base image from 12.8.1 to 12.9.2 (CUDA 12.9, cuDNN 9.10). This is a minor CUDA 12 update, binary compatible with the previous image, and also addresses known vulnerabilities in a bundled NVIDIA profiler component.

Security

Updated the bundled Ruby gems rexml and net-imap to patched versions, addressing known vulnerabilities.

Deprecated

Removed the JupyterLab 3 environment from the Python 3.12 custom container; JupyterLab 4 is now the only JupyterLab environment and is always used. The Python 3.10 images are unaffected.

Security

Updated aiohttp, joblib and cryptography to patched versions, addressing known vulnerabilities including CVE-2022-21797 and CVE-2025-69223.

Change

Installed latest packages from upstream dependencies.

## August 09, 2026

Change

Installed latest packages from upstream dependencies.

Change

### 20260809-2330-rc0 Release

Fixed

Fixed the Git panel's grayed out buttons which were disabled due to an issue with the Jupyter Lab's Git plugin introduced in version 0.54.0.

## August 02, 2026

Change

### 20260802-2330-rc0 Release

Fixed

Fixed issue with JupyterLab UI silently reverting file changes and interrupting kernels due to Gemini CLI's auto reload extension.

Change

The JupyterLab last-active and auto-reload extensions are now enabled only when Gemini CLI is configured, preventing them from affecting the native JupyterLab UI otherwise.

Change

Installed latest packages from upstream dependencies.

Fixed

Fixed an error that could prevent creating new `micromamba` environments at runtime due to package cache permissions.

## July 13, 2026

Feature

**Secure Boot is compatible with GPUs**

You can now enable Secure Boot on Agent Platform Workbench instances that have a GPU attached. Secure Boot with GPUs is supported on the `workbench-instances-2603` VM image and the `workbench-container-2606` custom container, which include a Secure Boot-signed NVIDIA GPU driver so the driver loads under Secure Boot. For more information, see [Create an instance](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/create) .

## June 30, 2026

Feature

**Python 3.12 base containers for Agent Platform Workbench custom containers**

You can build [custom containers](https://docs.cloud.google.com/gemini-enterprise-agent-platform/notebooks/workbench/instances/create-custom-container) for Agent Platform Workbench instances using Python 3.12 base containers, in addition to the default Python 3.10 base containers. The Python 3.12 standard and slim base containers are available at the following URIs:

- `us-docker.pkg.dev/workbench-images/gcr.io/workbench-container-2606:latest`
- `us-docker.pkg.dev/workbench-images/gcr.io/workbench-container-slim-2606:latest`
