# 贡献指南

每个提交的示例应只解决一个可验证的学习目标，并保持可独立阅读和运行。

## 准备示例

1. 按最终验收目标选择仿真、数据准备、模型开发或运行管理，再选择具体任务。用户提供的公开样例放在 `samples/<domain>/third-party/<task>/<publisher>/<sample-id>/`，其中 `publisher` 使用 GitHub 用户名或组织名。
2. 提供 `README.md` 和 `manifest.yaml`。写清前置条件、步骤、预期结果、清理方式和已知限制；需要上传时，写清打包内容、入口、上传位置和验证方式。
3. 保留工程所需的目录结构，注明引用代码和资产的来源及许可证。使用可公开、脱敏的最小样例输入，通过环境变量或本地配置注入凭据。
4. 在对应业务域的 README 中添加示例入口。首次为某个业务域贡献时，创建该业务域的 README，并在示例索引中加入链接。运行最小验收流程，记录已验证的软硬件环境和结果。[示例索引](samples/README.md)

例如，GitHub 用户 `example-user` 贡献一个数据集格式转换算子时，可以采用下面的目录。用你的 GitHub 用户名或组织名替换 `example-user`。

```text
samples/data-preparation/third-party/operators/example-user/dataset-conversion-operator/
├── README.md
├── manifest.yaml
├── scripts/
└── fixtures/
```

## 从 Fork 提交 PR

1. 创建 Fork。需要检出已有示例的网格和纹理时，先安装 Git LFS 并运行 `git lfs install`。克隆自己的 Fork，添加上游远程，再从最新的上游 `dev` 创建开发分支。[GitHub 仓库](https://github.com/huaweicloud-samples/cloudrobo-samples)

   ```bash
   git clone https://github.com/example-user/cloudrobo-samples.git
   cd cloudrobo-samples
   git remote add upstream https://github.com/huaweicloud-samples/cloudrobo-samples.git
   git fetch upstream dev
   git switch -c add-dataset-conversion-operator --no-track upstream/dev
   ```

2. 提交示例和导航更新，用一句话描述变更。

   ```bash
   git add samples/data-preparation samples/README.md
   git commit -m "Add dataset conversion operator sample"
   git push -u origin add-dataset-conversion-operator
   ```

3. 在 GitHub 发起 Pull Request，源分支选自己 Fork 上的开发分支，目标选 `huaweicloud-samples/cloudrobo-samples:dev`。
4. 根据 CI 结果和维护者意见更新同一分支。检查通过、审阅意见处理完毕后，由维护者合入。

## PR 描述

- **用途和路径**。说明用户可以完成什么任务，附示例相对路径。
- **环境和依赖**。填写 CloudRobo、运行时、SDK 和相关硬件的版本或规格。
- **验收步骤和结果**。给出实际执行的命令、预期输出与验证结果，并说明仍需真实设备或平台资源验证的部分。
- **来源和许可证**。说明引用的代码、模型、资产或数据的来源和对应许可证。

完整约定见 [示例开发规范](docs/conventions/sample-authoring.md)。
