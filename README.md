# CloudRobo Samples

[![Status](https://img.shields.io/badge/Status-Incubating-blue)]()
[![Huawei Cloud](https://img.shields.io/badge/Huawei%20Cloud-Samples-red)]()
[![Scenario](https://img.shields.io/badge/Scenario-application%20intelligence-success)](https://3ms.huawei.com/docs/docinfo/1300901382590492672?bookstackId=866760814559879168&gid=3591759&l=zh-cn&documentkind=&attachmentIdx=5)

CloudRobo 具身智能开发平台的示例仓库。这里提供可参考的仿真工程、数据算子、模型开发和运行接入代码。

## 已有示例

| 想完成的任务 | 示例 |
| --- | --- |
| 用 RoboTwin 评测 CloudRobo 模型 | [RoboTwin 评测桥接](samples/simulation/official/evaluation/robotwin-policy-evaluation/) |
| 将 USD 场景转换为 ME 可导入的 glTF | [USD 转 glTF](samples/simulation/official/scene-assets/usd-to-gltf/) |
| 构建自定义机器人本体用于仿真 | [自定义机器人接入](samples/simulation/official/robot-assets/custom-robot-onboarding/) |

以上为 CloudRobo 自有示例。打开示例的 README，核对前置条件后按步骤运行，并用文档中的预期产物验收。[按业务域浏览](samples/)

## 新增示例的目录结构

先选业务域，再看来源和具体任务。每个业务域都分为 `official/`（CloudRobo 自有样例）和 `third-party/`（用户通过 PR 提供、经审阅合入的样例）。用户样例使用 GitHub 用户名或组织名作为发布者目录。下树是目标布局，目录随示例落地。

```text
samples/
├── simulation/
│   ├── official/                         # 自有
│   │   ├── evaluation/robotwin-policy-evaluation/
│   │   ├── scene-assets/usd-to-gltf/
│   │   └── robot-assets/custom-robot-onboarding/
│   └── third-party/                       # 用户提供
│       └── scene-assets/<publisher>/custom-scene/
├── data-preparation/
│   ├── official/                         # 自有
│   │   ├── operators/custom-data-operator/
│   │   └── pipelines/conversion-and-cleaning/
│   └── third-party/                       # 用户提供
│       └── operators/<publisher>/dataset-conversion-operator/
├── model-development/
│   ├── official/                         # 自有
│   │   └── training/vla-fine-tuning/
│   └── third-party/                       # 用户提供
│       └── training/<publisher>/custom-model-fine-tuning/
└── runtime-operations/
    ├── official/                         # 自有
    │   ├── robot-projects/cloudrobo-project/
    │   └── agent-integration/agent-adapter/
    └── third-party/                       # 用户提供
        ├── teleoperation/<publisher>/custom-teleop-adapter/
        └── robot-projects/<publisher>/<project-id>/
```

仿真示例可包含场景、本体、配置和启动脚本。数据准备示例可提供算子源码和少量用于验收的样例输入。工作空间、资源配额和资源池等通用管理接口见 [CloudRobo SDK](https://github.com/huaweicloud/cloudrobo-sdk-client)。示例需要这些资源时，在自己的 README 中说明前置条件。

自有样例中也可以有需要用户上传到 CloudRobo 的模板。例如，官方算子模板归 `data-preparation/official/operators/`，README 负责说明打包上传步骤。仓库内的用户贡献目录用于公开共享的样例。

四个业务域的全部任务路径、SO101 的 R2C 和 Harness Provider 布局，以及发包方案见 [完整目录与项目发布设计](docs/cloudrobo-project.md)。

## 开发规范

- 每个示例围绕一个可验证的用户任务，提供 `README.md`、`manifest.yaml` 和最小验收步骤。
- README 写清适用版本、依赖、硬件、运行步骤、预期产物和已知限制。需要打包上传的仿真工程、算子或适配器，还要说明包结构、入口和上传位置。
- 保留仿真引擎要求的工程结构。示例数据用可公开的最小输入，源码和资产注明来源与许可证，访问凭据通过环境变量或本地配置注入。

完整字段、目录约定和上传示例要求见 [示例开发规范](docs/conventions/sample-authoring.md)。

## 提交自己的示例

1. Fork 本仓库，从上游 `dev` 创建自己的开发分支。
2. 在 `samples/<业务域>/third-party/<任务>/<publisher>/<sample-id>/` 添加示例，同时在对应业务域的 README 中加入入口。
3. 跑通最小验收流程，推送到自己的 Fork，然后向本仓库的 `dev` 创建 Pull Request。
4. 在 PR 写明用途、路径、运行环境和验收结果。CI 检查通过并处理审阅意见后，由维护者合入。

示例分支、PR 描述和审阅流程见 [贡献指南](CONTRIBUTING.md)。

## License

This project is licensed under the MIT-0 license.

## Maintainers

CODEOWNERS: @rebornczs

## Feedback

Please use GitHub Issues: https://github.com/huaweicloud-samples/cloudrobo-samples/issues
