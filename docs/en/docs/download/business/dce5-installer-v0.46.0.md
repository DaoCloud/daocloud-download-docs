---
MTPE: windsonsea
date: 2026-11-12
hide:
  - navigation
---

# DCE with Installer v0.46.0

This page provides offline installation packages and checksum files for DCE.

[Return to Download Index](../index.md#download-dce-enterprise){ .md-button } [More Legacy Versions](./dce5-installer-history.md){ .md-button }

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

- See [DCE Installation Guide](../../install/commercial/start-install.md)
- Contact: info@daocloud.io or 400 002 6898

## Modules

DCE includes the following modules, which can be used on-demand to meet various application scenarios:

| Modules | Description | Versions |
| ------- | ----------- | -------- |
| Global Management | Responsible for user access control, permissions, workspace and hierarchy, audit logs, and custom appearance. | [v0.51.0](../../ghippo/intro/release-notes.md#v0510) |
| Container Management | Manages clusters, nodes, workloads, Helm applications, CRDs, namespaces, and other core Kubernetes features. | [v0.51.0](../../kpanda/intro/release-notes.md#v0510) |
| Insight | Provides rich dashboards, scene monitoring, data querying, and alert information. | [v0.45.1](../../insight/intro/release-notes.md#v0451) |
| Workbench | A container-based DevOps application platform that supports Jenkins, Tekton, GitOps, and other pipeline jobs. | [v0.42.0](../../amamba/intro/release-notes.md#v0420) |
| MultiCloud Management | Centralized management of multicloud, hybrid cloud, and cross-cloud resources for application orchestration, with capabilities such as multicloud disaster recovery and fault recovery. | [v0.24.0](../../kairship/intro/release-notes.md#v0240) |
| Microservice Engine | Provides governance capabilities such as service registration, discovery, configuration management, and microservice gateway. | [v0.57.3](../../skoala/intro/release-notes.md#v0573) |
| Service Mesh | Next-generation service mesh built on Istio open-source technology for cloud-native applications. | [v0.40.0](../../mspider/intro/release-notes.md#v0400) |
| Middleware Elasticsearch | Currently the preferred full-text search engine. | [v0.29.0](../../middleware/elasticsearch/release-notes.md#v0290) |
| Middleware Kafka | Distributed message queue service based on the open-source software Kafka. | [v0.31.0](../../middleware/kafka/release-notes.md#v0310) |
| Middleware MySQL | The most widely used open-source relational database. | [v0.31.0](../../middleware/mysql/release-notes.md#v0310) |
| Middleware RabbitMQ | Open-source message broker software that implements the Advanced Message Queuing Protocol (AMQP). | [v0.34.0](../../middleware/rabbitmq/release-notes.md#v0340) |
| Middleware Redis | An in-memory database caching service. | [v0.31.2](../../middleware/redis/release-notes.md#v0312) |
| Container Registry | Used to store images for K8s, DevOps, and container application development. | [v0.26.0](../../kangaroo/intro/release-notes.md) |
| Networking | Supports multiple CNI combination solutions for different Linux kernels. | [v0.19.2](../../network/intro/release-notes.md) |
| Storage | Provides unified data storage services, supporting file, object, block, and local storage, easily integrating with storage vendor solutions. | [v1.1.1](../../storage/hwameistor/release-notes.md) |

## More

- [Online Docs](../../dce/index.md)
- [Report Bugs](https://github.com/DaoCloud/DaoCloud-docs/issues)
