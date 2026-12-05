# progress.json：掌握度进度与核验台账模板

本文件说明如何在 Step 2–7 建立和更新 `progress.json`。它是跨会话恢复进度、驱动无预告间隔抽查、以及审计每个 `0–5` 等级是否“真正考出来”的唯一结构化真相。

## 字段约定

1. **顶层字段**：
   - `schema_version`：固定为 `1`。
   - `topic`：本次学习主题名称。
   - `scenario`：`research_direction`（研究方向入门）、`method_family`（方法家族专题）、`framework`（技术框架学习）或 `math_foundation`（数理基础补课）；混合场景填主场景，并在 `goal.md` 说明辅助侧重。
   - `structure`：`flat`（单层知识点）或 `two_level`（两层：学习模块 → 知识点）。
   - `created_at` / `updated_at`：ISO 日期或带时区时间戳。
   - `target_level`：统一默认 `4`；用户明确要求彻底精通时设为 `5`。
   - `status`：`pending_diagnostic`（待摸底）、`in_progress`（进行中）、`paused`（暂停）、`final_assessment`（综合考核中）、`completed`（已结课）。
   - `upstream_refs`：关联的本地上游产物路径数组（如调研报告、阅读清单、论文学习记录、代码笔记）；没有时为空数组。
   - `current_focus`：当前正在学习的 `module_id`（单层时为 `null`）和 `item_id`，以及简短的 `next_action`。
   - `modules`：数组。即使是单层主题，也放在一个默认模块（`id: "M1"`）下，保持数据结构统一，便于大主题随时平滑扩展为多模块。
   - `final_assessment`：记录结课综合考核状态（`not_started` / `in_progress` / `failed` / `passed`）、考核日期与暴露出的薄弱项。
2. **知识点（`items[]`）字段**：
   - `id`：稳定短编号，如 `K01`、`K02`（插入前置知识点可用 `K00`）。
   - `title`：知识点名称，与 `notes/` 和进度图展示名称一致。
   - `level`：`null`（尚未摸底）或 `0`–`5` 整数。
   - `status`：`not_started`、`learning`、`mastered`（已达 `target_level`）、`needs_review`（间隔抽查或综合考核未过、已降级待重练）。
   - `independent_checks`：当前等级上已通过的独立核验次数（整数）。
   - `unprompted_recall_passed`：布尔值，记录当前升档周期内是否已通过至少 1 次**非刚讲完的主动回忆或迁移题**（升到 `4` 级必须为 `true`）。
   - `last_reviewed_at`：最近一次核验或间隔抽查的日期/时间；未核验为 `null`。
   - `note_path`：对应单知识点笔记的相对路径（如 `notes/01-kl-reward-objective.md`）；尚未生成时为 `null`。
   - `misconceptions`：用户在该知识点上真实暴露过的误区简述数组（便于间隔抽查精准回打痛点）。
   - `history`：等级变动记录数组，每条含 `date`、`from`、`to`、`kind`（`diagnostic` / `upgrade` / `spaced_review_fail` / `final_exam_fail`）与具体 `evidence`。
3. **空值规范**：未知标量用 `null`，无条目用 `[]`，不能用 `0` 表示“还没摸底”（未摸底填 `null`，摸底确认完全不会才填 `0`）。

## 最小结构与分阶段示例

以下沿用「LLM 后训练中的强化学习方法（从 PPO 到 DPO 与 GRPO）」演示 **摸底完成并推进到第二个知识点** 时的状态。日期与内容均为演示值。

