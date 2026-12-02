# yuluo554

确定性规则引擎 —— 中文法规与国标条文做成可复算、可溯源、可离线跑的本地判定工具；纯本地、零上传，每条结论都挂依据，没有依据就不下结论。

## 30 秒上手

在对应产品仓根目录运行（命令逐字取自该产品 README）：

```bash
byteproof check artifact-drift --input samples/artifact-drift.minimal.json
```

四产品入口与退出码一致，详见「共同契约」。

## 四个产品（活跃）

| 产品 | 一句话 | 账本 / 依据 |
|---|---|---|
| [clauseproof](https://github.com/yuluo554/clauseproof) | 条文判定：中文法规 / 国标条文 → 可复算判定 + 条款锚点 | 判定账本 · `clause_id + path + version` |
| [byteproof](https://github.com/yuluo554/byteproof) | 字节层缺陷取证：给定工件，判「哪里不对」 | 缺陷账本 · `rule_id + rule_version` |
| [speccalc](https://github.com/yuluo554/speccalc) | 规范计算书：按条款逐条验算，给算式与限值 | 计算书 · `code + clause + version` |
| [traceproof](https://github.com/yuluo554/traceproof) | 取证账本：把主张逐条对到会话痕迹 | 取证账本 · `session_id + turn + tool_call_id` |

四产品已按最简洁架构原地重写，各自 README 已收敛；核心判定与产物语义不变。

## 共同契约

| 项 | 约定 |
|---|---|
| 唯一入口 | `<product> list` / `check <slug> --input <file\|->`；器官不自带 CLI 与输出排版 |
| 退出码 | `0` 无阻断 / `1` 有阻断或交付不通过 / `2` 输入不合法 / `3` 契约违约 |
| 产物 | 确定性 JSON（同输入同输出），每条结论附依据键 |
| 运行 | 纯本地、可离线复跑、零上传；不调 LLM |

## 已归档项目（只读保留，不再活跃维护）

| 项目 | 一句话 |
|---|---|
| [medical-record-quality-checker](https://github.com/yuluo554/medical-record-quality-checker) | 病历内涵质控（形式 + 内涵双通道） |
| [standard-radar](https://github.com/yuluo554/standard-radar) | 标准 / 规范更新雷达（本地快照 diff） |
| [steel-design-checker](https://github.com/yuluo554/steel-design-checker) | 钢结构连接与构件验算；能力由 speccalc `steel-member` 继承 |
| [UHPC-Mixture-Design](https://github.com/yuluo554/UHPC-Mixture-Design) | 钢纤维 UHPC 配比设计流程平台（私有、归档） |
| [awesome-dsh-plugin](https://github.com/yuluo554/awesome-dsh-plugin) | DeepSeek Harness 插件精选列表 fork（上游维护） |

## 边界

- 仓库清单：5 活跃（含本仓）+ 5 归档，共 10；**不链接**已下线仓库 `hard-math-solution-auditor`、`10-17-license-compliance-skill`。
- 纯本地、零上传：输入不出本机，不调网络与模型。
- 不替代专家论证或法律意见；不宣称规范原文已逐字核对。
- 安全审计未完成，不宣称通过安全审计。
