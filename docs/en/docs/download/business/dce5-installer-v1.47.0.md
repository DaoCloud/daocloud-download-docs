---
MTPE: windsonsea
date: 2026-12-08
hide:
  - navigation
---

# DCE Enterprise with Installer v1.47.0

This page provides offline installation packages and checksum files for DCE Enterprise edition.

[Return to Download Index](../index.md#download-dce-enterprise){ .md-button } [更多历史版本](./dce5-installer-history.md){ .md-button }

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

- For installation instructions, see [Install DCE Enterprise](../../install/commercial/start-install.md).
- Contact: info@daocloud.io or 400 002 6898

## Modules

DCE Enterprise includes the following modules, which can be used on-demand to meet various application scenarios:

| Modules | Description | Versions |
| ------- | ----------- | -------- |
| 全局管理 | 负责用户访问控制、权限、工作空间与层级、审计日志、个性化外观设置等 | [v1.52.0](../../ghippo/intro/release-notes.md#v1520) |
| 容器管理 | 管理集群、节点、工作负载、Helm 应用、CRD、命名空间等 K8s 核心功能 | [v0.52.0](../../kpanda/intro/release-notes.md#v0520) |
| 可观测性 | 提供丰富的仪表盘、场景监控、数据查询、告警等图文信息 | [v1.46.0](../../insight/intro/release-notes.md#v1460) |
| 应用工作台 | 基于容器的 DevOps 应用平台，支持 Jenkins, Tekton, GitOps 等流水线作业 | [v0.43.0](../../amamba/intro/release-notes.md#v0430) |
| 多云编排 | 集中管理多云、混合云、跨云资源的应用编排，具备多云灾备、故障恢复等能力 | [v0.25.0](../../kairship/intro/release-notes.md#v0250) |
| 微服务引擎 | 提供注册发现、服务治理、配置管理、微服务网关等治理能力 | [v0.58.0](../../skoala/intro/release-notes.md#v0580) |
| 服务网格 | 基于 Istio 开源技术构建的面向云原生应用的下一代服务网格 | [v0.41.0](../../mspider/intro/release-notes.md#v0410) |
| 中间件 Elasticsearch | 目前首选的全文搜索引擎 | [v0.30.0](../../middleware/elasticsearch/release-notes.md#v0300) |
| 中间件 Kafka | 基于开源软件 Kafka 提供的分布式消息队列服务 | [v0.32.0](../../middleware/kafka/release-notes.md#v0320) |
| 中间件 MinIO | 一款非常热门的轻量、开源对象存储方案 | [v0.27.0](../../middleware/minio/release-notes.md#v0270) |
| 中间件 MySQL | 应用最广泛的开源关系数据库 | [v0.32.0](../../middleware/mysql/release-notes.md#v0320) |
| 中间件 RabbitMQ | 实现了高级消息队列协议 (AMQP) 的开源消息代理软件 | [v0.35.0](../../middleware/rabbitmq/release-notes.md#v0350) |
| 中间件 Redis | 一款内存数据库缓存服务 | [v0.32.0](../../middleware/redis/release-notes.md#v0320) |
| 镜像仓库 | 用于存储 K8s、DevOps 和容器应用开发的镜像 | [v0.26.0](../../kangaroo/intro/release-notes.md) |
| 网络 | 针对不同的 Linux 内核，支持多种 CNI 组合方案 | [v0.19.3](../../network/intro/release-notes.md) |
| 存储 | 提供统一数据存储服务，支持文件、对象、块、本地存储，轻松接入存储厂商方案 | [v1.1.2](../../storage/hwameistor/release-notes.md) |

## More

- [Online Docs](../../dce/index.md)
- [Report Bugs](https://github.com/DaoCloud/DaoCloud-docs/issues)
