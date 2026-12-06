# 恢复研究与执行上下文

本文件说明怎样在新会话或换机器后，仅凭磁盘上的真实产物找回当前研究轮次、获批任务、实际运行状态和下一步行动。先用只读操作核对现场，再在已批准范围内继续。

## 1. 定位研究轮次和获批任务

1. **确认项目根和实际代码。** 从用户指定的仓库、轮次或产物开始。换机器时分别记下当前副本和原运行所在的机器与工作目录，核对当前 Git commit 及未提交改动。研究代码默认沿 `main` 推进多个轮次，轮次身份按项目记录核对：

   ```bash
   hostname
   git rev-parse --show-toplevel
   git status --short --branch
   git log -1 --oneline
   git diff --stat
   git diff --cached --stat
   ```

2. **定位本次讨论的轮次。** 用户点名了轮次、执行批次或决定时，从对应记录开始；其余情况先读 `docs/research/research-rounds.json`，按 [轮次登记说明](research-rounds.md) 识别候选轮次，若索引尚未建立（如刚从本地同步过来首轮材料），用下面的只读命令扫描现场：

   ```bash
   rg --files docs/research docs/idea-find \
       -g 'HANDOFF.md' -g 'research-proposal.md' -g 'spec.json' \
       -g 'research-rounds.json' -g 'research-plan.md' \
       -g 'next-step-decision.md' -g 'execution-conclusion.json'
   ```

3. **核本次允许做什么。**
   - **首轮刚从 `idea-find` 接手**：优先打开 `docs/idea-find/<目录>/HANDOFF.md`，依次核对 `research-proposal.md`、`specs/` 三份草案及 `spec.json` 中的批准决定、硬件时间上限与**严禁越界启动项**。
   - **已开立的研究轮次**：打开本轮 `research-spec.md`、`research-plan.md` 和来源决定（索引的 `approval_ref` 或同轮新增修订对应的 `decisions/<决定-slug>/next-step-decision.md`），逐项核实方案修订、任务 slug、对称比较条件、预算和停止点。
4. **对照执行、证据和决定。** 用下表读取续做所需的最少材料：

| 要确认什么 | 先读哪些记录 |
| --- | --- |
| 本轮问题、预测和当前证据 | `research-spec.md`、`claims.json`、`execution-conclusion.md` 和 `execution-conclusion.json` |
| 哪些批次已交回，哪些运行仍在继续 | `experiments/index.json` 的批次与实验条目，以及各实验 `experiments/exp-<slug>/meta.json` 中的 `attempts[]` 尝试记录与 `report.md` |
| 哪一份结果做过独立核查 | 台账或结论引用的 `executions/<批次-slug>/execution-result-review.md`，核其覆盖的实验、尝试和子论点 |
| 最近相关的决定允许继续到哪里 | 本轮 `decisions/<决定-slug>/next-step-decision.md`（及可选的 `autopsy.md`）或上一轮决定，核实际获批修订与停止点 |
| 真实实现、环境和基线 | 从 `claim-code-map.md`、实际命令和已跑尝试核入口、配置、代码、数据和权重；再按需从 `docs/research/PROJECT_CONTEXT.md` 找前置准备资料 |

| 发现什么现场情况 | 怎样判断下一步 |
| --- | --- |
| 正在续做 `v2`，但看到未整理的 `v1` 日志 | 对照 `index.json` 与实验 `meta.json` 确认日志绑定的轮次与 commit；`v1` 读数归档回 `v1`，`v2` 只执行自身已获批任务 |
| 同轮 `plan` 有多次修订，或当前只批了 `P0` / 归因微实验 | 严格按最新有效决定覆盖的任务 slug 执行，到达停止点即汇报，未获批的主训练任务保持 `not_started` |
| 换机器后当前代码副本与原运行 commit 不同 | 分别记录机器、目录、commit、配置与环境差异；复用前序结果前先核差异是否影响可比性 |
| 报告、论点记录与原始 `metrics.json` 数字不一致 | 以原始运行日志与 `metrics.json` 为准复算核实，只保留有真实数据支撑的判断 |

