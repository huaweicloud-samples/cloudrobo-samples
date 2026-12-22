# 示例业务域

`samples/` 下按用户想完成的任务组织。业务域随首个示例落地。

| 业务域 | 示例内容 | 状态 |
| --- | --- | --- |
| [仿真](simulation/) | 仿真本体、场景构建与导入、仿真评测 | 已有示例 |
| `data-preparation/` | 数据采集与回流、转换清洗、质量评测、自定义算子 | 规划中 |
| `model-development/` | 训练、微调、仿真强化学习、昇腾训练适配和权重产出 | 规划中 |
| `runtime-operations/` | 模型服务部署、真机接入、Agent 运行和 R2C 遥操作 | 规划中 |

每个业务域按来源分为 `official/<task>/<sample-id>/`（CloudRobo 自有样例）和 `third-party/<task>/<publisher>/<sample-id>/`（用户提供的样例）。跨模块的示例按验收目标归类，例如导入自定义仿真本体属于仿真，让真实设备接入控制链路属于运行管理。示例间通过 README 链接串联。详见[示例开发规范](../docs/conventions/sample-authoring.md)。
