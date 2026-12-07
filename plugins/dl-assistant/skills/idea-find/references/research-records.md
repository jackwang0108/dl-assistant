# 产出约定与决策日志

本文件规定 `idea-find` 的落盘目录分工、唯一中枢日志 `spec.json` 的格式，以及如何从已有记录无损恢复上下文。各阶段的推进逻辑见 [运行手册](research-workflow.md)。

---

## 1. 精简目录与文件分工（零孤儿文件）

默认路径为 `<项目>/docs/idea-find/<日期>-<topic-slug>/`。按实际走到的阶段按需创建，不预建空目录，也不再生成无人读取的历史遗留台账（原 `idea-seed.json`、`literature/literature.json`、`evidence-design/design.md` 已全部废除收拢）。

```text
<日期>-<topic-slug>/
├── spec.json                              # 唯一中枢 JSON：起点真矛盾、候选筛选、每次拍板决定、交接状态与下一步
├── research-proposal.md                   # 面向人阅读讨论的独立研究提案（重大改版前旧稿存 proposal-history/）
├── HANDOFF.md                             # 阶段四生成：给跨机器 Agent 或下游执行方的一页纸主入口
├── candidates/
│   ├── candidate-1-<slug>.md              # 高赔率候选卡（含强基线/最近邻对比与二次淬炼记录）
│   └── reviews/
│       └── <编号>-<主题>.md               # 按需保存：资深审稿人反方审视或最近邻正文核查原件
├── literature/
│   ├── search/
│   │   └── <批次>.json                    # 检索快照（直接沿用 literature-survey 通用检索记录格式）
│   └── papers/
│       └── <论文-slug>-note.md            # 最接近工作的正文解剖笔记（核方法公式、妥协设计与实验条件）
└── specs/
    ├── <方向slug>-idea-spec-draft.md      # 研究说明草案（完整科学问题、总假设与新增边界）
    ├── <方向slug>-idea-plan-draft.md      # 首轮取证方案草案（生死探针、强基线对照、预算与停止规则）
    ├── <方向slug>-claim-tree-draft.json   # 初始两层论点树（状态 pending，供 code-idea-execution 建轮）
    └── reviews/
        └── <核查主题>.md                  # 按需保存：首轮实验对照与泄漏风险独立核查原件
```

| 阶段 | 主要更新文件 | 写入纪律 |
| --- | --- | --- |
| **阶段一：抓矛盾与扒正文** | `spec.json`（`origin`）、`literature/search/`、`literature/papers/` | 检索批次保留真实调用参数、截至日期与命中/无命中/失败状态；核心最近邻必须有正文级解剖笔记 |
| **阶段二：破局·狙击·淬炼** | `candidates/candidate-*.md`、`candidates/reviews/`（按需）、`spec.json` | 每个上桌候选一张卡，重要被毙路线简记死因防止原地绕圈；只读子 Agent 只写各自独立文件，主会话串行合并更新 `spec.json` |
| **阶段三：提案与方向拍板** | `research-proposal.md`、`proposal-history/`（按需）、`spec.json` | 提案每次修订整节重融，不留聊天补丁痕迹；用户拍板研究方向后立刻记入 `decisions` |
| **阶段四：探针与交接** | `specs/` 三件套、`specs/reviews/`（按需）、`HANDOFF.md`、`spec.json` | 确认 `proposal`、`spec-draft`、`plan-draft`、`claim-tree-draft` 与 `HANDOFF.md` 口径一致，记录获批范围与版本号 |

