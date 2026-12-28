---
MTPE: windsonsea
date: 2026-12-08
hide:
  - navigation
---

# DCE with Installer v1.47.0

This page provides offline installation packages and checksum files for DCE.

[Return to Download Index](../index.md#download-dce-enterprise){ .md-button } [More Legacy Versions](./dce5-installer-history.md){ .md-button }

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

- For installation instructions, see [Install DCE](../../install/commercial/start-install.md).
- Contact: info@daocloud.io or 400 002 6898

## Modules

DCE includes the following modules, which can be used on-demand to meet various application scenarios:

| Modules | Description | Versions |
| ------- | ----------- | -------- |
| Global Management | Responsible for user access control, permissions, workspace and hierarchy, audit logs, and custom appearance. | [v1.52.0](../../ghippo/intro/release-notes.md#v1520) |
| Container Management | Manages clusters, nodes, workloads, Helm applications, CRDs, namespaces, and other core Kubernetes features. | [v0.52.0](../../kpanda/intro/release-notes.md#v0520) |
| Insight | Provides rich dashboards, scene monitoring, data querying, and alert information. | [v1.46.0](../../insight/intro/release-notes.md#v1460) |
| Workbench | A container-based DevOps application platform that supports Jenkins, Tekton, GitOps, and other pipeline jobs. | [v0.43.0](../../amamba/intro/release-notes.md#v0430) |
| MultiCloud Management | Centralized management of multicloud, hybrid cloud, and cross-cloud resources for application orchestration, with capabilities such as multicloud disaster recovery and fault recovery. | [v0.25.0](../../kairship/intro/release-notes.md#v0250) |
| Microservice Engine | Provides governance capabilities such as service registration, discovery, configuration management, and microservice gateway. | [v0.58.0](../../skoala/intro/release-notes.md#v0580) |
| Service Mesh | Next-generation service mesh built on Istio open-source technology for cloud-native applications. | [v0.41.0](../../mspider/intro/release-notes.md#v0410) |
| Middleware Elasticsearch | Currently the preferred full-text search engine. | [v0.30.0](../../middleware/elasticsearch/release-notes.md#v0300) |
| Middleware Kafka | Distributed message queue service based on the open-source software Kafka. | [v0.32.0](../../middleware/kafka/release-notes.md#v0320) |
| Middleware MySQL | The most widely used open-source relational database. | [v0.32.0](../../middleware/mysql/release-notes.md#v0320) |
| Middleware RabbitMQ | Open-source message broker software that implements the Advanced Message Queuing Protocol (AMQP). | [v0.35.0](../../middleware/rabbitmq/release-notes.md#v0350) |
| Middleware Redis | An in-memory database caching service. | [v0.32.0](../../middleware/redis/release-notes.md#v0320) |
| Container Registry | Used to store images for K8s, DevOps, and container application development. | [v0.26.0](../../kangaroo/intro/release-notes.md) |
| Networking | Supports multiple CNI combination solutions for different Linux kernels. | [v0.19.3](../../network/intro/release-notes.md) |
| Storage | Provides unified data storage services, supporting file, object, block, and local storage, easily integrating with storage vendor solutions. | [v1.1.2](../../storage/hwameistor/release-notes.md) |

## More

- [Online Docs](../../dce/index.md)
- [Report Bugs](https://github.com/DaoCloud/DaoCloud-docs/issues)
