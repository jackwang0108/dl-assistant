# 独立证据核查契约

本文件定义在 [运行手册 Step 5](workflow.md#step-5-核查执行测量与证据自动校验与默认独立审阅) 如何由**未参与本批代码编写与实验运行的只读审阅子 Agent** 独立核查执行真实性、防泄漏对称性与命题支持边界，输出 `executions/<批次-slug>/execution-result-review.md`。

---

## 1. 触发规则与独立性保障（自主并行调度，无需先请示用户）

- **默认必做触发条件**：只要当前批次的结果将用于更新 `claims.json` 里的任何科学子论点（`C1`、`C2` 等，纯工程环境/尺子核查 `P0` 除外），主会话在跑通 `check-exp-artifacts.sh` 后**直接自主唤醒 1 个只读审阅子 Agent**，无需先打断用户请求委派许可。
- **盲审防带偏**：主会话只向审阅子 Agent 提供客观输入路径（`research-spec.md`、`research-plan.md`、`claims.json`、`claim-code-map.md`、真实 `git diff`、`experiments/index.json` 及各实验的 `meta.json`、`configs/`、`run.log`、`metrics.json`），**不提前喂主会话主观写好的结论草稿**，让审阅者先独立下判断。

---

## 2. 审阅子 Agent 必查的四道关卡

1. **核真实执行**：对照 `meta.json` 的 `attempts[]`、`EXIT_CODE` 与 `run.log` 末尾，确认各对照组真正跑完且代码 commit、生效配置与声明一致，重试或崩溃未被隐瞒。
2. **核静默泄漏与基线公平性（重点！）**：直接翻看真实 `git diff` 与评测统计脚本，严查五大静默陷阱——各组适配头容量与调参机会是否对称？时间帧率/空间分辨率是否对齐？流式窗口或生成条件是否存在越界读取未来帧或目标真值的情况？是不是在 `dev` 上选超参而在独立 `test` 上只测了一次？
3. **核数值与统计可比性**：抽检原始 `metrics.json` 与报告数字是否逐位吻合，样本量、掩码分母与波动范围是否足以支撑差异判断。
4. **逐条给出子论点 `evidence_assessment` 建议**：

| 建议值 | 判定标准 |
| --- | --- |
| `supported` | 运行完整、对照严格对称无泄漏、实测读数清晰符合该子论点预测；同时写明所测数据与规模的适用边界 |
| `contradicted` | 运行完整、测量干净有效，但实测读数与该子论点预测正面相反（如生死探针证伪了捷径假设）；如实判定，这是极高价值的排错证据 |
| `plausible` | 方向符合预测，但存在次要范围限制或单种子波动，尚不足以彻底钉死 |
| `insufficient_evidence` | 存在多变量同时变动无法单独归因、关键对称对照缺失、测量被混杂污染或核心运行中途失败 |
| `pending` | 本批仅完成了工程准备 `P0`，尚未触及该子论点的科学对照 |

主会话收到 `execution-result-review.md` 后逐条核实并串行更新 `claims.json`（在 `evidence_assessment_source` 填入核查报告相对路径；若有分歧，保留原报告并在结论中如实披露分歧理由，严禁篡改审阅原件）。

---

## 可复制的 `execution-result-review.md` 模板

```markdown
# {研究轮次} · `{批次-slug}` 独立证据核查

- **核查范围** | {批次 slug、涵盖实验与 attempt ID、被核子论点 ID}
- **核查材料** | {research-plan.md、git commit/diff、生效配置、原始日志与 metrics.json 路径}

## 1. 执行真实性与防泄漏对称性核查

| 实验 ID | 实际完成与代码/配置核验 | 对照公平性与防泄漏检查 | 发现的偏差或限制 |
| --- | --- | --- | --- |
| `{exp-id}` | {attempt 状态、退出码、commit 与配置一致性} | {头容量、帧率对齐、零泄漏、dev/test 隔离核查结果} | {无偏差 ／ 具体混杂及影响范围} |

## 2. 子论点证据判断建议

| 子论点与预测 | 原始读数与出处 | 建议 `evidence_assessment` 及理由 | 适用边界与未排除解释 |
| --- | --- | --- | --- |
| `{C1}` | {具体组别数值、单位及 metrics.json 路径} | {supported / contradicted / insufficient_evidence 等 + 核心理由} | {结论仅适用于什么条件，还剩什么未知} |

## 3. 跨实验风险与交接提醒

{是否存在影响下一轮迭代决策的共性瓶颈、算力偏差或待补对照。}
```

---

## 完整填写示例 · `v1-causal-video-jepa` 的 `probe-batch-01` 独立核查

文件保存位置：`executions/probe-batch-01/execution-result-review.md`（虚构教学案例）。

```markdown
# v1-causal-video-jepa · `probe-batch-01` 独立证据核查

- **核查范围** | 批次 `probe-batch-01`，含 `exp-p0-interface-sanity`、`exp-probe-motion-readout`、`exp-probe-flow-vs-l2-decode`，核查子论点 `C1` 与 `C2`。
- **核查材料** | `research-plan.md` v1、`git diff 4a91c20..9f03e1b`、`claim-code-map.md`、`experiments/index.json` 及三项实验各自的 `meta.json`、`run.log` 与 `runs/attempt-01/metrics.json`。

## 1. 执行真实性与防泄漏对称性核查

| 实验 ID | 实际完成与代码/配置核验 | 对照公平性与防泄漏检查 | 发现的偏差或限制 |
| --- | --- | --- | --- |
| `exp-p0-interface-sanity` | `attempt-01` 退出码 `0`，绑定 `9f03e1b`，耗时 3.2h | 核实 `wrapper.py` 对齐了有效帧掩码，强基线 `V-C` 原生与 2× 池化组 EPE 为 2.1 / 2.4 px，评测基线正常 | 仅用于测量流程校准，不直接回答科学子论点 |
| `exp-probe-motion-readout` | 四组编码器各 3 档学习率均跑满 20k 步，退出码全 `0` | 核实基础编码器全程冻结，4.2M 读出头独立初始化训练；`vc_pool2` 与 `V-A`/`V-B` 严格同为每 2 帧 1 步；仅在 `val_split` 选最优 lr 后单次评 `test_occ_split` | 现成开源模型的预训练数据规模原本不同，但 `V-B` 与 `V-A` 同源可比 |
| `exp-probe-flow-vs-l2-decode` | 两组解码器均完成训练与评测，退出码 `0` | 核实 `head_compare.py` 硬编码关闭了 `V-B` 浅层残差且均未输入首帧真实像素，参数量 18.5M vs 18.7M 对等 | 仅测试了 16 步条件流匹配头，未测试更大规模视频扩散主干 |

## 2. 子论点证据判断建议

| 子论点与预测 | 原始读数与出处 | 建议 `evidence_assessment` 及理由 | 适用边界与未排除解释 |
| --- | --- | --- | --- |
| `C1`：8 帧管状掩码高层特征在遮挡与快速运动片段上显著丢失帧间轨迹信息 | `test_occ_split` 点轨迹 EPE：`V-A` 为 `9.8 px`，去旁路 `V-B` 为 `9.4 px`，同帧率 2× 池化 `V-C` 为 `2.4 px`（见 `exp-probe-motion-readout/runs/attempt-01/metrics.json`） | **`supported`**（`evidence_strength: strong`，`data_validity: valid`）。排除了 2× 时间步降采样混杂后，管状掩码模型误差仍高出近 4 倍 | 证实所测现成管状掩码特征丢失了细粒度运动；因果单步掩码能否救回需下一轮受控预训练直接验证 |
| `C2`：固定去旁路 `V-B` 高层特征不变，仅换条件流匹配解码头即可大幅消除遮挡运动果冻化 | 第 8 帧后遮挡重现区 `occ_fvd`：L2 解码为 `310`，条件流匹配解码为 `195`，远差于带浅层旁路参考值 `68`；边缘闪烁率仅降 14%（见 `exp-probe-flow-vs-l2-decode/runs/attempt-01/metrics.json`） | **`contradicted`**（`evidence_strength: moderate`，`data_validity: valid`）。在零首帧像素泄漏的公平条件下，单换分布型解码器无法凭空恢复编码端已抹除的运动相位 | 干净排除了“不改编码器、只靠换流解码就能破局”的捷径分支 |

## 3. 跨实验风险与交接提醒

`C1: supported` 与 `C2: contradicted` 形成完整闭环证据链：死因确系编码端管状掩码平滑了帧间位移，单改解码器走不通。交 `code-idea-iterate` 推进第二阶段受控预训练时，提醒沿用本轮建立的 `vc_pool2` 同帧率基线与无首帧泄漏评测协议。
```
