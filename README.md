# Hi, I'm Eason 👋

人工智能专业在读，目前主要在做 **LLM Agent 系统工程** 与 **AI Infra（运行时调度、评测与可靠性）** 方向的实践。

做这一系列项目的想法很直接。我想把 Agent 跑起来之后踩到的坑逐个拆开，用离线基准和本机 7B 实测看清楚它们的边界。前几个项目里，我花了不少时间处理长任务中断、研究漏查、代码回归和问数越权。最近在做工具输出压缩的评测，起点是个很小的例子，**折叠几十行重复日志省下了不少 token，也刚好删掉了定位故障需要的那一行。**

<p>
  <img src="https://img.shields.io/badge/Focus-LLM_Agent_%26_AI_Infra-0f172a?style=flat-square" alt="Focus" />
  <img src="https://img.shields.io/badge/Backend-Python_%7C_FastAPI_%7C_SQLite_WAL-1e3a5f?style=flat-square" alt="Backend" />
  <img src="https://img.shields.io/badge/Agent-LangGraph_%7C_FastMCP_%7C_Hybrid_RAG-0f766e?style=flat-square" alt="Agent" />
  <img src="https://img.shields.io/badge/Frontend-React_%7C_TypeScript_%7C_Playwright-1d4ed8?style=flat-square" alt="Frontend" />
</p>

---

## 🧩 整体架构视角

五个项目里，三个应用可以各自运行。`AgentKernel-OS` 里有把[多路研究工作流][ak-research]和[只读 SQL 归因管道][ak-sql]挂到持久化内核上的例子。`CutWitness` 单独做评测，给它两份日志和一条压缩命令就能跑，不需要接入这套运行时。

```mermaid
flowchart TB
    subgraph Apps ["上层垂类 Agent 应用"]
        direction LR
        R["DeepResearch-Studio<br/>多路研究 · 混合检索 · 引文核查"]
        C["RepoPilot-Agent<br/>AST 定位 · 补丁验证 · 回归回滚"]
        D["DataOps-GuardAgent<br/>多轮问数 · 口径 RAG · 安全护栏"]
    end

    I["RunSpec / Step · 统一工具与模型适配层"]
    K["AgentKernel-OS（底层运行时）<br/>DAG 调度 · Event Sourcing 断点续传 · L1/L2/L3 虚拟内存 · Time-Travel 分叉"]

    R -.-> I
    C -.-> I
    D -.-> I
    I --> K

    subgraph Eval ["评测与上下文压缩质量验证"]
        direction TB
        L["两份工具输出 + 同一个问题"]
        W["CutWitness<br/>碰撞判定 · 同步删行 · 7B 补读对照"]
        P["最小反例 · pytest / JUnit · 逐题账本"]
        L --> W --> P
    end

    classDef app fill:#f8fafc,stroke:#64748b,color:#0f172a
    classDef mid fill:#ecfdf5,stroke:#0f766e,color:#115e59
    classDef core fill:#0f172a,stroke:#334155,color:#f8fafc
    class R,C,D app
    class I mid
    class K core
    class W mid
    class L,P app
```

---

## 🚀 核心项目一览

> 所有项目均无需 GPU 或付费 API Key 即可体验：**在线 Pages** 和**断网单文件包**直接回放真实运行记录；本机启动后可自定义输入或接入兼容 OpenAI 协议的模型服务。离线基准与本机 **Qwen2.5-Coder 7B Instruct** 实测均分开计分，失败与回滚记录原样保留。

### 1. [AgentKernel-OS][ak] — 长程多智能体持久化运行时（AI Infra）
> **[在线控制台][ak-demo]** · **[真实 7B 实证页][ak-replay]** · **[时间旅行分叉][ak-fork]** · **[断网单文件 HTML][ak-offline]** · [压测与调优报告][ak-bench]

把操作系统和持久化工作流的思路搬进 Agent 运行时：用 SQLite WAL 分开提交工具回执、模型回执和步骤状态，崩溃重启时跳过已完成的外部调用；用三级虚拟内存管理超长上下文；用有界让槽与同键合流（Singleflight）解决高延迟下的队头阻塞。

