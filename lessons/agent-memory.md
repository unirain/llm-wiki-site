# Agent 记忆，何时该相信上次的经验？

Wiki 3.0.39 · 2026-12-30

> [!abstract] 摘要
> 当智能体要跨会话或跨仓库重用研发经验时，可以用记忆缩小查证范围。是否采纳一条记忆，取决于它的适用条件、当前仓库的配置和实际运行反馈。

假设甲仓从 Jest 迁到 Vitest，同事在一次会话中纠正了智能体，随后目标测试通过。下一次在乙仓做类似改动，智能体召回甲仓的新命令并直接运行，提示找不到对应脚本。乙仓仍用 Jest，而甲仓迁移前的旧分支也仍有维护任务。

## 1. 一次成功能留下什么

**示例**　甲仓这次通过测试，能确认的是那次运行使用的修订、环境和测试入口可以配合完成目标任务。把这段经历缩成团队现在都用 Vitest，下一次遇到相似任务就可能命中同一句话，却丢掉决定它是否适用的仓库和版本。

得物的 Akashic 把可跨任务使用的知识与会随代码变化的实现约束放在不同层。淘天交易业务技术团队的共用工作台支持替换底层执行智能体，并在不同工具之间复用团队积累的业务规则和经验。[^1][^2]

**实践建议**　从会话和运行记录里提取两类内容。把先查当前仓的测试入口再运行目标用例写成可复用的做法，把甲仓采用的具体测试入口留作仓库级事实。遇到工具纠正时，记录纠正前后的选择和可观察到的结果，便于下一次区分配置变化与临时修复。


## 2. 候选经验何时能进入正式记忆

得物在提炼和复核研发对话的候选知识时，两步使用同一份会话快照，并固定源码和已有知识的版本。腾讯云开发者刊载的一项个人插件实践则把模型抽出的内容先存入候选表，经人工明确批准后才纳入正式记忆。[^3][^4]

**实践建议**　甲仓的候选卡应写明哪次会话发现入口变化、在哪个修订上验证、跑了哪些用例、观察到了什么。审批者对照当时的脚本和运行记录，检查迁移是否只覆盖部分测试，以及卡片是否把临时设置写成了常规要求。适用范围含糊或验证记录缺失时，留在待审区并写明要补查的内容。


## 3. 接到新任务时应该读哪条记忆

腾讯云开发者刊载的个人记忆插件把索引与正文分开，由模型按需读取正文。Octop Memory 的混合召回则允许宿主在回合开始前预取少量核心约定，复杂分支或追问再由智能体进一步查证。[^5][^6]

**实践建议**　先识别任务所在仓库、当前修订和目标测试，再从索引筛选适用的记忆。索引可保留仓库、适用版本、状态和用途。找到命中后读正文里的前置条件与验证依据。乙仓的问题即使和甲仓很像，也只应借用先检查测试入口的做法。查不到适用条目时，直接沿当前仓库声明的测试入口查起。


## 4. 迁移后如何处理旧规则

Octop Memory 的一项工程实践在规则变化时写入一张替代卡，并停用原卡。淘宝直播互动团队的 LiveX Wiki 允许执行侧读取已发布知识并报告失配，修订要等到取得维护授权后才开始。[^7][^8]

**实践建议**　把甲仓的 Vitest 条目用于迁移生效后的范围，让旧 Jest 条目退出这个范围内的日常召回。若甲仓旧分支仍在维护，就为它保留明确限于旧分支的有效条目。用替代关系记录迁移依据和生效版本。运行结果与记忆冲突时，先记录当前修订、配置和输出，交由维护者核查是否要更改适用范围或替换规则。


## 5. 怎样判断记忆确实帮上了忙

Anthropic 的 CL-Bench 数据库实验让每题从新会话开始，作答后给出正确解答，并允许记忆组跨会话读取持久目录。该设置把前序答题和后续可读取的记录联系起来，为设计跨任务对照提供了一个例子。[^9]

**实践建议**　先由维护者按各仓当前配置定好正确入口和要运行的用例，再让开关两组从同一状态开始。记录首次选中的入口、是否命中目标用例、结果和纠错次数。拿到零用例的成功退出也应判为未完成。乙仓和甲仓旧分支都要纳入对照，观察开组会不会因一条看似相关的记忆多走弯路。


## 6. 哪些经验值得花时间维护

Anthropic 的游戏案例中，Claude 曾记错一处补给点的位置。对照会话记录改正笔记后，它在随后一次运行中到达下一座城市。保留错误笔记和关闭记忆的两次运行均未通过山区。[^10]

