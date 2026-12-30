---
title: "长任务中断后，怎样安全地接着做？"
tags: ["agents", "recovery", "reliability", "workflows"]
created: 2026-12-30
updated: 2026-12-30
source: "https://unirain.github.io/llm-wiki-site/lessons/resumable-agents.html"
wiki_version: "3.0.39"
---

# 长任务中断后，怎样安全地接着做？

> [!abstract] 摘要
> 当长任务在工具调用发出后中断，先恢复对话与任务进度，再按原动作标识核对外部结果。用户的补充回答要与原问题对应，并在执行受影响的步骤前纳入任务状态。

假设智能体负责生成一份周报。它已向报表平台提交生成作业，同时请用户选择交付时要汇总版还是明细版。执行进程在收到提交回执前中断，用户在这期间回复“只要汇总版”。界面重新打开后，值班人看到上次对话还在，准备点“重新生成”。

首次阅读从第一节开始。动手时可直接查 [[#6.1 恢复检查点与待确认动作|模板]] 和 [[#6.2 执行与验收|检查步骤]]。实际案例的原文列在 [[#来源与参考|文末脚注]]。

---

## 一、重新打开会话后能确认什么

### 1.1 断线以后，哪三件事可能各自走到了不同位置

周一早上九点，值班人看到报表助手停在“正在生成”。刷新页面之后，昨天的聊天一条也没少。收件箱里还有业务同事刚回复的一句“只要汇总版”。他准备点击重新生成。先让他回答一个问题，报表平台现在究竟有几份生成作业？

把一条调用拆成三个时刻。执行器把意图保存到自己的数据库，平台接受请求并创建作业，最后执行器把收到的回执写回本地。进程可以在其中任意两个时刻之间中断。正常运行时，这些动作相隔很短。故障一发生，每一处存储都可能留下一个不同的答案。

小红书的 Leto 在服务切换后用快照和增量事件重建会话。对 DeepSeek Harness 的源码解析还提到，崩溃会话重新载入时，缺少结果的工具调用会被标记为结果未知。[^1][^2]

**示例**　周报会话恢复后，值班人能读到原始要求、提交记录和发给用户的版本选择题。提交记录能证明本地记下了这次调用。此时平台可能正在生成，也可能已经生成完毕，只是回执没有写入本地。点“重新生成”会再发一次请求，平台可能因此创建第二份作业。

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:20px 0;color:#e7e3f0;font-family:-apple-system,BlinkMacSystemFont,Segoe UI,sans-serif"><div style="flex:1 1 184px;border-top:3px solid #c9b8ff;border-radius:10px;padding:16px 15px;background:#1e1b2e;min-width:0;box-sizing:border-box"><div style="color:#c9b8ff;font-size:15px;font-weight:650;margin-bottom:6px">会话 W42</div><div style="font-size:14px;line-height:1.75">用户想要汇总版</div><div style="font-size:13px;color:#cbc6d8;line-height:1.65;margin-top:8px;padding-top:9px;border-top:1px solid #ffffff26">还不知道是否已执行</div></div><div style="flex:1 1 184px;border-top:3px solid #7fd0c0;border-radius:10px;padding:16px 15px;background:#2d2844;min-width:0;box-sizing:border-box"><div style="color:#7fd0c0;font-size:15px;font-weight:650;margin-bottom:6px">动作 A17</div><div style="font-size:14px;line-height:1.75">本地已记录提交意图</div><div style="font-size:13px;color:#cbc6d8;line-height:1.65;margin-top:8px;padding-top:9px;border-top:1px solid #ffffff26">还不知道平台是否受理</div></div><div style="flex:1 1 184px;border-top:3px solid #fbbf24;border-radius:10px;padding:16px 15px;background:#1e1b2e;min-width:0;box-sizing:border-box"><div style="color:#fbbf24;font-size:15px;font-weight:650;margin-bottom:6px">作业 J9</div><div style="font-size:14px;line-height:1.75">仅平台能确认运行状态</div><div style="font-size:13px;color:#cbc6d8;line-height:1.65;margin-top:8px;padding-top:9px;border-top:1px solid #ffffff26">还要另查交付记录</div></div></div>

### 1.2 把“不知道”保存成一条可以继续处理的记录

**实践建议**　先按顺序找回这次任务的对话和工具事件。对只有提交记录、缺少结果的调用，明确记为结果未知，并保留可用于回查的原动作标识。恢复界面应让值班人看见这个状态，以便先查作业再决定是否重试。

我们给这份周报一个任务号 W42，给“生成报表”这个动作一个编号 A17。平台如果成功受理，它还会分配自己的作业号，例如 J9。三个编号分别回答“哪件事”“哪次外部意图”和“平台上的哪份作业”。不要把恢复进程刚生成的请求号当成之前的动作号。

可以先在纸上做个检查。盖住平台那一栏，假设本地日志完全相同，分别推演“请求从没到达”和“已受理但回执丢失”。两个世界都符合现有记录，重新提交只在其中一个世界里是必要的。下一步的目标因此很明确，找一条能区分这两个世界的新证据。

---

## 二、从哪一步恢复任务

### 2.1 恢复检查点后，必须再读哪些事件

Leto 将会话状态写入追加式事件记录，用单独的检查点保存执行图的进度。支持检查点的流程可以从记录的进度续跑。WeClaw 也将检查点定义为执行到某个边界时留下的状态，供中断后恢复。[^3][^1][^4]

**示例**　周报任务的最后一个检查点在提交前。提交事件比检查点新，用户的回答又比提交事件晚。如果执行器按检查点直接重跑提交节点，就会漏掉检查点之后已经发出的调用。如果它跳到交付节点，又缺少平台结果和已应用的版本选择。

给事件日志加一个在任务内单调递增的序号。假设检查点覆盖到第 40 个事件，序号 41 留下动作 A17，42 表示请求已发出，43 收到了用户回复。恢复时从 41 开始折叠事件，先得到“动作未知、回答未处理”两项状态，再考虑调任何外部工具。重建阶段只读已发生的事实，不重新发送历史调用。

必须说明检查点到底覆盖到哪里。假如文件写到一半就被新进程读取，或者序号已经更新但前面的状态还没有提交，恢复端可能永久跳过某条事件。可以让状态快照与覆盖序号一起提交，只有校验通过后才让后继进程使用。图中给出单个动作的状态，周报交付还另有人的选择条件。

![提交作业后如果回执丢失，先进入结果未知，再按原编号取证或转人工处理](https://unirain.github.io/llm-wiki-site/lessons/figures/resumable-agents-task.png)

### 2.2 用依赖条件决定下一步

**实践建议**　以最近的检查点找回已完成的步骤，再对照之后属于该任务的事件，列出未确认的调用和未处理的回答。这个例子的恢复位置是等待核对生成作业。交付节点还要等到作业可用、版本选择已生效，才具备执行条件。

另一个常见故障是两个执行器同时恢复。第一个进程只是网络变慢，调度器却判断它已经失联。新进程开始接管后，旧进程又恢复运行。两者都可能读到同一个待执行节点。解决办法之一是为接管分配递增的执行代号，写本地进度时只接受当前代号。对外部操作仍需要单独的去重机制。

得物的中间件巡检方案允许其他工作智能体在原任务租约到期后接手尚未完成的批次。[^5]

租约回答“现在由谁推进”。它无法追溯“上一个人已经做了什么”。如果报表平台不识别执行代号，接管者要继续保留 A17，不能因为换了进程就换掉业务动作。

---

## 三、平台上的作业该查什么

### 3.1 让远端能够按原编号找到那一次调用

小红书的推荐发布引擎在中断后沿用原动作标识，对结果不明的操作保留未确认状态，并向发布平台查询。WeClaw 的发布中断案例也先查询远端集群，确认实例就绪后才进行压测。[^6][^7]

要做到按 A17 回查，最迟在第一次发出请求前就得想到恢复。若唯一可用的查询条件是平台返回的 J9，恰好丢失回执时，本地手里就没有这个号码。可以在提交前持久化 A17，再把它作为业务关联键随请求送到平台。前提是平台支持按该键查询，或者对相同键提供明确定义的重复请求处理。

记录动作时连同请求参数摘要一起保存。两次同为 A17 的请求如果一个生成汇总版、一个生成明细版，即使平台按键去重，也不清楚返回的是哪一份。把生成范围、日期和数据版本写进原始意图。请求语义变化时另行决策，再决定是否需要新动作。

![生成动作 A17 的回执在途中丢失，恢复端向报表平台查到原作业 J9 后补记关系](https://unirain.github.io/llm-wiki-site/lessons/figures/resumable-agents-external-effect.png)

### 3.2 什么样的“没有查到”才允许重试

**实践建议**　用原动作标识或已保存的平台作业编号查询。查到已完成，就记录结果并使用原作业产物。查到仍在执行，就继续等待并保留同一标识。只有平台能明确确认原请求未生效，或者明确支持以同一标识安全重试时，才考虑再次提交。超时、查不到或结果无法对应原请求时，保留未确认状态。

**示例**　假设平台查到原周报作业已完成，恢复端先保存平台作业编号和完成状态。此时取得的是生成结果，交付仍要等用户的版本选择应用到任务上。如果平台暂时查不到原作业，回答“只要汇总版”也无法证明作业有没有生成。

需要问清平台的查询语义。按编号查询是在主记录上执行，还是读取可能延迟的索引？去重键的保留期有没有短于最长停机时间？如果故障持续了一天，原键只保留一小时，用同一键重试也可能再创建一份作业。此时要延长核实流程，或由平台操作员检查执行日志。

回查能确认受理后，还要判断是否已经有可用产物。J9 显示完成但下载地址过期时，应先尝试为原产物重新取得访问入口。重新计算可能读到更新的数据，把本来一致的两份报表变成两套数字。

---

## 四、怎样接住中断期间的回答

### 4.1 “只要汇总版”究竟回答了哪个问题

得物的 Text2SQL 在收到选择后恢复原来的图会话并重跑选表节点。它在暂停前按选表动作标识保存题目快照，让恢复端仍能使用用户当时看到的候选项。[^8][^9]

**综合判断**　Qwen Code 的发布说明将用户要求和工具结果作为送往相应任务的事件。结合选表案例，恢复时除了要确定回答属于哪项任务，还要找回当时等待回答的问题。任务归属和题目对齐，是把一句简短回复应用到正确步骤的两个条件。[^10][^9]

假设值班人同时还在处理一份月报。周报与月报的问题都是“要汇总还是明细”。群里刚出现一条回复“第二个”，而新的界面已经重新排序了选项。只拿最新列表和回复文字去匹配，可能既选错任务，又选错版本。

阿里技术介绍的多轮归属案例把对象建立时的证据快照、有效选择及上轮待确认命题保存在状态中。[^11]

**示例｜同一句回复，对应三种后续动作**

| 回复上下文 | 恢复判断 | 下一步 |
| --- | --- | --- |
| 周报问题 Q7，原选项仍有效 | 明确指向汇总版 | 保存已应用的回答编号 |
| 同时存在周报与月报选择题 | 无法唯一归属 | 请用户指明任务 |
| 问题已被新版替换 | 旧选项可能失效 | 对照旧题后重问变化部分 |

### 4.2 把收到、理解和生效分开保存

**实践建议**　先按任务和问题标识找回原题，再核对回复是否满足当时的选项。确认“只要汇总版”对应周报的交付问题后，记录回复事件、所答问题与生效的交付版本，下次恢复时据此识别已处理的回复。如果对应关系不清，先向用户核实，暂停受这个选择影响的交付。

Datawhale 记录的一次排查中，宿主的插话队列在执行下一步之前已经可以读到消息，传往 Flutter 的轮次数据却遗漏了对应字段。[^12][^13]

这个例子给了一个排查顺序。先确认消息有没有到达入口，再看它是否被路由到正确任务，然后检查是否写入待执行步骤，最后才看界面回显。只检查聊天界面，可能把数据传递问题误诊成模型没有理解用户。

若用户的回答改变的是生成内容而非交付格式，原产物可能已经不合用。恢复逻辑要重新检查本次动作的输入范围。如果原来生成的是两种版本，可以仅筛选汇总版交付。若原作业只生成了明细，就要先确认能否从该产物派生汇总，不能只改文件名。

---

## 五、恢复的代价和能力边界在哪里

### 5.1 主动制造第二次中断

小红书的推荐发布流程按至少一次执行设计，并单独核实操作效果。对 DeepSeek Harness 原型的解读也区分了后台启动通知与后续结果事件，调用方会先收到启动状态，再由会话接收结果。[^14][^15]

**综合判断**　以这些设计为参照，恢复至少要跨过两道可能再次中断的边界。外部平台可能已经受理，本地却还没记下结果。用户的回复也可能已经收到，执行器却还没记下它已如何生效。把状态逐项落盘、向平台回查并核对题目，会增加存储、查询和等待成本。[^6][^9][^15]

把演练安排在最不方便的时刻。平台已确认 J9，恢复端刚拿到结果，立刻终止执行器，让它来不及写入本地。第二次恢复仍应通过 A17 找到 J9。这时核对的是平台真实创建了几份作业，不能只看界面最后显示几份。界面可能按报告名把两份合并展示。

再试一次，把中断点移到文件已经送达、送达回执尚未记录的瞬间。即使生成作业只执行了一次，通知仍可能发两次。给发送动作独立编号 D18，保存接收对象、文件版本和渠道。交付失败后先检查 D18，不要把生成作业 J9 的成功记录当成已发送。

**故障注入清单｜终止执行器后从持久状态重新启动**

| 中断点 | 恢复端先做什么 | 验收证据 |
| --- | --- | --- |
| 提交后丢失回执 | 按 A17 回查 | 平台只有一份作业 |
| 回查后未落盘 | 再次查原编号 | 仍指向 J9 |
| 收到回复未应用 | 按问题快照核对 | 回复只生效一次 |
| 交付后丢失回执 | 单独查 D18 | 收件方只有一份汇总版 |

### 5.2 给恢复能力划出可承诺的范围

**实践建议**　设计恢复演练时，应覆盖提交回执丢失，以及回查成功后、本地保存前再次中断。预期第二次恢复仍能用原标识回查，并在交付前识别用户回复是否已处理。平台若缺少可靠的关联查询和安全重试约定，自动恢复应停在未确认状态，由值班人核实后再决定是否继续。

在真实系统里，给每种外部操作列出能够取得的证据和可接受的等待时间。能凭稳定编号查询的生成动作可以自动恢复。没有查询接口的发送动作，应先展示当前已知事实、最后查证时间和负责核对的人。交给人工也要有明确的结束条件，例如找到可验证的送达记录。

验收时让评审人只看两份材料。本地事件记录能否推导出为什么选择继续等、回查或停止，平台记录能否独立证明最终只产生了预期的变更。两份材料有任何一处对不上，都保留为未核实。

---

## 六、实践手册

### 6.1 恢复检查点与待确认动作

```yaml
task_id: W42
checkpoint_through: 40
replayed_through: 43
generation:
  action_id: A17
  request_revision: weekly-v1
  state: unknown
  remote_job_id: null
selection:
  question_id: Q7
  response_event: 43
  requested_format: summary
  applied: false
delivery:
  action_id: D18
  state: not_started
```

这份示例停在外部回查之前。先用 A17 核对受理状态，再按 Q7 的选项处理事件 43。两条路径分别落盘。只有取得可用产物且汇总版选择已经生效，才能启动 D18。每次改动后保存相应的事件序号。

### 6.2 执行与验收

- **重建会话**　按顺序载入会话快照和后续事件，找回原始要求、工具调用和待答问题。对缺少结果的调用标记未知。
- **定位任务进度**　读取最近的任务检查点，核对之后的任务事件。下一步所依赖的调用结果或用户选择仍有缺口时，先留在等待该条件的位置。
- **回查外部作业**　用原动作标识或作业编号查平台，记录查询时间、结果及关联编号。结果不明时保留待核实状态，只有确认未生效或有安全重试约定时才考虑再提交。
- **应用用户补充**　核对任务、问题标识和原选项，保存回复事件和生效选择。已处理的回复可在恢复时识别，归属不明的回复须核实。
- **检查交付条件**　确认原作业已有可用产物，且交付版本与已生效的选择一致。保存这些判断后再进入交付步骤。
- **演练再次中断**　模拟首次提交后丢失回执，再在回查成功但保存结果前中断。通过条件是恢复端继续按原标识回查、没有重复提交，并遵守用户选择。

---

## 七、评价与适用边界

### 7.1 值得迁移的做法

最先值得投入的是把“已提交但结果未知”做成可查询、可见、可接手的状态。即使团队还没有完整的任务图，这一个改动也能消除大量靠猜测决定是否重试的时刻。

### 7.2 还缺少哪些证据

如果远端既不能按稳定编号查询，又不保证重复请求的行为，单靠本地日志无法证明外部效果只发生一次。恢复速度、重复风险和人工核查成本需要按动作分别取舍。

### 7.3 迁移练习

智能体提交会议室预订后没收到回执。接管者查到原预订已确认，尚未保存查询结果就再次中断。用户此时回复上一轮通知选择题“只通知组织者”。下一次恢复要做哪些核对，什么条件下可以发通知？

> [!tip]- 参考思路
> 用原预订动作标识重新查询平台。上一次查询结果未保存，仍要确认预订确实生效。把回复与原任务、通知选择题和当时的选项核对，并保存生效范围。确认原预订有效、组织者身份明确，且能确认通知尚未发出或可安全重试时，才按该范围发通知。若通知是否发过也未知，先回查通知动作。

## Professor 整体判断

下次演示恢复能力时，请让同事在屏幕之外查一遍报表平台和收件箱。聊天记录可以完全恢复，外部世界里却仍然可能多出一项作业或一封邮件。

---

## 来源与参考

[^1]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-interruption-recovery-9) · [小红书技术REDtech · 小红书自研 Agent Harness 支撑复杂 C 端业务生产落地](https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247497310&idx=1&sn=3486fe7fcf94e0c54c3ce05a56777246) · 第4节，取消与恢复，服务切换段

[^2]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-interruption-recovery-7) · [腾讯技术工程 · 按下回车之后，Agent 到底做了什么？——从 DeepSeek Harness 源码看一次完整执行](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649812211&idx=1&sn=f7a675689d737f06437d4624c8552cf3) · 第4节第3项，进程崩溃，语义恢复段

[^3]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-interruption-recovery-10) · [小红书技术REDtech · 小红书自研 Agent Harness 支撑复杂 C 端业务生产落地](https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247497310&idx=1&sn=3486fe7fcf94e0c54c3ce05a56777246) · 第3节，上下文与状态，会话事件和图进度段

[^4]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-interruption-recovery-3) · [腾讯技术工程 · 从 Prompt 到 Agent Runtime：WeClaw 从零开始做Agent](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649812289&idx=1&sn=b452590bfc0dc45dcd47720af5193cb9) · 第六节，会话状态与恢复边界，检查点定义段

