---
MTPE: windsonsea
date: 2026-12-08
hide:
  - navigation
---

# DCE Community with Installer v1.47.0

This page provides downloads for the offline installation package and verification files for DCE Community.

[Return to Download Guide](../index.md#download-dce-community){ .md-button } [更多历史版本](./dce5-installer-history.md){ .md-button }

## Download

| Filename | Version | Architecture | Size | Download | Date |
| ------- | --- | ---- | ------ | --- | ------- |
| offline-community-v1.47.0-amd64.tar | v1.47.0 | AMD 64 | 8.21 GB | [:arrow_down: Download](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/dce5/offline-community-v1.47.0-amd64.tar) | 2026-12-08 |
| offline-community-v1.47.0-arm64.tar | v1.47.0 | <font color="green">ARM 64</font> | 7.67 GB | [:arrow_down: Download](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/dce5/offline-community-v1.47.0-arm64.tar) | 2026-12-08 |

## Verification

Go to the directory where the offline installation package is downloaded.

=== "AMD 64"

    Run the following command to verify the installation package:

    ```sh
    echo "8f71a4dcac67ac66e9ef1c9fc9ba18767fade130fd0389ed3db0d95f0aeba56bd713746dd1f5e656e4f999e21c0871a09ef0330edc3989ba1e7623536edac9ee  offline-community-v1.47.0-amd64.tar" | sha512sum -c
    ```

    A successful verification prints:

    ```none
    offline-community-v1.47.0-amd64.tar: OK
    ```

=== "<font color="green">ARM 64</font>"

    Run the following command to verify the installation package:

    ```sh
    echo "de6ee54e7c4e647dd52f0dce7d56cf91ed33c43cdf36aa833a5d04b24ded9d43ae3f6873a2cdbaa0237b6695242aa47ebea01a054be9242df33e2f7bebd2440b  offline-community-v1.47.0-arm64.tar" | sha512sum -c
    ```

    A successful verification prints:

    ```none
    offline-community-v1.47.0-arm64.tar: OK
    ```

## Installation

After verifying the offline package:

=== "AMD 64"

    Run the following command to extract the tarball:

    ```sh
    tar -zxvf offline-community-v1.47.0-amd64.tar
    ```

=== "<font color="green">ARM 64</font>"

    Run the following command to extract the tarball:

    ```sh
    tar -zxvf offline-community-v1.47.0-arm64.tar
    ```

- For installation instructions, see [Install DCE Community](../../install/community/k8s/online.md#_2).
- After installation, [apply for a free community trial](../../dce/license0.md).

## Modules

DCE Community includes the following modules by default:

| Modules | Description | Versions |
| -------- | -------------- | -------------- |
| 全局管理 | 负责用户访问控制、权限、工作空间与层级、审计日志、个性化外观设置等 | [v1.52.0](../../ghippo/intro/release-notes.md#v1520) |
| 容器管理 | 管理集群、节点、工作负载、Helm 应用、CRD、命名空间等 K8s 核心功能 | [v0.52.0](../../kpanda/intro/release-notes.md#v0520) |
| 可观测性 | 提供丰富的仪表盘、场景监控、数据查询、告警等图文信息 | [v1.46.0](../../insight/intro/release-notes.md#v1460) |

## More

- [Online Docs](../../dce/index.md)
- [Report Bugs](https://github.com/DaoCloud/DaoCloud-docs/issues)
