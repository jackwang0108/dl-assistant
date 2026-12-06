# 研究实验执行手册

本手册规定怎样从获批方案接手、排查静默作弊与翻车漏洞、在硬预算与双闸门约束下执行实验，并把经独立核查的干净证据交回 `code-idea-iterate`。阶段与确认点对应 [SKILL 运行流程图](../SKILL.md#运行流程图)。

---

## Step 1 恢复现场，核对 HANDOFF 与批准范围

按 [会话恢复说明](../../dl-assistant/references/session-recovery.md) 先核当前代码仓库、分支、工作区干净度以及是否有正在运行的会话或集群作业：

```bash
git rev-parse --show-toplevel
git status --short --branch
git log -1 --oneline
git diff --stat
git diff --cached --stat
```

| 接手来源 | 按顺序读什么 | 必须核清的关键边界 |
| --- | --- | --- |
| **首轮从 `idea-find` 接手** | 优先打开 `docs/idea-find/<目录>/HANDOFF.md`，按其指引依次读 `research-proposal.md`、`specs/*-{spec,plan,claim-tree}-draft.*` 及 `spec.json` | 全局科学目标与禁止引入的妥协旁路（防写代码时暗加浅层跳连违背初衷）、本轮唯一获批任务、硬件与墙钟上限、**严禁越界启动项** |
| **后续轮从 `iterate` 接手** | 读 `docs/research/research-rounds.json` 当前轮、`research-spec.md`、`research-plan.md` 最新修订及来源 `next-step-decision.md` | 上一轮已排除与待区分的解释、本轮新增或升档的获批任务、保留的基线对照条件与停止点 |
| **前置工程与复现记录** | `setup.json`、`reproduction.json`、`cleanup.json`（如有）及 `code-reading` 笔记 | 真实 Python/容器环境、已核权重与数据路径、参考基准实测分数、计划接入的函数入口 |

首轮开立时，将获批的 `spec`、`plan` 和初始 `claim-tree` 固定快照保存为 `docs/research/v1-<slug>/` 下的 `research-spec.md`、`research-plan.md` 和 `claims.json`，按 [研究轮次登记](../../dl-assistant/references/research-rounds.md) 更新 `research-rounds.json`，缺 `PROJECT_CONTEXT.md` 时按 [项目背景模板](../../dl-assistant/references/project-context-template.md) 补齐。

开工前用几句干净的话向用户简报：**① 本轮服务于哪个总假设、具体验哪条未知；② 目前获批能跑哪些任务（如 `P0` + 48h 生死探针）及预算上限；③ 哪些后续阶段明确不在本轮授权内。** 若批准范围模糊或发现方案落地必须改动核心对照，先列清原因与备选请用户确认（研究设计变更回 `idea-find` 或 `iterate`）。

---

## Step 2 核对方案落地与排查静默混杂

1. **从命令一路追到底层读数。** 按 [论点、代码与防翻车映射指引](claim-code-map-guide.md) 顺着真实 CLI 命令追参数解析、模型与数据加载、特征/损失计算、评测聚合与落盘代码，按 [映射模板](claim-code-map-template.md) 起草 `claim-code-map.md`。
2. **锁死对称比较条件。** 逐组写清“改了哪一个变量、锁死了哪些共享条件、排除了哪条替代解释”：
   - **固定检查点探针/读出**：确认各待测编码器的有效时间帧率/空间分辨率、下游读出头结构、独立学习率搜索预算与训练步数严格对称；严禁拿偏向某一方的预调解码器直接套另一方。
   - **受控机制训练/消融**：核对起始初始化、训练数据子集、总更新步数、参数量/FLOPs 量级与验证集选模规则完全一致。
   - **Reduced 缩减设置**：核对缩减后是否仍保留了会让旧方法暴露病灶的困难条件（如遮挡运动、噪声干扰、高错误率难样本），严禁缩成全员 99% 的玩具考场。
3. **缺项分流。** 缺环境或权重回 `code-project-setup`；缺参考基线实测结果先补同口径基准或回 `code-paper-reproduction`；发现关键混杂（如帧率差 2× 未设对称池化组，或首帧条件不对称泄漏）时，先在设计内补齐对称组并向用户说明，不带着混杂硬跑。

---

## Step 3 准备实现、跑通 Smoke Run 并交用户审阅

需要修改或新增代码时，核实 `main` 分支起点并保持最小侵入式实现。正式申请挂长任务前，**必须完成两道自检**：

1. **逐项过「深度学习五大静默翻车自检表」**（详见 [映射指引 §3](claim-code-map-guide.md#3-开跑前深度学习五大静默翻车自检表)）：核查基线适配对称性、零未来/目标信息泄漏、dev 选超参而 test 只测一次、新增分支梯度与激活非退化、有效掩码与分母非零。
2. **跑通 5–10 分钟最小端到端 Smoke Run**：用极小批次真实数据走完「加载 → 前向/训练几步 → 评测算指标 → `metrics.json` 落盘」全链路，避免训完几十小时倒在最后一行的保存或统计报错上。出现数值异常或梯度假死时，按 [训练与测量异常诊断](training-dynamics-debug.md) 定位首处偏离。

**向用户呈现开跑前审阅（直观简洁，不甩原始日志，不奉承）：**
- **3–8 行纯文本改动流向图**：标出在哪个 `文件:函数` 切入了什么逻辑、数据维度怎么走；
- **对照公平性与防泄漏核对表**：一眼看清各组唯一差异、锁死的对称条件及 Smoke Run 验过的结果；
- **判决规则与预算边界**：重申 `P0` 校准门槛、探针各读数对应的行动及预计卡时。

经用户确认关键 diff 与本批开跑范围后，进入 Step 4 正式登记启动。

---

## Step 4 登记并按阶段执行（严守 P0 与探针双闸门）

每次接收一批获批任务（如 `probe-batch-01`），在 `experiments/index.json` 登记批次与各实验条目：

1. **开跑前冻结设计与元记录（单点维护，不搞套娃）。**
   - 在 `experiments/exp-<slug>/design.json` 按 [实验设计模板](experiment-design-template.json) 冻结本实验对照、观测指标、预设判决规则与停止条件，并建好 `report.md` 前半部分（目的与计划，见 [单实验报告模板](exp-report-template.md)）。
   - 在 `experiments/exp-<slug>/meta.json` 按 [实验元记录模板](experiment-meta-template.json) 登记身份；每次启动尝试统一写入该 `meta.json` 的 `attempts[]` 数组（记录真实 `git_commit`、`code_dirty`、命令、环境、设备、日志与结果路径），`runs/<attempt-id>/` 目录只放真实运行产物（`run.log`、`EXIT_CODE`、`metrics.json`、`outputs/`），无需再重复手写子目录 `meta.json`。接入 W&B 时按 [W&B 共同记录](../../wandb/references/experiment-records.md) 绑定。
2. **长任务一律用 `tmux` 或集群调度器托管。** 预计超过 5 分钟的任务按 [长任务托管](../../dl-assistant/references/long-run-ops.md) 启动，确保断连不丢现场：

```bash
repo=/srv/research/causal-video-jepa
run_long=/srv/skills/dl-assistant/scripts/run-long.sh
exp_dir="$repo/docs/research/v1-causal-video-jepa/experiments/exp-probe-motion-readout"
run_dir="$exp_dir/runs/attempt-01"
session=idea-video-probe-01
cd "$repo" || exit 1
mkdir -p "$run_dir" || exit 1
printf -v run_command 'bash %q %q' "$exp_dir/scripts/run.sh" "$run_dir"
bash "$run_long" "$session" "$run_dir" "$run_command"
```

3. **严格执行「P0 校准闸门」与「生死探针硬止损闸门」：**
   - **闸门一（`P0` 强基线评测校准）**：包含 `P0` 校准任务时必须先跑 `P0`。若已知强基线（如逐帧编码器 `V-C` 或 HuBERT）读出异常低劣、帧长错位或耗时远超估算，**立即停在 `P0` 排查接口与预处理错误**，严禁在评测流程未校对准确前盲目开跑正式探针！
   - **闸门二（生死探针边界止损）**：正式生死探针跑完并拿到有效读数后，对照 `design.json` 预设判决表——无论读数是证实假设、指向捷径分支还是直接证伪前提，**一律如实回填 `report.md` 并停在获批边界进入 Step 5**，严禁因为结果不如预期就私自改损失权重、换数据集或消耗剩余预算调参修补，更严禁越界启动未获批的全量预训练。

运行中途报错崩溃时，保留原 `attempt-01` 的失败日志与退出码，排障修复后新建 `attempt-02`（填 `retry_of: "attempt-01"`，代码若有新提交更新 `git_commit`）。

---

## Step 5 核查执行、测量与证据（自动校验与默认独立审阅）

按顺序严格核查三件事：**① 运行是否真实完成；② 数据与测量是否干净无泄漏；③ 证据在所测条件下支持或反驳命题到什么边界。**

1. **先跑结构与产物一致性脚本：**

```bash
bash "$execution_skill_dir/scripts/check-exp-artifacts.sh" --all "$experiments_dir"
```

退出码须为 `0`（失败或未启动任务只要原因与日志齐全同样可通过结构检查，但科学状态按实情记录；报 `1` 则先补齐缺失记录或修复不一致字段）。

2. **默认唤醒独立只读审阅子 Agent（触及科学子论点必做）：**
   只要本批结果将用于更新 `claims.json` 中的科学子论点（`C1`、`C2` 等，纯工程 `P0` 除外），主会话**直接自主唤醒 1 个未参与本批代码编写的只读审阅子 Agent**（无需先停下请示用户），按 [独立证据核查契约](acceptance-contract.md) 对照 `research-plan.md`、真实 `git diff`、生效配置与原始 `metrics.json` 独立复核，输出 `executions/<批次-slug>/execution-result-review.md`。若审阅揪出帧率/条件泄漏或混淆变量（如两因素同时变动无法单独归因），主会话如实采纳并将对应子论点标为 `insufficient_evidence` 或 `limited`，绝不强行判 `supported`。

---

## Step 6 更新论点与结论，干净交接 `code-idea-iterate`

1. **串行更新 `claims.json` 子论点。** 对照原始读数与独立核查报告，更新本批检验子论点的 `evidence_assessment`（`supported` / `contradicted` / `plausible` / `insufficient_evidence`）、`evidence_assessment_source`、`evidence`、`evidence_quality` 和 `inference_limits`。总论点 `P1` 的去留与 `is_innovation` 留交 `code-idea-iterate` 与用户判断。
2. **生成本轮结论双文件。** 按 [结论与机读交接模板](execution-conclusion-template.md) 更新 `execution-conclusion.md` 和 `execution-conclusion.json`（校验 JSON 可解析且数值与 `metrics.json` 完全一致）。
3. **向用户简明汇报并交接。** 用 **3–5 句话核心结论 + 一张干净的组间关键读数对比表** 说明：本轮原想验什么、实测跑出了什么、哪条解释成立/被排除、花了多少卡时，以及交到 `code-idea-iterate` 后待拍板的核心分叉是什么。整轮收尾时按授权核对提交与轮次 tag。

---

## 连贯示例：v1-causal-video-jepa 的 48 小时双分支生死探针执行

承接 [idea-find 交接案例](../../idea-find/references/research-handoff.md)（虚构教学设定）：`HANDOFF.md` 授权在 2 张 96GB GPU、上限 48 小时内完成 `p0-interface-sanity` 及两项生死探针 `probe-motion-readout`（验 `C1`：管状掩码是否真抹掉了帧间运动）与 `probe-flow-vs-l2-decode`（验 `C2`：仅把 `V-B` 的确定性解码器换成条件流匹配能否救回遮挡运动），严禁越界启动新编码器预训练。

1. **Step 1–3 核落地与防翻车修正**：映射源码时对照 `specs/reviews/probe-fairness-check.md`，给逐帧强基线 `V-C` 补上“相邻 2 帧平均池化对齐帧率”对照臂（防帧率混杂），并锁死流解码与 L2 解码均不喂真实首帧像素（防首帧纹理泄漏）。10 分钟 Smoke Run 验通全链路落盘后经用户确认开跑。
2. **Step 4 双闸门执行**：
   - 先跑 3.2 小时 `exp-p0-interface-sanity`：强基线 `V-C`（原帧率与 2× 池化组）在遮挡运动子集上的点轨迹终点误差（EPE，越低越好）分别为 2.1 px 与 2.4 px，评测基线正常，放行主探针；
   - `exp-probe-motion-readout`（耗时 17 小时）：`V-A` 与去旁路 `V-B` 高层特征在同容量读出头下 EPE 高达 9.8 px 与 9.4 px，远劣于同帧率池化的 `V-C`（2.4 px）；
   - `exp-probe-flow-vs-l2-decode`（耗时 21 小时）：固定去旁路 `V-B` 高层特征，换同容量潜条件流匹配解码器后，静态背景清晰度改善，但第 8 帧后遮挡重现区的运动 FVD 仍高达 195（原 L2 解码为 310，带浅层旁路参考为 68），果冻化错位依然明显。两探针合计用时 41.2 小时，到获批边界即停，未私自调参抢救。
3. **Step 5–6 独立核查与交接**：产物脚本全绿，独立审阅子 Agent 复核确认帧率与首帧条件严格对称无泄漏，建议 `C1: supported`（证实 8 帧管状掩码确实在编码端抹除了帧间运动轨迹）、`C2: contradicted`（单靠换流匹配解码器救不回已丢失的运动相位）。主会话更新 `claims.json` 与 `execution-conclusion.{md,json}`，带着“编码端运动丢失已坐实，建议第二轮正式启动慢内容 + 因果帧间潜增量受控预训练”的干净证据交接 `code-idea-iterate`。
