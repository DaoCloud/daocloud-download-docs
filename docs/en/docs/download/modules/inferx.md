---
hide:
  - toc
---

# Turbo Inference

Turbo Inference (InferY) is the control plane for managing inference services. InferX provides templates for accelerated model inference. InferY uses InferX templates to deploy model services, so offline deployments require compatible versions of both packages.

## Latest versions

| Product | Version | Architecture | File Size | Package | Checksum File | Release Date |
| ------- | ------- | ------------ | --------- | ------- | ------------- | ------------ |
| InferY | [v0.1.0](../../inferx/release-notes.md) | <font color=green>ARM 64</font> | 281.43 MB | [:arrow_down: infery_v0.1.0_arm64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/infery_v0.1.0_arm64.tar) | [:arrow_down: infery_v0.1.0_arm64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/infery_v0.1.0_arm64_checksum.sha512sum) | 2026-12-02 |
| InferY | [v0.1.0](../../inferx/release-notes.md) | AMD 64 | 300.30 MB | [:arrow_down: infery_v0.1.0_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/infery_v0.1.0_amd64.tar) | [:arrow_down: infery_v0.1.0_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/infery_v0.1.0_amd64_checksum.sha512sum) | 2026-12-02 |
| InferX | [v0.7.0](../../inferx/release-notes.md) | AMD 64 | 21.47 GB | [:arrow_down: inferx_v0.7.0_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.7.0_amd64.tar) | [:arrow_down: inferx_v0.7.0_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.7.0_amd64_checksum.sha512sum) | 2026-11-24 |

??? note "Click to view InferX historical releases"

    The following InferX packages are retained for existing environment installation and upgrades.

    | Version | Architecture | File Size | Package | Checksum File | Release Date |
    | ------- | ------------ | --------- | ------- | ------------- | ------------ |
    | [v0.6.1](../../inferx/release-notes.md) | AMD 64 | 21.49 GB | [:arrow_down: inferx_v0.6.1_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.6.1_amd64.tar) | [:arrow_down: inferx_v0.6.1_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.6.1_amd64_checksum.sha512sum) | 2026-10-29 |
    | [v0.6.0](../../inferx/release-notes.md) | AMD 64 | 21.48 GB | [:arrow_down: inferx_v0.6.0_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.6.0_amd64.tar) | [:arrow_down: inferx_v0.6.0_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.6.0_amd64_checksum.sha512sum) | 2026-10-19 |
    | [v0.5.0](../../inferx/release-notes.md) | AMD 64 | 22.27 GB | [:arrow_down: inferx_v0.5.0_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.5.0_amd64.tar) | [:arrow_down: inferx_v0.5.0_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.5.0_amd64_checksum.sha512sum) | 2026-09-03 |
    | [v0.4.0](../../inferx/release-notes.md) | AMD 64 | 9.90 GB | [:arrow_down: inferx_v0.4.0_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.4.0_amd64.tar) | [:arrow_down: inferx_v0.4.0_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.4.0_amd64_checksum.sha512sum) | 2026-07-20 |
    | [v0.3.0](../../inferx/release-notes.md) | AMD 64 | 10.77 GB | [:arrow_down: inferx_v0.3.0_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.3.0_amd64.tar) | [:arrow_down: inferx_v0.3.0_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.3.0_amd64_checksum.sha512sum) | 2026-06-08 |
    | [v0.2.0](../../inferx/release-notes.md) | AMD 64 | 10.77 GB | [:arrow_down: inferx_v0.2.0_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.2.0_amd64.tar) | [:arrow_down: inferx_v0.2.0_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.2.0_amd64_checksum.sha512sum) | 2026-05-12 |
    | [v0.1.0](../../inferx/release-notes.md) | AMD 64 | 9.98 GB | [:arrow_down: inferx_v0.1.0_amd64.tar](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.1.0_amd64.tar) | [:arrow_down: inferx_v0.1.0_amd64_checksum.sha512sum](https://qiniu-download-public.daocloud.io/DaoCloud_Enterprise/inferx_v0.1.0_amd64_checksum.sha512sum) | 2026-04-27 |

## Verify the InferX offline package

For InferX `v0.7.0`, run the following command in the directory containing the package and checksum file:

```sh
sha512sum --check inferx_v0.7.0_amd64_checksum.sha512sum
```

Successful verification prints:

```none
inferx_v0.7.0_amd64.tar: OK
```

## Install Turbo Inference offline

The InferY package contains the `infery` and `infery-agent` charts and their dependent images. It does not contain the InferX chart, model runtimes, or inference-service images. Prepare the matching InferX offline package separately before installation.

1. Download the package and checksum file for the target architecture, then verify the package with `sha512sum --check`.

2. Extract the package on a staging node and use charts-syncer to synchronize its charts and images to the target Helm/OCI repositories.

3. Install or upgrade `infery` on the management cluster and `infery-agent` on each worker cluster. Keep existing values during upgrades and confirm which component owns Dynamo Operator, Gateway API, and InferencePool CRDs to avoid duplicate installation.

For details, see [Install and upgrade Turbo Inference offline](../../inferx/offline.md).

If you have any license key-related questions, please contact the DaoCloud delivery team.
Email info@daocloud.io or call 400 002 6898.
