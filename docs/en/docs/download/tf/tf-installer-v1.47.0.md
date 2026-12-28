---
MTPE: windsonsea
date: 2026-12-08
hide:
  - navigation
---

# d.run Token Factory v1.47.0

This page provides offline installation packages and checksum files for d.run Token Factory.

[Return to Download Index](../index.md#download-drun-token-factory){ .md-button } [More Legacy Versions](./index.md){ .md-button }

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

- For installation instructions, see [Offline Install d.run Token Factory](https://docs.daocloud.io/en/tf/install/start-install/).
- Contact: info@daocloud.io or 400 002 6898

## Modules

d.run Token Factory includes the following modules, which can be used on-demand to meet various application scenarios:

| Modules | Description | Versions |
| ------- | ----------- | -------- |
| 大模型服务平台 | 提供从模型部署到运维管理的全生命周期服务，帮助企业和开发者高效地接入和使用各类大模型能力 | [v0.21.3](../../hydra/intro/release-notes.md#v0213) |
| Compute Management Platform | A platform for operating compute resources | [v0.19.0](../../tf/zestu/index.md) |
| 容器管理 | 管理集群、节点、工作负载、Helm 应用、CRD、命名空间等 K8s 核心功能 | [v0.52.0](../../kpanda/intro/release-notes.md#v0520) |
| 设备管理 | 面向智算中心打造的 Kubernetes 云原生基础设施管理组件，能够统一管理主机、交换机等硬件资源 | [v0.7.2](../../topohub/intro/release-notes.md#v072) |
| 镜像仓库 | 用于存储 K8s、DevOps 和容器应用开发的镜像 | [v0.26.0](../../kangaroo/intro/release-notes.md#v0260) |
| 云原生网络 | 针对不同的 Linux 内核，支持多种 CNI 组合方案 | [v0.19.3](../../network/intro/release-notes.md) |
| 云原生存储 | 提供统一数据存储服务，支持文件、对象、块、本地存储，轻松接入存储厂商方案 | [v1.1.2](../../storage/hwameistor/release-notes.md) |
| 费用中心 | 费用和账单管理系统 | [v0.20.1](../../tf/leopard/index.md) |
| 全局管理 | 负责用户访问控制、权限、工作空间与层级、审计日志、个性化外观设置等 | [v1.52.0](../../ghippo/intro/release-notes.md#v1520) |
| 可观测性 | 提供丰富的仪表盘、场景监控、数据查询、告警等图文信息 | [v1.46.0](../../insight/intro/release-notes.md#v1460) |

## More

- [Online Docs](../../index.md)
- [Report Bugs](https://github.com/DaoCloud/DaoCloud-docs/issues)
