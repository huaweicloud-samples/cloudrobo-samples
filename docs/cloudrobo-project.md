# CloudRobo Samples 完整目录与项目发布设计

`cloudrobo-project` 是可按机器人型号构建的运行接入工程。首版以 SO101 为例，一个源码包包含云侧、机器人侧、遥操作适配器和对应的 Harness Provider。

设计建议同时提供两条交付路径。使用官方版本的用户从 GitHub Releases 下载成品包；需要改适配逻辑的用户从对应标签克隆仓库，在本地用同一个入口构建。本文的清单字段、命令和压缩包布局是拟定的仓库交付约定。Harness Provider 的实际入口及平台导入要求需要和对应的加载器确认。

## 实施顺序

1. 迁移三个现有示例，保留其运行入口、相对依赖和工程内部结构。更新示例导航、清单、开发规范和面向用户的贡献指南。所有示例贡献向上游 `dev` 提交 PR。[贡献指南](../CONTRIBUTING.md)
2. 各业务域随首个示例建立目录。公开贡献按任务和发布者归档，通过对应业务域的 README 提供入口。
3. SO101 工程落地时，先确认 R2C 与 Harness Provider 的入口和平台导入要求，再交付本地构建脚本、发布工作流及兼容性验收。

仓库门禁测试统一放在 `.github/tests/`，在仓库根目录运行 `python3 -m unittest discover -s .github/tests -q`。示例专用脚本和验收文件随示例维护。

## 仓库完整目录

目标路径依次是业务域、来源、任务、示例。自有样例在 `official/<task>/<sample-id>/`，用户和合作伙伴的样例在 `third-party/<task>/<publisher>/<sample-id>/`。

```text
cloudrobo-samples/
├── .gitattributes
├── .gitignore
├── README.md
├── CONTRIBUTING.md
├── docs/
│   ├── platform-overview.md
│   ├── compatibility.md
│   ├── conventions/
│   │   └── sample-authoring.md
│   └── cloudrobo-project.md
├── .github/
│   ├── CODEOWNERS
│   ├── workflows/
│   │   ├── ci.yml
│   │   └── release-cloudrobo-project.yml                # 规划
│   ├── scripts/
│   │   └── pr_gate.py
│   └── tests/
│       └── test_pr_gate.py
├── .grape/                                             # 现有审阅配置
│   ├── docs/custom-pr-review/
│   └── skills/qa/custom-pr-review/
└── samples/
    ├── README.md
    ├── simulation/
    │   ├── README.md
    │   ├── official/
    │   │   ├── robot-assets/custom-robot-onboarding/   # 已有示例
    │   │   ├── scene-assets/usd-to-gltf/               # 已有示例
    │   │   ├── evaluation/robotwin-policy-evaluation/  # 已有示例
    │   │   └── synthetic-data/trajectory-generation/
    │   └── third-party/
    │       ├── robot-assets/<publisher>/custom-robot/
    │       └── scene-assets/<publisher>/custom-scene/
    ├── data-preparation/
    │   ├── README.md
    │   ├── official/
    │   │   ├── collection/robot-data-recording/
    │   │   ├── ingestion/local-data-upload/
    │   │   ├── operators/
    │   │   │   ├── custom-data-operator/
    │   │   │   ├── dataset-format-conversion/
    │   │   │   └── dataset-quality-check/
    │   │   └── pipelines/conversion-and-cleaning/
    │   └── third-party/
    │       ├── operators/<publisher>/dataset-conversion-operator/
    │       └── pipelines/<publisher>/custom-cleaning-pipeline/
    ├── model-development/
    │   ├── README.md
    │   ├── official/
    │   │   ├── training/
    │   │   │   ├── vla-fine-tuning/
    │   │   │   └── simulation-rl/
    │   │   ├── hardware-adaptation/ascend-training-adaptation/
    │   │   └── training-outputs/checkpoint-and-metrics/
    │   └── third-party/
    │       ├── training/<publisher>/custom-model-fine-tuning/
    │       └── hardware-adaptation/<publisher>/custom-model-porting/
    └── runtime-operations/
        ├── README.md
        ├── official/
        │   ├── model-serving/inference-service-deployment/
        │   ├── robot-integration/ros2-robot-connection/
        │   ├── task-dispatch/agent-task-dispatch/
        │   ├── agent-integration/agent-adapter/
        │   └── robot-projects/cloudrobo-project/        # 完整工程见下一节
        └── third-party/
            ├── robot-integration/<publisher>/custom-robot-connection/
            ├── agent-integration/<publisher>/custom-agent-adapter/
            ├── teleoperation/<publisher>/custom-teleop-adapter/
            └── robot-projects/<publisher>/<project-id>/
```

标为「已有示例」的三组目录提供源码，其余业务任务和示例路径随交付落地。普通示例在叶子目录提供 README 和清单，再按需要添加 `scripts/`、`project/`、`configs/`、`assets/` 和 `fixtures/`。[示例撰写规范](conventions/sample-authoring.md)

## cloudrobo-project 内部目录

CloudRobo 自有工程路径是 `samples/runtime-operations/official/robot-projects/cloudrobo-project/`。完整工程的组件、构建入口和版本一起维护。同一个型号标识 `so101` 用于关联 R2C 与 Harness。

```text
cloudrobo-project/
├── README.md
├── manifest.yaml                          # 项目版本、支持型号和组件入口
├── LICENSE
├── requirements-build.txt
├── scripts/
│   └── build_release.py                   # 本地与 CI 共用
├── r2c-adapter/
│   └── so101/
│       ├── r2c-cloud-adapter/
│       │   ├── main.py
│       │   ├── config.example.yaml
│       │   └── requirements.txt
│       ├── r2c-robot-adapter/
│       │   ├── main.py
│       │   ├── config.example.yaml
│       │   └── requirements.txt
│       └── r2c-teleop-adapter/
│           ├── main.py
│           ├── config.example.yaml
│           └── requirements.txt
└── harness-providers/
    └── so101/
        ├── provider.py
        ├── config.example.yaml
        └── requirements.txt
```

