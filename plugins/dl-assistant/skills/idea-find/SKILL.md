---
name: idea-find
description: 从论文、研究方向、反常观察或初步想法出发，挖掘结构性真矛盾，经异构破局、强基线与最近邻对撞及二次淬炼形成高赔率研究构想，并设计最小生死探针与首轮取证方案。已有本项目实验结果并要决定下一轮研究时，使用 code-idea-iterate。
---

# 研究破局与高赔率构想形成

从现有工作的结构性别扭感、反常失效或新解锁前提切入，往下深挖一层找到真正的底层病灶，通过「大胆破局发散 → 极简强基线与最近邻正文严格检验 → 围绕妥协设计二次淬炼」磨出锋利的研究构想，再用最快证伪的生死探针检验最薄弱前提。

**共同研究流程**

提出假设 → 设计实验 → 收集数据 → 分析并修订假设 → 提出下一步假设。

每轮明确「原来相信什么、实际观察到什么、因此改变了什么判断」。本 skill 负责打磨首轮科学问题、核心机制假设与首轮取证计划。无论用户只给宽泛方向、给了一个外层架构设想，还是带了具体机制点子，主会话都负责主动深扒原文、提出互斥破局方案、用反方视角狙击平庸套路并给出清晰推荐。实验后由 `code-idea-iterate` 用本项目真实读数复核。

## SKILL 交接关系

```mermaid
flowchart LR
    USER["用户提供论文、方向、观察或初步想法"] --> IF["idea-find"]
    HF["hf-trending-papers"] -.->|"近期论文线索"| IF
    AD["arxiv-daily-paper"] -.->|"近期论文线索"| IF
    PR["paper-reading"] -.->|"论文卡、原文证据与研究线索"| IF
    LS["literature-survey"] -.->|"分类、已有工作与待验证问题"| IF
    DT["direction-tracking"] -.->|"主题与近期工作记录"| IF
    RT["research-teaching"] -.->|"打好基础后形成研究构想"| IF
    IF -->|"研究说明、取证方案与仓库线索"| BS["baseline-survey"]
    IF -.->|"前置准备完成后交接草案、论点树与 HANDOFF.md"| EX["code-idea-execution"]
```