[^5]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-interruption-recovery-11) · [得物技术 · 多 Agent 架构的三次反转：从中心调度到自驱协作｜得物技术](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547547&idx=1&sn=29d59aedf6f185f365e2c214889fc01f) · 第 5 节，组件巡检的任务看板方案

[^6]: 参考、引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-interruption-recovery-15) · [小红书技术REDtech · 小红书推荐系统的 Agentic 发布：跨昼夜任务 Harness 实践](https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247496545&idx=1&sn=3ad93a13a794c91de818fa7ffd0c121c) · 第3.4节，外部动作接续，正文第59行

[^7]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-interruption-recovery-4) · [腾讯技术工程 · 从 Prompt 到 Agent Runtime：WeClaw 从零开始做Agent](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649812289&idx=1&sn=b452590bfc0dc45dcd47720af5193cb9) · 第六节，会话状态与恢复边界，推理服务发布中断示例

[^8]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-interruption-recovery-1) · [得物技术 · 得物 Text2SQL 的 HITL 实战：从一次选表看暂停与恢复](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547953&idx=1&sn=69fc34bdae8c06ebce5cc5ffd757bec9) · 第五节，答案完整往返，原图会话恢复与选表节点段

[^9]: 参考、引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-interruption-recovery-2) · [得物技术 · 得物 Text2SQL 的 HITL 实战：从一次选表看暂停与恢复](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547953&idx=1&sn=69fc34bdae8c06ebce5cc5ffd757bec9) · 第七节第1项，节点重跑导致候选变化，暂停前缓存段