```json
{
  "schema_version": 1,
  "topic": "LLM 后训练中的强化学习方法（从 PPO 到 DPO 与 GRPO）",
  "scenario": "method_family",
  "structure": "flat",
  "created_at": "2026-08-10T20:00:00+08:00",
  "updated_at": "2026-08-10T21:15:00+08:00",
  "target_level": 4,
  "status": "in_progress",
  "upstream_refs": [
    "docs/literature-survey/2026-08-05-llm-post-training/report.md",
    "docs/literature-survey/2026-08-05-llm-post-training/reading-list.md"
  ],
  "current_focus": {
    "module_id": "M1",
    "item_id": "K02",
    "next_action": "从负优势情形下的重要性采样比率切入，追问 PPO 裁剪的上下界作用"
  },
  "modules": [
    {
      "id": "M1",
      "title": "从策略梯度到 PPO、DPO 与 GRPO",
      "status": "in_progress",
      "items": [
        {
          "id": "K00",
          "title": "策略梯度与基线减方差",
          "level": 4,
          "status": "mastered",
          "independent_checks": 2,
          "unprompted_recall_passed": true,
          "last_reviewed_at": "2026-08-10T20:45:00+08:00",
          "note_path": "notes/00-policy-gradient-baseline.md",
          "misconceptions": [
            "最初认为减去常数基线会改变梯度的期望方向"
          ],
          "history": [
            {
              "date": "2026-08-10",
              "from": null,
              "to": 1,
              "kind": "diagnostic",
              "evidence": "知道策略梯度名字，但说不出 log-derivative 技巧和基线期望为零的原因"
            },
            {
              "date": "2026-08-10",
              "from": 1,
              "to": 4,
              "kind": "upgrade",
              "evidence": "独立完成两动作离散分布下的梯度手算，且在 20 分钟后独立推导出基线项期望为零"
            }
          ]
        },
        {
          "id": "K01",
          "title": "奖励最大化与 KL 惩罚目标",
          "level": 4,
          "status": "mastered",
          "independent_checks": 2,
          "unprompted_recall_passed": true,
          "last_reviewed_at": "2026-08-10T21:05:00+08:00",
          "note_path": "notes/01-kl-reward-objective.md",
          "misconceptions": [
            "曾把前向 KL 与反向 KL 在目标函数中的方向写反"
          ],
          "history": [
            {
              "date": "2026-08-10",
              "from": null,
              "to": 2,
              "kind": "diagnostic",
              "evidence": "知道要加 KL 防止跑偏，但说不清去掉 KL 后的具体退化行为与 KL 方向"
            },
            {
              "date": "2026-08-10",
              "from": 2,
              "to": 4,
              "kind": "upgrade",
              "evidence": "独立写出带 β 的目标函数、正确解释 β→0 与 β→∞ 的极端行为，并通过一次反方追问"
            }
          ]
        },
        {
          "id": "K02",
          "title": "PPO 裁剪目标与价值网络开销",
          "level": 2,
          "status": "learning",
          "independent_checks": 1,
          "unprompted_recall_passed": false,
          "last_reviewed_at": "2026-08-10T21:15:00+08:00",
          "note_path": null,
          "misconceptions": [],
          "history": [
            {
              "date": "2026-08-10",
              "from": null,
              "to": 1,
              "kind": "diagnostic",
              "evidence": "知道 PPO 有 clip，但说不出比率 r(θ) 的含义与 Critic 的显存来源"
            },
            {
              "date": "2026-08-10",
              "from": 1,
              "to": 2,
              "kind": "upgrade",
              "evidence": "能顺着提示说出正优势下裁剪上界的作用，负优势情形待独立验证"
            }
          ]
        },
        {
          "id": "K03",
          "title": "DPO 闭式解推导与隐式奖励",
          "level": 0,
          "status": "not_started",
          "independent_checks": 0,
          "unprompted_recall_passed": false,
          "last_reviewed_at": null,
          "note_path": null,
          "misconceptions": [],
          "history": []
        },
        {
          "id": "K04",
          "title": "GRPO 组内相对优势与去 Critic 设计",
          "level": 0,
          "status": "not_started",
          "independent_checks": 0,
          "unprompted_recall_passed": false,
          "last_reviewed_at": null,
          "note_path": null,
          "misconceptions": [],
          "history": []
        }
      ]
    }
  ],
  "final_assessment": {
    "status": "not_started",
    "date": null,
    "weak_items": [],
    "summary": null
  }
}
```

## 总体进度百分比计算约定

渲染 ASCII 进度图时，总体百分比按当前约定范围内的所有知识点计算：`sum(level) / (count * target_level) * 100%`（未摸底的 `null` 按 `0` 计入分母，或仅统计当前活跃模块并在标题标明模块号）。例如上例中 5 个知识点目标 `4/5`（满分 20），当前总分 `4 + 4 + 2 + 0 + 0 = 10`，总体进度为 `50%`。
