---
title: "Agent 记忆，何时该相信上次的经验？"
tags: ["agents", "agent-memory", "knowledge-engineering", "evaluation"]
created: 2026-12-30
updated: 2026-12-30
source: "https://unirain.github.io/llm-wiki-site/lessons/agent-memory.html"
wiki_version: "3.0.39"
---

# Agent 记忆，何时该相信上次的经验？

> [!abstract] 摘要
> 当智能体要跨会话或跨仓库重用研发经验时，可以用记忆缩小查证范围。是否采纳一条记忆，取决于它的适用条件、当前仓库的配置和实际运行反馈。

假设甲仓从 Jest 迁到 Vitest，同事在一次会话中纠正了智能体，随后目标测试通过。下一次在乙仓做类似改动，智能体召回甲仓的新命令并直接运行，提示找不到对应脚本。乙仓仍用 Jest，而甲仓迁移前的旧分支也仍有维护任务。

首次阅读从第一节开始。动手时可直接查 [[#7.1 项目记忆卡与复核记录|模板]] 和 [[#7.2 执行与验收|检查步骤]]。实际案例的原文列在 [[#来源与参考|文末脚注]]。

---

## 一、一次成功能留下什么

### 1.1 记忆从哪一次决策开始

先把任务倒回昨天。甲仓的前端包刚从 Jest 迁到 Vitest。助手读了一份旧说明，跑错了命令。维护者指给它新的测试脚本，它改用脚本，终于跑通了那条失败用例。假如今天它能在新会话里直接选对命令，你会把这算作记忆的功劳吗？

先别看结果，查它在选命令之前读了什么。它可能翻到了新提交的脚本，也可能想起了上次的纠正。两条路径能产生完全相同的动作。要讨论跨会话记忆，至少得指出一条过去留下的记录，以及这条记录怎样改变了今天的选择。

**示例**　甲仓这次通过测试，能确认的是那次运行使用的修订、环境和测试入口可以配合完成目标任务。把这段经历缩成团队现在都用 Vitest，下一次遇到相似任务就可能命中同一句话，却丢掉决定它是否适用的仓库和版本。

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:20px 0;color:#e7e3f0;font-family:-apple-system,BlinkMacSystemFont,Segoe UI,sans-serif"><div style="flex:1 1 184px;border-top:3px solid #c9b8ff;border-radius:10px;padding:16px 15px;background:#1e1b2e;min-width:0;box-sizing:border-box"><div style="color:#c9b8ff;font-size:15px;font-weight:650;margin-bottom:6px">事件</div><div style="font-size:14px;line-height:1.75">昨晚更换入口后用例通过</div><div style="font-size:13px;color:#cbc6d8;line-height:1.65;margin-top:8px;padding-top:9px;border-top:1px solid #ffffff26">回看该次运行的日志</div></div><div style="flex:1 1 184px;border-top:3px solid #7fd0c0;border-radius:10px;padding:16px 15px;background:#2d2844;min-width:0;box-sizing:border-box"><div style="color:#7fd0c0;font-size:15px;font-weight:650;margin-bottom:6px">项目事实</div><div style="font-size:14px;line-height:1.75">甲仓前端包已用 Vitest</div><div style="font-size:13px;color:#cbc6d8;line-height:1.65;margin-top:8px;padding-top:9px;border-top:1px solid #ffffff26">再查目录、修订和脚本</div></div><div style="flex:1 1 184px;border-top:3px solid #fbbf24;border-radius:10px;padding:16px 15px;background:#1e1b2e;min-width:0;box-sizing:border-box"><div style="color:#fbbf24;font-size:15px;font-weight:650;margin-bottom:6px">可迁移方法</div><div style="font-size:14px;line-height:1.75">先定位目标包的测试入口</div><div style="font-size:13px;color:#cbc6d8;line-height:1.65;margin-top:8px;padding-top:9px;border-top:1px solid #ffffff26">换仓库验证方法是否有效</div></div></div>

### 1.2 怎样区分事实、经验与偏好

得物的 Akashic 把可跨任务使用的知识与会随代码变化的实现约束放在不同层。淘天交易业务技术团队的共用工作台支持替换底层执行智能体，并在不同工具之间复用团队积累的业务规则和经验。[^1][^2]

这里有个容易忽视的层次。开发者说“这回先跑单测”，表达的是当次任务的优先级。脚本声明了 Vitest，描述的是一个目录在某个修订上的事实。“进陌生项目先核对脚本”才是一条有机会跨仓复用的方法。这三句话可能来自同一段聊天，却各自需要不同的验证方式和保存期限。

Orca Bot 的实践把正式知识和临时会话记忆分开存放，目的是减少零散对话对正式知识检索排序的干扰。[^3]

**实践建议**　从会话和运行记录里提取两类内容。把先查当前仓的测试入口再运行目标用例写成可复用的做法，把甲仓采用的具体测试入口留作仓库级事实。遇到工具纠正时，记录纠正前后的选择和可观察到的结果，便于下一次区分配置变化与临时修复。

---

## 二、候选经验何时能进入正式记忆

### 2.1 把一句纠正还原成可以核实的主张

把原话“我们已经切到 Vitest 了”交给另一个同事。他很可能会追问“我们”指谁、“切到”从哪天开始、哪些包还没切完。记忆系统也要保留这些疑问。一张看起来完整的卡片如果没有记录适用范围，后续助手只好替作者做一次猜测。

得物在提炼和复核研发对话的候选知识时，两步使用同一份会话快照，并固定源码和已有知识的版本。腾讯云开发者刊载的一项个人插件实践则把模型抽出的内容先存入候选表，经人工明确批准后才纳入正式记忆。[^4][^5]

可以给提炼过程留两份东西。一份是不可变的依据，例如一次运行的编号、提交号和配置位置。另一份是可以修改的判断，例如这次证据是否足以批准一条项目规则。这样下周代码又变了，审核者仍能回答两个不同的问题，原结论当时是否正确，以及今天是否还能用。

![候选记忆经证据复核后生效，冲突时暂停使用，旧卡被替代后保留历史](https://unirain.github.io/llm-wiki-site/lessons/figures/agent-memory-approval.png)

### 2.2 审批究竟在判断什么

Datawhale 的持续任务示例用同一问题两次被驳回来触发规则记录。Octop Memory 的后台提炼还区分自动晋升与人工待审。关闭自动晋升，或者候选因证据冲突被挂起时，仍需人工确认。[^6][^7]

试着给“所有仓库都改用 Vitest”做一次审查。两次纠正如果都发生在甲仓的同一个包里，只能提高你对这个局部事实的信心。它们没有增加对乙仓的覆盖面。审核者可以批准“甲仓前端包在迁移后的版本使用新脚本”，同时驳回那条全局规则。两次操作都保留原来的会话编号。

**实践建议**　甲仓的候选卡应写明哪次会话发现入口变化、在哪个修订上验证、跑了哪些用例、观察到了什么。审批者对照当时的脚本和运行记录，检查迁移是否只覆盖部分测试，以及卡片是否把临时设置写成了常规要求。适用范围含糊或验证记录缺失时，留在待审区并写明要补查的内容。

---

## 三、接到新任务时应该读哪条记忆

### 3.1 按任务缩小范围，再比较相似度

假设甲仓和乙仓都有一个叫 checkout 的前端包。用户只说“再跑一次结账测试”，按用词检索会发现甲仓那张卡非常相似。如果相似度已经决定了命令，助手就会在乙仓重演昨天的错误。把仓库、目标目录和执行环境放到查询前面，能更早排除这种误用。

腾讯云开发者刊载的个人记忆插件把索引与正文分开，由模型按需读取正文。Octop Memory 的混合召回则允许宿主在回合开始前预取少量核心约定，复杂分支或追问再由智能体进一步查证。[^8][^9]

拿乙仓举例。助手先读到两条记录的摘要，一条是通用的“检查目标包脚本”，一条是只在甲仓有效的命令。前者留下，后者直接排除。随后它读取乙仓自己的配置，发现此处仍由 Jest 执行。即使两个仓库的测试文件同名，决定也不会跟着标题走。

![开发者要求验证乙仓，索引排除甲仓约定，助手读取当前脚本后再执行测试](https://unirain.github.io/llm-wiki-site/lessons/figures/agent-memory-recall.png)

### 3.2 检索命中之后还有一次决策

**实践建议**　先识别任务所在仓库、当前修订和目标测试，再从索引筛选适用的记忆。索引可保留仓库、适用版本、状态和用途。找到命中后读正文里的前置条件与验证依据。乙仓的问题即使和甲仓很像，也只应借用先检查测试入口的做法。查不到适用条目时，直接沿当前仓库声明的测试入口查起。

把一次调用分成四个可观察的动作。检索返回哪几张卡，实际展开哪张卡，模型为什么采用或放弃它，最后运行了哪条命令。只记录命中率，会把“读到后发现不适用”混进“成功采用”。在乙仓的例子里，拒绝一张相关但越界的卡恰恰是正确表现。

Octop Memory 的召回对照中，题目包括 26 道有答案题和 6 道无答案题，并设置了两种规模的干扰记忆。[^10]

给自己的检索测试加一道无答案题。例如全库只有甲仓记录，却问“乙仓使用哪种测试工具”。如果助手能先说明现有笔记没有依据，再查当前配置，就同时展示了检索边界和补证能力。

---

## 四、迁移后如何处理旧规则

### 4.1 过期、写错和只适用于别处

同一条命令失效，可能有三种原因。昨天写入时抄错了包名，需要纠正原事实。命令过去确实能用，后来迁移了框架，需要补上失效条件。命令今天仍能用，只是只对旧分支有效，需要收窄范围。把这三种情况都处理成“删除旧卡”，会让维护旧版本的人失去仍然正确的依据。

Octop Memory 的一项工程实践在规则变化时写入一张替代卡，并停用原卡。淘宝直播互动团队的 LiveX Wiki 允许执行侧读取已发布知识并报告失配，修订要等到取得维护授权后才开始。[^11][^12]

设甲仓在修订 M 切换了工具。把适用性写成“创建时间晚于周二”会误伤一条周三才从旧版本切出的维护分支。判断时要看这次构建有没有包含那次迁移，并复核目标目录使用的配置。下面三条规则可以同时成立。

**示例｜工具迁移后的适用范围**

| 当前目标 | 应读取的依据 | 允许采用的入口 |
| --- | --- | --- |
| 甲仓新主干 | 迁移提交及包内脚本 | Vitest |
| 甲仓维护分支 | 该分支仍在使用的配置 | Jest |
| 乙仓同名包 | 乙仓的项目声明 | 由乙仓独立决定 |

### 4.2 让历史解释得通，让今天的选择可查

**实践建议**　把甲仓的 Vitest 条目用于迁移生效后的范围，让旧 Jest 条目退出这个范围内的日常召回。若甲仓旧分支仍在维护，就为它保留明确限于旧分支的有效条目。用替代关系记录迁移依据和生效版本。运行结果与记忆冲突时，先记录当前修订、配置和输出，交由维护者核查是否要更改适用范围或替换规则。

LiveX Wiki 团队还会定期复查近期没有代码提交的场景，因为运行控制可能发生改变。[^13]

因此，记录提交号之外还要记录环境差异。开发机走默认脚本，持续集成可能通过环境变量切换入口。可以让实际执行失败、配置发生变更、读到两条互斥规则这三类事件触发复核。收到冲突报告时先缩小适用范围，等证据补齐再扩大范围，历史记录继续承担解释旧任务的作用。

---

## 五、怎样判断记忆确实帮上了忙

### 5.1 先把“收益”写成一个可以失败的测试

Anthropic 的 CL-Bench 数据库实验让每题从新会话开始，作答后给出正确解答，并允许记忆组跨会话读取持久目录。该设置把前序答题和后续可读取的记录联系起来，为设计跨任务对照提供了一个例子。[^14]

该数据库任务中，Opus 5 的平均奖励由 0.564 升至 0.828，Sonnet 4.6 由 0.330 升至 0.364。两组差值分别是 0.264 和 0.034。[^14]

两组数字的单位是各自任务的平均奖励。把差值直接当成编码成功率的提升，或者当成所有模型的预期收益，都会跳过实验条件。换到我们自己的任务，可以把目标写得更具体些。开记忆之后，首次选错入口的次数是否减少，目标用例的实际完成数有没有下降？

**教学算例｜同一组十个任务，按是否首次选对入口配对**

| 无记忆 → 有记忆 | 任务数 | 接下来查什么 |
| --- | --- | --- |
| 正确 → 正确 | 6 | 是否更快，读取代价多大 |
| 错误 → 正确 | 3 | 用到了哪条可迁移经验 |
| 正确 → 错误 | 1 | 是否误用了别处的约定 |
| 错误 → 错误 | 0 | 若出现，检查共同缺失的证据 |

### 5.2 从会话记录追到最终结果

**实践建议**　先由维护者按各仓当前配置定好正确入口和要运行的用例，再让开关两组从同一状态开始。记录首次选中的入口、是否命中目标用例、结果和纠错次数。拿到零用例的成功退出也应判为未完成。乙仓和甲仓旧分支都要纳入对照，观察开组会不会因一条看似相关的记忆多走弯路。

想象做了十对任务。无记忆组有七次首次选对，记忆组有九次。差值看似不错，但把配对记录展开，可能出现三次由错变对、一次由对变错、六次一直正确。那一次退化假如发生在旧分支，正好暴露了作用域问题。只报总数就会把有价值的错误冲掉。

重新测试时冻结记忆快照。如果第一轮结束后记忆组读到了针对同一道题的标准答案，第二轮测到的就混入了直接复用答案的收益。可以把训练用的纠正放在甲仓，把检验迁移的任务放到乙仓和旧分支。先写好判定规则，再看输出。

---

## 六、哪些经验值得花时间维护

### 6.1 给记忆维护算一笔账

Anthropic 的游戏案例中，Claude 曾记错一处补给点的位置。对照会话记录改正笔记后，它在随后一次运行中到达下一座城市。保留错误笔记和关闭记忆的两次运行均未通过山区。[^15]

这个案例值得借鉴的地方有两层。纠错时有更接近原始经历的材料可查。纠错后还能检查一个独立于笔记的结果。如果我们只验收“卡片已更新”，一个始终不被召回的正确答案也会算作成功。对工程任务来说，可以把这两层写成检查项，分别由知识维护者和执行端核实。

假设某条方法每月用二十次，每次少排查两分钟，节省四十分钟。若维护者每月复核用去十分钟，另有一次误用造成四十五分钟返工，净效果是多花十五分钟。数字是假设值，作用是提醒你把一次严重误用和多次小节省放在同一张账上。

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:20px 0;color:#e7e3f0;font-family:-apple-system,BlinkMacSystemFont,Segoe UI,sans-serif"><div style="flex:1 1 184px;border-top:3px solid #c9b8ff;border-radius:10px;padding:16px 15px;background:#1e1b2e;min-width:0;box-sizing:border-box"><div style="color:#c9b8ff;font-size:15px;font-weight:650;margin-bottom:6px">只用一次</div><div style="font-size:14px;line-height:1.75">保留会话事件</div><div style="font-size:13px;color:#cbc6d8;line-height:1.65;margin-top:8px;padding-top:9px;border-top:1px solid #ffffff26">还原当时做过什么</div></div><div style="flex:1 1 184px;border-top:3px solid #7fd0c0;border-radius:10px;padding:16px 15px;background:#2d2844;min-width:0;box-sizing:border-box"><div style="color:#7fd0c0;font-size:15px;font-weight:650;margin-bottom:6px">随代码改变</div><div style="font-size:14px;line-height:1.75">留一条查找路径</div><div style="font-size:13px;color:#cbc6d8;line-height:1.65;margin-top:8px;padding-top:9px;border-top:1px solid #ffffff26">执行前回到当前配置</div></div><div style="flex:1 1 184px;border-top:3px solid #fbbf24;border-radius:10px;padding:16px 15px;background:#1e1b2e;min-width:0;box-sizing:border-box"><div style="color:#fbbf24;font-size:15px;font-weight:650;margin-bottom:6px">跨项目重复</div><div style="font-size:14px;line-height:1.75">维护可验证的方法</div><div style="font-size:13px;color:#cbc6d8;line-height:1.65;margin-top:8px;padding-top:9px;border-top:1px solid #ffffff26">定期拿反例回测</div></div></div>

### 6.2 先用最容易暴露错误的场景验收

**实践建议**　如果查当前脚本已经足够省时，单独维护命令卡可能会增加审批、召回和过期清理的负担。优先维护那些会反复遇到、适用条件可核对、用错后需要返工的经验，例如迁移期间如何识别测试入口。手工对照覆盖的仓库、修订和用例有限，记录还未验证的分支与环境，后续复查时从这些缺口补起。

给甲仓设一个很小的起点。只维护测试入口识别方法和一条迁移记录，持续记录首次采用、目标用例完成、纠正耗时与旧规则误用。等积累到足够多的新任务，再判断是否加更复杂的检索。若简单的目录筛选已经挡住绝大多数误用，就把精力放在仍然出错的环境差异上。

下面的手册把这组判断落成可以逐项复查的字段。任何尚未得到证据支持的字段都保留空缺。特别是“全团队适用”这种范围，应当由跨项目的验证结果来填。

---

## 七、实践手册

### 7.1 项目记忆卡与复核记录

```yaml
rule_id: tests-web-v2
scope:
  repository: repo-a
  package: packages/web
  environment: local
  requires_migration: M
claim: 按当前包的脚本运行 Vitest
status: candidate
evidence:
  revision: revision-after-M
  config: packages/web/package.json
  run: sample-run-17
  expected_case: checkout-refund
  observed_cases: 1
recheck_on: script_change, scope_conflict, failed_run
supersedes: null
```

示例中的 M、修订名和运行编号都要换成真实定位。先在测试工作区重放，再把状态从候选改为已审核。若迁移只覆盖了部分目录，拆成两条范围互不重叠的记录。每轮实验另存组别、卡片版本、实际采用、首次命令和目标用例结果。

### 7.2 执行与验收

- **确定每个场景的预期结果**　选定甲仓新版本、甲仓迁移前维护分支和乙仓各一个修订。人工核对各自声明的入口，并跑通一个目标用例，记下预期入口、用例名和通过结果。
- **准备同一起点的两组会话**　每个场景分别新开两个会话，使用相同的任务提示、模型、工具和环境。开组可读取相同的已审批记忆快照，关组关闭跨会话记忆，两组均可查当前仓库。每轮从相同的工作区状态开始，不把结果写回快照。
- **记录首次选择与实际运行**　逐轮记下召回的条目版本、首次选择的入口、实际运行的用例、结果和纠错次数。入口与基准相符且目标用例运行并通过，才计为完成。
- **检查相似任务的反例**　让乙仓任务沿用甲仓任务的描述，只替换仓库。开组若采用仅适用于甲仓的入口，即使后来修正，也记为首次误用。甲仓旧分支同样检查是否误用了迁移后的入口。
- **对照结果并复核失配条目**　按场景并排核对完成情况与纠错次数。开组若在甲仓新版本少走弯路，且两个反例均未增加误用，才能记录为这组任务上的收益。若有失配，提交复核并在修订后复跑对应场景。

---

## 八、评价与适用边界

### 8.1 值得迁移的做法

值得维护的是那些跨任务重复、每次都要重新解释、又能被独立观察验证的判断。项目切换时能主动拒绝旧经验，和在原项目里记住命令同样有价值。

### 8.2 还缺少哪些证据

这组实验只检查命令选择和实际执行。它没有比较向量库、图检索和纯文件搜索的性能，也没有回答哪些隐私内容应该长期保留。需要评估检索架构时，应把任务和记忆快照固定下来，单独更换检索方式。

### 8.3 迁移练习

同一仓库把打包工具迁到新版本，分支与修订都不变，但本地互动任务与持续集成作业读取不同配置。一条在本地验证的入口被持续集成任务召回。你会怎样审批、召回和验证这条记忆？

> [!tip]- 参考思路
> 把执行环境和配置来源写进适用条件。审批只确认本地运行记录支持的范围。持续集成任务先查该作业实际加载的配置，再选用匹配的条目或按当前配置查证。判定依据是该环境下实际执行了目标打包步骤并得到预期产物，同一修订只能确认代码版本一致。

## Professor 整体判断

我会把“明天出现相反证据时，怎样让这条记忆退出当前决策”写进每张记忆卡。若连这个条件都说不清，就先留一条带出处的观察，别急着把它变成通用规则。

---

## 来源与参考

[^1]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-1) · [得物技术 · 从研发经验到团队知识：Akashic知识工程实践｜得物技术](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547753&idx=1&sn=cb228982ab9aa9a11b41ef7523b1e460) · 第三节，知识库结构，分层原则段

[^2]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-4) · [大淘宝技术 · 授人以鱼不如授人以渔：我对企业级 AI 研发提效的思考与实践](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650547253&idx=1&sn=75a351da622c1621a8690c1e486aeab7) · 如何从个人提效转向组织提效，第二步，共用工作台段

[^3]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-orca-local-assistant-2) · [大淘宝技术 · 我的本地个人助理实践：Super-Agent 从理论到落地](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650547496&idx=1&sn=47f2f41ebbc8c3d4630e9c8449c2d5f4) · 第5.5节，知识库选型，正式知识与会话记忆分层段

[^4]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-2) · [得物技术 · 从研发经验到团队知识：Akashic知识工程实践｜得物技术](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547753&idx=1&sn=cb228982ab9aa9a11b41ef7523b1e460) · 第五节，对话知识回写，固定输入段

