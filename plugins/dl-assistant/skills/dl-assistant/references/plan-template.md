# 本轮取证方案（plan）· v<N>-<slug>

**本轮取证方案（plan）** 回答「这轮要弄清什么、怎样取得证据、不同结果怎么解释」。

首轮由 `idea-find` 起草（优先安排最快检验最薄弱前提的生死探针），后续由 `code-idea-iterate` 起草（含低成本归因定位微实验或结构升级训练），`code-idea-execution` 按获批版本实施。用下方结构写 `docs/research/<轮次>/research-plan.md`。

## 1. 本轮目标与批准范围

- **来源与版本**　[对应的研究说明、`plan` 修订标识、命题快照和批准决定记录。]
- **关键未知**　[对应 Q/H/C 编号或待核归因前提。写已有认识、竞争解释及本轮要减少的未知。]
- **批准范围**　[用户实际批准的版本、任务 slug、硬件与时间上限及汇报停点；尚未确认的后续阶段任务分开列。]
- **成本依据**　[用已有运行、Smoke Run 实测吞吐或 `P0` 校准结果估算，区分估算值与硬上限。]

## 2. 任务总览

| 任务 slug 与标题 | 类型 | 对应问题、命题或前提 | 要取得的证据 | 依赖 | 投入与停止点 | 批准状态 |
| --- | --- | --- | --- | --- | --- | --- |
| `[p0-interface-sanity · 核对齐与强基线校准]` | `[准备／探针／归因定位／确认／消融]` | `[编号或前提]` | `[必需读数与落盘记录]` | `[前置任务或资产]` | `[设备、上限及停止条件]` | `[已批准／待确认]` |

一个任务可包含多组对称比较。任务用本轮内唯一、语义清晰的英文 slug 并配一句中文标题，批准决定引用任务 slug 与方案修订号。

## 3. 逐项取证设计

### [任务 slug]

[任务名称。按任务逐节复制填写。]

- **目的与类型**　[工程校准写验收前提；生死探针或归因定位写要区分的候选原因；确认性对照写预先锁定的假设预测。]
- **对称比较与防泄漏办法**　[各组唯一改变的变量、严格锁死的共享条件（如适配头容量、独立学习率网格、帧率对齐、零未来帧或目标泄漏、`dev` 选超参而 `test` 单次评测），以及每组能排除哪条解释。]
- **数据、测量与重复**　[数据与权重版本、子集切分、测量单位及统计方式、独立重复次数与随机种子规则。]
- **判据与结果解释**　[预先写清支持、证伪止损、指向捷径分支或测量失效分别对应什么观测及下一步行动。]
- **操作与实现**　[输入输出、模块与函数入口、关键改动位置；代码未绑定时写待核模块，读过真实源码后绑定命令。]
- **前置条件、成本与授权**　[启动闸门（如 `P0` 通过才放行）、卡时上限与硬停止点；严禁私自超范围调参或扩训。]
- **所需产物**　[声明 `design.json`、生效配置、启动脚本、`run.log`、`EXIT_CODE`、`metrics.json` 等必存产物。]

### 使用 reduced 设置时

引用 [已核查的 reduced 配置和证据](../../code-paper-reproduction/references/reduced-setting.md)。说明相对完整目标规模缩减了什么，并确认**仍保留了会暴露原方法病灶的关键困难条件**（如遮挡运动、强噪干扰，严禁缩成全员高分的简单子集），写明何种观察触发升档及所需批准。

## 4. 执行顺序与交接

- **依赖与闸门**　[列明先做 `P0` 校准、通过后并行或串行的正式任务及汇报节点。]
- **完成与停止**　[到达获批任务终点、命中生死探针止损判据或达到预算上限即停跑汇报。]
- **交接材料**　[引用 `experiments/index.json`、各实验 `meta.json` 与 `report.md`、批次 `executions/<批次-slug>/execution-result-review.md`，按 [执行结论模板](../../code-idea-execution/references/execution-conclusion-template.md) 交付 `execution-conclusion.md` 和 `execution-conclusion.json`。]

## 5. 修订记录

