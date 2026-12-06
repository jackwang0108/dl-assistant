---
name: code-idea-execution
description: 将已确认的研究说明和本轮取证方案落实为可复查的实现、测量与实验，记录执行状态、测量质量和证据判断，交给 code-idea-iterate。适用于设计已明确、需要实现或取得证据的阶段。
---

# 执行研究实验并交付证据

在「提出假设 → 设计实验 → 收集数据 → 分析并修订假设 → 提出下一步假设」的科研循环中，本 skill 负责把已确认的研究方案（含首轮生死探针与受控机制对照）落实到真实代码与测量，取得可复查证据，并诚实回答：**运行是否完成、数据和测量是否有效、证据对命题意味着什么**。共同研究流程见 [dl-assistant](../dl-assistant/SKILL.md#共同研究流程)。

## SKILL 交接关系

```mermaid
flowchart LR
    IF["idea-find"] -->|"HANDOFF.md、研究提案、三份草案与批准记录"| EX["code-idea-execution"]
    IT["code-idea-iterate"] -->|"下一轮研究说明、取证方案与证据记录"| EX
    SETUP["code-project-setup"] -->|"实际环境、资产与已核入口"| EX
    REPRO["code-paper-reproduction"] -->|"基准版本、协议、实际运行及范围"| EX
    PREP["code-idea-prepare"] -.->|"整理后的可用版本、检查与未覆盖项"| READ["code-reading"]
    REPRO -.->|"无需整理时直接阅读基线"| READ
    READ -->|"用户已理解的基线代码、入口与比较条件"| EX
    EX -->|"执行结论、原始读数、独立核查与未决解释"| IT
```

首轮接手优先从 `docs/idea-find/<目录>/HANDOFF.md` 进入，按序读取 `research-proposal.md`、`specs/` 三件套与 `spec.json` 确认授权范围及严禁越界项。实际任务可以是工程尺子校准（`P0`）、1–3 天生死探针（Killer Probe）、受控训练、评测或特征分析。

## 产出与保存

在 `docs/research/v<N>-<slug>/` 保存本轮产物，与 `code-idea-iterate` 共用目录。一个研究轮次可分多批接收和执行获批任务，用能说明目的的唯一 slug 命名任务与实验（如 `p0-interface-sanity`、`exp-probe-motion-readout`）。

| 产物 | 何时创建与记录内容 |
| --- | --- |
| `docs/research/research-rounds.json` | 首轮获批开立时登记，整轮交接时补实际收尾 commit 或轮次 tag |
| `docs/research/PROJECT_CONTEXT.md` | 首轮缺少前置初始化时，按已核事实补建 |
| `research-spec.md`、`research-plan.md` | 接收本轮研究说明和取证方案时保存固定快照，保留来源与批准决定 |
| [论点与代码映射](references/claim-code-map-template.md) `claim-code-map.md` | 开跑前实现与审阅时更新。关联命题、真实代码 diff、五大静默翻车自检与 Smoke Run 证据 |
| [论点记录](../dl-assistant/references/claims-template.json) `claims.json` | 接收上游快照；证据核查后更新被检验子论点的 `evidence_assessment` 与边界 |
| `executions/<批次-slug>/execution-result-review.md` | 批次触及科学子论点时，由独立只读审阅子 Agent 对照原始产物与 diff 出具核查报告 |
| [结论与机读交接](references/execution-conclusion-template.md) `execution-conclusion.md`、`execution-conclusion.json` | 本批/本轮结束、触发探针止损或受阻时整理，分开写执行、测量质量、证据判断和待决项 |
| `experiments/index.json` | 登记首项任务时建立，持续同步实验状态、数据有效性与证据路径 |
| `experiments/exp-<实验-slug>/` | 每项实验独立目录，保存设计引用、元记录、报告及每次尝试的真实运行产物 |
| `scratch/` | 按需存临时排查材料；支撑结论的记录归入对应实验目录 |

```text
experiments/exp-<实验-slug>/
├── design.json        # 开跑前冻结获批对照、读数与停止规则（或绑定获批方案副本）
├── meta.json          # 唯一实验与尝试元信息真源（含 attempts[] 完整记录，无需在 runs/ 下重复建 meta.json）
├── report.md          # 开跑前写目的与判据，运行后回填实测读数与解释边界
├── configs/           # 按需保存生效配置、覆盖项与样本清单
├── scripts/           # 按需保存可复跑入口脚本
├── runs/<run-id>/     # 每次实际运行、重试或恢复独立存放原始产物（run.log、EXIT_CODE、metrics.json、outputs/）
└── analysis/          # 按需保存聚合统计脚本、中间分析表与图表
```

失败、中止和阴性结果全部如实保留，严禁删改不利尝试。跨机器交接时标明大体积资产位置、版本与校验方式，结论中的每个数字必须能追回原始产物。

## 运行流程图

```mermaid
flowchart TD
    START(["开始 code-idea-execution"]) --> S1["Step 1 恢复现场，核对 HANDOFF 与批准范围<br/>对齐提案全局目标、严禁越界项、代码与环境，向用户简报"]
    S1 --> SCOPE{"当前批准范围清楚吗？"}
    SCOPE -->|"范围未明或需改核心设计"| REVIEW_PLAN["交用户审阅；研究设计问题回 idea-find 或 iterate"]
    REVIEW_PLAN -->|"取得确认版本"| S1
    SCOPE -->|"只批准 P0 校准或准备任务"| PREP_ONLY["执行 P0 强基线与接口校准<br/>测量异常即停下排障，严禁带偏差跑主实验"]
    PREP_ONLY --> WAIT(["汇报实测吞吐与校准结论，待主探针/对照确认"])
    WAIT -->|"确认后续做"| S1
    SCOPE -->|"已批准 P0 + 生死探针或正式对照"| S2["Step 2 核对落地并排查静默翻车风险<br/>定位入口与读数，核基线对称性、无泄漏与帧率/容量对齐"]

    S2 --> READY{"实现、资产和公平对照条件具备吗？"}
    READY -->|"缺环境、资产或参考基准"| FIX_INPUT["补对应准备或基准核查"]
    FIX_INPUT --> S2
    READY -->|"需改变核心对照或判据"| REVIEW_PLAN
    READY -->|"具备"| S3["Step 3 最小改动实现 + 端到端 Smoke Run<br/>过五大静默翻车自检表，形成 claim-code-map"]
    S3 --> CODE_REVIEW{"用户审阅数据流向、关键 diff 与开跑范围"}
    CODE_REVIEW -->|"需修代码或补对称对照"| S3
    CODE_REVIEW -->|"需改研究设计"| REVIEW_PLAN
    CODE_REVIEW -->|"确认开跑"| REGISTER

    subgraph RUN["Step 4 登记并按阶段执行 · 长任务用 tmux 或调度器"]
        REGISTER["冻结 design.json、meta.json、对照判据与硬停止点"]
        EXECUTE["先过 P0 校准闸门，再跑正式探针/对照，逐次留存日志与读数"]
        PHASE["核阶段读数与测量质量；命中探针止损/捷径边界即停，禁私自改超参勉强修补"]
        REGISTER --> EXECUTE --> PHASE
    end

    PHASE --> NEXT{"当前证据与获批预算支持哪一步？"}
    NEXT -->|"P0 通过且在获批范围内继续下一项"| REGISTER
    NEXT -->|"需改关键条件或追加预算"| REVIEW_PLAN
    NEXT -->|"获批任务完成、命中探针止损或受阻"| S5

    S5["Step 5 核查执行、测量与证据<br/>产物脚本校验 + 默认唤醒只读子 Agent 独立核查子论点"]
    S5 --> S6["Step 6 更新 claims.json 与本轮结论<br/>清晰汇总观察、替代解释与下一步分支，交 code-idea-iterate"]
```

## 参考资料列表

| 参考资料 | 什么时候读 |
| --- | --- |
| [运行手册](references/workflow.md) | 开始或续做时必读，按六步执行并严守 P0 与探针双闸门 |
| [研究交接规范](../idea-find/references/research-handoff.md)、[会话恢复](../dl-assistant/references/session-recovery.md) | 首轮从 `HANDOFF.md` 接手研究草案，或中断恢复现场时 |
| [论点、代码与防翻车映射指引](references/claim-code-map-guide.md) | Step 2–3 追实际入口、排查深度学习五大静默翻车陷阱并做 Smoke Run 时 |
| [论点与代码映射模板](references/claim-code-map-template.md) | 编写 `claim-code-map.md` 向用户做开跑审阅时 |
| [组件与差距排查](../code-paper-reproduction/references/trust-traps.md)、[训练与测量异常诊断](references/training-dynamics-debug.md) | Smoke Run 或正式运行出现梯度假死、`NaN`、指标异常需要定位根因时 |
| [实验台账](references/experiment-index-template.json)、[实验元记录](references/experiment-meta-template.json)、[实验设计记录](references/experiment-design-template.json) | Step 4 登记实验、冻结设计与回填 `attempts[]` 尝试状态时 |
| [单实验报告模板](references/exp-report-template.md) | 开跑前立判据、运行后回填单项实测结果时 |
| [长任务托管](../dl-assistant/references/long-run-ops.md)、[W&B 共同记录](../wandb/references/experiment-records.md) | 用 `tmux` / 调度器跑长任务，或绑定 W&B 运行身份时 |
| [独立证据核查契约](references/acceptance-contract.md)、[共享论点记录](../dl-assistant/references/claims-template.json) | Step 5 唤醒只读审阅子 Agent 独立核查证据并更新子论点判断时 |
| [结论与机读交接模板](references/execution-conclusion-template.md) | Step 6 汇总本批/本轮结论交给 `code-idea-iterate` 时 |

## 执行原则与确认点

1. **严守 `HANDOFF.md` 授权边界与「P0 校准 → 生死探针」双闸门。** 先核获批版本、卡时上限与严禁越界项。`P0` 强基线校准未达正常水平前，严禁在评测流程存在偏差时盲目开跑耗时主实验；生死探针一旦命中预设的证伪止损或捷径分支，如实保存现场停在边界交 `iterate`，严禁私自消耗剩余预算改超参勉强修补或越界启动未批准的大规模预训练。
2. **开跑前必过「五大静默翻车自检 + 端到端 Smoke Run」，审阅表达直观不啰嗦。** 向用户交审代码时，先给 3–8 行数据流向/改动位置图和对照公平性表，逐条交代基线对称性、零未来/目标泄漏、dev/test 隔离、新增模块梯度活性与 Smoke Run 落盘验证；绝不甩大段原始日志，讨论不奉承。研究实验在关键 diff 与本次开跑范围获用户确认后启动。
3. **尝试元信息单点维护，原始产物自动核验。** 每次运行的命令、commit、配置、退出码与产物路径统一记在实验 `meta.json` 的 `attempts[]` 中，`runs/<run-id>/` 只存真实运行日志与读数，消除多处手抄同步负担；交接前必跑 `check-exp-artifacts.sh`。
4. **科学子论点默认启用独立只读审阅，杜绝自审自判。** 凡涉及更新 `claims.json` 子论点（`C1`、`C2` 等）的执行批次，主会话默认自主唤醒未参与本批编码的只读子 Agent 对照原始数据与 `git diff` 独立核查，无需先停下请示用户；总论点与下一步研究取向留交 `code-idea-iterate` 与用户决断。
5. **代码版本与每次尝试强绑定。** 默认沿研究仓库 `main` 推进，每次尝试记录真实 `git_commit`（有未提交改动时保存 diff 文件），整轮收尾按项目授权打轮次 tag。