| 组件 | 使用位置 | 交付内容 |
| --- | --- | --- |
| `r2c-cloud-adapter` | 云侧推理环境 | 模型调用与观测、动作映射的示例，复用 R2C SDK。 |
| `r2c-robot-adapter` | 机器人侧 | 硬件接入、观测上报、动作接收及型号相关配置。 |
| `r2c-teleop-adapter` | 遥操客户端侧 | 将操作者输入接入 R2C，提供对应设备的配置模板。 |
| `harness-providers/so101` | Harness 所在环境 | 将 SO101 注册到约定的 Harness，提供加载入口和配置模板。 |

SO101 的机器人侧可复用 SDK 已有的 LeRobot 适配器和配置，工程负责提供各组件的接线与运行示例。[R2C SDK 支持的机器人](https://support.huaweicloud.com/sdkreference-cloudrobo/cloudrobo_03_0040.html)

## 清单与打包边界

`manifest.yaml` 延续 Samples 的示例元数据，增加项目交付所需的字段。版本只在此处维护。组件通过相对于工程根目录的路径引用，各角色按各自的依赖文件部署。

```yaml
id: cloudrobo-project
title: CloudRobo SO101 接入工程
summary: SO101 的 R2C 与 Harness 接入示例
version: "1.0.0"
format_version: 1
maturity: adaptation-required
tags: [r2c, harness, so101]
cloudrobo_version: ""
dependencies: [hw-cloudrobo-r2c]
hardware: [so101]
maintainers: []
robots:
  so101:
    components:
      r2c-cloud-adapter:
        path: r2c-adapter/so101/r2c-cloud-adapter
        entrypoint: main.py
      r2c-robot-adapter:
        path: r2c-adapter/so101/r2c-robot-adapter
        entrypoint: main.py
      r2c-teleop-adapter:
        path: r2c-adapter/so101/r2c-teleop-adapter
        entrypoint: main.py
      harness-provider:
        path: harness-providers/so101
        entrypoint: provider.py
```

- `--robot so101` 只收录 SO101 的清单条目与声明的组件。构建入口校验组件目录、入口、示例配置及依赖文件，并检查它们在解包后仍可按原相对路径访问。完整的 SDK、Harness 和系统兼容版本以实测结果填入清单和发布说明。
- 包中附带运行说明和相应许可证。配置使用占位值，用户在部署时另行提供凭证包、证书、模型地址、串口及标定文件。模型权重、工作站依赖、缓存和生成物由部署环境各自管理。
- 在临时目录组包，按固定顺序归档，并生成 `SHA256SUMS`。CI 需要解包后验证清单、Python 语法和模拟联调入口，通过后再上传制品。

首版只交付 SO101，可使用短文件名 `cloudrobo-project-1.0.0.tar.gz`。同一版本开始发布多个型号后，按型号出包，例如 `cloudrobo-project-1.1.0-so101.tar.gz`。每个包保留版本化的解包根目录。

```text
dist/
├── cloudrobo-project-1.0.0.tar.gz
└── SHA256SUMS

# 解包后
cloudrobo-project-1.0.0/
├── README.md
├── manifest.yaml
├── LICENSE
├── r2c-adapter/so101/
│   ├── r2c-cloud-adapter/
│   ├── r2c-robot-adapter/
│   └── r2c-teleop-adapter/
└── harness-providers/so101/
```

## 本地构建

以下为构建脚本落地后的命令示例。需要自定义的用户可以在检出标签后创建开发分支，再修改对应的组件或配置模板。

```bash
git clone --branch cloudrobo-project-v1.0.0 \
  https://github.com/huaweicloud-samples/cloudrobo-samples.git
cd cloudrobo-samples/samples/runtime-operations/official/robot-projects/cloudrobo-project
python3 -m pip install -r requirements-build.txt
python3 scripts/build_release.py --robot so101 --output-dir dist
cd dist
shasum -a 256 -c SHA256SUMS
tar -xzf cloudrobo-project-1.0.0.tar.gz
```

## 官方发布

1. 维护者通过 PR 将工程变更合入 `dev`，将 `manifest.yaml` 中的项目版本更新为拟发布版本，并记录已验证的 SDK、Harness 和硬件环境。
2. 从通过检查的 `main` 提交打项目标签，例如 `cloudrobo-project-v1.0.0`。发布工作流核对标签与清单版本，调用本地同款脚本构建。
3. 工作流完成解包验收后，创建 GitHub Release 草稿并附上 `cloudrobo-project-1.0.0.tar.gz`、`SHA256SUMS` 及兼容性说明。维护者检查制品后发布。
4. 首页链接到该 Release 的构建附件。GitHub 自动提供的源码压缩包覆盖整个标签对应的仓库，工程制品通过 Release 附件另外提供。[GitHub Releases 文档](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases)

用户仅调整本地部署参数时，可以下载成品包并填写配置。需要新增机器人型号或更改适配逻辑时，修改源码再自行打包。希望公开分享完整工程的贡献者，可在 `samples/runtime-operations/third-party/robot-projects/<publisher>/<project-id>/` 提交示例，附清单、运行方式和验收结果。构建入口计划支持 `--project-dir` 指向第三方工程目录，按该工程自己的 ID 和版本命名制品。

首版验收以 SO101 工程为单位。先验证包结构、依赖与配置，再在隔离环境中验证观测、模拟动作和 Provider 加载。真机联调与实测版本单独记录。
