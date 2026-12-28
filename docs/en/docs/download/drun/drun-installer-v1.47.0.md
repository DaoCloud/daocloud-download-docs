---
MTPE: windsonsea
date: 2026-12-08
hide:
  - navigation
---

# d.run AI OS v1.47.0

This page provides offline installation packages and checksum files for d.run AI OS.

[Return to Download Index](../index.md#download-drun-ai-os){ .md-button } [More Legacy Versions](./index.md){ .md-button }

## Download

| Filename | Version | Architecture | Size | Download | Date |
| ------- | --- | ---- | ------ | --- | ------- |
| offline-v1.47.0-amd64.tar | v1.47.0 | AMD 64 | 46.56 GB | [:arrow_down: Download](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/dce5/offline-v1.47.0-amd64.tar) | 2026-12-08 |
| offline-v1.47.0-arm64.tar | v1.47.0 | <font color="green">ARM 64</font> | 43.23 GB | [:arrow_down: Download](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/dce5/offline-v1.47.0-arm64.tar) | 2026-12-08 |

## Verification

Go to the directory where the offline installation package is downloaded.

=== "AMD 64"

    Run the following command to verify the installation package:

    ```sh
    echo "f03ccf522d6d1f3bcc88cbcb91c1b48883daf78bcedb250e774bcb66c3e69cb77fcaaf1343ee6764e1a1a12ad9473c487b160f4abc37fb99a9920e8d41e15ebc  offline-v1.47.0-amd64.tar" | sha512sum -c
    ```

    A successful verification prints:

    ```none
    offline-v1.47.0-amd64.tar: OK
    ```

=== "<font color="green">ARM 64</font>"

    Run the following command to verify the installation package:

    ```sh
    echo "458e35fb2e8a18e17905782052d07432203dd1c634335741ea84e1e42a5a5a05c3549087ce744b6d3df9494c9a71c6609e2d63931d3a0ff503ab0a87c1bc34d4  offline-v1.47.0-arm64.tar" | sha512sum -c
    ```

    A successful verification prints:

    ```none
    offline-v1.47.0-arm64.tar: OK
    ```

## Installation

After verifying the offline package:

=== "AMD 64"

    Run the following command to extract the tarball:

    ```sh
    tar -zxvf offline-v1.47.0-amd64.tar
    ```

=== "<font color="green">ARM 64</font>"

    Run the following command to extract the tarball:

    ```sh
    tar -zxvf offline-v1.47.0-arm64.tar
    ```

- For installation instructions, see [Offline Install d.run AI OS](https://docs.daocloud.io/en/drun/install/start-install/).
- Contact: info@daocloud.io or 400 002 6898

## Modules

d.run AI OS includes the following modules, which can be used on-demand to meet various application scenarios:

| Modules | Description | Versions |
| ------- | ----------- | -------- |
| ClawOS | Multi-agent runtime and governance platform | [v0.8.0](../../drun/clawos/workspace/index.md) |
| LLM Studio | Provides end-to-end lifecycle services from model deployment to operation and maintenance, helping enterprises and developers efficiently integrate and use various large model capabilities. | [v0.21.3](../../hydra/intro/release-notes.md#v0213) |
| AI Lab | An integrated training and inference platform with unified scheduling of compute resources, simplifying AI application development and deployment. | [v0.32.1](../../baize/intro/release-notes.md#v0321) |
| Container Management | Manages clusters, nodes, workloads, Helm applications, CRDs, namespaces, and other core Kubernetes features. | [v0.52.0](../../kpanda/intro/release-notes.md#v0520) |
| Device Management | A Kubernetes cloud native infrastructure management component built for intelligent computing centers, enabling unified management of hosts, switches, and other hardware resources. | [v0.7.2](../../topohub/intro/release-notes.md#v072) |
| Container Registry | Used to store images for K8s, DevOps, and container application development. | [v0.26.0](../../kangaroo/intro/release-notes.md) |
| Cloud Native Network | Supports multiple CNI combination solutions for different Linux kernels. | [v0.19.3](../../network/intro/release-notes.md) |
| Cloud Native Storage | Provides unified data storage services, supporting file, object, block, and local storage, easily integrating with storage vendor solutions. | [v1.1.2](../../storage/hwameistor/release-notes.md) |
| Global Management | Responsible for user access control, permissions, workspace and hierarchy, audit logs, and custom appearance. | [v1.52.0](../../ghippo/intro/release-notes.md#v1520) |
| Insight | Provides rich dashboards, scene monitoring, data querying, and alert information. | [v1.46.0](../../insight/intro/release-notes.md#v1460) |

## More

- [Online Docs](../../index.md)
- [Report Bugs](https://github.com/DaoCloud/DaoCloud-docs/issues)
