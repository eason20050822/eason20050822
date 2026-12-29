# AI 专业在读 · LLM Agent Systems & AI Infra 工程实践

**两个失败用例都通过了，为什么还要回滚？** 在 [RepoPilot 051][rp-051] 中，7B 生成的三份补丁都修好了满版时多印一张纸的问题，也都破坏了内页补齐逻辑。我让修复器每轮重跑整套测试，三份补丁全部回滚。[按岗位速览](#给面试官的-3-分钟速览)

## Agent 技术栈

```mermaid
---
config:
  flowchart:
    wrappingWidth: 216
    nodeSpacing: 32
    rankSpacing: 32
---
flowchart BT
    K["AgentKernel-OS · 运行时<br/>DAG 调度 · 回执复用 · 分叉"]
    I["RunSpec / Step<br/>工具与模型适配接口"]
    R["DeepResearch-Studio<br/>信息研究 · 引文核查"]
    C["RepoPilot-Agent<br/>编程自愈 · 补丁回滚"]
    D["DataOps-GuardAgent<br/>业务问数 · 安全护栏"]
    K --> I
    I -.-> R
    I -.-> C
    I -.-> D
    classDef app fill:#eef4fa,stroke:#829ab1,color:#142f46
    classDef adapter fill:#f0f8f7,stroke:#55958f,color:#124d49
    classDef kernel fill:#183449,stroke:#63849e,color:#ffffff
    class R,C,D app
    class I adapter
    class K kernel
```

三个应用独立运行。虚线表示可接入的工作流，内核提供[多路研究][ak-research]和[只读 SQL 归因][ak-sql]两个可运行示例。

## 四个项目的实测结果

离线基准使用模拟器或确定性引擎。本机实测使用 **Qwen2.5-Coder 7B Instruct**。两列分别链接到对应版本的报告。

| GitHub 源码 | 工程问题与机制 | 离线基准 | 本机 7B 实测 | 演示与下载 |
| --- | --- | --- | --- | :---: |
| [**AgentKernel-OS**][ak] | 崩溃重算与队头阻塞<br>回执复用、同键合流<br>等待者让出执行槽 | [高延迟让槽 · 6 对中位数][ak-bench]<br>成功任务 P95 **−48.50%**<br>模拟费用 **+14.32%** | [强杀续传 · 单次][ak-real]<br>前三步重发 **0 次**<br>比重跑少等 **40.87 s** | [Pages][ak-demo]<br>[离线 HTML][ak-offline] |
| [**DeepResearch-Studio**][dr] | 引文未覆盖关键事实<br>混合检索、Critic 核查<br>沿论文编号定向补查 | [二跳 · 等次数检索][dr-bench]<br>重搜原题 **0/12**<br>定向补查 **12/12** | [同题复测][dr-real]<br>原流程 **4/12**<br>宿主直发补查词 **11/12** | [Pages][dr-demo]<br>[离线 ZIP][dr-offline] |
| [**RepoPilot-Agent**][rp] | 补丁破坏旧行为<br>AST 定位、LangGraph 编排<br>pytest 检出回归即回滚 | [v3 · 三轮内修通][rp-bench]<br>开发集 **40/40**<br>冻结后盲测 **3/30** | [v4 行级编辑 · 同题复测][rp-real]<br>可编译 **34/90** 次<br>修通 **0/30** 题 | [Pages][rp-demo]<br>[离线 HTML][rp-offline] |
| [**DataOps-GuardAgent**][do] | 口径漂移与越权<br>指标 RAG、SQL 语法树审查<br>SQLite 只读执行 | [模拟数仓 · 业务与安全][do-bench]<br>人工纠偏 **30/35 → 35/35**<br>红队拦截 **15/15** | [完整结果集匹配][do-real]<br>仅表结构 **0/15**<br>增强组 **5/15** | [Pages][do-demo]<br>[离线 ZIP][do-offline] |

**断网单文件包**　右键另存 HTML 或解压 ZIP，双击 HTML 即可。单文件与 Pages 均可回放记录，无需运行模型。

## 给面试官的 3 分钟速览

按岗位选一行。前 **2 分钟**依次打开两个演示，最后 **1 分钟**核对实现或失败记录。

| 岗位 | 第 1 分钟 · 回放 | 第 2 分钟 · 对照 | 第 3 分钟 · 追问 |
| --- | --- | --- | --- |
| **AI Infra** | [强杀与续传][ak-replay]<br>核对重启前后的请求 | [检查点分叉][ak-fork]<br>创建分支 B，查看重跑步骤 | [恢复逻辑][ak-code]<br>回执提交前崩溃，谁负责去重？ |
| **Coding Agent / 平台** | [修复案例 034][rp-demo]<br>回放并比较两轮补丁 | [回归案例 051][rp-051]<br>找出反复失败的旧用例 | [验收与回滚][rp-code]<br>跳过旧用例为何也算回归？ |
| **大模型应用 / RAG / 问数** | [二跳检索 H01][dr-hop]<br>对比原题重搜与编号补查 | [华东净 GMV][do-demo]<br>点「净额拆解」核对退款 | [7B 问数实测][do-replay]<br>选 B03，改写丢了哪个过滤条件？ |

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
