# 论点、代码与防翻车映射模板

本模板用于在 [运行手册 Step 2–3](workflow.md#step-2-核对方案落地与排查静默混杂) 编写本轮目录下的 `claim-code-map.md`，将获批任务、真实源码位置、五大静默翻车自检结果与 Smoke Run 证据压缩成一份清晰的开跑前审阅文档（排查细则见 [映射指引](claim-code-map-guide.md)）。

---

## 可复制模板

````markdown
# {研究轮次} · 论点、代码与防翻车映射

- **研究依据与批准** | {引用 research-spec.md、research-plan.md、claims.json 版本及 HANDOFF.md / spec.json 批准决定 ID}
- **代码仓库与版本** | {真实仓库路径、分支、基准 commit、本次改动 commit 或 diff 文件路径}
- **本批审阅范围** | {拟开跑任务列表、预计卡时上限与停止边界}

## 1. 数据与改动流向图

```text
{用 3–8 行纯文本流向图标出：输入数据 → 共享/分支模块（注明文件:函数）→ 对照开关 → 评测指标与 metrics.json 落盘点}
```

## 2. 逐任务与子论点映射

| 任务 / 命题 ID | 唯一改变的变量 | 锁死的对称共享条件 | 关键源码位置与生效验证 | 产出读数与判决边界 |
| --- | --- | --- | --- | --- |
| `{P0 / C1 / C2}` | {各组切换什么} | {数据、帧率、头容量、独立调参网格} | `{file.py:func}`，Smoke Run 已核分支生效 | `{metrics.json 字段}`，何种读数支持/反驳/停跑 |

## 3. 五大静默翻车自检与 Smoke Run 记录

| 自检项 | 核查结果与源码/试跑依据 |
| --- | --- |
| **1. 基线与帧率/容量对称性** | {各组头参数量、学习率网格、帧率对齐方式} |
| **2. 零未来/目标信息泄漏** | {因果掩码、padding、参考条件隔离的验证结果} |
| **3. dev/test 严格隔离** | {超参与层选择只看 dev，test 只评一次的代码确认} |
| **4. 梯度活性与非退化检查** | {Smoke Run 打印的 grad_norm、特征方差与非零掩码分母} |
| **5. 端到端落盘 Smoke Run** | {试跑命令、耗时、单卡显存峰值及已生成的试跑 metrics.json 核验} |

## 4. 开跑顺序、预算与用户审阅记录

- **执行顺序与硬闸门** | {先跑 P0 校准，通过后再启动哪些任务；何时触发硬停止}
- **用户审阅确认** | {审阅对应的 commit/diff、用户实际回复与获准启动范围}
````

---

## 完整填写示例 · `v1-causal-video-jepa` 双分支生死探针

```markdown
# v1-causal-video-jepa · 论点、代码与防翻车映射

- **研究依据与批准** | `research-spec.md` v1（`Q1/P1`）、`research-plan.md` v1、`claims.json`（`C1/C2`），承接 `docs/idea-find/2026-12-06-video-shared-latent/HANDOFF.md` 的决定 `approve-48h-killer-probe`。
- **代码仓库与版本** | `/srv/research/causal-video-jepa`（`main`），复现基线起点 `4a91c20`，本次探针接入提交 `9f03e1b`（改动见 `git diff 4a91c20..9f03e1b`）。
- **本批审阅范围** | `p0-interface-sanity`（上限 4h）→ `probe-motion-readout`（20h）+ `probe-flow-vs-l2-decode`（24h），总上限 2×96GB GPU 共 48 小时。

## 1. 数据与改动流向图

```text
验证集视频片段 x_{1:16} ──► encoders/wrapper.py:extract_frozen_z() [冻结 V-A / 去旁路 V-B / 原生与 2×池化 V-C]
                                   │
         ┌─────────────────────────┴──────────────────────────┐
         ▼ (C1: probe-motion-readout)                         ▼ (C2: probe-flow-vs-l2-decode，仅喂去旁路 V-B 的 z)
probes/track_head.py:MotionReadoutHead              decoders/head_compare.py:[L2DetHead vs ConditionalFlowHead]
         ▼                                                    ▼
eval/metrics_track.py ──► runs/*/metrics.json (EPE)  eval/metrics_fvd.py ──► runs/*/metrics.json (occ_fvd, flicker)
```

## 2. 逐任务与子论点映射

| 任务 / 命题 ID | 唯一改变的变量 | 锁死的对称共享条件 | 关键源码位置与生效验证 | 产出读数与判决边界 |
| --- | --- | --- | --- | --- |
| `p0-interface-sanity` | 核四组编码器包装接口（含 `V-C` 2× 时间池化组） | 同一批 128 段含遮挡运动片段、16 帧 224×224 | `encoders/wrapper.py:42-108`，断言输出帧长与时间戳严格对齐 | 强基线 `V-C` 轨迹 EPE 须落在正常参考范围（< 3.0 px）才放行后续探针 |
| `C1 · probe-motion-readout` | 待测冻结高层特征来源（`V-A` vs 去旁路 `V-B` vs 2×池化 `V-C`） | 相同 2 层时空交叉注意力读出头（4.2M 参数）、各自独立搜 3 档学习率、同训 20k 步 | `probes/track_head.py:19-86`，已确认基础编码器 `requires_grad=False` | 独立测试集遮挡重现区 `epe_px`；若 `V-A/V-B` 显著劣于同帧率 `V-C` 则支持 `C1` |
| `C2 · probe-flow-vs-l2-decode` | 解码头目标与结构（确定性 L2 头 vs 16 步潜条件流匹配头） | 固定同一份去旁路 `V-B` 高层特征缓存、解码器参数量对齐（18.5M vs 18.7M）、均不喂首帧真实像素 | `decoders/head_compare.py:31-140`，`use_ shallow_skip=False` 硬编码断言关闭 | 第 8 帧后遮挡重现区 `occ_fvd` 与边缘闪烁率；能否逼近带旁路参考值（68）决定 `C2` |

## 3. 五大静默翻车自检与 Smoke Run 记录

| 自检项 | 核查结果与源码/试跑依据 |
| --- | --- |
| **1. 基线与帧率/容量对称性** | 采纳 `probe-fairness-check.md` 的 `R1`：因 `V-A/V-B` 时间步降采样 2×，已在 `wrapper.py:88` 为逐帧 `V-C` 新增相邻 2 帧平均池化臂 `vc_pool2`，消除帧率混叠；两个解码头参数量差距 < 1.1%。 |
| **2. 零未来/目标信息泄漏** | 采纳 `R2`：在 `head_compare.py:54` 彻底移除首帧真实像素输入，并在 `wrapper.py:67` 断言关闭 `V-B` 的 `local_residual_r` 分支（将浅层特征置零后输出逐位完全一致，证实零旁路泄漏）。 |
| **3. dev/test 严格隔离** | `eval/runner.py:73` 仅在 `val_split` 上从 `{1e-4, 3e-4, 1e-3}` 选最优学习率 checkpoint，锁定后对 `test_occ_split` 只做单次前向落盘。 |
| **4. 梯度活性与非退化检查** | Smoke Run 跑 50 步：读出头与流匹配头首步/第 50 步 `grad_norm` 分别为 `1.42 -> 0.38` 与 `2.15 -> 0.61`，冻结编码器权重校验和前后零变化，遮挡掩码归约加了 `clamp_min(1.0)` 防 `0/0`。 |
| **5. 端到端落盘 Smoke Run** | 在单卡跑通 64 样本 × 50 步全流程（耗时 6 分钟，峰值显存 34GB），成功生成可解析的 `metrics.json` 与轨迹可视化文件。 |

## 4. 开跑顺序、预算与用户审阅记录

- **执行顺序与硬闸门** | 先用单卡跑 `p0-interface-sanity`（约 3.5h）；确认 `V-C` 评测校准正常后，双卡并行启动 `probe-motion-readout`（卡 0，约 18h）与 `probe-flow-vs-l2-decode`（卡 1，约 21h），跑完即停交 `iterate`。
- **用户审阅确认** | 已向用户展示 `4a91c20..9f03e1b` 关键 diff 与上述防泄漏核验，获准按 `9f03e1b` 正式启动 `probe-batch-01`。
```
