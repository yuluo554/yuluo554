# yuluo554

确定性规则引擎 —— 把中文法规与国标条文做成可复算、可溯源、可离线跑的本地判定工具。

不联网、不调模型；每条结论都挂**依据**（条款锚点 / 规则登记 / 痕迹节点），
没有依据就不下结论（进程退出码 3，而不是静默放过）。

## 四个产品

| 产品 | 一句话 | 账本 / 依据 |
|---|---|---|
| [clauseproof](https://github.com/yuluo554/clauseproof) | 条文判定引擎：中文法规/国标条文 → 可复算判定 | 判定账本 · `clause_id + path + version` |
| [byteproof](https://github.com/yuluo554/byteproof) | 字节层缺陷取证：给定工件判「哪里不对」 | 缺陷账本 · `rule_id + rule_version` |
| [speccalc](https://github.com/yuluo554/speccalc) | 规范计算书：按条款算一遍，给算式与限值 | 计算书 · `code + clause + version` |
| [traceproof](https://github.com/yuluo554/traceproof) | 取证账本：把主张逐条对到会话痕迹上 | 取证账本 · `session_id + turn + tool_call_id` |

四个产品共用一套契约：唯一入口（`<product> list` / `check <slug> --input <file|->`）、
固定退出码（0 无阻断 / 1 有阻断 / 2 输入不合法 / 3 契约违约）、确定性 JSON 输出、
器官不得自带 CLI 与输出排版。

## 其它公开项目

| 项目 | 一句话 |
|---|---|
| [hard-math-solution-auditor](https://github.com/yuluo554/hard-math-solution-auditor) | 数学解答步骤级错误定位 |
| [math-paper-replay-auditor](https://github.com/yuluo554/math-paper-replay-auditor) | 数学论文结论可复现性审计 |
| [HWS-formal-math-navigator](https://github.com/yuluo554/HWS-formal-math-navigator) | 形式化数学导航 |
| [10-17-license-compliance-skill](https://github.com/yuluo554/10-17-license-compliance-skill) | 开源许可证传染与冲突判定 |
| [steel-design-checker](https://github.com/yuluo554/steel-design-checker) | 钢结构连接与构件验算（GB 50017） |
| [UHPC-Mixture-Design](https://github.com/yuluo554/UHPC-Mixture-Design) | UHPC 配合比设计 |
| [ad-copy-compliance-skill](https://github.com/yuluo554/ad-copy-compliance-skill) | 广告文案合规扫描 + 真值基准 |
| [medical-record-quality-checker](https://github.com/yuluo554/medical-record-quality-checker) | 病历内涵质控（形式 + 内涵双通道） |
| [standard-radar](https://github.com/yuluo554/standard-radar) | 标准动态雷达 |
| [awesome-dsh-plugin](https://github.com/yuluo554/awesome-dsh-plugin) | 外部 awesome 清单的 fork（上游维护） |

其余历史项目已转为私有，不再对外提供。

---

所有工具：纯本地、零上传；能离线复跑。