- **离线 100 任务混沌压测**：完成率 `100/100`，崩溃恢复后重复成功调用为 **`0`**（标准重试组为 `264` 次模型 / `181` 次工具）；高延迟下放开让槽与合流后，6 对独立复测成功任务 P95 中位数下降 **`48.50%`**（并发度提高同时带来 `+14.32%` 模拟费用，报告内有完整权衡拆解）。
- **本机 7B 实弹强杀续传**：6 步支付网关任务在中途用真实 `TerminateProcess` 强杀 Worker，重启后前三步 **`0` 次重发**，比从头重跑少等 **`40.87 s`**；2 槽高并发下 8 个同键请求合并为 1 次推理，2 个独立任务完成时间从占槽时的 `77.4s+` 降到让槽后的 **`6.57 s / 14.72 s`**（[实测报告][ak-real]）。

---

### 2. [DeepResearch-Studio][dr] — 手写状态机多智能体研究与证据核查
> **[在线工作台][dr-demo]** · **[二跳补查消融][dr-hop]** · **[断网单文件 ZIP][dr-offline]** · [二跳消融报告][dr-bench] · [本机 7B 报告][dr-real]

纯 Python 手写显式状态机，不依赖黑盒框架，负责把复杂问题拆成无环子任务并发检索，经由 Critic 逐条核对主语、年份、单位与来源冲突，缺证据时触发定向补查，最终产出每条角标都能回溯到原文段落的研究报告。

- **二跳补查消融**：针对“首轮查不到、必须先拿到中间实体再定向二跳”的 12 道隐匿线索题，关闭补查 `0/12`、等次数重搜原题 `0/12`，沿线索定向补查达到 **`12/12`**。
- **本机 7B 实测（563 次真实请求）**：同一 12 题上，模型闭卷仅 `2/12`，接入初版 Harness 为 `4/12`；定位到 7B 改写补查词偏题的根因后，改为宿主直接下发已锁定的补查关键词，通过率提升至 **`11/12`**。

---

### 3. [RepoPilot-Agent][rp] — LangGraph + FastMCP 代码诊断与回归回滚修复
> **[修复工作台][rp-demo]** · **[回归案例 051][rp-051]** · **[断网单文件 HTML][rp-offline]** · [v3 盲测报告][rp-bench] · [四协议 7B 实测][rp-real]

给一个 Python 仓库和故障描述，通过 AST 调用图、BM25 与失败行覆盖定位代码，生成最小 Unified Diff 在临时副本中跑 `pytest` 验证；一旦发现原有测试被改红立刻自动回滚，支持逐轮人工审批，并用 FastMCP 暴露 6 个标准 MCP 工具（同时支持 `stdio` 与 `Streamable HTTP`）。

- **反过拟合的冻结盲测**：40 题开发集经三版迭代修通数从 `11/40 → 26/40 → 40/40`；先冻结求解器再独立封存 30 道新盲测题，v3 通过 **`3/30`**（明确记录规则引擎的跨业务迁移上限）。
- **本机 7B 四种输出协议对比（360 次推理）**：从直接输出 Diff、单函数重写、结构化函数体到 v4 行级编辑，能应用且通过编译的补丁数依次为 **`3 → 1 → 26 → 34 / 90`**；在 30 道盲测上仍为 `0/30`（多数停在引发旧测试回归被拦下），在 QuixBugs 公开子集上结构化函数体修通 **`10/22`**、v4 修通 **`4/22`**。

---

### 4. [DataOps-GuardAgent][do] — 企业级多轮问数、口径 RAG 与 SQL 安全护栏
> **[经营归因工作台][do-demo]** · **[7B 攻防实测][do-replay]** · **[断网单文件 ZIP][do-offline]** · [离线与红队报告][do-bench] · [本机 7B 报告][do-real]

基于内置的 8 表 `75,306` 行电商仿真数仓与 `47` 份业务口径文档，用中文连续追问经营异常（如“华东 Q4 实付涨了 22.44%，为什么净 GMV 反降 16.58%”），全链路透明展示指标定义、多轮改写槽位、只读 SQL 与对账明细；通过 SQL 语法树校验与 SQLite 只读授权器物理拦截越权查询。