**实践建议**　如果查当前脚本已经足够省时，单独维护命令卡可能会增加审批、召回和过期清理的负担。优先维护那些会反复遇到、适用条件可核对、用错后需要返工的经验，例如迁移期间如何识别测试入口。手工对照覆盖的仓库、修订和用例有限，记录还未验证的分支与环境，后续复查时从这些缺口补起。

## 实践手册

- **确定每个场景的预期结果**　选定甲仓新版本、甲仓迁移前维护分支和乙仓各一个修订。人工核对各自声明的入口，并跑通一个目标用例，记下预期入口、用例名和通过结果。
- **准备同一起点的两组会话**　每个场景分别新开两个会话，使用相同的任务提示、模型、工具和环境。开组可读取相同的已审批记忆快照，关组关闭跨会话记忆，两组均可查当前仓库。每轮从相同的工作区状态开始，不把结果写回快照。
- **记录首次选择与实际运行**　逐轮记下召回的条目版本、首次选择的入口、实际运行的用例、结果和纠错次数。入口与基准相符且目标用例运行并通过，才计为完成。
- **检查相似任务的反例**　让乙仓任务沿用甲仓任务的描述，只替换仓库。开组若采用仅适用于甲仓的入口，即使后来修正，也记为首次误用。甲仓旧分支同样检查是否误用了迁移后的入口。
- **对照结果并复核失配条目**　按场景并排核对完成情况与纠错次数。开组若在甲仓新版本少走弯路，且两个反例均未增加误用，才能记录为这组任务上的收益。若有失配，提交复核并在修订后复跑对应场景。

## 迁移练习

同一仓库把打包工具迁到新版本，分支与修订都不变，但本地互动任务与持续集成作业读取不同配置。一条在本地验证的入口被持续集成任务召回。你会怎样审批、召回和验证这条记忆？

> [!tip]- 参考思路
> 把执行环境和配置来源写进适用条件。审批只确认本地运行记录支持的范围。持续集成任务先查该作业实际加载的配置，再选用匹配的条目或按当前配置查证。判定依据是该环境下实际执行了目标打包步骤并得到预期产物，同一修订只能确认代码版本一致。

## 来源与参考

[^1]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-1) · [得物技术 · 从研发经验到团队知识：Akashic知识工程实践｜得物技术](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547753&idx=1&sn=cb228982ab9aa9a11b41ef7523b1e460) · 第三节，知识库结构，分层原则段

[^2]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-4) · [大淘宝技术 · 授人以鱼不如授人以渔：我对企业级 AI 研发提效的思考与实践](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650547253&idx=1&sn=75a351da622c1621a8690c1e486aeab7) · 如何从个人提效转向组织提效，第二步，共用工作台段

[^3]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-2) · [得物技术 · 从研发经验到团队知识：Akashic知识工程实践｜得物技术](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547753&idx=1&sn=cb228982ab9aa9a11b41ef7523b1e460) · 第五节，对话知识回写，固定输入段

[^4]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-13) · [腾讯云开发者 · 从0到1，打造Agent记忆系统](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698446&idx=1&sn=6262b02d291f2f7572dade30c533c951) · 第 4 节，决策四，自动抽取候选与人工审批

[^5]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-12) · [腾讯云开发者 · 从0到1，打造Agent记忆系统](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698446&idx=1&sn=6262b02d291f2f7572dade30c533c951) · 第 4 节，决策一，索引与正文分离

[^6]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-24) · [腾讯技术工程 · 如何让Agent 记得住、查得准、改得对？腾讯Octop Memory实践](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649808338&idx=1&sn=57cfea874bf5950111a3c255609227b5) · 第 2 节第 4 项，召回与查证，混合召回段

[^7]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-6) · [腾讯云开发者 · 让Agent沉淀“工作直觉”：Octop Memory的工程实践](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698595&idx=1&sn=7f227e3084a17026c0b86d42afa055e7) · 第 2.2 节，记忆治理与变更，追加及停用旧卡段

[^8]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-agent-knowledge-maintenance-10) · [大淘宝技术 · 基于 LLM Wiki、OKF 与 Git 的Agent知识库：淘宝直播互动团队的AI Coding实践](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650547154&idx=1&sn=0de514e7cac1b4e3fe62a89b2a073c2a) · 知识生命周期总览，生产、消费和维护的衔接段

[^9]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-isolate-gain-3) · [Anthropic · The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) · Memory can be a prediction about what the future will need · CL-Bench 1.0 设置及均值图

[^10]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-verify-outcome-2) · [Anthropic · The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) · Dreaming can correct memory · Mt. Moon 对照及末图