开始时先检查项目的 `docs/literature-survey/` 或用户指定的已有调研。找不到且起点只是宽泛大方向时，建议先做 `literature-survey`；问题已较聚焦时可直接做定向深查（见 [运行手册](references/research-workflow.md#开始或续做)）。讨论中若发现用户对前置方向或核心数理原理仍停留在“听过名词、讲不清机制”，可随时建议先转配套 skill `research-teaching` 把基础学透再回来。

实验执行前按项目情况完成代码选型、环境与数据准备、复现及基线代码跟读，完整链路见 [dl-assistant 全局图](../dl-assistant/SKILL.md#全局-skill-流向图)。

## 产出与保存

默认保存在 `docs/idea-find/<日期>-<topic-slug>/`。续做时先读 `spec.json` 和最新落盘记录恢复现场；同位置已有独立课题时使用可区分的新目录。只保留人会读或下游真会消费的文件，不维护无人读取的中间孤儿台账。

| 进展阶段 | 落盘位置与用途 |
| --- | --- |
| 抓真矛盾与深扒原文 | `spec.json` 的 `origin` 记录起点、核心矛盾与约束；`literature/search/` 保存检索批次快照；`literature/papers/` 保存最接近工作的正文证据笔记（核到具体方法公式与妥协点） |
| 破局、狙击与二次淬炼 | `candidates/candidate-<编号>-<slug>.md` 记录高赔率候选及关键淘汰项的死因；按需将独立审稿挑刺存 `candidates/reviews/`；筛选结论记入 `spec.json` |
| 提案讨论与方向拍板 | `research-proposal.md` 是零上下文独立可读的研究提案，供思考对齐、导师讨论与汇报；大改前旧版存 `proposal-history/` |
| 生死探针与实验交接 | `specs/` 保存 `<slug>-idea-spec-draft.md`、`<slug>-idea-plan-draft.md`、`<slug>-claim-tree-draft.json`（按需独立核查存 `specs/reviews/`）；根目录生成跨机器接手主入口 `HANDOFF.md` |

详细目录结构与 `spec.json` 格式见 [产出约定](references/research-records.md)。提案用于建立深度共识，其讨论认可不替代实验资源批准；具体执行边界以 `spec.json` 记录的获批 `specs/` 版本为准。

## 运行流程图

```mermaid
flowchart TD
    START(["论文、方向、反常观察、初步想法或续做"])
    subgraph S1["一、抓真矛盾与精读最近邻"]
        ENTRY["明确入口类型与约束，复用已有调研"]
        FRICTION["抓结构性真矛盾：复杂补丁／反常失效／目标错位／新前提解锁"]
        AUTOPSY["精读最接近 2-3 篇正文（tex-mcp / pdf-mcp）<br/>定位强基线瓶颈与最近邻妥协设计"]
        ENTRY --> FRICTION --> AUTOPSY
    end
    subgraph S2["二、异构破局 · 反方淘汰 · 二次淬炼"]
        DIV["Step 2A 异构破局（放开约束，可并行多视角子 Agent）<br/>下钻真病灶，用破题方法长出具体机制赌注"]
        ATK["Step 2B 严格反方淘汰（资深审稿人视角）<br/>5 类平庸警示 + 极简强基线对比 + 最近邻撞车核查"]
        REFORGE["Step 2C 二次淬炼升级<br/>从最近邻妥协设计反推根因算子，打磨第 2 代机制洞见"]
        GATE4["Step 2D 核心四问过筛，用场景与流向图向用户讲透候选"]
        DIV --> ATK --> REFORGE --> GATE4
    end
    subgraph S3["三、立住研究提案与反方追问拍板"]
        CHECK["补齐近期查新与反面证据缺口"]
        PROP["编写零上下文可读、无补丁腐烂的 research-proposal.md"]
        DEVIL["抛 1 道尖锐反方追问检验最薄弱前提"]
        D1{"用户拍板继续推进该构想？"}
        CHECK --> PROP --> DEVIL --> D1
    end
    subgraph S4["四、设计生死探针与实验交接"]
        PROBE["严分完整方法主张与首轮 1-3 天最小生死探针<br/>编写 spec / plan / claim 树草案"]
        REV["按需独立核查对照与归因漏洞，同步更新 proposal"]
        HAND["生成跨机器主入口 HANDOFF.md"]
        D2{"用户确认首轮取证范围与预算？"}
        PROBE --> REV --> HAND --> D2
    end

    START --> ENTRY
    AUTOPSY --> DIV
    REFORGE -->|"全部沦为平庸补丁且无淬炼空间"| FRICTION
    GATE4 -->|"收敛主推方向"| CHECK
    GATE4 -->|"换切入点重想"| DIV
    D1 -->|"确认方向"| PROBE
    D1 -->|"暴露致命硬伤但可重锻"| REFORGE
    D1 -->|"暂缓或放弃"| STOP(["在 spec.json 保存已知、死因与重启条件"])
    D2 -->|"调整探针或预算"| PROBE
    D2 -->|"暂缓实验投入"| STOP
    D2 -->|"批准版本与范围"| NEXT(["交 baseline-survey 或 code-idea-execution"])
```

## 参考资料列表

| 参考资料 | 什么时候读 |
| --- | --- |
| [运行手册](references/research-workflow.md) | 开始或续做时必读。包含四阶段完整推进逻辑、确认点与连贯示范案例 |
| [破局发散、反方淘汰与二次淬炼](references/question-discovery.md) | 阶段一至二必读。包含 4 类高价值切入点、5 种破题视角、5 类平庸套路警示、妥协点反推四步法、多子 Agent 分工与核心四问 |
| [提案写作指南](references/proposal-guide.md) | 阶段三编写或修订 `research-proposal.md` 时必读。含论述重心、防补丁腐烂铁律与去免责声明腔规范 |
| [生死探针与取证设计](references/evidence-design.md) | 阶段四把高上限构想拆出最小生死探针、强基线对照与停止规则时使用 |
| [产出约定](references/research-records.md) | 核对精简目录分工、`spec.json` 决策日志字段与续做恢复规则时使用 |
| [实验交接与 HANDOFF 规范](references/research-handoff.md) | 阶段四编写 `specs/` 三件套与根目录 `HANDOFF.md` 跨机器入口时使用 |
| [候选构想卡模板](references/templates/research-candidate.md) | 保存高赔率候选、强基线对撞记录、二次淬炼演进与生死探针时使用 |
| [研究提案模板](references/templates/research-proposal-template.md) | 编写 `research-proposal.md` 时的结构骨架、完整示范与完稿检查单 |
| [原文证据解剖笔记模板](references/templates/paper-evidence-note.md) | 精读最接近论文的方法公式、妥协设计与实验条件限制时使用 |
| [独立审视与核查模板](references/templates/independent-review.md) | 保存候选构想严格反方审稿（`candidates/reviews/`）或实验对照核查（`specs/reviews/`）时使用 |
| [论文检索](../paper-search/SKILL.md)、[论文源码](../tex-mcp/SKILL.md)、[论文 PDF](../pdf-mcp/SKILL.md) | 检索近作、追踪引用，并用 `tex-mcp` / `pdf-mcp` 精读固定版本正文 |

## 核心原则

1. **从真矛盾与结构性别扭感破题，拒绝填分类表空格。** 不顺着综述表格找“谁和谁还没拼过、哪个场景还没测过”。盯住现有最强方案堆满复杂补丁的地方、违反直觉的反常失效、代理指标与真实瓶颈的错位，或新近被证明的前提所解锁的历史难题，往下多挖一层找到数学、表征、信息流或优化上的真病灶。
2. **发散创造与反方淘汰彻底分离，靠二次淬炼出真洞见。** 破局阶段（Step 2A）暂时放下保守免责心态，围绕底层病灶大胆提出具体机制赌注；淘汰阶段（Step 2B）再用 5 类平庸套路警示、极简强基线与最近邻正文证据严格筛除平庸构想；关键在淬炼阶段（Step 2C）——不因撞上最近邻就消极退缩成纯跑分评测，而是用「妥协点反推四步法」针对最近邻被迫引入的折中设计打磨出第二代更锋利的机制。
3. **严分用户的「方向框架」与「核心机制洞见」。** 用户给的若是外层架构或应用愿景，主会话负责在框架内长出 2–3 个互斥的具体机制赌注（严禁把核心方法留白写成“等首轮测完再定”），并配 1 个跳出原框架的强竞争路线；用户若已给出具体机制，先打磨到最强形态，再立极简强基线与正交竞争假说正面打擂台。
4. **追逐高赔率赌注：高上限愿景配 1–3 天最小生死探针。** 好的课题赢了能改变细分领域的默认做法，输了只需几天就能看清死因。首轮实验优先设计低成本生死探针直插最薄弱前提，但**绝不允许因为首轮只做探针，就把整个课题本身阉割成一篇冻结探针测量报告**。
5. **最近邻必核正文细节，严禁靠摘要判生死。** 决定候选新颖性与胜算的最接近 2–3 篇论文，必须用 `tex-mcp` 或 `pdf-mcp` 读到方法公式、架构旁路与消融局限，弄清对方到底做成了什么、依赖哪项妥协设计支撑；只读摘要的条目一律标明待核。
6. **证据边界严守于内，提案成文自信清晰于外。** 推理时严格区分已核事实、有依据预期与待验假设，无依据不编造提升倍数或预算；但对外写候选和 `research-proposal.md` 时主线清晰、克制自信，严禁三句一段“本轮不承诺首创或发表等级”的免责碎碎念，每次更新整节重融，绝不残留“用户指出/本轮后移”等对话补丁痕迹。
7. **人在回路把关品味与拍板，只读子 Agent 自主并行调度。** 本地只读检索、原文解剖、多视角独立发散与严格审稿审视，主会话可按需直接并行唤醒子 Agent 执行，无需先停下来请示用户；讨论构想时不奉承、不替模糊逻辑圆话，拍板前必抛 1 道尖锐反方追问压测。

## 用户协作与确认

| 关键拍板点 | 主会话先交付什么 |
| --- | --- |
| 阶段三：这个构想值得立项深挖吗 | 高赔率候选的场景化讲解、核心反直觉洞见、极简强基线与最近邻妥协设计对比、`research-proposal.md` 讨论稿、1 道尖锐反方追问 |
| 阶段四：同意首轮生死探针与资源投入吗 | 本轮要证伪的最薄弱前提、对照与判据、完整课题与首轮探针的边界、预算依据、`specs/` 三件套与 `HANDOFF.md` |

用户简短回复「好」「继续」时，只对应上一轮明确提出的那一步具体行动；研究方向认可与实验资源批准分开记录在 `spec.json` 中。若范围仍有歧义，先一句话澄清再落盘。
