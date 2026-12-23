---
MTPE: windsonsea
date: 2026-07-07
hide:
  - navigation
---

# d.run Token Factory v0.42.0

This page provides offline installation packages and checksum files for d.run Token Factory.

[Return to Download Index](../index.md#download-drun-token-factory){ .md-button } [More Historical Versions](./index.md){ .md-button }

## Download

| Filename | Version | Architecture | Size | Download | Date |
| ------- | --- | ---- | ------ | --- | ------- |
| offline-v0.42.0-amd64.tar | v0.42.0 | AMD 64 | 35.57 GB | [:arrow_down: Download](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/dce5/offline-v0.42.0-amd64.tar) | 2026-07-07 |
| offline-v0.42.0-arm64.tar | v0.42.0 | <font color="green">ARM 64</font> | 31.52 GB | [:arrow_down: Download](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/dce5/offline-v0.42.0-arm64.tar) | 2026-07-07 |

## Verification

Navigate to the directory where the offline package is downloaded.

=== "AMD 64"

    Run the following command to verify the package:

    ```sh
    echo "37ced76d90898efb4b74175127314f9a8c83b4e36add741f0df03bcace877a13c0f1aab3dda0b0464d027f6f4f54a3b25b9f7a2f596c84d9300dde2aba7a15bb  offline-v0.42.0-amd64.tar" | sha512sum -c
    ```

    If the verification succeeds, the output will be:

    ```none
    offline-v0.42.0-amd64.tar: OK
    ```

=== "<font color="green">ARM 64</font>"

    Run the following command to verify the package:

    ```sh
    echo "af5e028ad928de3ce02305b9416bad5bdf2e49e52fc32be689a911915029e424abe50f84720b03aa5d0f360c3db3e74424e7db2f9a1b090070c1bcbc9f218697  offline-v0.42.0-arm64.tar" | sha512sum -c
    ```

    If the verification succeeds, the output will be:

    ```none
    offline-v0.42.0-arm64.tar: OK
    ```

## Installation

After successfully verifying the offline package,

=== "AMD 64"

    Run the following command to extract the tar package:

    ```sh
    tar -xvf offline-v0.42.0-amd64.tar
    ```

=== "<font color="green">ARM 64</font>"

    Run the following command to extract the tar package:

    ```sh
    tar -xvf offline-v0.42.0-arm64.tar
    ```

- For installation instructions, see [Offline Install d.run Token Factory](https://docs.daocloud.io/en/tf/install/start-install/).
- After successful installation, contact us for a license: email info@daocloud.io or call 400 002 6898.

## Modules

d.run Token Factory includes the following modules, which can be used on-demand to meet various application scenarios:

| Modules | Description | Versions |
| ---- | --- | ------ |
| LLM Studio | Provides end-to-end lifecycle services from model deployment to operation and maintenance, helping enterprises and developers efficiently integrate and use various large model capabilities. | [v0.16.0](../../hydra/intro/release-notes.md#v0160) |
| AI Apps | Build intelligent applications | [v0.5.0](../../tf/dak/index.md) |
| InferX | Inference acceleration management | [v0.3.0](../../inferx/index.md) |
| Compute Management Platform | A platform for operating compute resources | [v0.16.0](../../tf/zestu/index.md) |
| Container Management | Manages clusters, nodes, workloads, Helm applications, CRDs, namespaces, and other core Kubernetes features. | [v0.48.1](../../kpanda/intro/release-notes.md#v0481) |
| Device Management | A Kubernetes cloud native infrastructure management component built for intelligent computing centers, enabling unified management of hosts, switches, and other hardware resources. | [v0.6.0](../../topohub/intro/release-notes.md#v060) |
| Container Registry | Used to store images for K8s, DevOps, and container application development. | [v0.25.0](../../kangaroo/intro/release-notes.md#v0250) |
| Cloud Native Network | Supports multiple CNI combination solutions for different Linux kernels. | [v0.16.6](../../network/intro/release-notes.md#v0166) |
| Cloud Native Storage | Provides unified data storage services, supporting file, object, block, and local storage, easily integrating with storage vendor solutions. | [v1.0.2](../../storage/hwameistor/release-notes.md#v102) |
| Billing Center | A billing and invoice management system | [v0.1.0](../../tf/leopard/index.md) |
| Global Management | Responsible for user access control, permissions, workspace and hierarchy, audit logs, and custom appearance. | [v0.48.0](../../ghippo/intro/release-notes.md#v0480) |
| Insight | Provides rich dashboards, scene monitoring, data querying, and alert information. | [v0.42.2](../../insight/intro/release-notes.md#v0422) |

## More

- [Online Docs](../../index.md)
- [Report Bugs](https://github.com/DaoCloud/DaoCloud-docs/issues)
