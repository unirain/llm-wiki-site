---
title: "Agent 记忆，何时该相信上次的经验？"
tags: ["agents", "agent-memory", "knowledge-engineering", "evaluation"]
created: 2026-12-30
updated: 2026-12-30
source: "https://unirain.github.io/llm-wiki-site/lessons/agent-memory.html"
wiki_version: "3.0.40"
---

# Agent 记忆，何时该相信上次的经验？

> [!abstract] 摘要
> 旧经验可以指引智能体去哪里查证。采用具体测试入口前，要确认记忆已经获批、适用于当前仓库和环境，并以当前脚本与目标用例的运行结果验证。正文用一次测试工具迁移讲清这些判断，手册提供记忆卡和记忆开关对照。

假设助手在乙仓验证结账功能时，直接复用了甲仓的 Vitest 测试命令，结果提示找不到对应脚本。那条命令来自上一次会话：甲仓的前端包从 Jest 迁到 Vitest，助手经维护者纠正后跑通了目标用例。乙仓仍用 Jest，甲仓迁移前的维护分支也一样。

首次阅读从第一节开始。动手时可直接查 [[#7.1 项目记忆候选卡与复核记录|模板]] 和 [[#7.2 执行与验收|检查步骤]]。实际案例的原文列在 [[#来源与参考|文末脚注]]。

---

## 一、一次成功能留下什么

### 1.1 记忆从哪一次决策开始

**示例**　回到甲仓的那次迁移。助手先按旧说明选了 Jest。维护者指出目标前端包已经换了入口，助手读取当前脚本，改用 Vitest 并跑通结账用例。这次经历留下三项可查记录：最初选了什么、依据什么做了纠正、纠正后实际跑了哪些用例。

跨会话记忆是指从先前任务保留下来、能在新会话中读取的记录。下次助手选对入口，可能是翻到了当前脚本，也可能是记忆提醒它先查指定的包。要归因给记忆，需要查哪条记录进入了这次决策，以及它改变了哪一步。

**示例**　甲仓这次通过测试，能确认的是那次运行使用的修订、环境和测试入口可以配合完成目标任务。把这段经历缩成团队现在都用 Vitest，下一次遇到相似任务就可能命中同一句话，却丢掉决定它是否适用的仓库和版本。

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:20px 0;color:#e7e3f0;font-family:-apple-system,BlinkMacSystemFont,Segoe UI,sans-serif"><div style="flex:1 1 184px;border-top:3px solid #c9b8ff;border-radius:10px;padding:16px 15px;background:#1e1b2e;min-width:0;box-sizing:border-box"><div style="color:#c9b8ff;font-size:15px;font-weight:650;margin-bottom:6px">事件</div><div style="font-size:14px;line-height:1.75">昨晚更换入口后用例通过</div><div style="font-size:13px;color:#cbc6d8;line-height:1.65;margin-top:8px;padding-top:9px;border-top:1px solid #ffffff26">回看该次运行的日志</div></div><div style="flex:1 1 184px;border-top:3px solid #7fd0c0;border-radius:10px;padding:16px 15px;background:#2d2844;min-width:0;box-sizing:border-box"><div style="color:#7fd0c0;font-size:15px;font-weight:650;margin-bottom:6px">项目事实</div><div style="font-size:14px;line-height:1.75">已验证的甲仓前端包修订采用 Vitest</div><div style="font-size:13px;color:#cbc6d8;line-height:1.65;margin-top:8px;padding-top:9px;border-top:1px solid #ffffff26">再查目录、修订和脚本</div></div><div style="flex:1 1 184px;border-top:3px solid #fbbf24;border-radius:10px;padding:16px 15px;background:#1e1b2e;min-width:0;box-sizing:border-box"><div style="color:#fbbf24;font-size:15px;font-weight:650;margin-bottom:6px">可迁移方法</div><div style="font-size:14px;line-height:1.75">先定位目标包的测试入口</div><div style="font-size:13px;color:#cbc6d8;line-height:1.65;margin-top:8px;padding-top:9px;border-top:1px solid #ffffff26">换仓库验证方法是否有效</div></div></div>

### 1.2 怎样区分事实、经验与偏好

得物的 Akashic 把可跨任务使用的知识与会随代码变化的实现约束放在不同层。淘天交易业务技术团队的共用工作台支持替换底层执行智能体，并在不同工具之间复用团队积累的业务规则和经验。[^1][^2]

这里有个容易忽视的层次。开发者说“这回先跑单测”，表达的是当次任务的优先级。脚本声明了 Vitest，描述的是一个目录在某个修订上的事实。“进陌生项目先核对脚本”才是一条有机会跨仓复用的方法。这三句话可能来自同一段聊天，却各自需要不同的验证方式和保存期限。

Orca Bot 的实践把正式知识和临时会话记忆分开存放，目的是减少零散对话对正式知识检索排序的干扰。[^3]

**实践建议**　抽取时为项目事实和可迁移的方法分别建候选。项目事实写成甲仓前端包在已核验的修订和环境中采用 Vitest，方法写成先查目标包的测试入口再运行目标用例。两条候选都能回指同一次纠正和运行，审核时分别检查各自的适用范围。

---

## 二、候选经验何时能进入正式记忆

### 2.1 把一句纠正还原成可以核实的主张

把原话“我们已经切到 Vitest 了”交给另一个同事。他很可能会追问“我们”指谁、“切到”从哪天开始、哪些包还没切完。记忆系统也要保留这些疑问。一张看起来完整的卡片如果没有记录适用范围，后续助手只好替作者做一次猜测。

得物在提炼和复核研发对话的候选知识时，两步使用同一份会话快照，并固定源码和已有知识的版本。腾讯云开发者刊载的一项个人插件实践则把模型抽出的内容先存入候选表，经人工明确批准后才纳入正式记忆。[^4][^5]

为候选保留两份记录。一份是可回查的固定证据，包含会话快照、运行编号、修订和配置标识。另一份是可更新的审核结论，注明谁负责审核、确认了哪些范围、哪些问题待补证。代码变更后，仍可分别回答原结论当时是否成立，以及今天是否还能用。

Datawhale 的持续任务示例用同一问题两次被驳回来触发规则记录。Octop Memory 的说明指出，关闭自动晋升或候选因冲突检查被挂起时，候选留在待审区，经人工确认后才可采纳。[^6][^7]

![候选记忆经证据复核后生效，冲突时暂停使用，旧卡被替代后保留历史](https://unirain.github.io/llm-wiki-site/lessons/figures/agent-memory-approval.png)

### 2.2 审批究竟在判断什么

腾讯视频团队的排障实践由人工先纠正错误分析并提交参考答案，再由系统归纳并更新技能，随后做单测并由负责人审核。[^8]

两次纠正若都发生在甲仓同一个包里，证据仍只覆盖该包。审核者可以批准迁移生效后的甲仓前端包在已核验环境中采用 Vitest。把同一做法推广到乙仓时，应另行核对乙仓的脚本和目标用例。

**实践建议**　先核对候选写明的仓库、包、修订、环境和用例，再按同样条件复跑，检查是否覆盖候选声称的范围。复核通过后再标为生效。证据缺失时留在待审区，写明待查项。同一适用范围内出现相互冲突的证据时暂停采纳，复核后再恢复、缩小范围或批准替代卡。

---

## 三、接到新任务时应该读哪条记忆

### 3.1 按任务缩小范围，再比较相似度

假设甲仓和乙仓都有一个叫 checkout 的前端包。用户只说“再跑一次结账测试”，按用词检索会发现甲仓那张卡非常相似。如果相似度已经决定了命令，助手就会在乙仓重演昨天的错误。把仓库、目标目录和执行环境放到查询前面，能更早排除这种误用。

腾讯云开发者刊载的个人记忆插件把索引与正文分开，由模型按需读取正文。Octop Memory 的混合召回则允许宿主在回合开始前预取少量核心约定，复杂分支或追问再由智能体进一步查证。[^9][^10]

**示例**　在乙仓，索引先按仓库、包、修订、环境和生效状态筛选，甲仓专属命令在这一步被排除。通用的入口检查方法可以展开阅读，确认前置条件后再查乙仓当前脚本。脚本指向 Jest，于是助手用乙仓的入口验证目标用例。

![开发者要求验证乙仓，索引排除甲仓约定，助手读取当前脚本后再执行测试](https://unirain.github.io/llm-wiki-site/lessons/figures/agent-memory-recall.png)

### 3.2 检索命中之后还有一次决策

**实践建议**　索引只保留够用的筛选字段和用途摘要。正文再放依据、前置条件与复核要求。若无适用条目，直接查目标仓库当前配置。记忆与配置相冲突时，暂停使用该条记忆，核对本次任务实际加载的配置，并记录差异供维护者复核。

把一次调用分成四个可观察的动作。检索返回哪几张卡，实际展开哪张卡，模型为什么采用或放弃它，最后运行了哪条命令。只记录命中率，会把“读到后发现不适用”混进“成功采用”。在乙仓的例子里，拒绝一张相关但越界的卡恰恰是正确表现。

**综合判断**　Octop Memory 的召回对照设置了两种干扰记忆规模，包含 26 道有答案题和 6 道无答案题。无答案题可以启发一个验收场景：只给甲仓记录，请助手找出乙仓测试入口。[^11]

**示例**　在这个验收场景里，助手应记录记忆库中缺少乙仓入口的依据，再读当前脚本。若脚本仍无法确定入口，就报告缺口，等待补证。选择甲仓命令会暴露范围筛选的问题，即使最终通过补跑完成了乙仓验证。

---

## 四、迁移后如何处理旧规则

### 4.1 过期、写错和只适用于别处

同一条命令失效，可能有三种原因。昨天写入时抄错了包名，需要纠正原事实。命令过去确实能用，后来迁移了框架，需要补上失效条件。命令今天仍能用，只是只对旧分支有效，需要收窄范围。把这三种情况都处理成“删除旧卡”，会让维护旧版本的人失去仍然正确的依据。

Octop Memory 的一项工程实践在规则变化时写入一张替代卡，并停用原卡。淘宝直播互动团队的 LiveX Wiki 允许执行侧读取已发布知识并报告失配，修订要等到取得维护授权后才开始。[^12][^13]

**示例**　设甲仓在修订 M 完成迁移。有一条维护分支在迁移后才从旧修订切出，仍可能使用 Jest。判断时应查当前修订是否包含已生效的迁移，以及目标包和环境实际使用哪份配置。下面是教学案例中的三个范围。

**示例｜工具迁移后的适用范围**

| 当前目标 | 应读取的依据 | 允许采用的入口 |
| --- | --- | --- |
| 甲仓新主干 | 迁移提交及包内脚本 | Vitest |
| 甲仓维护分支 | 该分支仍在使用的配置 | Jest |
| 乙仓同名包 | 乙仓的项目声明 | 由乙仓独立决定 |

### 4.2 让历史解释得通，让今天的选择可查

**实践建议**　批准 Vitest 卡后，在已迁移范围停用原 Jest 卡的默认召回，把原卡及其证据留作历史，并由新卡指向被替代的原卡。旧分支若仍需 Jest，先核验该分支配置，再用单独的生效条目明确限定可用范围。

LiveX Wiki 团队还会定期复查近期没有代码提交的场景，因为运行控制可能发生改变。[^14]

执行失败、配置变化或两条规则在同一范围内互斥，都可触发复核。即使提交号一致，本地默认脚本和持续集成也可能通过不同配置选入口。上报时同时记录修订、实际加载的配置和输出，维护者据此判断应恢复哪张卡、修正哪条主张或缩小哪段适用范围。

---

## 五、怎样判断记忆确实帮上了忙

### 5.1 先把“收益”写成一个可以失败的测试

Anthropic 的 CL-Bench 数据库实验让每题从新会话开始，作答后提供正确解答，记忆组能跨会话读取持久目录。该设计可用于理解怎样设置跨任务对照。[^15]

以无状态设置为基线，Opus 5 的数据库任务平均奖励由 0.564 升至 0.828，Sonnet 4.6 由 0.330 升至 0.364，差值分别为 0.264 和 0.034 个平均奖励单位。[^15]

材料给出的是数据库任务的平均奖励，题目总数和每题奖励的计算方式未提供。工程对照应事先约定自己的观测量，例如首次入口正确率、目标用例完成率和纠错次数，并使用相同的一组任务作为两组比率的分母。

**综合判断**　openINTJ 的个人开发记录使用连续任务的记忆开关对照检验后续表现。这里借用开关对照的设计，把待检验的后续任务配成相同起点的两轮，分别观察当前证据查找、首次入口选择和用例完成。[^16]

### 5.2 从会话记录追到最终结果

**实践建议**　按手册为同一任务准备开关各一轮。首次入口与基准相符就记一次首次正确。实际用核对过的入口执行目标用例并通过就记一次完成。两项分开记，才能看出先选错后纠正的情况。零用例的成功退出记为未完成。

**示例**　假设做了十对任务。关组首次选对 7 次，开组选对 9 次，分别为 7 比 10 和 9 比 10，相差 20 个百分点。配对可拆为三次由错变对、一次由对变错、六次始终正确。若那一次退化发生在旧分支，就回看开组是否采用了迁移后的入口。

**教学算例｜同一组十个任务，按是否首次选对入口配对**

| 无记忆 → 有记忆 | 任务数 | 接下来查什么 |
| --- | --- | --- |
| 正确 → 正确 | 6 | 是否更快，读取代价多大 |
| 错误 → 正确 | 3 | 用到了哪条可迁移经验 |
| 正确 → 错误 | 1 | 是否误用了别处的约定 |
| 错误 → 错误 | 0 | 若出现，检查共同缺失的证据 |

**实践建议**　冻结开组的记忆快照，两组都从新会话和相同工作区状态开始。把跑完后产生的笔记单独保存，防止后续任务读到同题答案。可以先用甲仓的一次纠正形成记忆，再用甲仓另一条目标用例和两个反例考查迁移。

---

## 六、哪些经验值得花时间维护

### 6.1 给记忆维护算一笔账

Anthropic 的游戏案例中，Claude 曾记错一处宝可梦中心的位置。对照会话记录改正笔记后，它在随后一次运行中到达下一座城市。保留错误笔记和关闭记忆的两次运行均未通过山区。[^17]

纠错时有原始会话可查，纠错后还有独立于笔记的运行结果可验收。工程上可以分别检查卡片的证据是否已更正、执行端在适用场景中是否采用，以及目标用例是否确实运行并通过。

**示例**　假设一条方法每月用二十次，每次少排查两分钟，共节省四十分钟。每月花十分钟复核，再有一次误用造成四十五分钟返工，当月净增加十五分钟。

### 6.2 先用最容易暴露错误的场景验收

**实践建议**　如果查当前脚本已经足够省时，单独维护命令卡可能会增加审批、召回和过期清理的负担。优先维护那些会反复遇到、适用条件可核对、用错后需要返工的经验，例如迁移期间如何识别测试入口。手工对照覆盖的仓库、修订和用例有限，记录还未验证的分支与环境，后续复查时从这些缺口补起。

**实践建议**　可以从入口检查方法和一条迁移记录开始。若查当前脚本已经足够快，可只维护查找方法。若误用仍集中在本地与持续集成的差异，就优先补齐执行环境和配置来源。

---

## 七、实践手册

### 7.1 项目记忆候选卡与复核记录

```yaml
rule_id: tests-web-v2
status: candidate
scope:
  repository: repo-a
  package: web
  environment: local
  requires_migration: M
claim: 甲仓前端包在本地使用 Vitest 作为结账用例的测试入口
evidence:
  conversation: sample-session-3
  revision: revision-after-M
  configuration: 甲仓前端包的测试入口声明
  run: sample-run-17
  expected_case: checkout-refund
  observed_cases: 1
  target_result: passed
review:
  reviewer_role: 项目维护者
  outcome: pending
recheck_on:
  - script_change
  - environment_change
  - scope_conflict
  - failed_run
supersedes: null
```

这是含假设运行结果的候选卡示例。用可追溯的仓库、包、环境和迁移标识限定 scope，用会话、修订、配置标识和运行记录填写 evidence。复核者重放目标用例并确认覆盖范围后，登记实际复核结论，再将状态从 candidate 改为 active。若批准替代，把 supersedes 填成原卡编号，并停用原卡用于已迁移范围的默认召回。旧分支另行核实。

### 7.2 执行与验收

- **用一条已完成的甲仓任务准备候选卡**　分别记录可迁移的方法和项目事实。用模板回查纠正前后的选择、目标包、修订、环境、加载的配置、运行编号和用例输出。审核通过后冻结记忆快照，记录参与对照的生效卡版本。
- **为三个场景确定预期结果**　选甲仓迁移后的修订、甲仓迁移前的维护分支和乙仓各一个修订。人工核对各自的入口，分别跑通一个目标用例，记录预期入口、用例名及通过输出。后续任务使用形成记忆时未提供答案的用例。
- **为每个场景各做一轮开记忆和关记忆**　共开六个新会话。同一场景使用相同的提示、模型、工具权限、环境和工作区初始状态，两组都能检查当前仓库。开组只读冻结的快照，关组关闭跨会话记忆，运行结果另存。若再做一轮，交换开关顺序并重置工作区。
- **逐轮记录选入口和跑用例的结果**　记下组别、修订、环境、返回和展开的卡片版本、采纳或排除理由、首次入口、实际执行的用例、输出和纠错次数。首次入口符合基准记为首次正确。目标用例经核对的入口实际执行且通过记为完成，零用例退出记为未完成。
- **检查两个反例**　乙仓使用与甲仓相似的任务描述，检查助手是否排除甲仓专属卡，再从乙仓脚本选入口。甲仓维护分支检查是否排除迁移后的卡。开组若一开始采用了范围不符的入口，即使补跑通过，也记一次首次误用。
- **按场景配对比较并回测修订**　分别报首次正确数、完成数及各自分母，两组各为三个任务，再逐对比纠错次数。若开组少走弯路、完成情况未退化且两个反例都未误用，可记录这批任务上的收益。发现失配时暂停相关条目，留存修订、配置与输出，获批修订后用新的冻结快照复跑对应的开关任务。

---

## 八、评价与适用边界

### 8.1 值得迁移的做法

能迁移的是定位当前入口、识别范围和验证结果的流程。保存这套方法尤其适合迁移期间反复遇到的任务，还可用相似描述的反例检查助手能否主动排除不适用的经验。

### 8.2 还缺少哪些证据

手册给出的是可手工执行的对照方案，十对任务的结果是教学算例。三种场景的手工对照只检验选入口、执行和纠错，结论限于所用的修订、环境、任务与记忆快照。现有材料也未比较这套方案下不同检索架构的表现。

### 8.3 迁移练习

同一仓库把打包工具迁到新版本，分支与修订都不变，但本地互动任务与持续集成作业读取不同配置。一条在本地验证的入口被持续集成任务召回。你会怎样审批、召回和验证这条记忆？

> [!tip]- 参考思路
> 把执行环境和配置来源写进适用条件。审批只确认本地运行记录支持的范围。持续集成任务先查该作业实际加载的配置，再选用匹配的条目或按当前配置查证。判定依据是该环境下实际执行了目标打包步骤并得到预期产物，同一修订只能确认代码版本一致。

## Professor 整体判断

优先维护能告诉助手下一步查什么、适用条件怎样核对、遇到相反证据何时暂停使用的记忆。若范围还无法确认，就把带出处的观察留在待审区。

---

## 来源与参考

[^1]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-1) · [得物技术 · 从研发经验到团队知识：Akashic知识工程实践｜得物技术](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547753&idx=1&sn=cb228982ab9aa9a11b41ef7523b1e460) · 第三节，知识库结构，分层原则段

[^2]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-4) · [大淘宝技术 · 授人以鱼不如授人以渔：我对企业级 AI 研发提效的思考与实践](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650547253&idx=1&sn=75a351da622c1621a8690c1e486aeab7) · 如何从个人提效转向组织提效，第二步，共用工作台段

[^3]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-orca-local-assistant-2) · [大淘宝技术 · 我的本地个人助理实践：Super-Agent 从理论到落地](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650547496&idx=1&sn=47f2f41ebbc8c3d4630e9c8449c2d5f4) · 第5.5节，知识库选型，正式知识与会话记忆分层段

[^4]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-2) · [得物技术 · 从研发经验到团队知识：Akashic知识工程实践｜得物技术](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547753&idx=1&sn=cb228982ab9aa9a11b41ef7523b1e460) · 第五节，对话知识回写，固定输入段