写入或更新 `spec.json` 和 `claim-tree-draft.json` 时，确保完整 JSON 可解析且键无重复。论文统一用稳定 arXiv ID / DOI / URL 标识并注明已核版本与阅读深度（正文具体章节 vs 仅摘要），符号与跨机器规范遵循 [dl-assistant 公共规则](../../dl-assistant/SKILL.md#所有技能共用的规则)。

**所有 Markdown 产出的共同可读性底线**：不仅 `research-proposal.md` 要写给人看，其余给人查阅的 Markdown 文件（`candidates/`、`literature/papers/`、`candidates/reviews/`、`specs/` 草案与 `reviews/`、`HANDOFF.md`）也必须遵守四条底线——① 顶部先给 2–3 句通俗导读（说清这份文件解决什么、当前结论是什么）；② 所有内部编号（`Q1/H1/C1/R1`）和英文任务 slug 首次出现必带中文解释，且沿用 `research-proposal.md` 的同一套通俗叫法；③ 不要把大段论证塞进 5–7 列宽表，也不要把几百字压缩进同一条列表项；④ 独立查错报告区分「核心漏洞（最多 3–5 条详讲）」与「文末工程与审计细则清单」，`plan-draft` 按「人类审阅区 + Agent 执行与审计细则」上下拆层。

---

## 2. `spec.json` 决策日志字段规范

`spec.json` 是续做恢复、下游核验批准边界（`code-idea-execution` 读取）以及后续论文选题复盘（`writing-paper` 读取选题理由）的唯一结构化真源。

| 字段 | 记录内容 |
| --- | --- |
| `schema_version`、`topic`、`created` | 当前使用 `3`；记录研究主题与创建日期 |
| `origin` | 整合原起点信息：`entry_mode`（`broad_direction` / `direction_framing` / `specific_mechanism`）、用户输入摘要、`core_friction`（抓到的核心张力与最近邻妥协设计）、`root_pathology`（底层真病灶陈述）、已知资源与约束、复用的上游调研路径 |
| `candidates_summary` | 简明列出各候选 ID、核心机制一句话概括、当前裁决（`recommended` / `backup` / `rejected`）及淘汰或主推的关键理由 |
| `current_problem`、`current_hypotheses` | 当前锁定的科学问题 `{id, statement}` 与核心假设数组 `[{id, role, statement}]`（可区分总机制假设与首轮探针操作假设） |
| `status` | `exploring`（阶段一至二探索淬炼中）、`discussing_proposal`（阶段三讨论提案中）、`designing_probe`（阶段四设计探针与草案中）、`ready_for_handoff`（方案与预算已获用户确认）、`handed_off`（已交下游）、`paused`、`stopped` |
| `decisions` | 按时间顺序记录关键节点（`candidate_screening` / `direction_approval` / `probe_and_budget_approval`）。包含 `id`、`date`、`actor`、`summary`、`selection_rationale`（选题理由快照，供日后写作复盘为什么选它、当时赌什么）、`basis`（文件路径、版本与证据位置）、`user_response`、`approved_scope`、`not_approved_yet` |
| `revisions` | 当科学问题或核心机制发生实质跃迁（如经二次淬炼从第 1 代粗胚升级为第 2 代机制，或因查新撤回原主张）时，记录 `from`、`to`、`trigger_evidence` 与价值变化 |
| `handoff` | 交接就绪后填写：`entrypoint`（默认 `"HANDOFF.md"`）、`proposal_version`、`spec_draft`、`plan_draft`、`claim_tree_draft`、`approved_decision_id`、`target_skill`（`baseline-survey` 或 `code-idea-execution`）与服务器待核项 |
| `next_step` | 明确下一项具体行动、对应文件、前置条件与完成标准；已彻底结束时填 `null` |

---

## 3. 完整 `spec.json` 示例

以下对应 [运行手册流式视频共享潜空间虚构案例](research-workflow.md#连贯示范案例流式视频理解与生成共享潜空间)，展示完成二次淬炼、提案获批并确认首轮 48 小时生死探针预算后的记录形态：

```json
{
  "schema_version": 3,
  "topic": "流式视频理解与生成共享潜空间",
  "created": "2026-12-06",
  "origin": {
    "entry_mode": "direction_framing",
    "user_input": "希望用 Video-JEPA 类连续潜空间同时支撑流式视频动作理解与条件视频生成，服务具身世界模型",
    "upstream_surveys": [
      "docs/literature-survey/2026-12-01-video-world-models/survey.json"
    ],
    "core_friction": "最近邻 V-B 虽号称统一视频理解与生成，但 §3.2 解码器被迫偷偷拼接第 2 层高维像素残差 r_t；去掉 r_t 后 FVD 从 68 崩至 310，破坏了单一紧凑世界模型潜空间的初衷。",
    "root_pathology": "连续 8 帧同位置管状掩码（Tube Masking）配单点 L2 均值回归，在数学上对多解帧间位移取条件期望，抹平了瞬时运动速度与几何边界相位。",
    "constraints": {
      "hardware": "2×RTX PRO 6000 96GB，首轮探针上限 48 小时（96 GPU 小时）",
      "target_venue": null
    }
  },
  "candidates_summary": [
    {
      "id": "candidate-1-causal-motion-delta",
      "mechanism": "拔掉浅层像素旁路，同编码器拆出慢内容潜态 z_slow 与低维因果帧间转移增量 Δz_t，配合潜空间条件速度场匹配",
      "verdict": "recommended",
      "reason": "正面移除 V-B 的浅层像素残差旁路，顺应规模化扩展，且可用 48 小时冻结探针快速核验根因"
    },
    {
      "id": "candidate-2-keyframe-skeleton-lead",
      "mechanism": "逐帧语义特征上先自回归预测稀疏运动骨架 token，再同流条件插值",
      "verdict": "backup",
      "reason": "低熵领跑逻辑自洽，但引入离散化瓶颈与两步延迟，留作候选 1 预训练受阻时的备选"
    },
    {
      "id": "candidate-3-gated-shallow-skip",
      "mechanism": "对 V-B 的浅层残差分支做门控通道压缩",
      "verdict": "rejected",
      "reason": "命中警示二（叠加模块拼凑修补），世界模型预测未来时仍需同时生成浅层细节，无实质原理突破"
    }
  ],
  "current_problem": {
    "id": "Q1",
    "statement": "在不依赖浅层像素残差旁路的因果流式约束下，能否通过解耦慢内容潜态与帧间转移增量，让单一紧凑潜空间同时支撑动作理解与高保真条件视频生成？"
  },
  "current_hypotheses": [
    {
      "id": "H1",
      "role": "core_mechanism",
      "statement": "将管状掩码单点 L2 回归拆分为跨块慢内容预测与单步因果帧间潜增量速度场匹配，可在无像素重建损失下保住生成所需的瞬时运动相位。"
    },
    {
      "id": "H1-probe",
      "role": "killer_probe",
      "statement": "现成管状掩码模型 V-A/V-B 的高层特征在快速运动与遮挡重现片段上丢失了帧间轨迹信息（区别于仅因 L2 确定性解码器造成的平均模糊）。"
    }
  ],
  "status": "ready_for_handoff",
  "decisions": [
    {
      "id": "approve-direction-q1",
      "date": "2026-12-06",
      "type": "direction_approval",
      "actor": "user",
      "summary": "批准 research-proposal.md v1.0，锁定无像素旁路的因果帧间潜增量主线",
      "selection_rationale": "相比在 V-B 旁路上做压缩修补，直接针对管状掩码抹平帧间位移这一根因算子改造，上限可支撑真正的纯潜空间流式世界模型，且失败可在 48 小时内证伪。",
      "basis": [
        "research-proposal.md (v1.0)",
        "candidates/candidate-1-causal-motion-delta.md",
        "literature/papers/video-b-note.md (§3.2, §4.3 表 4)"
      ],
      "user_response": "提案 v1.0 逻辑很清楚，就按这个方向推进，若纯 EMA 微位移坍缩可接受帧差锚定。",
      "approved_scope": [
        "确立 Q1 与 H1 为课题主线",
        "进入阶段四设计 48 小时生死探针"
      ],
      "not_approved_yet": [
        "新编码器全量自监督预训练预算"
      ]
    },
    {
      "id": "approve-48h-killer-probe",
      "date": "2026-12-06",
      "type": "probe_and_budget_approval",
      "actor": "user",
      "summary": "批准首轮 48 小时双分支生死探针（轨迹读出 + 流解码 vs L2 解码）",
      "selection_rationale": "先花 48 小时分清信息到底丢在编码器管状掩码还是丢在确定性 L2 解码器，决定第二轮是改预训练还是直接攻潜流解码。",
      "basis": [
        "specs/causal-video-jepa-idea-spec-draft.md (v1)",
        "specs/causal-video-jepa-idea-plan-draft.md (v1)",
        "HANDOFF.md"
      ],
      "user_response": "同意按 v1 跑 48 小时探针，跑完看结果定下一步。",
      "approved_scope": [
        "P0-interface-sanity（上限 4h）",
        "probe-motion-readout 与 probe-flow-vs-l2-decode（合计上限 2 卡 48 小时）"
      ],
      "not_approved_yet": [
        "新因果潜增量编码器预训练",
        "完整世界模型未来预测训练"
      ]
    }
  ],
  "revisions": [
    {
      "date": "2026-12-06",
      "from": "初胚：直接冻结 V-A 高层特征换更强扩散解码器生成视频",
      "to": "Q1/H1：慢内容潜态 + 因果帧间转移增量 Δz_t，先以双分支 48h 探针定位信息丢失环节",
      "trigger_evidence": "literature/papers/video-b-note.md 核实 V-B §4.3 表 4 去掉浅层旁路后 FVD 崩至 310，且 V-A 8 帧管状掩码在数学上平滑帧间位移",
      "value_change": "从盲目赌解码器容量升级为精准命中管状掩码均值坍缩病灶的第二代机制假说"
    }
  ],
  "handoff": {
    "entrypoint": "HANDOFF.md",
    "proposal_version": "v1.0",
    "spec_draft": "specs/causal-video-jepa-idea-spec-draft.md (v1)",
    "plan_draft": "specs/causal-video-jepa-idea-plan-draft.md (v1)",
    "claim_tree_draft": "specs/causal-video-jepa-idea-claim-tree-draft.json (v1)",
    "approved_decision_id": "approve-48h-killer-probe",
    "target_skill": "baseline-survey",
    "pending_on_server": [
      "V-A 与 V-B 官方权重版本及帧对齐接口实测",
      "P0 实测单卡吞吐与显存占用"
    ]
  },
  "next_step": {
    "action": "读取 HANDOFF.md，先由 baseline-survey 静态核定 V-A / V-B / V-C 权重与评测仓库，随后在服务器完成 P0 与 48 小时生死探针",
    "path": "HANDOFF.md",
    "done_when": "带回帧间轨迹读出误差对比与流解码 vs L2 解码对照读数，交 code-idea-iterate 拍板第二轮路线"
  }
}
```
