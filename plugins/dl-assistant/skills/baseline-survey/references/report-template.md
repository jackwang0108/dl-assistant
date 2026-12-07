# 选型报告与执行交接模板

本文件说明怎样把候选的选型依据、用户确认的使用范围，以及下游需要做的首批实测写进报告和交接记录。

默认保存到 `docs/baseline-survey/<日期>-<slug>/`，用户指定位置时用该位置。按[运行手册](workflow.md)填写 `baseline-survey.json` 和 `report.md`，需要保留详细出处时用[候选核查事实记录模板](fact-record-template.md)写到 `facts/`。用户确认后在报告中附 clone 卡。记录实际日期、版本和调查范围。

## baseline-survey.json

下面是可复制的起始结构。用本次材料替换示意条目，允许零个、一个或多个候选。未知值用 `null` 或明确的未知状态，空数组表示当前没有记录。有意义的未知应说明原因和影响。

```json
{
  "schema_version": 2,
  "direction": null,
  "created_at": null,
  "updated_at": null,
  "intent": null,
  "source_spec": null,
  "source_plan": null,
  "resource_constraint": null,
  "requirements": [
    { "id": "R1", "need": null, "mandatory": true, "rationale": null, "source_refs": [] }
  ],
  "search_scope": {
    "checked_at": null, "queries": [], "sources": [],
    "inclusion_reasons": [], "exclusions": [], "limitations": []
  },
  "sources": [],
  "paper_metrics": [],
  "validation_targets": [],
  "candidates": [
    {
      "id": "B1",
      "repo": null,
      "url": null,
      "revision": null,
      "revision_status": "unresolved",
      "roles": [],
      "repo_role": null,
      "official": null,
      "official_source_refs": [],
      "research_fit": [
        {
          "requirement_id": "R1", "assessment": "unknown", "finding": null,
          "basis_type": null, "source_refs": [], "unverified": [], "effect_on_choice": null
        }
      ],
      "exec_chain": {
        "train": null, "eval": null, "data": null, "measurement": null,
        "source_refs": [], "runtime_validated": false
      },
      "method_insertion_point": null,
      "env_deps": { "key_deps": null, "compile_landmines": null, "uncommon": null, "source_refs": [] },
      "weights": {
        "identity": null, "url": null, "revision": null, "config": null,
        "availability": "unknown", "aligns_code_version": null, "source_refs": [],
        "download_validation": "not_performed", "load_validation": "not_performed"
      },
      "dataset": {
        "identity": null, "url": null, "version": null, "split": null, "protocol": null,
        "aligns_paper": null, "source_refs": [], "runtime_validated": false
      },
      "licenses": {
        "code": { "terms": null, "source_refs": [] },
        "weights": { "terms": null, "source_refs": [] },
        "data": { "terms": null, "source_refs": [] },
        "use_constraints": [], "unresolved": []
      },
      "community_reports": [],
      "build_cost": { "assessment": "unknown", "basis": null, "unknowns": [] },
      "adapt_cost": { "changes": [], "changes_core_method": null, "basis": null, "unknowns": [] },
      "eligibility": "unassessed",
      "key_risks": []
    }
  ],
  "recommendation": {
    "status": "needs_more_information", "by_use": [], "combination_checks": [],
    "repo": null, "reason": null, "limitations": []
  },
  "decision": {
    "status": "pending", "primary_candidate_id": null, "repo": null, "repo_role": null,
    "components": [], "reason": null, "user_response": null, "date": null,
    "approved_scope": [], "pending_scope": [], "conditions": []
  },
  "self_checks": { "requirements": [], "recommendation": [] },
  "verification_tasks": [],
  "revisions": []
}
```

### 需求、来源与候选

- `intent` 写真实的目标和用途，例如原样复现、选择本轮实现、测量分析或准备数据。`source_spec` 和 `source_plan` 记录实际读取的路径和版本。直接发起调研时引用用户提供的目标与条件。每项 `requirements` 说明为何需要、来自哪里，以及它是必要条件还是偏好。
- `search_scope` 写实际执行的查询、来源、纳入排除理由和未覆盖处。每项 `sources` 写 `id`、`kind`、`location`、`revision`、`accessed_at`（带时区）和 `read_scope`。关键判断在 `finding` 或事实记录指到章节、表格行、`文件:函数` 或配置键。不同版本和运行条件各留出处。
- `revision_status` 用 `resolved` 或 `unresolved`。优先记录实际读过的 commit 或可核对的发布版本。官方关系用 `official` 的 `true`、`false` 或 `null` 记录，并给出处。
- `roles` 可同时包含 `comparison`、`implementation`、`measurement` 和 `data_preparation`。`research_fit` 逐项对应必要条件，使用 `supported_by_sources`、`mismatch`、`unknown` 或 `not_applicable`。依据用 `basis_type` 标注为 `documentation`、`source_inspection`、`community_report` 或 `provided_run_result`，并写清证据范围。来源彼此冲突时保留版本和条件差异。
- `eligibility` 按实际用途判断。依据足够时用 `eligible`，可通过具体准备任务解除关键未知时用 `conditional`，已核到必要条件不匹配时用 `excluded`，调查尚不足时用 `unassessed`。推荐其他用途时重新说明适用条件。
- `exec_chain` 写实际核到的入口、关键调用和配置。按用途填写训练、评测、数据或测量链，无关或未知项可留空并在报告说明。需要改造时写 `method_insertion_point`、要改的模块及是否影响核心方法。依赖、编译问题、接入及改造成本都写依据，机器耗时和显存未知时保留未知。