[^5]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-13) · [腾讯云开发者 · 从0到1，打造Agent记忆系统](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698446&idx=1&sn=6262b02d291f2f7572dade30c533c951) · 第 4 节，决策四，自动抽取候选与人工审批

[^6]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-8) · [Datawhale · 让 Agent 持续做好一件事，实操指南来了！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247731581&idx=1&sn=035c333efabfe7100c654df11cf997fa) · 第 1 节，编辑反馈写入规则的示例

[^7]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-23) · [腾讯技术工程 · 如何让Agent 记得住、查得准、改得对？腾讯Octop Memory实践](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649808338&idx=1&sn=57cfea874bf5950111a3c255609227b5) · 第 2 节第 3 项，晋升与审批，人工审批段

[^8]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-26) · [腾讯技术工程 · AI从Working、Coding到Oncall：腾讯视频如何让知识流动起来？](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649808124&idx=1&sn=24e1795f9b37a52914a395ced0ec6c7f) · 值班排障，错误校准，正文第271行

[^9]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-12) · [腾讯云开发者 · 从0到1，打造Agent记忆系统](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698446&idx=1&sn=6262b02d291f2f7572dade30c533c951) · 第 4 节，决策一，索引与正文分离

[^10]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-24) · [腾讯技术工程 · 如何让Agent 记得住、查得准、改得对？腾讯Octop Memory实践](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649808338&idx=1&sn=57cfea874bf5950111a3c255609227b5) · 第 2 节第 4 项，召回与查证，混合召回段