| 日期 | 原版本 → 新版本 | 改动与原因 | 影响的任务、比较或预算 | 实际批准或待确认 |
| --- | --- | --- | --- | --- |
| `[日期]` | `[标识]` | `[改了什么及依据]` | `[影响范围]` | `[决定 ID]` |

同轮追加任务（如追加低成本归因定位实验）时，保留原批准稿快照，新增修订并绑定新的决定 ID。

---

## 完整填写示例：`v1-causal-video-jepa` 的 P0 校准与双分支生死探针

承接 [执行手册中的虚构案例](../../code-idea-execution/references/workflow.md#连贯示例v1-causal-video-jepa-的-48-小时双分支生死探针执行)，展示首轮开跑前的获批 `rev-1` 方案：

```markdown
# 本轮取证方案（plan）· v1-causal-video-jepa

## 1. 本轮目标与批准范围

- **来源与版本**　`research-spec.md` v1（`Q1 / P1`），`claims.json`（`C1 / C2`），承接 `docs/idea-find/2026-12-06-video-shared-latent/spec.json` 的 `approve-48h-killer-probe`。轮次为 `v1-causal-video-jepa`，方案修订为 `rev-1`。
- **关键未知**　在投入几百卡时重训双尺度新编码器前，先分清去旁路 `V-B` 视频生成运动退化究竟源于 8 帧管状掩码丢失帧间位移（`C1`），还是仅源于确定性 L2 解码头平均模糊（`C2`）。
- **批准范围**　批准在 2×96GB GPU、墙钟上限 48 小时（共 96 GPU 小时）内完成 `p0-interface-sanity`、`probe-motion-readout` 与 `probe-flow-vs-l2-decode`；`causal-delta-pretrain` 保持待确认，严禁越界启动。
- **成本依据**　按单卡 64 样本 × 50 步 Smoke Run（耗时 6 分钟、显存 34GB）线性外推，`P0` 约需 3.5h，两项主探针双卡并行约需 21h 墙钟（合计约 42 GPUh），留有充足余量。

## 2. 任务总览

| 任务 slug 与标题 | 类型 | 对应问题、命题或前提 | 要取得的证据 | 依赖 | 投入与停止点 | 批准状态 |
| --- | --- | --- | --- | --- | --- | --- |
| `p0-interface-sanity` · 核帧对齐与强基线校准 | 准备 | `Q1` 评测有效性前提 | `V-C` 原生与 2× 池化组轨迹 EPE 及各模型输出帧长校验 | 官方 fp32 权重与验证子集 | 单卡上限 4h；强基线异常即停跑排障 | `approve-48h-killer-probe` 已批准 |
| `probe-motion-readout` · 对称轨迹读出生死探针 | 探针 | `C1` | `vc_pool2`、`V-A`、去旁路 `V-B` 在 `test_occ_split` 的 EPE | `P0` 校准通过 | 单卡上限 20h；跑完单次测试集即停 | `approve-48h-killer-probe` 已批准 |
| `probe-flow-vs-l2-decode` · 条件流匹配 vs L2 解码探针 | 探针 | `C2` | 去旁路 `V-B` 特征下两种解码头的第 8 帧后 `occ_fvd` | `P0` 校准通过 | 单卡上限 24h；跑完单次测试集即停 | `approve-48h-killer-probe` 已批准 |
| `causal-delta-pretrain` · 慢内容与单步因果增量预训练 | 确认 | `P1` | 同数据同算力预训练后的理解与无旁路生成双侧指标 | 首轮探针确认编码端丢运动且预算获批 | 待探针交回后审定 | 待确认 |

## 3. 逐项取证设计

### probe-motion-readout

- **目的与类型**　确认性生死探针，检验 8 帧管状掩码高层特征是否真在遮挡与快速运动区丢失帧间位移（`C1`）。
- **对称比较与防泄漏办法**　冻结 `V-A`、去旁路 `V-B` 及 2× 时间池化对齐的逐帧强基线 `vc_pool2`（严格同为每 2 帧 1 步特征，排除时间降采样混杂）；各组独立初始化并训练同结构 4.2M 读出头，在 `val_split` 独立搜索 `{1e-4, 3e-4, 1e-3}` 最优学习率，锁定后对 `test_occ_split` 只评测一次。
- **数据、测量与重复**　500 段独立遮挡运动测试片段，16 帧 224×224，记录整体及遮挡重现后第 1–4 帧的点轨迹终点误差 EPE（单位 px，越低越好）。
- **判据与结果解释**　若 `V-A` 与去旁路 `V-B` 的 EPE 显著高于 `vc_pool2`（差距 > 2×），支持 `C1`；若与 `vc_pool2` 接近，则证伪“编码端丢运动”前提，立即止损不启动预训练改造。
- **操作与实现**　入口为 `encoders/wrapper.py:extract_frozen_z` 与 `probes/track_head.py`，绑定提交 `9f03e1b`。
- **前置条件、成本与授权**　须在 `p0-interface-sanity` 确认 `vc_pool2` EPE < 3.0 px 后启动，单卡上限 20h。
- **所需产物**　`design.json`、`meta.json`、`report.md`、`configs/probe-motion.yaml`、`runs/attempt-01/{run.log, EXIT_CODE, metrics.json, outputs/trajectory_summary.json}`。

## 4. 执行顺序与交接

- **依赖与闸门**　先单卡跑 `p0-interface-sanity`；通过后双卡并行跑 `probe-motion-readout` 与 `probe-flow-vs-l2-decode`。
- **完成与停止**　两项探针拿到 `test_occ_split` 读数即停在获批边界，不擅自调参或启动 `causal-delta-pretrain`。
- **交接材料**　跑通 `check-exp-artifacts.sh` 并完成 `executions/probe-batch-01/execution-result-review.md` 独立核查，交付 `execution-conclusion.{md,json}`。

## 5. 修订记录

| 日期 | 原版本 → 新版本 | 改动与原因 | 影响的任务、比较或预算 | 实际批准或待确认 |
| --- | --- | --- | --- | --- |
| 2026-12-06 | 初稿 → `rev-1` | 采纳公平性核查补入 `vc_pool2` 同帧率组并移除流解码首帧像素泄漏 | 锁定 `P0` 与两项 48h 探针 | `approve-48h-killer-probe` |
```

---

## 同轮补证示例：追加 1.5 小时逐层归因定位微实验（`verify-layerwise-motion`）

仍在 `v1-causal-video-jepa` 时，双分支探针已完成（`V-A` 末层第 12 层 EPE 高达 `9.8 px`，流解码 `occ_fvd` 仍为 `195`）。在进入 `code-idea-iterate` 阶段二时，归因验证门禁指出：仅凭第 12 层读数尚不能排除“第 0 层 3D 卷积下采样进门时就已拍扁快速位移”这一竞争原因。用户遂批准**留在 `v1` 追加一项 1.5 小时归因定位微实验**：

- **原获批方案**　`rev-1` 保持历史快照与 `probe-batch-01` 运行记录不动。
- **新批准**　`decisions/verify-layerwise-loss/next-step-decision.md` 确认 `rev-2` 新增 `verify-layerwise-motion`，单卡上限 2 小时，只补测现成 `V-A` 第 0、4、8、12 层与 EMA 教师特征的同口径轨迹误差，查实后再拍板 `v2` 预训练预算。

| 任务 slug 与标题 | 类型 | 对应前提 | 要取得的证据 | 依赖 | 投入与停止点 | 批准状态 |
| --- | --- | --- | --- | --- | --- | --- |
| `verify-layerwise-motion` · 逐层定位运动信息丢失位置 | 归因定位 | `Q1 / C1` 的五段链路环节 ② 排查 | 冻结 `V-A` 第 0/4/8/12 层及 EMA 教师在 `test_occ_split` 的 EPE 曲线 | 复用 `v1` 已验通的 `track_head.py` 与测试集 | 单卡上限 2h；拿到各层读数即停 | `approve-layerwise-check` 已批准 |

修订记录追加 `rev-1 → rev-2，新增逐层归因定位微任务以排除前端 3D 卷积下采样嫌疑，v2 预训练仍待审`，执行端作为新批次 `layerwise-check-02` 运行并更新 `v1` 的台账与结论。
