---
date: 2026-12-08
hide:
  - navigation
---

# DCE 社区版 v1.47.0

本页可下载 DCE 社区版的离线安装包和校验文件。

[返回下载导览页](../index.md#dce){ .md-button } [更多历史版本](./dce5-installer-history.md){ .md-button }

## 下载

| 文件名称 | 版本 | 架构 | 文件大小 | 下载 | 更新日期 |
| ------- | --- | ---- | ------ | --- | ------- |
| offline-community-v1.47.0-amd64.tar | v1.47.0 | AMD 64 | 8.21 GB | [:arrow_down: 下载](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/dce5/offline-community-v1.47.0-amd64.tar) | 2026-12-08 |
| offline-community-v1.47.0-arm64.tar | v1.47.0 | <font color="green">ARM 64</font> | 7.67 GB | [:arrow_down: 下载](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/dce5/offline-community-v1.47.0-arm64.tar) | 2026-12-08 |

## 校验

进入离线安装包下载目录。

=== "AMD 64"

    执行以下命令校验安装包：

    ```sh
    echo "8f71a4dcac67ac66e9ef1c9fc9ba18767fade130fd0389ed3db0d95f0aeba56bd713746dd1f5e656e4f999e21c0871a09ef0330edc3989ba1e7623536edac9ee  offline-community-v1.47.0-amd64.tar" | sha512sum -c
    ```

    校验成功会打印：

    ```none
    offline-community-v1.47.0-amd64.tar: OK
    ```

=== "<font color="green">ARM 64</font>"

    执行以下命令校验安装包：

    ```sh
    echo "de6ee54e7c4e647dd52f0dce7d56cf91ed33c43cdf36aa833a5d04b24ded9d43ae3f6873a2cdbaa0237b6695242aa47ebea01a054be9242df33e2f7bebd2440b  offline-community-v1.47.0-arm64.tar" | sha512sum -c
    ```

    校验成功会打印：

    ```none
    offline-community-v1.47.0-arm64.tar: OK
    ```

## 安装

成功校验离线包之后，

=== "AMD 64"

    执行以下命令解压缩 tar 包：

    ```sh
    tar -zxvf offline-community-v1.47.0-amd64.tar
    ```

=== "<font color="green">ARM 64</font>"

    执行以下命令解压缩 tar 包：

    ```sh
    tar -zxvf offline-community-v1.47.0-arm64.tar
    ```

- 安装请参阅[社区版安装流程](../../install/community/k8s/online.md#_2)
- 成功安装之后请[申请免费社区体验](../../dce/license0.md)

## 模块

DCE 社区版默认包含以下模块：

| 模块     | 介绍            | 最新动态         |
| -------- | -------------- | -------------- |
| 全局管理 | 负责用户访问控制、权限、工作空间与层级、审计日志、个性化外观设置等 | [v1.52.0](../../ghippo/intro/release-notes.md#v1520) |
| 容器管理 | 管理集群、节点、工作负载、Helm 应用、CRD、命名空间等 K8s 核心功能 | [v0.52.0](../../kpanda/intro/release-notes.md#v0520) |
| 可观测性 | 提供丰富的仪表盘、场景监控、数据查询、告警等图文信息 | [v1.46.0](../../insight/intro/release-notes.md#v1460) |

## 更多

- [在线文档](../../dce/index.md)
- [报告 bug](https://github.com/DaoCloud/DaoCloud-docs/issues)
