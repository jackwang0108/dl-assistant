# 本轮实验结论与证据交接模板

本文件定义在 [运行手册 Step 6](workflow.md#step-6-更新论点与结论干净交接-code-idea-iterate) 如何将本批或本轮的执行状态、测量质量、经独立核查的子论点判断及下一步关键分叉汇总为 `execution-conclusion.md` 与 `execution-conclusion.json`，干净交给 `code-idea-iterate`。

两份文件必须使用完全一致的实验 ID、观察 ID、数值与命题判断；哪怕中途受阻、失败或探针证伪止损，也如实保存已有读数与停点。

---

## 可复制的 `execution-conclusion.md`

```markdown
# {研究轮次} · 本轮实验结论

> **核心结论速览**　{用 2–3 句话直接报出最关键的实测对比数字与条件}。{点明支持了哪条命题、排除了哪条捷径或替代解释，以及还剩什么未知}。

- **本轮范围与授权** | {科学问题、总假设及已获批执行的任务范围与预算消耗}
- **本次覆盖批次** | {批次 slug、实验列表、单实验报告与独立证据核查路径}
- **追溯入口** | [研究说明](research-spec.md)、[取证方案](research-plan.md)、[代码与防翻车映射](claim-code-map.md)、[实验台账](experiments/index.json)

## 1. 实验前要验证的核心未知

{本轮开跑前相信什么、生死探针或受控对照瞄准哪个最脆弱前提。}

## 2. 实际执行与有效观察对比

| 观察 ID / 任务 | 执行与测量质量 | 关键组别实测读数、条件与原始出处 |
| --- | --- | --- |
| `{OBS-01 / task}` | {完成/失败/受阻，数据有效性范围} | {具体对比数值、单位、样本条件及 metrics.json 路径} |

{简明交代失败尝试、任何计划外偏差或意外发现及其影响。}

## 3. 逐子论点证据判断

| 子论点 | 本轮 `evidence_assessment` 与核查出处 | 实测依据、适用边界与仍未排除的解释 |
| --- | --- | --- |
| `{C1}` | `{supported / contradicted / insufficient_evidence 等}`（引自 `claims.json` 与独立核查报告） | {对应观察 ID、可比条件及结论不能外推的边界} |

## 4. 交接给 `code-idea-iterate` 的决策抓手

- **可复查资产** | {当前代码 commit、已验通的评测尺子/基线缓存、原始日志与读数位置}
- **触发的下一步分叉** | {对照 plan 预设判决表，当前结果指向升档训练、改走捷径还是止损重锻；需用户拍板的事项与实测算力估算依据}
```

---

## `execution-conclusion.json` 结构与字段说明

```json
{
  "schema_version": 2,
  "version": null,
  "status": "not_started",
  "status_reason": null,
  "sources": {
    "spec": "research-spec.md",
    "plan": "research-plan.md",
    "claim_code_map": "claim-code-map.md",
    "index": "experiments/index.json",
    "claims_json": "claims.json"
  },
  "review": {"status": "not_reviewed", "path": null, "scope": [], "batches": []},
  "experiment_counts": {"registered": 0, "completed": 0, "failed": 0, "blocked": 0, "cancelled": 0, "not_started": 0, "in_progress": 0},
  "prior_beliefs": [],
  "observations": [],
  "measurement_quality": [],
  "evidence_updates": [],
  "deviations": [],
  "unexpected_observations": [],
  "scale_risks": [],
  "handoff": {
    "next": "iterate",
    "remaining_tasks": [],
    "recommendations": []
  }
}
```

- `status`：填获批任务的真实执行状态（`completed` / `partial` / `failed` / `blocked` / `cancelled` / `in_progress`）；探针跑完且读数证伪某条假设时，执行状态仍是 `completed`，证伪结论记在对应子论点的 `evidence_updates`（`contradicted`）。
- `review`：记录独立只读审阅子 Agent 的完成情况（`completed` / `partial` / `not_reviewed`）及各批次 `execution-result-review.md` 路径。
- `observations`、`measurement_quality`、`evidence_updates`：数值与状态须同 `experiments/*/runs/*/metrics.json`、`claims.json` 严格一致。

---

## 完整填写示例 · `v1-causal-video-jepa`（48h 双分支生死探针收尾交接）

### `execution-conclusion.md`

```markdown
# v1-causal-video-jepa · 本轮实验结论

> **核心结论速览**　在 500 段遮挡与快速运动测试集上，排除 2× 帧率降采样因素后，8 帧管状掩码模型 `V-A` 与去旁路 `V-B` 的轨迹读出误差（9.8 / 9.4 px）仍比同帧率池化强基线 `vc_pool2`（2.4 px）差近 4 倍；同时在零首帧泄漏条件下，将去旁路 `V-B` 的 L2 解码头换成同容量条件流匹配头后，遮挡重现区 FVD 仍高达 195（远差于带浅层旁路的 68）。两条证据闭环坐实：**运动相位确在编码端管状掩码阶段丢失，单换流解码器的捷径走不通。**

- **本轮范围与授权** | `Q1 / P1`。按 `approve-48h-killer-probe` 完成 `p0-interface-sanity` 与双分支生死探针，累计消耗 82.4 GPU 小时（上限 96 GPU 小时），按规停在首轮探针边界。
- **本次覆盖批次** | `probe-batch-01`（含 `exp-p0-interface-sanity`、`exp-probe-motion-readout`、`exp-probe-flow-vs-l2-decode`，另含一次失败的社区权重加载排查 `exp-ckpt-align-check`）。
- **追溯入口** | [研究说明](research-spec.md)、[取证方案](research-plan.md)、[代码与防翻车映射](claim-code-map.md)、[实验台账](experiments/index.json)、[独立证据核查](executions/probe-batch-01/execution-result-review.md)。

## 1. 实验前要验证的核心未知

课题总假设 `P1` 拟通过拆解“慢内容潜态 + 单步因果帧间潜增量”拔掉 `V-B` 的浅层像素残差拐杖。首轮先花 48 小时分清两件事：`V-B` 拔掉旁路后运动果冻化，究竟是因为 8 帧管状掩码真抹除了运动信息（`C1`），还是信息其实还在、仅仅被确定性 L2 解码头平均糊掉了（`C2`）。

## 2. 实际执行与有效观察对比

| 观察 ID / 任务 | 执行与测量质量 | 关键组别实测读数、条件与原始出处 |
| --- | --- | --- |
| `OBS-01` / `p0-interface-sanity` | 完成（3.2h），验尺有效 | 强基线 `V-C` 原生与 2× 池化组 `vc_pool2` 遮挡区轨迹 EPE 为 `2.1 / 2.4 px`，见 [P0 读数](experiments/exp-p0-interface-sanity/runs/attempt-01/metrics.json) |
| `OBS-02` / `probe-motion-readout` | 完成（17.0h），四组同帧率对称有效 | `test_occ_split` EPE：`vc_pool2` `2.4 px` vs `V-A` `9.8 px`、去旁路 `V-B` `9.4 px`，见 [轨迹探针读数](experiments/exp-probe-motion-readout/runs/attempt-01/metrics.json) |
| `OBS-03` / `probe-flow-vs-l2-decode` | 完成（21.0h），无首帧泄漏对称有效 | 固定去旁路 `V-B` 高层特征，第 8 帧后 `occ_fvd`：L2 头 `310` vs 16 步条件流匹配头 `195`（带旁路参考 `68`），见 [解码探针读数](experiments/exp-probe-flow-vs-l2-decode/runs/attempt-01/metrics.json) |
| `exp-ckpt-align-check`（辅助排查） | 失败（0.5h），不影响主链路 | 第三方转换版 `V-B-fp16` 因键名缺失退出，主探针统一采用官方原版 fp32 权重，失败日志留存于 [run.log](experiments/exp-ckpt-align-check/runs/attempt-01/run.log) |

## 3. 逐子论点证据判断

| 子论点 | 本轮 `evidence_assessment` 与核查出处 | 实测依据、适用边界与仍未排除的解释 |
| --- | --- | --- |
| `C1` · 管状掩码高层特征丢失帧间轨迹 | **`supported`**（[独立核查](executions/probe-batch-01/execution-result-review.md) → `claims.json`） | `OBS-02` 排除 2× 帧率降采样后仍差近 4 倍；跨现成模型存在预训练数据差异，因果增量能否救回待 v2 同数据同算力预训练检验 |
| `C2` · 仅换潜条件流匹配解码头即可消除果冻化 | **`contradicted`**（[独立核查](executions/probe-batch-01/execution-result-review.md) → `claims.json`） | `OBS-03` 显示无首帧泄漏时流匹配头仍停在 FVD 195，排除了不改编码器只换轻量流解码的捷径 |

## 4. 交接给 `code-idea-iterate` 的决策抓手

- **可复查资产** | 代码提交 `9f03e1b`，已验通的对称评测管线（`vc_pool2` 同帧率基线 + 无首帧泄漏 `occ_fvd` 协议）可直接复用于下一轮。
- **触发的下一步分叉** | 命中 `research-plan.md` 预设的**读数分支 A**：编码端运动抹除已证实且纯解码捷径已排除，建议开启 `v2` 受控机制预训练（固定同一中等规模视频集与因果骨干，对比 8 帧管状掩码 vs 慢内容 + 单步因果帧间潜增量，并预留反方压测讨论过的冻结帧差锚定对照）。
```

### `execution-conclusion.json`

```json
{
  "schema_version": 2,
  "version": "v1-causal-video-jepa",
  "status": "completed",
  "status_reason": "approve-48h-killer-probe 批准的 P0 验尺与两项生死探针全部按对称无泄漏条件完成，第三方转换权重辅助检查失败不影响主结论，按规停在首轮探针边界。",
  "sources": {
    "spec": "research-spec.md",
    "plan": "research-plan.md",
    "claim_code_map": "claim-code-map.md",
    "index": "experiments/index.json",
    "claims_json": "claims.json"
  },
  "review": {
    "status": "completed",
    "path": "executions/probe-batch-01/execution-result-review.md",
    "scope": ["C1", "C2", "p0-interface-sanity"],
    "batches": [
      {
        "id": "probe-batch-01",
        "status": "completed",
        "path": "executions/probe-batch-01/execution-result-review.md",
        "scope": ["核验 P0 尺子、C1 轨迹读出与 C2 流解码对照"]
      }
    ]
  },
  "experiment_counts": {
    "registered": 4,
    "completed": 3,
    "failed": 1,
    "blocked": 0,
    "cancelled": 0,
    "not_started": 0,
    "in_progress": 0
  },
  "prior_beliefs": [
    {
      "question_id": "Q1",
      "scope": "需先分清去旁路 V-B 生成运动崩溃源于编码端管状掩码抹除位移（C1），还是仅源于确定性 L2 解码平均模糊（C2）",
      "source": "research-spec.md"
    }
  ],
  "observations": [
    {
      "id": "OBS-01",
      "plan_task_id": "p0-interface-sanity",
      "experiment_id": "exp-p0-interface-sanity",
      "run_ids": ["attempt-01"],
      "metric": "遮挡运动子集点轨迹终点误差 EPE",
      "readings": {"vc_native": 2.1, "vc_pool2": 2.4},
      "unit": "px",
      "elapsed_hours": 3.2,
      "conditions": "128 段验证片段，16 帧 224x224，4.2M 读出头",
      "evidence_paths": ["experiments/exp-p0-interface-sanity/runs/attempt-01/metrics.json"]
    },
    {
      "id": "OBS-02",
      "plan_task_id": "probe-motion-readout",
      "experiment_id": "exp-probe-motion-readout",
      "run_ids": ["attempt-01"],
      "metric": "test_occ_split 点轨迹终点误差 EPE",
      "readings": {"vc_native": 2.1, "vc_pool2": 2.4, "va_tube8": 9.8, "vb_no_skip": 9.4},
      "unit": "px",
      "elapsed_hours": 17.0,
      "conditions": "500 段独立遮挡运动测试集，冻结主干，4.2M 读出头各自独立 3 档 lr 选优（val_split）",
      "evidence_paths": ["experiments/exp-probe-motion-readout/runs/attempt-01/metrics.json"]
    },
    {
      "id": "OBS-03",
      "plan_task_id": "probe-flow-vs-l2-decode",
      "experiment_id": "exp-probe-flow-vs-l2-decode",
      "run_ids": ["attempt-01"],
      "metric": "第 8 帧后遮挡重现区 occ_fvd",
      "readings": {"l2_det_head": 310, "cond_flow_head": 195, "vb_with_shallow_skip_ref": 68},
      "unit": "FVD",
      "elapsed_hours": 21.0,
      "conditions": "固定去旁路 V-B 高层特征，解码头参数对齐（18.5M vs 18.7M），零首帧真实像素输入",
      "evidence_paths": ["experiments/exp-probe-flow-vs-l2-decode/runs/attempt-01/metrics.json"]
    }
  ],
  "measurement_quality": [
    {
      "experiment_id": "exp-p0-interface-sanity",
      "data_validity": "valid",
      "scope": "强基线读出与时间帧率池化对齐验尺",
      "observation_ids": ["OBS-01"]
    },
    {
      "experiment_id": "exp-probe-motion-readout",
      "data_validity": "valid",
      "scope": "同帧率冻结高层特征的运动轨迹可读性比较",
      "observation_ids": ["OBS-02"],
      "source": "executions/probe-batch-01/execution-result-review.md"
    },
    {
      "experiment_id": "exp-probe-flow-vs-l2-decode",
      "data_validity": "valid",
      "scope": "无浅层旁路与无首帧泄漏条件下的确定性 vs 条件流匹配解码对比",
      "observation_ids": ["OBS-03"],
      "source": "executions/probe-batch-01/execution-result-review.md"
    },
    {
      "experiment_id": "exp-ckpt-align-check",
      "data_validity": "unassessed",
      "scope": "社区 fp16 转换权重键名不兼容提前退出，主探针全部采用官方原版 fp32 权重",
      "evidence_paths": ["experiments/exp-ckpt-align-check/runs/attempt-01/run.log"]
    }
  ],
  "evidence_updates": [
    {
      "claim_id": "C1",
      "evidence_assessment": "supported",
      "source": "docs/research/v1-causal-video-jepa/executions/probe-batch-01/execution-result-review.md",
      "review_ref": "executions/probe-batch-01/execution-result-review.md",
      "observation_ids": ["OBS-02"],
      "inference_limits": ["证实所测 8 帧管状掩码检查点显著丢失帧间轨迹；新因果增量机制的有效性需在同数据同算力预训练中直接确认。"]
    },
    {
      "claim_id": "C2",
      "evidence_assessment": "contradicted",
      "source": "docs/research/v1-causal-video-jepa/executions/probe-batch-01/execution-result-review.md",
      "review_ref": "executions/probe-batch-01/execution-result-review.md",
      "observation_ids": ["OBS-03"],
      "inference_limits": ["排除了仅替换 16 步条件流匹配解码头即可在无旁路下恢复遮挡运动清晰度的捷径。"]
    }
  ],
  "deviations": [
    {
      "experiment_id": "exp-ckpt-align-check",
      "attempt_id": "attempt-01",
      "finding": "社区 fp16 转换版 V-B 权重缺少 norm 层参数导致加载退出",
      "impact": "改用官方原版 fp32 权重完成全部正式探针，科学可比性不受影响。",
      "evidence_path": "experiments/exp-ckpt-align-check/runs/attempt-01/run.log"
    }
  ],
  "unexpected_observations": [
    {
      "observation_id": "OBS-02",
      "finding": "V-A 与去旁路 V-B 的轨迹误差高度集中在遮挡重现后的前 4 帧（峰值 14.2 px），匀速无遮挡段差距较小（4.1 px vs 1.9 px）",
      "implication": "下一轮设计单步因果潜增量时，可重点观察非线性变速与遮挡边界帧的速度场预测损失"
    }
  ],
  "scale_risks": [],
  "handoff": {
    "next": "iterate",
    "remaining_tasks": [
      {
        "claim_id": "P1",
        "needed": "固定同一视频子集、因果主干与算力预算，受控预训练对比 8 帧管状掩码 vs 慢内容 + 单步因果帧间潜增量（含纯 EMA 与帧差锚定对照）",
        "approval": "待 code-idea-iterate 与用户确认 v2 方案及预训练预算"
      }
    ],
    "recommendations": [
      {
        "action": "开启 v2 受控机制预训练轮次，沿用 v1 验通的 vc_pool2 基线与遮挡重现前 4 帧专项切片指标",
        "basis": "C1 supported 与 C2 contradicted 共同确认病灶在编码端时间掩码与点估计目标",
        "purpose": "正面检验课题核心方法主张 P1"
      }
    ]
  }
}
```