### 权重、数据与验证目标

- `weights.availability` 用 `unknown`、`listed`、`restricted`、`not_provided` 或 `reported_unavailable`。发布信息只支持 `listed`。本轮的下载、加载均标 `not_performed`，其他人或此前的运行结果记独立来源和条件。
- 写清权重身份、来源、配置、数据版本和划分。预处理、筛样规则、指标定义和聚合方式写入 `protocol` 或候选详情。版本或协议是否匹配用 `true`、`false` 或 `null`，同时给出依据。分别记录代码、权重和数据的条款。一个候选内若有不同资产配置，逐项写清身份，实际选择某套配置时把身份写入 `decision.components`。
- 社区报告应注明来源、日期、仓库版本、权重、数据、配置、指标和结果，说明适用范围与是否为重复转述。未查到相关记录时写搜索范围。
- `paper_metrics` 只存已核到的、与拟复现对象可比的论文结果。保留 `metric`、`value`、`dataset` 和 `source_page`，补充数值单位、划分、模型、权重、配置、预处理、聚合方式和表格行。没有合适论文参考值时保留空数组。
- `validation_targets` 每项写 `id`、`candidate_id`、`requirement_ids`、行为或指标、核验协议、参考依据与未知。参考可以是核过的论文结果、相同条件的发布结果或可检查的预期行为。若参考仍待确定，在记录中说明。角色字段只概括仓库用途，具体目标取决于实际协议和参考证据。

### 推荐、用户决定与下游读取范围

- `recommendation.status` 用 `recommended`、`needs_more_information` 或 `no_suitable_candidate`。`by_use` 逐用途写候选、关联需求、出处、推荐及替代方案取舍。条件推荐要说清哪项结果会改变建议。组合时在 `combination_checks` 记录组件及接口、版本、数据、指标协议或许可的匹配依据与未决项。
- `decision.status` 用 `pending`、`selected`、`declined` 或 `deferred`。用户实际确认后填写 `user_response`、理由、时间、获准和待确认的范围。`components` 逐项记录候选 ID、用途、版本、实际选定的权重、配置、数据和关联的验证目标。只批准准备验证时，把准备任务和条件列入 `approved_scope`，把后续正式实验列入 `pending_scope`。
- 当前 `code-project-setup` 用 `decision.repo` 定位主要仓库并读取同名候选，包括 `exec_chain`、`env_deps` 和 `key_risks`。它将 `decision.repo_role` 和 `paper_metrics` 传给 `code-paper-reproduction`。用户明确选定主仓库时填写 `primary_candidate_id` 和 `decision.repo`。实际用途可归纳为用于比较的基线或用于分析实验的仓库时，`repo_role` 分别用 `baseline` 或 `substrate`。尚未确认、没有主仓库或主用途无法归纳时，相应字段留空。
- 多组件、详细验证目标、批准范围和实测待办目前由接手方在报告和 clone 卡中逐项核对。交接时让接手方核对全部组件和条件。复现目标仍需核所选版本、配置、数据和实际参考结果。若报告、事实记录或批准文件跨机器尚未取得，标明缺项，取得后再引用。

### 自查、首批实测与修订

- `self_checks` 写清每项判断的状态（`clear`、`limited`、`needs_revision`）、依据、未知和对选型的影响。可引用报告已有内容。必要条件无法确定时，按影响补查或给出有限的准备建议。
- `verification_tasks` 每项写 `id`、`candidate_ids`、`requirement_ids`、`source_refs`、已知（`known`）、待测（`unknown`）、为何必须运行（`why_runtime`）、负责 skill（`owner`）、实际条件和观察方法（`check`）、继续标准（`continue_if`）、当前可做范围（`allowed_scope`）、前置任务（`depends_on`）、资源（`resources`）、状态（`status`）和失败返回点（`return_to`）。可静态补齐的来源留在调查缺口。未获准或前置缺失的任务标 `blocked` 并说明原因。调查阶段准备验证任务记录为待办或阻塞。
- `revisions` 记录实际发生的变化、时间、原判断、触发变化的证据及受影响组件。后续实测附来源和实际设置，供复查调查判断的变化。

## report.md

`baseline-survey.json` 和 `facts/` 负责机读与溯源，**`report.md` 的第一读者是人类**，目标是让用户在几分钟内看懂选型结论、关键风险和需要拍板的事项。编写 `report.md` 时必须遵守以下五条规范：

