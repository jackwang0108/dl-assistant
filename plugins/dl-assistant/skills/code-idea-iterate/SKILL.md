---
name: code-idea-iterate
description: 根据实际实验证据，通过细粒度切片、五段计算链路归因验证与结构性改进推动研究构想演进，或吸纳意外高价值发现、打包进入论文写作。继续实验时产出获批研究说明与取证方案交 code-idea-execution。
---

# 基于实验证据推动研究构想演进

在「提出假设 → 设计实验 → 收集数据 → 分析并修订假设 → 提出下一步假设」的科研循环中，本 skill 不只是核对上一轮假设是否通过，而是负责**利用真实实验读数推动研究构想往更深、更准、更高价值的方向演进**。

每轮依次回答四件事：**① 切开总平均分后，具体的失效表现或意外优势出现在哪里；② 造成该现象的根本原因是否已由证据确认——在深度学习里，任何失效绝不可能凭空产生，信号从输入 $x$ 进入模型到指标算出来，必然是在计算图的某一个精确时空坐标上开始失真的，因此找原因不靠灵感瞎猜，而靠顺着计算链路定位并验证（严禁把未验证的猜测直接当成原因去训高成本新模型）；③ 基于已确认的原因或新发现，怎样做单刀结构升级或转换主线（避免退化为盲目调参或叠加补丁）；④ 当前证据是否足以进入论文写作。** 共同研究流程见 [dl-assistant](../dl-assistant/SKILL.md#共同研究流程)。

## SKILL 交接关系

```mermaid
flowchart LR
    EX["code-idea-execution"] -->|"执行结论、原始读数、独立核查与未决问题"| IT["code-idea-iterate"]
    IT -->|"低成本归因定位实验、同轮补证或新轮次研究方案"| EX
    IT -.->|"核心路线证伪且需从新方向重新探索"| IF["idea-find"]
    IT -->|"paper-package.md、核心证据链与代码版本"| WP["writing-paper"]
    WP -.->|"写作期发现核心立论缺口或新结果动摇总论点"| IT
    CPE["code-paper-experiment"] -.->|"补充实验结果触及核心研究判断"| IT
```

本轮既有完整完成的结果，也可能是部分完成、中途失败或首轮探针止损记录，均从真实落盘证据出发分析。需要核查文献或离线切片复算时，主会话可自主并行调度只读子 Agent 执行。

## 产出与保存

分析哪一轮证据，就在该轮的 `decisions/<决定-slug>/` 下保存本次决策产物（如 `docs/research/v1-causal-video-jepa/decisions/verify-layerwise-loss/`）。每轮可有多次决策，用语义清晰且本轮唯一的英文 slug 命名。

| 产物路径 | 何时创建与记录内容 |
| --- | --- |
| `decisions/<决定-slug>/next-step-decision.md` | 必写。记录实测带来的认识变化、归因验证状态、下一步方案比较、反方追问结论、用户实际决定与批准范围 |
| `decisions/<决定-slug>/autopsy.md` | 需要做细粒度样本切片、五段链路排查或离线复算时按 [归因排查模板](references/templates/autopsy-template.md) 保存 |
| `decisions/<决定-slug>/drafts/` | 按需暂存尚未获用户最终批准的新方案草案 |
| 本轮 `research-plan.md` | 批准在本轮追加低成本归因定位实验或同轮补证时，保留原批准版本并追加新修订 |
| `docs/research/v<N>-<slug>/` | 用户批准开启新一轮结构改进或转向新主线时创建，写入获批的 `research-spec.md`、`research-plan.md` 与 `claims.json` 快照，并在 `research-rounds.json` 登记 |
| `docs/idea-find/<目录>/research-proposal.md` | 当核心问题、方法结构或主线发生实质演进且项目存有研究提案时，备份旧稿至 `proposal-history/` 后按零上下文整节重融规则同步更新 |
| `docs/research/paper-package.md` | 用户拍板进入论文写作时按 [论文材料包模板](references/templates/paper-package-template.md) 生成，完整对齐 `writing-paper` 需求 |

## 运行流程图

```mermaid
flowchart TD
    START(["接收 code-idea-execution 交回的结论与产物"])
    subgraph S1["一、恢复现场、细粒度切片与意外发现检查"]
        REC["核对执行完整性、测量有效性与代码版本"]
        SLICE["构造最小差异正反样本配对<br/>按难度子集与时间步切分具体失效表现"]
        SCAN["三类意外发现检查：<br/>困难子集反常占优／中间状态免费能力／消融反常识不掉点"]
        REC --> SLICE --> SCAN
    end
    subgraph S2["二、五段计算链路排查与归因验证门禁"]
        CHAIN["沿五段链路列候选原因：<br/>接口对齐 → 逐层信息保留 → 分支捷径遮蔽 → 梯度与坍缩 → 容量与暴露偏差"]
        GATE{"现有日志与检查点能否离线确认唯一主因？"}
        SURP["若发现意外好现象，执行两步真实性核验：<br/>排除数据伪影与混杂 + 对比零训练简单统计规则"]
        CHAIN --> GATE
        SCAN -.->|"发现疑似高价值新现象"| SURP
    end
    subgraph S3["三、基于已确认归因或新发现推进构想演进"]
        UPG["路径 A：针对已确认病灶做单刀结构改进<br/>（按需定向检索跨领域同构解法 + 过四类退化警示）"]
        PIVOT["路径 B：吸纳经核验的意外高价值发现<br/>（定为换主线或附加贡献 + 更换/补齐对应领域专门基线与标准评测）"]
        STOP_PATH["路径 C：核心前提确凿证伪 → 切换备选构想或回 idea-find"]
        PAPER_GATE["路径 D：核心立论闭环 → 切分必补硬缺口与写作期常规补表"]
    end
    subgraph S4["四、梳理递进叙事、反方追问与共同拍板"]
        STORY["更新多轮递进论证主线（必要时整节重融更新 research-proposal.md）"]
        PRESENT["清晰区分已确认事实、待验归因与下一步方案向用户汇报"]
        DEVIL["高成本训练、换主线或进写作前，抛 1 道尖锐审稿人反方追问"]
        DECIDE{"用户拍板下一步决定"}
        STORY --> PRESENT --> DEVIL --> DECIDE
    end

    START --> REC
    GATE -->|"已离线确认主因"| UPG
    GATE -->|"仍有多个候选原因未分清<br/>（严禁凭猜测直接训高成本新模型）"| LOC["设计 1-3h 低成本归因定位实验"]
    LOC --> PRESENT
    SURP -->|"确认为真且优于简单统计基线"| PIVOT
    SURP -->|"实为数据伪影或平凡现象"| CHAIN
    UPG --> STORY
    PIVOT --> STORY
    STOP_PATH --> PRESENT
    PAPER_GATE --> STORY

    DECIDE -->|"需补离线切片或背景"| SLICE
    DECIDE -->|"批准归因定位实验、同轮补证或新轮次方案"| HAND_EX(["整理获批方案交 code-idea-execution"])
    DECIDE -->|"批准进入论文写作"| HAND_WP(["生成 paper-package.md 交 writing-paper"])
    DECIDE -->|"返回重新探索方向或暂停"| HAND_IF(["保存实测认知与边界，交 idea-find 或暂停"])
```

## 参考资料列表

| 参考资料 | 什么时候读 |
| --- | --- |
| [运行手册](references/workflow.md) | 开始或续做时必读。定义五阶段完整操作、确认点与连贯演进案例 |
| [实验异常切片与根本原因排查指南](references/causal-autopsy.md) | 阶段一至二必读。详解最小差异正反样本配对、五段计算链路排查法、反事实微干预与归因验证门禁 |
| [构想演进与意外发现吸纳指南](references/idea-evolution.md) | 阶段三至四必读。详解结构性改进方法、四类低价值退化警示、意外发现核验与基线切换、递进叙事及进写作标准 |
| [研究证据讨论与反方追问规范](references/research-dialogue.md) | 向用户汇报本轮发现、区分已确认归因与待验猜测、执行关键节点反方追问时使用 |
| [归因排查记录模板](references/templates/autopsy-template.md) | 保存样本切片、五段链路逐项核验与归因结论（`autopsy.md`）时使用 |
| [下一步研究决定模板](references/templates/next-step-decision-template.md) | 起草并锁定用户确认的下一步行动、批准范围与停止点（`next-step-decision.md`）时使用 |
| [论文材料交接包模板](references/templates/paper-package-template.md) | 用户决定进入论文写作，生成 `docs/research/paper-package.md` 交 `writing-paper` 时使用 |
| [研究说明模板](../dl-assistant/references/spec-template.md)、[取证方案模板](../dl-assistant/references/plan-template.md)、[论点记录模板](../dl-assistant/references/claims-template.json) | 阶段五编写新一轮或同轮补证的正式交接文件时使用 |
| [会话恢复](../dl-assistant/references/session-recovery.md)、[研究轮次登记](../dl-assistant/references/research-rounds.md)、[W&B 共同记录](../wandb/references/experiment-records.md) | 恢复仓库与轮次现场、登记新轮次或核对 W&B 数据时使用 |
| [论文检索](../paper-search/SKILL.md)、[论文源码](../tex-mcp/SKILL.md)、[论文 PDF](../pdf-mcp/SKILL.md) | 针对实验中新暴露的具体病灶或意外现象定向检索跨领域文献并核对正文时使用 |

## 核心原则

1. **切开总平均分看具体样本与中间动态。** 总平均分掩盖失效位置与局部突破。每轮先通过最小差异正反样本配对、难度子集切片与训练动态曲线定位具体表现，并主动检查困难子集反常优势、中间状态免费能力与消融反常识不掉点三类意外信号。
2. **严守「表面现象 ≠ 根本原因」的归因验证门禁。** 观察到某项指标退化只是表面现象；在沿五段计算链路排除其他候选原因之前，**严禁凭主观猜测直接投入高算力训练新方法**。离线材料不足以确认唯一主因时，必须先安排 1–3 小时低成本归因定位实验把原因查实。
3. **用结构性改进替代盲目调参与叠加补丁。** 查明根本原因（如分支间捷径依赖、梯度方向冲突、时间分辨率混叠）后，优先结合跨领域同构机制做单刀结构改造，严防落入无依据网格调参、叠加辅助损失与外挂模块、无原则缩小适用范围或在已清楚的探针上原地踏步四类退化陷阱。
4. **意外高价值发现须经防伪核验并配齐对应领域基线。** 遇到意外好现象先排除数据伪影并与零训练简单统计规则对比；确认属实后，若决定转换研究主线或列为核心附加贡献，必须同步更换或补齐该新问题领域的专门强基线模型与标准评测集，绝不只拿原任务的无关基线做非对称比较。
5. **诚实严谨讨论，关键投入前必做反方追问。** 向用户汇报时用 3–5 句直白总结配切片对比表，严格区分「已由证据确认的原因」与「尚待验证的猜测」，绝不奉承或替跳步归因圆话；在拍板高成本训练、转换研究主线或进入论文写作前，主动抛 1 道尖锐审稿人反方追问确认无致命盲区。
