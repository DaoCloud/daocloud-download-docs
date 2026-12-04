---
hide:
  - toc
---

# 推理加速

推理加速（InferY）是管理推理服务的控制面产品，InferX 提供模型加速推理模板。InferY 通过 InferX 模板部署模型服务，因此离线部署时需要分别准备配套版本的 InferY 和 InferX 离线包。

## 最新版本

| 产品 | 版本 | 架构 | 文件大小 | 安装包 | 校验文件 | 更新日期 |
| ---- | ---- | ---- | ------ | ------ | ------ | ------- |
| InferY | [v0.1.0](../../inferx/release-notes.md) | <font color=green>ARM 64</font> | 281.43 MB | [:arrow_down: infery_v0.1.0_arm64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/infery_v0.1.0_arm64.tar) | [:arrow_down: infery_v0.1.0_arm64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/infery_v0.1.0_arm64_checksum.sha512sum) | 2026-12-02 |
| InferY | [v0.1.0](../../inferx/release-notes.md) | AMD 64 | 300.30 MB | [:arrow_down: infery_v0.1.0_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/infery_v0.1.0_amd64.tar) | [:arrow_down: infery_v0.1.0_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/infery_v0.1.0_amd64_checksum.sha512sum) | 2026-12-02 |
| InferX | [v0.7.0](../../inferx/release-notes.md) | AMD 64 | 21.47 GB | [:arrow_down: inferx_v0.7.0_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.7.0_amd64.tar) | [:arrow_down: inferx_v0.7.0_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.7.0_amd64_checksum.sha512sum) | 2026-11-24 |

??? note "展开查看 InferX 历史版本"

    以下版本为 InferX 历史离线包，继续保留用于已有环境的安装和升级。

    | 版本 | 架构 | 文件大小 | 安装包 | 校验文件 | 更新日期 |
    | ---- | --- | ------ | ------ | ------ | ------- |
    | [v0.6.1](../../inferx/release-notes.md) | AMD 64 | 21.49 GB | [:arrow_down: inferx_v0.6.1_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.6.1_amd64.tar) | [:arrow_down: inferx_v0.6.1_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.6.1_amd64_checksum.sha512sum) | 2026-10-29 |
    | [v0.6.0](../../inferx/release-notes.md) | AMD 64 | 21.48 GB | [:arrow_down: inferx_v0.6.0_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.6.0_amd64.tar) | [:arrow_down: inferx_v0.6.0_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.6.0_amd64_checksum.sha512sum) | 2026-10-19 |
    | [v0.5.0](../../inferx/release-notes.md) | AMD 64 | 22.27 GB | [:arrow_down: inferx_v0.5.0_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.5.0_amd64.tar) | [:arrow_down: inferx_v0.5.0_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.5.0_amd64_checksum.sha512sum) | 2026-09-03 |
    | [v0.4.0](../../inferx/release-notes.md) | AMD 64 | 9.90 GB | [:arrow_down: inferx_v0.4.0_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.4.0_amd64.tar) | [:arrow_down: inferx_v0.4.0_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.4.0_amd64_checksum.sha512sum) | 2026-07-20 |
    | [v0.3.0](../../inferx/release-notes.md) | AMD 64 | 10.77 GB | [:arrow_down: inferx_v0.3.0_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.3.0_amd64.tar) | [:arrow_down: inferx_v0.3.0_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.3.0_amd64_checksum.sha512sum) | 2026-06-08 |
    | [v0.2.0](../../inferx/release-notes.md) | AMD 64 | 10.77 GB | [:arrow_down: inferx_v0.2.0_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.2.0_amd64.tar) | [:arrow_down: inferx_v0.2.0_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.2.0_amd64_checksum.sha512sum) | 2026-05-12 |
    | [v0.1.0](../../inferx/release-notes.md) | AMD 64 | 9.98 GB | [:arrow_down: inferx_v0.1.0_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.1.0_amd64.tar) | [:arrow_down: inferx_v0.1.0_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.1.0_amd64_checksum.sha512sum) | 2026-04-27 |

## 校验 InferX 离线包

以 InferX `v0.7.0` 为例，在安装包和校验文件所在目录执行：

```sh
sha512sum --check inferx_v0.7.0_amd64_checksum.sha512sum
```

校验成功后应显示：

```none
inferx_v0.7.0_amd64.tar: OK
```

## 离线安装推理加速

推理加速离线包包含 `infery` 和 `infery-agent` 两个 Chart 及其依赖镜像，不包含 InferX 的 Chart、模型运行时或推理服务镜像。安装前请先分别准备匹配版本的 InferX 离线包。

1. 下载与目标节点架构匹配的推理加速安装包和校验文件，使用 `sha512sum --check` 校验完整性。

2. 将安装包解压到火种节点，使用 charts-syncer 将其中的 Chart 和镜像同步到目标 Helm/OCI 仓库。

3. 在管理集群安装或升级 `infery`，在每个工作集群安装或升级 `infery-agent`。升级已有实例时保留原有 values，并确认 Dynamo Operator、Gateway API 和 InferencePool 等 CRD 的维护方，避免重复安装。

详细步骤请参阅[推理加速离线安装与升级](../../inferx/offline.md)。

如有许可密钥相关问题，请联系 DaoCloud 交付团队：info@daocloud.io 或 400 002 6898。