[^5]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-13) · [腾讯云开发者 · 从0到1，打造Agent记忆系统](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698446&idx=1&sn=6262b02d291f2f7572dade30c533c951) · 第 4 节，决策四，自动抽取候选与人工审批

[^6]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-8) · [Datawhale · 让 Agent 持续做好一件事，实操指南来了！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247731581&idx=1&sn=035c333efabfe7100c654df11cf997fa) · 第 1 节，编辑反馈写入规则的示例

[^7]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-23) · [腾讯技术工程 · 如何让Agent 记得住、查得准、改得对？腾讯Octop Memory实践](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649808338&idx=1&sn=57cfea874bf5950111a3c255609227b5) · 第 2 节第 3 项，晋升与审批，人工审批段

[^8]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-12) · [腾讯云开发者 · 从0到1，打造Agent记忆系统](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698446&idx=1&sn=6262b02d291f2f7572dade30c533c951) · 第 4 节，决策一，索引与正文分离

[^9]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-24) · [腾讯技术工程 · 如何让Agent 记得住、查得准、改得对？腾讯Octop Memory实践](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649808338&idx=1&sn=57cfea874bf5950111a3c255609227b5) · 第 2 节第 4 项，召回与查证，混合召回段

[^10]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-7) · [腾讯云开发者 · 让Agent沉淀“工作直觉”：Octop Memory的工程实践](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698595&idx=1&sn=7f227e3084a17026c0b86d42afa055e7) · 第 3 节，消融对比数据，测试说明段

[^11]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-6) · [腾讯云开发者 · 让Agent沉淀“工作直觉”：Octop Memory的工程实践](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698595&idx=1&sn=7f227e3084a17026c0b86d42afa055e7) · 第 2.2 节，记忆治理与变更，追加及停用旧卡段

[^12]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-10) · [大淘宝技术 · 基于 LLM Wiki、OKF 与 Git 的Agent知识库：淘宝直播互动团队的AI Coding实践](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650547154&idx=1&sn=0de514e7cac1b4e3fe62a89b2a073c2a) · 知识生命周期总览，生产、消费和维护的衔接段

[^13]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-11) · [大淘宝技术 · 基于 LLM Wiki、OKF 与 Git 的Agent知识库：淘宝直播互动团队的AI Coding实践](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650547154&idx=1&sn=0de514e7cac1b4e3fe62a89b2a073c2a) · 第 5.3 节，知识自审查，检查范围与运行控制段

[^14]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-isolate-gain-3) · [Anthropic · The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) · Memory can be a prediction about what the future will need · CL-Bench 1.0 设置及均值图

[^15]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-verify-outcome-2) · [Anthropic · The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) · Dreaming can correct memory · Mt. Moon 对照及末图
