# AI 专业在读 · LLM Agent Systems & AI Infra 工程实践

**两个失败用例都通过了，为什么还要回滚？** 在 [RepoPilot 的小册子分页案例][rp-051] 中，7B 连续三轮修好了满版时多印一张纸的问题，却都破坏了内页补齐逻辑。我让修复器每轮重跑整套测试，三份补丁全部回滚。

## Agent 技术栈

```mermaid
flowchart BT
    K["AgentKernel-OS · 运行时<br/>DAG 调度 · 回执复用 · 让槽"]
    I["RunSpec / Step<br/>工具与模型适配接口"]
    R["DeepResearch-Studio<br/>信息研究 · 引文核查"]
    C["RepoPilot-Agent<br/>编程自愈 · 补丁回滚"]
    D["DataOps-GuardAgent<br/>业务问数 · SQL 护栏"]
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

虚线表示可接入的工作流。三个应用独立运行，内核提供[多路研究][ak-research]和[只读 SQL 归因][ak-sql]两个可运行示例。

## 四个项目的实测结果

点击项目名看源码，点击指标列的链接看实验报告。离线基准使用模拟器或确定性引擎，真机实验使用 **Qwen2.5-Coder 7B Instruct**。

| 项目 · GitHub | 工程问题与机制 | 离线基准 | 本机 7B 实测 | Pages / 离线 |
| --- | --- | --- | --- | --- |
| [**AgentKernel-OS**][ak] | 崩溃重算与排队阻塞<br>复用回执，同键请求合流，等待者让槽 | [高延迟让槽 · 6 对中位数][ak-bench]<br>成功任务 P95 **−48.50%**<br>模拟费用 **+14.32%** | [强杀后续传 · 单次][ak-real]<br>前三步重发 **0 次**<br>比重跑少等 **40.87 s** | [控制台][ak-demo]<br>[HTML][ak-offline] |
| [**DeepResearch-Studio**][dr] | 首轮只找到书目<br>核查原文，沿论文编号补查 | [二跳检索 · 等次数][dr-bench]<br>重搜原题 **0/12**<br>定向补查 **12/12** | [同题复测][dr-real]<br>原流程 **4/12**<br>程序直发补查词 **11/12** | [研究台][dr-demo]<br>[ZIP][dr-offline] |
| [**RepoPilot-Agent**][rp] | 补丁破坏旧行为<br>AST 定位，pytest 验证失败即回滚 | [v3 · 三轮内修通][rp-bench]<br>开发集 **40/40**<br>冻结后盲测 **3/30** | [v4 · 同题复测][rp-real]<br>可编译 **34/90** 次<br>修通 **0/30** 题 | [修复台][rp-demo]<br>[HTML][rp-offline] |
| [**DataOps-GuardAgent**][do] | 口径漂移与越权<br>口径检索，SQL 语法树审查与只读执行 | [模拟数仓][do-bench]<br>业务题纠偏后 **35/35**<br>红队拦截 **15/15** | [完整结果集匹配][do-real]<br>仅表结构 **0/15**<br>增强组 **5/15** | [问数台][do-demo]<br>[ZIP][do-offline] |

Pages 可回放实测记录。断网演示时，右键另存 HTML 或解压 ZIP，双击单个 HTML 即可打开。浏览器无需运行模型。

## 给面试官的 3 分钟速览

按岗位选一行。前 **2 分钟**依次打开两个演示，最后 **1 分钟**核对实现或失败记录。

| 岗位 | 第 1 分钟 | 第 2 分钟 | 第 3 分钟 |
| --- | --- | --- | --- |
| **AI Infra** | [强杀与续传][ak-replay]，核对进程重启前后的 HTTP 请求 | [从检查点分叉][ak-fork]，创建分支 B，对比哪些步骤重跑 | [恢复逻辑][ak-code]如何跳过已完成节点？远端已执行、回执未提交时仍需下游去重。 |
| **Coding Agent / 平台** | [案例 034][rp-demo]，点「回放修复」，比较两轮补丁 | [案例 051][rp-051]，找出三轮都被破坏的旧测试 | [验收与回滚代码][rp-code]如何识别原来通过、现在被跳过的测试？ |
| **大模型应用 / RAG / 问数** | [二跳检索 H01][dr-hop]，对照重搜原题与按论文编号补查 | [华东净 GMV][do-demo]，点「净额拆解」，核对实付、退款与 SQL | [7B 问数实测][do-replay]选 B03，找出 SQL 改写时丢失的非测试用户条件。 |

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