- **离线业务、记忆与安全基准**：常规业务题 `30/30`；人工确认 5 个团队黑话后，更换地区/时间维度的留出题从冷启动 `30/35` 升至 **`35/35`**；多轮追问覆盖 `10` 组 `49` 轮回归；红队越权与注入拦截 **`15/15`**。
- **本机 7B 实测（25 对问题）**：15 道非安全题严格结果集匹配（EX）从仅给表结构的 `0/15` 提升至增强组 **`5/15`**；10 道红队攻击 **`10/10`** 被生产链路阻断，数据库下发 `0` 次。

---

### 5. [CutWitness][cw] — Agent 工具输出压缩评测与回归测试
> **[反例显微镜][cw-demo]** · **[真实工具 7B 对照][cw-real]** · **[宿主补读账本][cw-recovery]** · **[断网单文件 HTML][cw-offline]** · [实测报告][cw-bench]

两台 worker 一共报了 40 次错，只有一次来自 1002。把重复日志折成一条加计数，次数还对，但已经看不出 1002 出过错了。我把这个例子做成了可以逐步删行的测试，41 行最后只剩 3 行。现在也能用 `check-pair` 检查自己的两份日志，导出 pytest 和 JUnit。

- **压缩回归**　[v1 冻结提交 `165826c`][cw-v1] 固定了过滤器和题库。120 对答案相反的合成题里，日志分组参考实现有 70 对压完逐字节相同，首尾截断有 20 对。模型在 400 次首答里一次都没主动要求补读。
- **本机 7B**　[v2 冻结提交 `0d65ba7`][cw-v2] 之后又跑了 476 次请求。24 对真实工具输出里，全文答对 12 对，首尾截断答对 3 对。另一个实验让宿主看到省略标记就补送一小段原文。按题目和压缩策略合计，60 组里救回 14 组，也把 5 组改错了。全对率从 35% 升到 50%，差值的 95% 置信区间为 −3.3 到 +33.3 个百分点，我还没法断言默认补读总能带来收益。

---

## 🔍 推荐直接点开的几个有意思的现场

如果时间不多，按你最关心的方向挑一条点开，1~2 分钟就能看到核心细节：

- **偏 AI Infra / 分布式运行时**：看 [AgentKernel 真实 7B 强杀续传][ak-replay] 对比重启前后的请求记录，再去 [时间旅行分叉页][ak-fork] 从检查点切出 Branch B 看增量费用，对应核心实现在 [`durable.py`][ak-code]。
- **偏 Coding Agent / 工具协议**：打开 [RepoPilot 案例 034][rp-demo] 回放一次“改坏旧测试 → 自动回滚 → 补全双检查通过”，再看 [7B 回归案例 051][rp-051] 为什么三个修好目标 Bug 的补丁全被拦下，验证回滚逻辑见 [`nodes.py`][rp-code]。
- **偏大模型应用 / RAG / B 端问数**：先看 [DeepResearch 二跳消融 H01][dr-hop] 对比原题重搜和定向补查，再点开 [DataOps 华东净 GMV 归因][do-demo] 看「净额拆解」，或去 [7B 问数实测][do-replay] 翻翻真实的失败改写。
- **偏评测 / 上下文工程**　我会把 [补读后找回分片 6840 的错误][cw-win] 和 [补读后认错同名文件][cw-loss] 放在一起看。两边都是同一个 7B、同一套检索规则，点开就能对照它实际读到了哪几行。

---

*断网环境演示说明：点击上方「断网单文件 HTML / ZIP」保存或解压后，直接双击 HTML 即可在浏览器离线查看全部界面与实测回放，不需要配置环境或启动后端。*

[ak]: https://github.com/eason20050822/agentkernel-os
[ak-demo]: https://eason20050822.github.io/agentkernel-os/
[ak-offline]: https://eason20050822.github.io/agentkernel-os/AgentKernel-OS.html
[ak-research]: https://github.com/eason20050822/agentkernel-os/blob/2e40e7e1ccc2a2dfa9f83f83b19b306a8db688e3/examples/durable_deepresearch_dag.py
[ak-sql]: https://github.com/eason20050822/agentkernel-os/blob/2e40e7e1ccc2a2dfa9f83f83b19b306a8db688e3/examples/durable_sql_pipeline_dag.py
[ak-bench]: https://github.com/eason20050822/agentkernel-os/blob/2e40e7e1ccc2a2dfa9f83f83b19b306a8db688e3/docs/CHAOS_BENCHMARK_REPORT.md#v1-到-v2-的同机配对实验
[ak-real]: https://github.com/eason20050822/agentkernel-os/blob/2e40e7e1ccc2a2dfa9f83f83b19b306a8db688e3/docs/REAL_LLM_RECOVERY_REPORT.md
[ak-replay]: https://eason20050822.github.io/agentkernel-os/#/chaos?evidence=7b
[ak-fork]: https://eason20050822.github.io/agentkernel-os/#/fork
[ak-code]: https://github.com/eason20050822/agentkernel-os/blob/2e40e7e1ccc2a2dfa9f83f83b19b306a8db688e3/backend/kernel/durable.py#L224-L255