## 2. 在实际运行机器核查长任务

从当前实验 `experiments/exp-<slug>/meta.json` 的 `attempts[]` 中取出 `session`（或集群作业 ID）、`log_path` 和 `exit_code_path`，先查原任务状态再决定继续监测、恢复或重试：

```bash
session=idea-video-probe-01
run_dir=/srv/research/causal-video-jepa/docs/research/v1-causal-video-jepa/experiments/exp-probe-motion-readout/runs/attempt-01
log_path="$run_dir/$session.log"
exit_code_path="$run_dir/$session.EXIT_CODE"

if tmux has-session -t "=$session" 2>/dev/null; then
    printf '%s\n' "找到原后台会话，任务仍在运行"
else
    printf '%s\n' "未查到原会话，继续核对日志末尾与退出码文件"
fi
test ! -f "$log_path" || tail -n 30 "$log_path"
test ! -f "$exit_code_path" || cat "$exit_code_path"
```

集群作业按原作业 ID 查询调度器状态与输出，详见 [长任务托管与恢复](long-run-ops.md)。

| 当前发现 | 处理规则 |
| --- | --- |
| 原会话或作业仍在运行 | 核对进程工作目录与日志最后更新时间，正常推进则继续监测 |
| 会话已消失且无退出码文件 | 检查节点进程、系统 OOM/超时记录、磁盘余量与最后日志；确认停止后在获批范围内新建 `attempt-02`（标注 `retry_of` 或 `resume_from`） |
| 退出码为 `0` | 核对 `required_artifacts`（如 `metrics.json`）存在且非空可解析，再回填为 `completed` 并进入测量有效性核查 |
| 退出码非 `0` 失败 | 如实保留原失败尝试与日志，排障修复后新建尝试重跑，严禁覆盖原失败记录 |

## 3. 恢复后向用户简报四项内容

| 汇报项 | 说明重点 |
| --- | --- |
| **当前问题与轮次** | 当前处于哪一轮、正在验证哪个核心前提或机制改进 |
| **已核实的进展与读数** | 哪些任务已完成、仍在跑或受阻，关键实测对比数字与测量有效性状态 |
| **绑定代码与配置** | 实际运行的 `git commit`、关联 diff 及基线参照 |
| **当前获批的下一步与停止点** | 接下来继续哪项已获批操作、做到哪个边界停下汇报、还有什么待确认 |

简报示例（恢复 `v1-causal-video-jepa` 现场）：

> **当前问题与轮次**　处于 `v1-causal-video-jepa`，正在用 48 小时双分支生死探针区分去旁路视频生成退化是源于管状掩码丢失帧间轨迹（`C1`），还是仅源于确定性 L2 解码模糊（`C2`）。
>
> **已核实的进展与读数**　`p0-interface-sanity`（`vc_pool2` 轨迹误差 `2.4 px`）与 `probe-motion-readout`（`V-A` `9.8 px`、去旁路 `V-B` `9.4 px`）均已完成落盘；`probe-flow-vs-l2-decode` 会话仍在卡 1 正常训练第 16k/20k 步。
>
> **绑定代码与配置**　全部运行绑定提交 `9f03e1b`（干净工作区），配置与防泄漏检查记录见 `claim-code-map.md`。
>
> **当前获批的下一步与停止点**　等卡 1 的 `probe-flow-vs-l2-decode` 完成评测后立即停在 `approve-48h-killer-probe` 边界，运行产物校验与独立证据核查后交 `code-idea-iterate`。

## 4. 查阅和更新项目背景

长期研究问题、采用的基线仓库与前置资料指针保存在 `docs/research/PROJECT_CONTEXT.md`（见 [项目背景模板](project-context-template.md)）。首次准备仓库时由 `code-idea-prepare` 创建，跳过整理时由 `code-idea-execution` 开立首轮时补建，仅在长期问题、主线方向或基础仓库变更时更新。