1. **结论先行**：开篇直接说清推荐用哪个仓库/组合、为什么不选其他候选、当前最大的一个待实测风险是什么，并配一张最多 4 列的精简状态对比表（每格只写短语 + `✅ 满足` / `⚠️ 待实测` / `❌ 不满足`）。
2. **正文不要只写内部编号**：不要在正文里直接写 `R1`、`S2`、`VT1`、`B1` 让读者回表对照；请直接写具体名称（如“候选 `vision-a`”“端到端延迟要求”），编号只作为括号里的轻量索引，来源出处统一沉到文末「附录：核查来源索引」。
3. **不要把长段落塞进表格或单条密集段落**：每个候选单独成节展开；重要发现、协议差异与风险评估用「小标题 + 2–3 条短句」写清，不要把 200 字以上的参数和结论压缩进同一段或同一个表格单元格。
4. **先讲运行逻辑，再贴路径与配置**：介绍调用链时，先用 1–2 句说清“数据怎么进、模型怎么跑、结果怎么出”，再附 3–4 行简明流向图和真实 `文件:函数` 路径。
5. **单独列出需要用户确认的事项**：如果静态核查发现资产缺口、协议口径冲突或算力预算压力，不要埋在正文段落里，单独放进「关键问题与待确认事项」，每条写清「发现了什么 → 对本轮的影响 → 建议怎么处理」，并在选型决定处汇总成明确的确认清单。

```markdown
# {目标中文简称} · 代码与资产选型报告

> **一句话结论**：{直接给推荐结论——推荐先用哪个仓库/组合、为什么不选其他候选、当前最大的一个待实测风险是什么。用户已拍板时同步标明「已确认」。}
> 核查日期：{YYYY-MM-DD} ｜ 性质：静态资料与源码核查（目标环境待实测） ｜ 机读记录：[baseline-survey.json](baseline-survey.json)

## 1. 核心结论与候选一览

{2–3 句人话总结本次选型目标与推荐逻辑，不堆内部编号。}

| 候选仓库（版本） | 推荐结论 | 关键硬条件匹配 | 最大优势 / 主要短板 |
| --- | --- | --- | --- |
| `{仓库名}`（`{commit}`） | **{推荐 / 先做有限验证 / 排除}** | ✅ {满足项} · ⚠️ {待测项} | {一句大白话点破核心优劣} |

## 2. 本轮必须满足哪些条件

{用 2–3 句讲清这轮实验/复现的目标、承接的上游计划与设备预算约束，再列出必须保住的硬条件：}

- **{硬条件 1 中文名（`R1`）}**：{要保住什么设置或测量口径}。**为什么不能改**：{改了会怎样破坏研究结论}。
- **{硬条件 2 中文名（`R2`）}**：{...}。**为什么不能改**：{...}。

## 3. 各候选深度拆解

### 推荐候选：`{仓库名}`（固定版本 `{commit}`）

- **一句话定位**：{它适合承担什么角色，为什么排在第一。}
- **怎么跑起来（调用链与改造点）**：{先用 1–2 句大白话讲清输入到输出的流程，再附 3–4 行流向图与真实 `文件:函数` 入口；若要改代码，写清接入位置与改动量。}
  ```text
  {入口脚本:函数} ──► {读取配置 / 加载权重} ──► {核心前向或测量} ──► {输出结果}
  ``` 
- **环境、权重与数据好不好配**：{核心依赖与编译雷区；权重和数据集的具体版本、获取方式与当前访问状态；代码、权重、数据各自的许可限制。}
- **社区复现与参考结果**：{可比的论文指标或社区踩坑记录；暂无适用参考时直接写明。}
- **主要风险与待实测项**：{哪些问题必须上机才能验证，最坏情况下会如何影响下一步。详细源码核查笔记见 [事实记录](facts/...)。}

### 未入选 / 备选候选：`{仓库名}`（固定版本 `{commit}`）

{未入选方案简洁写清“哪里不匹配硬条件、如果要重新启用需要先补什么”，不堆无关细节。}

## 4. 关键问题与待确认事项（有资产缺口、协议差异或预算风险时保留）

{把静态核查中发现的、需要用户知情或拍板的关键问题单独拎出来，每条用 3 行短句写清，不要把多件事揉成一大段：}

### 问题 1：{一句话说清发现了什么缺口或冲突}
- **具体情况**：{静态源码、论文或资产里实际查到了什么。}
- **对本轮的影响**：{如果不处理，会怎样影响实验结论或预算。}
- **建议处理**：{给出明确的处理建议或选项，供用户拍板。}

## 5. 选型取舍与用户决定

- **为什么选它不选别的**：{直击决定性差异，说明如果哪个实测结果不符预期，就需要退回重选或改方案。}
- **需要您现在确认的事项**（用户拍板后改为「已确认记录」并注明日期）：
  1. {是否同意采用 `{仓库名}` 作为主底座，其余候选仅作参考或排除？}
  2. {对应上面第 4 节中需要拍板的口径或资产方案。}
  3. {是否同意按下方首批实测待办启动，并在完成后再决定后续正式实验？}

## 6. 首批实测待办（上机前必测）

{按执行顺序列出每项必须上机验证的任务，不要塞进多列宽表：}

### 待办 1：{任务中文标题}（`{任务 ID}` · 负责：`{skill}`）
- **为什么必须上机测**：{静态源码已确认什么，还有什么只能跑起来才知道。}
- **怎么测与留什么证据**：{固定版本、设备、配置与观察对象，需要保存哪些原始日志和读数。}
- **什么结果算过关**：{满足什么具体条件即可进入下一步。}
- **不过关怎么处理**：{触发什么情况时停下来排查，或退回选型 / 取证设计。}

## 7. Clone 与交接速查卡（用户确认后填写）

### 已选组件：`{仓库名}`（用途：{基线比较 / 测量载体 / 方法实现}）
- **仓库与锁定版本**：`{URL}` @ `{commit / tag}`
- **候选入口与配置**：`{文件:函数}` · 配置 `{config 路径}`（注：实机运行待验证）
- **权重与数据**：{权重名称与版本}、{数据集名称与划分}（访问与许可：{说明}）
- **关联实测任务**：{列出上述待办名称}

- **本轮获准范围**：{现在可以立刻开始做什么。}
- **严禁提前启动**：{哪些正式实验必须等上述待办回报结果后再拍板。}

## 附录：搜索范围、核查来源与修订记录

- **搜索范围与缺口**：{查了哪些来源、为什么纳入/排除，哪些社区记录或分支尚未覆盖。}
- **核查来源索引**：
  - `S1`：{中文说明} — `{路径或 URL}`（版本 `{v}`，核查范围：`{...}`）
- **修订记录**：{若后续实测推翻了静态判断，在此记录变更时间、新证据与受影响组件。}
```