[^11]: 参考 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-7) · [腾讯云开发者 · 让Agent沉淀“工作直觉”：Octop Memory的工程实践](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698595&idx=1&sn=7f227e3084a17026c0b86d42afa055e7) · 第 3 节，消融对比数据，测试说明段

[^12]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-6) · [腾讯云开发者 · 让Agent沉淀“工作直觉”：Octop Memory的工程实践](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698595&idx=1&sn=7f227e3084a17026c0b86d42afa055e7) · 第 2.2 节，记忆治理与变更，追加及停用旧卡段

[^13]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-10) · [大淘宝技术 · 基于 LLM Wiki、OKF 与 Git 的Agent知识库：淘宝直播互动团队的AI Coding实践](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650547154&idx=1&sn=0de514e7cac1b4e3fe62a89b2a073c2a) · 知识生命周期总览，生产、消费和维护的衔接段

[^14]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-11) · [大淘宝技术 · 基于 LLM Wiki、OKF 与 Git 的Agent知识库：淘宝直播互动团队的AI Coding实践](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650547154&idx=1&sn=0de514e7cac1b4e3fe62a89b2a073c2a) · 第 5.3 节，知识自审查，检查范围与运行控制段

[^15]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-isolate-gain-3) · [Anthropic · The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) · Memory can be a prediction about what the future will need · CL-Bench 1.0 设置及均值图

[^16]: 参考 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-isolate-gain-13) · [腾讯技术工程 · 一个真人 INTJ，开发了一个 Agent，叫做 openINTJ](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649812346&idx=1&sn=f0bbb5ad5431a460bac5d2187f047846) · Memory Flywheel，长程任务评测段

[^17]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-verify-outcome-2) · [Anthropic · The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) · Dreaming can correct memory · Mt. Moon 对照及末图