[^10]: 参考 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-qwen-code-event-runtime-2) · [阿里技术 · Qwen4-Max 预览版上线，Qwen Code 1.0 Preview 发布](https://mp.weixin.qq.com/s?__biz=Mzg4NTczNzg2OA==&mid=2247512488&idx=1&sn=8a921e6683912e7b07038d4b16e25f58) · Qwen Code 1.0 章节，事件与任务段

[^11]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-interruption-recovery-8) · [阿里技术 · 可规模化的 Verifier 是 RSI 的核心：通过实战讲述如何使用形式化验证与 Critic Model 驾驭 Agent Swarm（纯干货）](https://mp.weixin.qq.com/s?__biz=Mzg4NTczNzg2OA==&mid=2247513085&idx=1&sn=acd5d6c73c3f82b7c5191a9ab3b4fe75) · 多轮主体归属，系统状态字段段落

[^12]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-qwen-code-event-runtime-8) · [Datawhale · 全新的Loop Transformer架构！GLM-5.4实测来了](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247730550&idx=1&sn=ba44ed603cd4c870222ab2e63b466d10) · 老项目实测，宿主队列，正文非空段第32段

[^13]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-qwen-code-event-runtime-9) · [Datawhale · 全新的Loop Transformer架构！GLM-5.4实测来了](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247730550&idx=1&sn=ba44ed603cd4c870222ab2e63b466d10) · 老项目实测，桥接层定位，正文非空段第32段

[^14]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-interruption-recovery-16) · [小红书技术REDtech · 小红书推荐系统的 Agentic 发布：跨昼夜任务 Harness 实践](https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247496545&idx=1&sn=3ad93a13a794c91de818fa7ffd0c121c) · 第3.4节，执行语义，正文第60行

[^15]: 参考、引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-qwen-code-event-runtime-4) · [腾讯云开发者 · 一文拆解DSH Super-agent双层架构：如何做到后台跑任务、前台继续接活](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698141&idx=1&sn=7934b5a33583a433f7e8a0c0099e8e9b) · 异步工具调用，启动与结果回流段