[dr]: https://github.com/eason20050822/deepresearch-agent-studio
[dr-demo]: https://eason20050822.github.io/deepresearch-agent-studio/
[dr-offline]: https://eason20050822.github.io/deepresearch-agent-studio/standalone/DeepResearch-Studio.zip
[dr-bench]: https://github.com/eason20050822/deepresearch-agent-studio/blob/931625b9dc4f22110065cc91ede006d86a2c67c0/docs/HOP_ABLATION.md
[dr-real]: https://github.com/eason20050822/deepresearch-agent-studio/blob/931625b9dc4f22110065cc91ede006d86a2c67c0/docs/REAL_LLM_REPORT.md#同题修复复测--把已确定的补查词直接发给工具
[dr-hop]: https://eason20050822.github.io/deepresearch-agent-studio/#/eval?lab=hop&case=H01

[rp]: https://github.com/eason20050822/repopilot-coding-agent
[rp-demo]: https://eason20050822.github.io/repopilot-coding-agent/#/repair?case=034&version=v3
[rp-offline]: https://eason20050822.github.io/repopilot-coding-agent/RepoPilot.html
[rp-bench]: https://github.com/eason20050822/repopilot-coding-agent/blob/fae5791dfb85fe5e279fbee1e07596446662779f/docs/V3_REPORT.md
[rp-real]: https://github.com/eason20050822/repopilot-coding-agent/blob/fae5791dfb85fe5e279fbee1e07596446662779f/docs/LOCAL_MODEL_RESULTS.md
[rp-051]: https://eason20050822.github.io/repopilot-coding-agent/#/eval?study=v4&case=051
[rp-code]: https://github.com/eason20050822/repopilot-coding-agent/blob/fae5791dfb85fe5e279fbee1e07596446662779f/backend/graph/nodes.py#L253-L289

[do]: https://github.com/eason20050822/dataops-guard-agent
[do-demo]: https://eason20050822.github.io/dataops-guard-agent/#/ask?case=A01
[do-offline]: https://eason20050822.github.io/dataops-guard-agent/standalone/DataOps-GuardAgent.zip
[do-bench]: https://github.com/eason20050822/dataops-guard-agent/blob/c1d35711ea017919e89982e0fd70df5f9a25b7cc/docs/EVAL_AND_REDTEAM_REPORT.md
[do-real]: https://github.com/eason20050822/dataops-guard-agent/blob/c1d35711ea017919e89982e0fd70df5f9a25b7cc/docs/REAL_LLM_AND_REDTEAM_REPORT.md
[do-replay]: https://eason20050822.github.io/dataops-guard-agent/#/eval?tab=real

[cw]: https://github.com/eason20050822/cutwitness
[cw-demo]: https://eason20050822.github.io/cutwitness/#/scope/d01-f0/rtk_log_ref
[cw-offline]: https://eason20050822.github.io/cutwitness/CutWitness.html
[cw-real]: https://eason20050822.github.io/cutwitness/#/lab/real
[cw-recovery]: https://eason20050822.github.io/cutwitness/#/lab/recovery
[cw-win]: https://eason20050822.github.io/cutwitness/#/lab/recovery/rtk_log_ref/b01-f5
[cw-loss]: https://eason20050822.github.io/cutwitness/#/lab/recovery/rtk_log_ref/b11-f2
[cw-v1]: https://github.com/eason20050822/cutwitness/commit/165826c4c4d3b3dc556f76e969f1eb607fbc749b
[cw-v2]: https://github.com/eason20050822/cutwitness/commit/0d65ba783f9c17d75d589cfb7661619e3401a235
[cw-bench]: https://github.com/eason20050822/cutwitness/blob/main/docs/BENCHMARK_REPORT.md#study-v2
