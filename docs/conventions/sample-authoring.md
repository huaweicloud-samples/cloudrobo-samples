# CloudRobo 示例撰写规范

## 目录层级

新增示例使用以下路径：

```text
samples/<domain>/official/<task>/<sample-id>/
samples/<domain>/third-party/<task>/<publisher>/<sample-id>/
```

- `domain` 取 `simulation`、`data-preparation`、`model-development` 或 `runtime-operations`，对应示例的验收目标。
- `official` 表示 CloudRobo 自有并维护的样例，包括官方提供的上传模板。
- `third-party` 表示用户通过 PR 提供、经审阅合入的公开样例。
- `task` 表示业务域下的一类任务，例如 `robot-assets`、`operators` 或 `teleoperation`。同一个任务在两个来源目录中使用同名目录。
- `publisher` 使用发布者的 GitHub 用户名或组织名。
- `sample-id` 描述具体样例，例如 `custom-robot-onboarding`、`dataset-conversion-operator` 或 `r2c-teleop-adapter`。

现有示例路径见[首页导航](../../README.md#已有示例)。

## 最末级示例结构

```text
<sample-id>/
├── README.md          # 学习入口和可执行说明
├── manifest.yaml      # 机器可读元数据
├── docs/              # 分步骤或背景说明（按需）
├── scripts/           # 该示例专用且可重复执行的脚本（按需）
├── project/           # 可直接导入平台或运行时的完整工程（按需）
├── configs/           # 可单独复用的配置（按需）
├── assets/            # 源模型、缩略图等非工程资产（按需）
└── fixtures/          # 可公开的最小验收输入（按需）
```

保留目标运行时所要求的结构，例如 Unity、O3DE 或 CloudRobo 工程的 `Assets/`。完整工程可放在 `project/` 或运行时约定的目录下。仓库 `.gitattributes` 匹配的网格和纹理文件通过 Git LFS 提交，并注明来源和许可证。提交可复现的源码、配置和最小验收输入，构建产物、临时缓存和私密配置保存在本地。

示例专用脚本随示例放在自己的 `scripts/` 中。在 README 提供最小验收步骤，已有的自动化验收也随对应示例维护。

## 上传类示例

| 示例类型 | README 需说明的内容 |
| --- | --- |
| 仿真本体或场景 | 工程入口、所需的网格和材质、目录层级、引擎版本、导入位置，以及成功导入后的验收步骤。 |
| 数据处理算子 | 算子入口、依赖和打包方式，输入输出的数据格式，运行参数，创建任务时的上传和选择方式，以及可复现的最小输入和预期输出。 |
| Agent 或 R2C 适配器 | 支持的运行环境、适配器入口、配置项、打包部署步骤和最小联调流程。 |

## 命名与内容

- 路径、示例 ID、脚本名使用英文小写 kebab-case；Python 模块可使用 `snake_case`。
- 一个示例只覆盖一个明确学习目标；复杂端到端流程拆分为多个可串联的示例。
- README 开头说明示例解决的问题、预计耗时、适用平台版本、硬件和软件前置条件及最终效果。
- README 包含执行步骤、预期结果、失败排查入口、清理方式和已知限制。
- 每个示例标记成熟度：`runnable`（可直接运行）、`adaptation-required`（需替换硬件/参数）或 `reference-only`（仅供配置参考）。

## manifest.yaml 最小字段

```yaml
id: sample-id
title: Human-readable title
summary: One-sentence summary
maturity: runnable
tags: []
cloudrobo_version: ""
dependencies: []
hardware: []
maintainers: []
```

`id` 与目录名一致。`dependencies` 和 `hardware` 列出跑通示例所需的依赖与硬件，`maintainers` 填写维护者的 GitHub 用户名。尚未验证具体 CloudRobo 版本时，`cloudrobo_version` 可留空，并在 README 中写清已验证环境及待验证事项。
