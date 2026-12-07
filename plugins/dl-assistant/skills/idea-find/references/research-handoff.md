# 研究说明、取证方案、论点树与 HANDOFF 交接规范

本文件说明如何在 [运行手册阶段四](research-workflow.md#阶段四设计生死探针与实验交接) 生成可直接交给下游 [baseline-survey](../../baseline-survey/SKILL.md) 与 [code-idea-execution](../../code-idea-execution/SKILL.md)（包括跨机器同步给服务器端 Agent）的四份核心交付物：`specs/` 下的三份实验草案与根目录的 `HANDOFF.md`。

---

## 1. 四份交接物的分工与对齐契约

加上阶段三已立住的 `research-proposal.md`，完整交接包各司其职，严禁互相矛盾或重复堆砌废话：

| 文件路径 | 给谁看 / 谁消费 | 核心职责 |
| --- | --- | --- |
| `research-proposal.md` | 用户、合作者、接手 Agent 建立全局直觉 | 把为什么做、最近邻妥协在哪、总体破局设想与三阶段蓝图讲透 |
| `specs/<slug>-idea-spec-draft.md` | `baseline-survey`、`code-idea-execution`、`code-idea-iterate` | 按 [共享 spec 模板](../../dl-assistant/references/spec-template.md) 锁定科学问题 Q、完整核心机制总论点 P1、最近邻新增边界与实验载体硬需求 |
| `specs/<slug>-idea-plan-draft.md` | `code-idea-execution` | 按 [共享 plan 模板](../../dl-assistant/references/plan-template.md) 与 [编写原则](../../dl-assistant/references/plan-writing-principles.md) 写清首轮获批生死探针/对照的操作、公平基线、判据映射表、预算与停止点 |
| `specs/<slug>-claim-tree-draft.json` | `code-idea-execution`、`code-idea-iterate` | 按 [共享论点模板](../../dl-assistant/references/claims-template.json) 建立两层初始论点树（P1 为总机制主张，C1/C2 对应首轮实际检验的子命题，状态全为 `pending`） |
| `HANDOFF.md` | 服务器端接手 Agent 与用户跨机器同步 | **一页纸总入口**：明确读文顺序、硬件与时间上限、首轮做到哪必须停、严禁越界启动什么、必须带回哪几条判断 |

---

## 2. 编写 `specs/` 三件套的关键要点

> **人类可读性底线（写给用户和合作者看，不只给下游 Agent 看）**：
> - `spec-draft`、`plan-draft` 与 `HANDOFF.md` 顶部都必须先放一段 **2–3 句大白话导读**（说清这份文件是干嘛的、这轮到底要验证什么问题、和 `research-proposal.md` 是什么关系）。
> - **不要在正文里只写内部编号和英文 slug**：正文中首次出现 `Q1`、`P1`、`C1` 或英文任务名（如 `probe-motion-readout`）时，必须顺手配中文解释（如「运动轨迹读出探针 `probe-motion-readout`（检验前提 `C1`：编码端是否丢了运动信息）」），不要让读者来回翻表对照。
> - **延续 `research-proposal.md` 的同一锚定场景与通俗术语**：指标首次出现写清测什么及越低/越高越好；绝不把长段塞进 5–7 列宽表，也不把多组对照和防泄漏细则全挤进同一条 300 字以上的列表项。
> - **严格上下拆层（`plan-draft` §3）**：每个实验任务先写「人类审阅区」（目的、每组一行的对比清单、2–3 条通俗公平设计、输赢/止损判据），再写「Agent 执行与审计细则」（数据指纹、FLOPs 计账、超参网格、种子、入口与产物）。吸收独立查错改动时，严禁把高度压缩的审稿缩写直接粘贴进人类审阅区。

### 一、研究说明草案（`<slug>-idea-spec-draft.md`）

严格沿用 [共享 spec 模板](../../dl-assistant/references/spec-template.md) 的 §0–§4 与附录结构：
- **§0 总论点与本轮范围**：`总论点 P1` 写淬炼后的**完整原创机制主张**，守住课题上限；`本轮研究重点` 则诚实说明首轮获批的是验证最薄弱前提的生死探针（引用 C1/C2 并附中文人话说明），讲清探针过关后才启动哪步训练。
- **§1–§3 问题、核心文献与新增边界**：§2 只列 4–6 篇直接决定方法与对照的核心论文（注明已核版本与具体章节公式/表，不抄全量综述）；§3 明确写出相对最近邻（移除了什么妥协设计）与极简强基线的实质差异。
- **§4 会改变研究判断的证据**：把探针或受控对照的不同读数如何支持、改写或直接否定 P1 用大白话写清楚。
- **附录（代码接入点与选型线索）**：写清实验载体用途（比较基线 / 探针测量 / 方法改造）、必须保住的数据与评测条件，以及已知候选 GitHub / Hugging Face 仓库线索供 `baseline-survey` 核实。

### 二、首轮取证方案草案（`<slug>-idea-plan-draft.md`）

严格沿用 [共享 plan 模板](../../dl-assistant/references/plan-template.md) 的 §1–§5 结构：
- 每个任务给唯一清晰的英文 slug（如 `p0-interface-sanity`、`probe-motion-readout`）**并配一句中文人话标题**，标明类型（准备 / 诊断探针 / 确认对照）与批准状态（`已批准` vs `待确认`）。
- 强制检查对称公平性：对比不同编码器或机制时，适配头结构一致且各自独立充分训练，预处理、帧率与搜索预算对称，严禁测试集挑超参或挑层；并用大白话说清“这样对齐是为了排除什么误判”。
- 设定硬停止点：到预算上限、P0 测量尺子失效或生死探针触发止损判据时立即保存现场并汇报，绝不擅自扩跑未批准的大规模训练。

### 三、初始两层论点树（`<slug>-claim-tree-draft.json`）

按 [claims-template.json](../../dl-assistant/references/claims-template.json) 填写：
- `paper_claim`（`P1`）写课题的核心机制总假设；`claims` 数组只放**本轮 `plan` 真正会取证检验的子命题**（`C1`、`C2` 等，类型选 `hypothesis` / `mechanism` / `performance`；纯工程环境校准 `P0` 写在 `plan` 里，不塞进科学论点树充数）。
- 草案阶段所有 `evidence_assessment` 均为 `"pending"`，`evidence_strength` 为 `"none"`，`is_innovation` 为 `false`，`evidence` 与 `supported_by` 为空数组，`data_validity` 为 `"unassessed"`。

---

## 3. 根目录 `HANDOFF.md` 标准模板（跨机器与下游接手主入口）

当用户在本地完成 `idea-find`、准备交由本机后续 skill 或同步到 GPU 服务器（如交给服务器上的 Agent 接手）时，必须在调研目录根生成 `HANDOFF.md`：

```markdown
# 研究交接主入口（HANDOFF）

> **一分钟看懂这次交接**：{用 2–3 句大白话写清：课题长期想解决什么问题、本轮唯一获批要跑的是哪 1–2 个轻量验证实验、跑完要回答什么关键问题。**当前尚无本项目实验结果，一切能力与收益均为待检验假设。**}

## 1. 必读文件与各自用途

接手后请按以下顺序读取材料：
1. [研究提案 `research-proposal.md`](research-proposal.md)（已批版本 `{vX}`）：建立全局直觉，看懂为什么做、最近邻卡在哪、总体破局设想。
2. [研究说明草案](specs/{slug}-idea-spec-draft.md)（`{vX}`）：看懂总科学问题（`{Q}`）、总机制假设（`{P1}`）以及相对已有工作的核心差异。
3. [首轮取证方案草案](specs/{slug}-idea-plan-draft.md)（`{vX}`）：看懂本轮具体跑哪些对照实验、如何保证公平无泄漏、预算上限与止损判据。
4. [初始论点树](specs/{slug}-claim-tree-draft.json)（`{vX}`）：机器可读的待验子命题清单（`{C1, C2...}`，目前全为待验证）。
5. [决策日志 `spec.json`](spec.json)：核对用户批准决定（`{decision_id}`）的授权范围与未决项。
{若已完成 baseline-survey，第 6 条附选型报告与 baseline-survey.json 相对路径}

## 2. 已批准范围、硬件预算与严禁越界项

- **课题长期主线**：{一句话概括完整原创机制目标}
- **本轮唯一获批范围**：{具体获批任务 slug，如 P0 校准 + 48h 生死探针}
- **硬件与时间上限**：{卡型、显存、卡数、墙钟时间与折算卡时上限；注明从服务器实际开跑 T0 计起，含下载与排错}
- **严禁越界启动项**：{明确列出本轮未授权的动作，如：严禁启动全量新预训练、严禁修改研究问题重新做 idea-find、严禁在测试集反复调门槛}

## 3. 接手推进步骤

1. 若尚未完成选型，先调 `baseline-survey` 静态核查候选仓库与权重；已有选型则按 `code-project-setup` → `code-paper-reproduction`（按需）→ `code-reading` 核实真实入口。
2. 优先跑通 `plan` 中的 `P0` 校准任务：确认强基线读出正常、帧/样本对齐无泄漏、实测吞吐与预算匹配。若 `P0` 异常，先停下修复评测与对齐流程并汇报，不在评测存在偏差时盲目启动正式探针。
3. `P0` 通过后锁定开发集校准口径，在获批卡时内交 `code-idea-execution` 执行首轮探针/对照，逐次落盘日志、配置与原始读数。达到获批任务终点或预算上限立即停止，交 `code-idea-iterate`。

## 4. 必须带回的核心判断

- {判断 1：测量流程与强基线参考水平是否可信}
- {判断 2：生死探针具体支持哪条分支解释（对应 plan 中的读数 A / B / C）}
- {判断 3：实测耗时、显存与下一轮若升档所需的真实算力估算}

## 5. 跨机器同步目录清单与启动指令

同步到 GPU 服务器时，请保持相对 `<项目>/docs/` 的目录结构一并复制：
- `docs/idea-find/{当前目录名}/`
- {如有：`docs/literature-survey/{上游调研目录名}/`、`docs/baseline-survey/{选型目录名}/`}

可直接复制以下指令发给服务器端 Agent：
> 请读取 `docs/idea-find/{当前目录名}/HANDOFF.md` 接手首轮研究。研究提案 `{vX}` 与首轮方案 `{vX}` 已获批准，硬件预算上限为 `{预算}`。请先核实环境、资产并完成 `P0` 校准，再严格在已批准范围内完成 `{获批任务列表}`，不要重做 `idea-find`，也不要启动未授权的 `{禁项}`。完成后保存完整运行证据并汇报带回判断。
```

---

## 4. 初始论点树填写示例（对应流式视频共享潜空间虚构案例）

以下对应 [运行手册虚构案例](research-workflow.md#连贯示范案例流式视频理解与生成共享潜空间) 中获批 48 小时双分支生死探针时的 `specs/causal-video-jepa-claim-tree-draft.json`：

```json
{
  "version": "",
  "snapshot_date": "",
  "parent_version": null,
  "paper_claim": {
    "id": "P1",
    "statement": "在无浅层像素残差旁路的因果流式约束下，将视频潜预测拆分为跨块慢内容潜态与单步因果帧间转移增量速度场匹配，可使单一紧凑潜空间同时支撑动作理解与高保真条件视频生成。",
    "status": "active",
    "evidence_assessment": "pending",
    "evidence_assessment_source": "",
    "supported_by": [],
    "lineage": {"derived_from": null},
    "notes": "对应研究说明 Q1/H1 的课题核心机制总主张；首轮先执行 48h 双分支生死探针检验其前提 C1 与 C2。"
  },
  "claims": [
    {
      "id": "C1",
      "statement": "在快速运动与遮挡重现视频片段上，采用 8 帧管状掩码 L2 回归的现成高层特征（V-A 及去旁路的 V-B）在受控轨迹与光流读出上显著劣于逐帧编码强基线 V-C。",
      "type": "mechanism",
      "status": "active",
      "evidence_assessment": "pending",
      "evidence_assessment_source": "",
      "is_innovation": false,
      "method_tag": "",
      "evidence_strength": "none",
      "evidence": [],
      "evidence_quality": {"data_validity": "unassessed", "issues": []},
      "inference_limits": [],
      "lineage": {"derived_from": null, "emerged_from": null, "superseded_by": null},
      "notes": "Q1 / H1-probe → C1 → probe-motion-readout（已由 approve-48h-killer-probe 批准）。检验信息是否真在管状掩码阶段丢失。"
    },
    {
      "id": "C2",
      "statement": "固定去旁路的 V-B 高层特征不变，将确定性 L2 解码头替换为同容量潜条件流匹配解码头后，帧间闪烁与边缘果冻化能否在不改编码器的前提下大幅消除。",
      "type": "mechanism",
      "status": "active",
      "evidence_assessment": "pending",
      "evidence_assessment_source": "",
      "is_innovation": false,
      "method_tag": "",
      "evidence_strength": "none",
      "evidence": [],
      "evidence_quality": {"data_validity": "unassessed", "issues": []},
      "inference_limits": [],
      "lineage": {"derived_from": null, "emerged_from": null, "superseded_by": null},
      "notes": "Q1 / H1-probe → C2 → probe-flow-vs-l2-decode（已由 approve-48h-killer-probe 批准）。隔离编码信息丢失与确定性点估计解码模糊两种死因。"
    }
  ]
}
```
