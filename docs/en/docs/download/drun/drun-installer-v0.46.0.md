---
MTPE: windsonsea
date: 2026-11-12
hide:
  - navigation
---

# d.run AI OS v0.46.0

This page provides offline installation packages and checksum files for d.run AI OS.

[Return to Download Index](../index.md#download-drun-ai-os){ .md-button } [More Legacy Versions](./index.md){ .md-button }

## Download

| Filename | Version | Architecture | Size | Download | Date |
| ------- | --- | ---- | ------ | --- | ------- |
| offline-v0.46.0-amd64.tar | v0.46.0 | AMD 64 | 44.76 GB | [:arrow_down: Download](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/dce5/offline-v0.46.0-amd64.tar) | 2026-11-12 |
| offline-v0.46.0-arm64.tar | v0.46.0 | <font color="green">ARM 64</font> | 41.45 GB | [:arrow_down: Download](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/dce5/offline-v0.46.0-arm64.tar) | 2026-11-12 |

## Verification

Go to the directory where the offline installation package is downloaded.

=== "AMD 64"

    Run the following command to verify the installation package:

    ```sh
    echo "19f9ef1f105dfe3636eac347c48a7ade67fdd676bd9f453340e99191006962efe95c8c990368d6e1986838e5349383bb901f9a6489effccf4c0ee903fcab5d0a  offline-v0.46.0-amd64.tar" | sha512sum -c
    ```

    A successful verification prints:

    ```none
    offline-v0.46.0-amd64.tar: OK
    ```

=== "<font color="green">ARM 64</font>"

    Run the following command to verify the installation package:

    ```sh
    echo "7bb70766597461581ea640db4ca8686884d11c6d1b7a24164c4af40837353dfc189da651bcb574c15c18a45e095e789c0e1dcb17727d1e98fac53139156613ff  offline-v0.46.0-arm64.tar" | sha512sum -c
    ```

    A successful verification prints:

    ```none
    offline-v0.46.0-arm64.tar: OK
    ```

## Installation

After verifying the offline package:

=== "AMD 64"

    Run the following command to extract the tarball:

    ```sh
    tar -zxvf offline-v0.46.0-amd64.tar
    ```

=== "<font color="green">ARM 64</font>"

    Run the following command to extract the tarball:

    ```sh
    tar -zxvf offline-v0.46.0-arm64.tar
    ```

- For installation instructions, see [Offline Install d.run AI OS](https://docs.daocloud.io/en/drun/install/start-install/).
- Contact: info@daocloud.io or 400 002 6898

## Modules

d.run AI OS includes the following modules, which can be used on-demand to meet various application scenarios:

| Modules | Description | Versions |
| ------- | ----------- | -------- |
| ClawOS | Multi-agent runtime and governance platform | [v0.7.1](../../drun/clawos/workspace/index.md) |
| LLM Studio | Provides end-to-end lifecycle services from model deployment to operation and maintenance, helping enterprises and developers efficiently integrate and use various large model capabilities. | [v0.20.0](../../hydra/intro/release-notes.md#v0200) |
| AI Lab | An integrated training and inference platform with unified scheduling of compute resources, simplifying AI application development and deployment. | [v0.31.1](../../baize/intro/release-notes.md#v0311) |
| Container Management | Manages clusters, nodes, workloads, Helm applications, CRDs, namespaces, and other core Kubernetes features. | [v0.51.0](../../kpanda/intro/release-notes.md#v0510) |
| Device Management | A Kubernetes cloud native infrastructure management component built for intelligent computing centers, enabling unified management of hosts, switches, and other hardware resources. | [v0.17.0](../../topohub/intro/release-notes.md#v0170) |
| Container Registry | Used to store images for K8s, DevOps, and container application development. | [v0.26.0](../../kangaroo/intro/release-notes.md) |
| Cloud Native Network | Supports multiple CNI combination solutions for different Linux kernels. | [v0.19.2](../../network/intro/release-notes.md) |
| Cloud Native Storage | Provides unified data storage services, supporting file, object, block, and local storage, easily integrating with storage vendor solutions. | [v1.1.1](../../storage/hwameistor/release-notes.md) |
| Global Management | Responsible for user access control, permissions, workspace and hierarchy, audit logs, and custom appearance. | [v0.51.0](../../ghippo/intro/release-notes.md#v0510) |
| Insight | Provides rich dashboards, scene monitoring, data querying, and alert information. | [v0.45.1](../../insight/intro/release-notes.md#v0451) |

## More

- [Online Docs](../../index.md)
- [Report Bugs](https://github.com/DaoCloud/DaoCloud-docs/issues)