## 完整填写示例 · 单张视觉请求的 T0 基准核查

沿用[运行手册的 T0 交接示例](workflow.md#交接示例--单张视觉请求的基准核查)和[候选 A 的事实记录示例](fact-record-template.md#完整填写示例--单张计时和轨迹)。下列仓库、权重、数据、路径、日期和用户答复均为示例。仓库使用保留域名 `example.invalid`。

### 示例 baseline-survey.json

```json
{
  "schema_version": 2,
  "direction": "端侧视觉推理的计时与轨迹核查",
  "created_at": "2025-07-01T10:00:00+08:00",
  "updated_at": "2025-07-01T15:00:00+08:00",
  "intent": "选择用于 T0 的单张推理测量实现",
  "source_spec": "inputs/approved-spec.json",
  "source_plan": "inputs/approved-plan.json",
  "resource_constraint": "一台目标设备，批大小 1。实测耗时和存储用量待核。",
  "requirements": [
    { "id": "R1", "need": "测输入处理开始至分类结果返回的延迟", "mandatory": true, "rationale": "建立此任务单张请求的计时基准", "source_refs": ["S1"] },
    { "id": "R2", "need": "取得写回量和实际算子实现的轨迹", "mandatory": true, "rationale": "判断后续能否用轨迹开展机制取证", "source_refs": ["S1"] },
    { "id": "R3", "need": "使用约定的模型权重与验证集", "mandatory": true, "rationale": "固定模型和数据条件", "source_refs": ["S1"] }
  ],
  "search_scope": {
    "checked_at": "2025-07-01T10:00:00+08:00",
    "queries": ["在两份给定实现内查找单张入口、计时边界和轨迹配置"],
    "sources": ["S1", "S2", "S3", "S4", "S5"],
    "inclusion_reasons": ["A、B 均为上游列出的端侧运行时"],
    "exclusions": [],
    "limitations": ["只核两条给定线索，未扩展社区复现检索"]
  },
  "sources": [
    { "id": "S1", "kind": "provided_plan", "location": "inputs/approved-plan.json", "revision": "v1", "accessed_at": "2025-07-01T10:00:00+08:00", "read_scope": "T0 的目标、资产及 T1 确认范围" },
    { "id": "S2", "kind": "code", "location": "https://example.invalid/vision-a/tree/a17c9d2", "revision": "a17c9d2", "accessed_at": "2025-07-01T10:30:00+08:00", "read_scope": "tools/infer_one.py、configs/single_request.yaml、requirements.txt 和 README 的轨迹说明" },
    { "id": "S3", "kind": "release", "location": "https://example.invalid/vision-a/releases/r1", "revision": "r1", "accessed_at": "2025-07-01T11:00:00+08:00", "read_scope": "Vision-S 权重、Vision-Val v1/val 的配置及访问条件" },
    { "id": "S4", "kind": "code", "location": "https://example.invalid/vision-b/tree/b28d0e3", "revision": "b28d0e3", "accessed_at": "2025-07-01T11:30:00+08:00", "read_scope": "README、bench.py:profile_subgraph 和 configs/batch.yaml" },
    { "id": "S5", "kind": "license", "location": "https://example.invalid/vision-a/releases/r1/terms", "revision": "r1", "accessed_at": "2025-07-01T12:00:00+08:00", "read_scope": "代码、Vision-S 权重和 Vision-Val 数据分别的使用条款" }
  ],
  "paper_metrics": [],
  "validation_targets": [
    { "id": "V1", "candidate_id": "B1", "requirement_ids": ["R1", "R3"], "behavior_or_metric": "同条件单张推理与端到端延迟", "protocol": "目标设备、批大小 1，使用 Vision-S r1 和 Vision-Val v1/val，从处理输入到取得分类结果", "reference": "S1 的流程边界与资产要求，无适用论文数值", "source_refs": ["S1", "S2", "S3"], "unknowns": ["目标设备能否加载，计时边界和重复运行波动"] },
    { "id": "V2", "candidate_id": "B1", "requirement_ids": ["R2"], "behavior_or_metric": "轨迹包含写回量和实际算子，且可说明采集对计时的影响", "protocol": "V1 同一设置，分别开启和关闭采集", "reference": "S1 所需字段，S2 提供候选采集入口", "source_refs": ["S1", "S2"], "unknowns": ["目标设备上的字段、对应事件和计时偏差"] }
  ],
  "candidates": [
    {
      "id": "B1", "repo": "vision-a", "url": "https://example.invalid/vision-a",
      "revision": "a17c9d2", "revision_status": "resolved", "roles": ["measurement"],
      "repo_role": "substrate", "official": null, "official_source_refs": [],
      "research_fit": [
        { "requirement_id": "R1", "assessment": "supported_by_sources", "finding": "tools/infer_one.py:main 包含输入处理至分类结果返回的计时，configs/single_request.yaml 指定批大小 1", "basis_type": "source_inspection", "source_refs": ["S2"], "unverified": ["目标设备上的计时完整性和波动"], "effect_on_choice": "优先核验 A 的端到端入口" },
        { "requirement_id": "R2", "assessment": "unknown", "finding": "README 有轨迹接口说明。目标设备的输出字段待定位", "basis_type": "documentation", "source_refs": ["S2"], "unverified": ["写回量、实际算子及采集干扰"], "effect_on_choice": "影响 T1 是否能沿用此运行时" },
        { "requirement_id": "R3", "assessment": "supported_by_sources", "finding": "发布记录与单张配置指向 Vision-S r1 和 Vision-Val v1/val", "basis_type": "documentation", "source_refs": ["S1", "S2", "S3"], "unverified": ["下载、加载及实际读取划分"], "effect_on_choice": "资产及协议可定位，需在 T0 核验" }
      ],
      "exec_chain": { "train": null, "eval": "tools/infer_one.py:main → 读取单张配置 → 加载 Vision-S → 返回分类结果", "data": "configs/single_request.yaml → Vision-Val v1/val", "measurement": "tools/infer_one.py:main 的输入处理前和分类结果返回后的计时边界", "source_refs": ["S2"], "runtime_validated": false },
      "method_insertion_point": null,
      "env_deps": { "key_deps": "requirements.txt 列 Python 3.11 与 vision-runtime 1.4", "compile_landmines": null, "uncommon": "目标设备驱动与运行时的兼容性待核", "source_refs": ["S2"] },
      "weights": { "identity": "Vision-S", "url": "https://example.invalid/vision-a/releases/r1", "revision": "r1", "config": "configs/single_request.yaml", "availability": "listed", "aligns_code_version": true, "source_refs": ["S2", "S3"], "download_validation": "not_performed", "load_validation": "not_performed" },
      "dataset": { "identity": "Vision-Val", "url": "https://example.invalid/vision-a/releases/r1", "version": "v1", "split": "val", "protocol": "按单张配置执行输入处理，批大小 1", "aligns_paper": null, "source_refs": ["S1", "S2", "S3"], "runtime_validated": false },
      "licenses": {
        "code": { "terms": "MIT", "source_refs": ["S5"] },
        "weights": { "terms": "发布条款允许内部研究", "source_refs": ["S5"] },
        "data": { "terms": "研究组现有授权覆盖内部验证", "source_refs": ["S1", "S5"] },
        "use_constraints": ["仅在当前内部验证范围使用资产"], "unresolved": []
      },
      "community_reports": [],
      "build_cost": { "assessment": "unknown", "basis": "配置入口明确，目标设备兼容性尚待实测", "unknowns": ["驱动兼容性", "安装时间与存储用量"] },
      "adapt_cost": { "changes": [], "changes_core_method": false, "basis": "T0 先按现有配置检验", "unknowns": ["是否需另选轨迹采集方式"] },
      "eligibility": "conditional",
      "key_risks": ["轨迹可能缺所需字段，采集可能影响计时"]
    },
    {
      "id": "B2", "repo": "vision-b", "url": "https://example.invalid/vision-b",
      "revision": "b28d0e3", "revision_status": "resolved", "roles": ["measurement"],
      "repo_role": "substrate", "official": null, "official_source_refs": [],
      "research_fit": [
        { "requirement_id": "R1", "assessment": "mismatch", "finding": "README 声明支持推理计时，所核 bench.py:profile_subgraph 只记录批量子图耗时", "basis_type": "source_inspection", "source_refs": ["S4"], "unverified": ["其他入口是否支持单张端到端计时"], "effect_on_choice": "当前入口不适合 T0" },
        { "requirement_id": "R2", "assessment": "unknown", "finding": "所核入口只查到子图吞吐和耗时", "basis_type": "source_inspection", "source_refs": ["S4"], "unverified": ["写回量和实际算子实现的采集支持"], "effect_on_choice": "若重评 B 则补查可用的轨迹入口" },
        { "requirement_id": "R3", "assessment": "unknown", "finding": "configs/batch.yaml 有权重与数据配置，未查明其与要求资产是否同版", "basis_type": "source_inspection", "source_refs": ["S4"], "unverified": ["与目标权重和数据划分的匹配"], "effect_on_choice": "若找到合格计时入口再补查资产" }
      ],
      "exec_chain": { "train": null, "eval": "bench.py:profile_subgraph → 批量子图运行 → 输出吞吐和耗时", "data": "configs/batch.yaml", "measurement": "子图计时，不含完整输入至分类结果的边界", "source_refs": ["S4"], "runtime_validated": false },
      "method_insertion_point": null,
      "env_deps": { "key_deps": null, "compile_landmines": null, "uncommon": null, "source_refs": [] },
      "weights": { "identity": null, "url": null, "revision": null, "config": "configs/batch.yaml", "availability": "unknown", "aligns_code_version": null, "source_refs": ["S4"], "download_validation": "not_performed", "load_validation": "not_performed" },
      "dataset": { "identity": null, "url": null, "version": null, "split": null, "protocol": "所查入口为批量子图测试", "aligns_paper": null, "source_refs": ["S4"], "runtime_validated": false },
      "licenses": { "code": { "terms": null, "source_refs": [] }, "weights": { "terms": null, "source_refs": [] }, "data": { "terms": null, "source_refs": [] }, "use_constraints": [], "unresolved": ["因当前入口与 R1 不匹配，未继续核条款"] },
      "community_reports": [],
      "build_cost": { "assessment": "unknown", "basis": "未进入工程尽调", "unknowns": ["依赖与设备兼容性"] },
      "adapt_cost": { "changes": [], "changes_core_method": null, "basis": "尚未核到可用单张端到端入口", "unknowns": ["需要替换入口还是补写测量链"] },
      "eligibility": "excluded",
      "key_risks": ["当前核到的子图读数无法代表端到端延迟"]
    }
  ],
  "recommendation": {
    "status": "recommended",
    "by_use": [
      { "use": "T0 有限准备验证", "candidate_id": "B1", "requirement_ids": ["R1", "R2", "R3"], "reason": "A 可定位端到端入口与资产，轨迹留待实测", "source_refs": ["S1", "S2", "S3", "S4"], "alternative": "B2 已查入口只计批量子图" }
    ],
    "combination_checks": [],
    "repo": "vision-a",
    "reason": "A 更适合直接核验单张端到端计时",
    "limitations": ["T0 以确认入口和轨迹能力为目标。正式四组 T1 待讨论"]
  },
  "decision": {
    "status": "selected",
    "primary_candidate_id": "B1",
    "repo": "vision-a",
    "repo_role": "substrate",
    "components": [
      { "candidate_id": "B1", "roles": ["measurement"], "revision": "a17c9d2", "config": "configs/single_request.yaml", "weights": "Vision-S r1", "dataset": "Vision-Val v1/val", "validation_target_ids": ["V1", "V2"] }
    ],
    "reason": "核实当前设备是否具备后续取证所需的测量能力",
    "user_response": "先用 A 做 T0。四组实验等结果回来再决定。",
    "date": "2025-07-01",
    "approved_scope": ["T0：目标设备上按约定资产和批大小核入口、计时和轨迹"],
    "pending_scope": ["T1：正式四组实验及投入"],
    "conditions": ["只使用选定版本和资产，改变测量含义前回取证设计"]
  },
  "self_checks": {
    "requirements": [
      { "check": "用途和必要条件均可追溯", "status": "clear", "finding": "R1–R3 来自 T0 方案", "source_refs": ["S1"], "unknowns": [], "effect": "按 T0 的条件比较" }
    ],
    "recommendation": [
      { "check": "推荐边界与关键未知", "status": "limited", "finding": "A 的 R2 待实测，B 所查入口与 R1 不匹配", "source_refs": ["S2", "S4"], "unknowns": ["目标设备轨迹字段及干扰"], "effect": "仅建议准备性验证" }
    ]
  },
  "verification_tasks": [
    {
      "id": "VT1", "candidate_ids": ["B1"], "requirement_ids": ["R1", "R3"], "source_refs": ["S1", "S2", "S3"],
      "known": "候选入口、配置与两项资产有固定来源",
      "unknown": "实际能否加载约定资产、计时是否覆盖完整请求及读数波动",
      "why_runtime": "目标设备上的加载、计时输出和波动需执行确认",
      "owner": "code-project-setup",
      "check": "在目标设备上按固定版本、权重、划分和批大小 1 运行，核资产、起止边界，记录实际配置及重复读数",
      "continue_if": "资产匹配，单张请求稳定完成且计时覆盖完整请求，可以继续 VT2",
      "allowed_scope": "T0，保持选定版本和资产",
      "depends_on": [],
      "resources": "一台目标设备，耗时和存储待核",
      "status": "pending",
      "return_to": "先查版本、资产和配置。口径对不上则回 baseline-survey 核入口"
    },
    {
      "id": "VT2", "candidate_ids": ["B1"], "requirement_ids": ["R2"], "source_refs": ["S1", "S2"],
      "known": "仓库说明存在轨迹接口",
      "unknown": "写回量、实际算子可观测性及采集对计时的偏差",
      "why_runtime": "字段和采集干扰取决于目标设备与实际运行",
      "owner": "code-project-setup",
      "check": "同设置分别开启和关闭轨迹，记录字段、对应事件、原始输出、重复读数、波动和差异",
      "continue_if": "两项轨迹均可定位，且计时基准在约定协议下仍可用，可带证据回来讨论 T1",
      "allowed_scope": "T0，只核轨迹与基准计时",
      "depends_on": ["VT1"],
      "resources": "与 VT1 同一台目标设备",
      "status": "blocked",
      "return_to": "字段缺失或采集影响计时时记录限制并核替代入口。测量含义要变则回取证设计"
    }
  ],
  "revisions": []
}
```

### 示例 report.md（含 clone 卡）

```markdown
# 端侧视觉推理基准核查 · 代码与资产选型报告

> **一句话结论（已确认）**：推荐并已确认先用 **`vision-a`**（版本 `a17c9d2`）跑首轮基础测量（`T0`）。它是两家候选中唯一在源码里明确支持“批大小 1、端到端完整请求计时”的实现；另一个候选 `vision-b` 所查入口只测批量子图耗时，直接不符合要求。当前最大未知是 `vision-a` 在目标设备上能否导出完整的算子与写回量轨迹，且不拖慢原计时——这将在上机后第一时间核实。
> 核查日期：2025-07-01 ｜ 性质：静态资料与源码核查（目标设备待实测） ｜ 机读记录：[baseline-survey.json](baseline-survey.json)

## 1. 核心结论与候选一览

本轮选型只为首轮摸底任务（`T0`）挑一套能在目标设备上稳定测量“单张请求端到端延迟 + 算子轨迹”的推理运行时，正式四组对比实验（`T1`）等摸底结果回来再拍板。

| 候选仓库（版本） | 推荐结论 | 关键硬条件匹配 | 最大优势 / 主要短板 |
| --- | --- | --- | --- |
| `vision-a`（`a17c9d2`） | **✅ 已确认先做有限验证** | ✅ 端到端计时 · ✅ 资产对齐 · ⚠️ 轨迹字段待实测 | 源码直接提供单张端到端计时入口；轨迹字段与采集开销需上机确认 |
| `vision-b`（`b28d0e3`） | **❌ 暂排除** | ❌ 仅测批量子图 · ⚠️ 轨迹未知 · ⚠️ 资产版本未核 | 所查入口不含完整输入到输出计时，无法回答本轮延迟问题 |

## 2. 本轮必须满足哪些条件

承接上游已批计划（`inputs/approved-plan.json` v1），硬件为单台目标设备，具体耗时与磁盘占用待上机实测。必须守住三条硬条件：

- **单张请求端到端延迟（`R1`）**：批大小必须为 1，计时起点在输入预处理之前、终点在分类结果返回之后。**为什么不能改**：如果换成批量吞吐或只计单个子图耗时，就不再回答单张真实请求的响应时间。
- **算子与写回量轨迹（`R2`）**：需要能观测到内存写回量和实际执行的算子实现。**为什么不能改**：这是后续 `T1` 做机制归因的核心观测手段。
- **锁定模型与验证集（`R3`）**：固定使用 `Vision-S`（版本 `r1`）权重与 `Vision-Val`（`v1/val` 划分）。**为什么不能改**：换权重或划分会直接改变延迟基准，必须重新对齐口径。

## 3. 各候选深度拆解

### 推荐候选：`vision-a`（固定版本 `a17c9d2`）

- **一句话定位**：唯一在源码层确认支持单张端到端计时的候选，最适合直接承接 `T0` 摸底。
- **怎么跑起来（调用链与改造点）**：`T0` 阶段无需改动核心代码，直接复用官方单张推理脚本与配置即可，数据流非常干净：
  ```text
  tools/infer_one.py:main（起始计时）──► 读取 configs/single_request.yaml（batch=1）
                                    ──► 加载 Vision-S 权重并跑完输入预处理与前向推理
                                    ──► 返回分类结果（结束计时）
  ``` 
- **环境、权重与数据好不好配**：依赖清单（`requirements.txt`）要求 Python 3.11 与 `vision-runtime 1.4`，目标设备的底层驱动兼容性需上机确认。模型权重 `Vision-S r1` 与验证集 `Vision-Val v1/val` 均可在发布页定位；许可清晰（代码 MIT，权重允许内部研究，数据已由研究组授权覆盖），目前尚未实际下载和加载。
- **主要风险与待实测项**：文档虽提到支持轨迹导出，但目标设备上究竟能输出哪些字段、开启轨迹采集后会不会明显拉长推理耗时，静态看代码无法确认，必须在 `T0` 上机实测。详细源码定位见 [单张推理与轨迹记录](facts/a-inference-and-trace.md)。

### 未入选候选：`vision-b`（固定版本 `b28d0e3`）

虽然 README 声称支持推理计时，但实际核查源码 `bench.py:profile_subgraph` 与 `configs/batch.yaml` 后发现，它只支持**批量跑单个子图**并输出吞吐和子图耗时，不包含完整的单张输入到分类结果边界，直接不满足硬条件 `R1`。若后续 `vision-a` 上机失败需要重新评估 `vision-b`，需先排查它是否隐藏了其他端到端入口，再补核资产版本与许可。

## 4. 选型取舍与用户决定

- **为什么选 `vision-a` 不选 `vision-b`**：`vision-a` 的端到端单张计时边界有源码实锤，资产版本也已对齐；如果上机后发现它的轨迹缺字段或采集严重干扰计时，届时再考虑外接独立采集工具或重新搜寻运行时，不会盲目投入 `T1`。
- **用户拍板记录**：用户已于 2025-07-01 确认“先用 `vision-a` 做 `T0`，正式四组 `T1` 实验等结果回来再决定”。

## 5. 首批实测待办（上机前必测）

### 待办 1：验证资产加载与单张端到端计时稳定性（`VT1` · 负责：`code-project-setup`）
- **为什么必须上机测**：源码与发布页只能证明入口和资产存在，目标设备上的驱动兼容、实际加载与计时波动必须跑起来确认。
- **怎么测与留什么证据**：在目标设备上使用 `vision-a`（`a17c9d2`）、`Vision-S r1` 与 `Vision-Val v1/val`，按批大小 1 重复运行，记录实际生效配置、计时起止位置、多次重复读数与波动范围。
- **什么结果算过关**：权重与数据核验无误，单张请求稳定跑通且计时覆盖完整流程，放行待办 2。
- **不过关怎么处理**：先排查版本与配置偏差；若确认为口径无法对齐，退回 `baseline-survey` 重核入口或换候选。

### 待办 2：验证算子/写回量轨迹与采集开销（`VT2` · 负责：`code-project-setup`，依赖待办 1）
- **为什么必须上机测**：具体能否导出现场写回量、实际算子名以及采集对计时的扰动，强依赖目标设备驱动。
- **怎么测与留什么证据**：保持与待办 1 完全相同的设置，分别开启和关闭轨迹采集各跑一组，保存导出的字段列表、原始轨迹样本以及开关前后的耗时对比。
- **什么结果算过关**：两项关键字段都能稳定采到，且开启采集不破坏基准计时可用性，即可带完整证据回来拍板 `T1`。
- **不过关怎么处理**：若字段缺失或采集严重拖慢计时，记录限制并寻找独立采集方案；若替代方案会改变测量含义，退回研究取证设计讨论。

## 6. Clone 与交接速查卡

### 已选组件：`vision-a`（用途：`T0` 测量载体）
- **仓库与锁定版本**：`https://example.invalid/vision-a` @ `a17c9d2`
- **候选入口与配置**：`tools/infer_one.py:main` · 配置 `configs/single_request.yaml`（批大小 1，实机待验）
- **权重与数据**：`Vision-S r1`、`Vision-Val v1/val`（发布页见附录 `S3`，内部研究许可见 `S5`）
- **关联实测任务**：待办 1（`VT1`）、待办 2（`VT2`）

- **本轮获准范围**：仅执行待办 1 及通过后的待办 2（`T0` 摸底）。
- **严禁提前启动**：正式四组对比实验（`T1`）及额外算力投入，须待 `T0` 带回实测耗时、波动与轨迹证据后再讨论决定。

## 附录：搜索范围、核查来源与修订记录

- **搜索范围与缺口**：本轮仅围绕上游给出的 `vision-a`、`vision-b` 固定版本核查单张入口、计时边界与轨迹说明，尚未检索社区复现记录，也未深查 `vision-b` 的其他入口与许可条款；若 `vision-a` 实测受阻再定向补查。
- **核查来源索引**：
  - `S1`：上游已批计划 — `inputs/approved-plan.json`（v1，核查 `T0` 目标、资产与 `T1` 确认边界）
  - `S2`：`vision-a` 源码 — `https://example.invalid/vision-a/tree/a17c9d2`（核查 `tools/infer_one.py`、`configs/single_request.yaml`、`requirements.txt` 与 README）
  - `S3`：`vision-a` 资产发布页 — `https://example.invalid/vision-a/releases/r1`（核查 `Vision-S` 与 `Vision-Val` 版本与获取方式）
  - `S4`：`vision-b` 源码 — `https://example.invalid/vision-b/tree/b28d0e3`（核查 README、`bench.py:profile_subgraph` 与 `configs/batch.yaml`）
  - `S5`：资产使用条款 — `https://example.invalid/vision-a/releases/r1/terms`（核查代码、权重与数据各自许可）
- **修订记录**：当前无修订。后续由 `code-project-setup` 回传 `T0` 实测证据后再决定是否推进 `T1`。若需核对独立论文参考结果，交 `code-paper-reproduction`。
```
