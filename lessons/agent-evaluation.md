---
title: "分数提高了，Agent 真的变好了吗？"
tags: ["agents", "evaluation", "benchmarking", "code-review"]
created: 2026-12-30
updated: 2026-12-30
source: "https://unirain.github.io/llm-wiki-site/lessons/agent-evaluation.html"
wiki_version: "3.0.39"
---

# 分数提高了，Agent 真的变好了吗？

> [!abstract] 摘要
> 当审查助手的离线分数上升时，先用同一批任务查清评分口径、失败样本和运行波动，再决定是否进入影子验证。扩大上线范围需要更进一步的证据，确认审查者确实更容易发现并处理应修的问题。

假设团队给代码审查助手换了提示词，报告显示候选版本的离线平均分上涨。新版的评论更详尽，却偶尔没有生成平台能展示的结果。发布负责人需要决定，能否把新版交给每个变更通常只收到一次自动审查的团队。

首次阅读从第一节开始。动手时可直接查 [[#7.1 按请求保留配对记录|模板]] 和 [[#7.2 执行与验收|检查步骤]]。实际案例的原文列在 [[#来源与参考|文末脚注]]。

---

## 一、评分器认出了有用的审查意见吗？

### 1.1 把“审查得好”改成能够推翻的命题

把新版在榜单上多出来的几分暂时盖住。请一位审查者看一段退款代码。它在全额退款时更新订单状态，部分退款时只写金额。若业务规则要求部分退款也留下状态标记，这个缺陷应该能被测试触发。现在请他说清楚，什么样的评论足以让作者修掉这个问题。

**示例**　一条评论详细解释了命名风格，另一条只用两句话指出退款状态漏更新，并定位到对应分支。如果评分器偏爱写得完整的评论，让第一条得分更高，平均分就可能奖励了与审查目标关系较弱的特征。

先把评分规则拆成三个可以按证据核验的判断。评论有没有指出部分退款这条路径，能否写出触发条件，给出的修改方向是否与业务规则一致。任何一项都能在具体代码和测试上被反驳。如果只问“评论有没有帮助”，把评分器换成另一个模型时，潜在标准也可能随之改变。

![使用缺陷版和修复版双向校准评分器，漏报、误报与理由错误分别停止](https://unirain.github.io/llm-wiki-site/lessons/figures/agent-evaluation-scorer.png)

### 1.2 让评分器也参加考试

淘宝购物助手团队在购后评测中抽样核对模型判分与人工判分，分析差异后调整提示或评分标准，再重评并抽样核对。[^1]

准备一对只差一处修复的样本。缺陷版应命中，修复版应安静。再给修复版附上一条看似专业但已过期的意见。评分器若仍然奖励它，说明评分规则可能在识别评论风格。只有缺陷版和修复版同时符合预期，才值得把这个评分器用于版本比较。

**实践建议**　让审查者在看不到版本标签的情况下，核实评论指向的问题是否成立、位置是否准确、作者能否据此修正。特意抽查漏报、误报和人工与评分器分歧的样本。若规则需要调整，先在校准样本上定稿，再用同一套冻结的评分器重评两版留存输出，将评分规则的变化与助手的变化分开。

阿里的 CODA 协议还用一致率检查技能经同义改写后，同一任务的成败是否改变。[^2]

同样的思路可以拿来测评分器。保留缺陷、位置和触发条件，将同一条意见改写成简洁版与解释版。若判定反转，就能在不重新调用审查助手的情况下，定位一个措辞敏感的评分点。

---

## 二、分数覆盖了多少次实际请求？

### 2.1 一次请求怎样从统计里消失

腾讯云开发者刊载的经营分析取数案例抽取了 2000 题，其中 71 个输出结构不合规，评分程序无法读取，因此发布统计以余下 1929 题为分母。[^3]

分母往往在管道的中间被改变。请求进入队列时有一个编号，成功解析后才进入评分表。若最后一张表只保留有分数的行，查询平均值时，缺失的请求会连同它们的失败原因一起消失。更稳妥的起点是先保存一张应审请求清单，再按编号把各阶段结果接回清单。

**示例**　假设两版各接到同样的 100 个审查请求。旧版有 100 个结果可展示，其中 80 个达标。新版只有 90 个结果可展示，其中 81 个达标。只看可展示结果，达标率从 80% 升到 90%。按全部请求计算，达标率从 80% 升到 81%，同时多了 10 次没有可用结果的审查。

**教学算例｜同一百次请求，不同分母下的达标率**

<div style="margin:18px 0;padding:2px 20px 23px;border-radius:10px;color:#182724;background:#eff4f0;font:14px/1.6 -apple-system,BlinkMacSystemFont,sans-serif"><div style="margin-top:17px"><div style="display:flex;align-items:baseline;justify-content:space-between;gap:8px;flex-wrap:wrap"><b>旧版 · 可展示结果</b><span>80 / 100　<strong style="color:#788882;font-size:17px">80%</strong></span></div><div style="height:12px;border-radius:4px;overflow:hidden;background:#dce5de;margin-top:4px"><div style="height:100%;width:80%;background:#788882"></div></div></div><div style="margin-top:8px"><div style="display:flex;align-items:baseline;justify-content:space-between;gap:8px;flex-wrap:wrap"><b>新版 · 可展示结果</b><span>81 / 90　<strong style="color:#00624f;font-size:17px">90%</strong></span></div><div style="height:12px;border-radius:4px;overflow:hidden;background:#dce5de;margin-top:4px"><div style="height:100%;width:90%;background:#00624f"></div></div></div><div style="margin-top:17px"><div style="display:flex;align-items:baseline;justify-content:space-between;gap:8px;flex-wrap:wrap"><b>旧版 · 全部请求</b><span>80 / 100　<strong style="color:#788882;font-size:17px">80%</strong></span></div><div style="height:12px;border-radius:4px;overflow:hidden;background:#dce5de;margin-top:4px"><div style="height:100%;width:80%;background:#788882"></div></div></div><div style="margin-top:8px"><div style="display:flex;align-items:baseline;justify-content:space-between;gap:8px;flex-wrap:wrap"><b>新版 · 全部请求</b><span>81 / 100　<strong style="color:#00624f;font-size:17px">81%</strong></span></div><div style="height:12px;border-radius:4px;overflow:hidden;background:#dce5de;margin-top:4px"><div style="height:100%;width:81%;background:#00624f"></div></div></div></div>

### 2.2 把表面增益拆成覆盖率和条件成功率

设应审总数为 N，有可展示结果的数量是 D，真正达标的数量是 S。只要达标必须先有可展示的结果，且 D 大于零，S 除以 N 就等于 D 除以 N 乘上 S 除以 D。对于新版，两项都是九成，所以乘积只有 81%。当 D 为零时，条件达标率没有定义，应单独报告零覆盖。

再改动一个数。新版仍然能让九成可展示的评论达标，但只有 80 次请求生成了评论。80 乘以 90% 得到 72。此时条件成功率依然比旧版高十个百分点，用户实际获得的合格审查却少了八次。这个反例说明，发布判断必须绑定产品实际承担的请求范围。

**实践建议**　同报可评分数占比、可评分结果的达标率和按全部应审请求计算的达标率。候选产生的格式错误、超时和工具失败留在分母内，并分开计数。若评测设施故障让一对结果无法比较，标明原因并成对补跑。再查看逐例的改善与退步，避免总数相近时漏看关键类型的回归。

---

## 三、回放时助手看到了当时能看到的材料吗？

### 3.1 先画一条证据时间线

回放一次历史事故时，最危险的泄露可能是一条看似无害的文件名。假设测试夹具叫部分退款状态遗漏回归，答案已经写进题面。即使没有放入修复补丁，检索工具也可能从后续提交的说明里读到同样的提示。

OpenAI 回测历史事故时禁止调查者查看以往调查笔记、事故报告和先前运行结果。团队检查调查者能看到的证据，并事后核查调查记录，因为当时的指标和追踪数据可能已过期，恢复后采集的证据也可能泄露事故原因。[^4][^5]

给每个样本设一个事件时点 T，通常是审查请求到达的时间。列出当时能打开的代码、文档、工具和权限，再列出今天还能重建的部分。某份指标当时存在但今天已过期，应当作为缺失记录。把事故结束后新生成的分析补进去，实际上已经改变了题目。

**回放边界｜T 是审查请求到达的时刻**

| 证据 | 助手可见 | 独立复核可见 |
| --- | --- | --- |
| T 之前的业务规则 | 可以 | 可以 |
| T 时的代码与工具权限 | 按当时权限 | 可以 |
| T 之后的修复和复盘 | 隔离 | 用于核实判断 |
| 已经过期的追踪记录 | 标明缺失 | 核实缺失影响 |

### 3.2 把助手能看的材料与裁判能看的材料分开

**实践建议**　把每个历史变更恢复到提交审查时的状态，两版共用相同快照与工具可见范围。后续修复、人工结论等可供评分者核对的材料应隔离，助手的检索、缓存和提示示例也要检查。若当时的必要材料无法恢复，单独标明该例不可比较。改提示只用开发样本，发布用的留出样本在配置冻结后再打开，并抽查访问记录。

还有一类泄露更隐蔽。团队用失败样例修改提示词，然后在同一批样例上验证改进。即使没有直接抄答案，这批数据也已经参与了开发。可以按仓库、时间段或缺陷家族切分，避免同一修复的不同提交同时进入开发集和验收集。

如果某个样本因为追踪记录缺失被放弃，要把它留在覆盖性报告里。假如排除项全部是最复杂的跨服务变更，结论应写成“在证据能重建的单服务变更上改善”，暂时不能代表整条业务链。

---

## 四、涨分能在重复运行中站得住吗？

### 4.1 重复判分与重复推理测的是两种波动

淘宝研发场景中的稳定性实验保持被评代码不变，对来自 24 个业务需求的 769 个评测点独立评分五轮。团队报告，相比单次评测，聚合多路评测后评分波动的中位数从 6.8 分降至 2.3 分。[^6][^7]

先保存一份固定输出，请评分器独立打五次分。如果同一条评论一会儿合格、一会儿不合格，就算两版助手完全相同，也可能出现分差。再把评分规则固定，同一个变更分别让助手从空会话开始执行多次。这次变化里才包含助手自身的波动。两次实验的输入和分母都要分开保留。

Anthropic 区分两种重复成功口径。一种看给定次数内至少成功一次的概率，另一种看同样次数内每次都成功的概率。[^8]

**教学算例｜四个任务分别运行三次**

| 变更 | 第一次 | 第二次 | 第三次 |
| --- | --- | --- | --- |
| 退款 | 通过 | 通过 | 通过 |
| 运费 | 失败 | 通过 | 失败 |
| 库存 | 通过 | 通过 | 通过 |
| 优惠 | 失败 | 失败 | 通过 |

### 4.2 同一份日志怎样得到三种成功率

读下面这组假设记录。四个任务各试三次，一共有八次通过，逐次达标率为 8/12。每个任务都至少过了一次，所以按任务计的 pass@3 为 4/4。只有退款和库存三次全过，所以 pass^3 为 2/4。三种读法都能复算，但对应三种不同的交付承诺。

如果产品只把第一条评论展示给开发者，第三次重跑才得到的正确意见无法补救第一次漏报。若产品确实允许重试，仍需明确谁能识别正确结果、要不要额外调用评分器、重试是否推高尾部时延。离线知道标准答案的人可以挑出最佳结果，线上选择器未必能做到。

**实践建议**　先固定助手输出，重复评分以估计评分器的波动。再冻结评分规则，让两版助手在每个变更上独立重跑同样次数，逐轮记录成败。常规流程只交付一次自动审查时，主要看单次达标率，并标出多轮中反复失败或时好时坏的变更。只有实际流程允许重试且能识别哪次成功，才把多次中至少一次成功作为对应的验收指标。

---

## 五、怎样用实际请求验证候选版本？

### 5.1 让新旧版本看见同一份输入

淘天的推荐策略案例在影子评测中用同一批历史样本比较基线与候选，衡量效率和体验，离线筛出的候选还要经过真实流量上的线上对照。得物的资产验收案例则把试跑结果写入独立任务，以隔离真实验收单状态和审批流程。[^9][^10][^11]

淘天直播搜推团队的迁移对照先记录旧链路发给召回与打分服务的请求和结果，再在新链路的相应位置回放相同数据。[^12]

把这件事迁到代码审查。入口生成一个对照编号，记录提交、文件范围、依赖版本和模型能够调用的工具。线上版本照常发布评论。候选版本只写到独立结果表，不写工单，也不进入后续评测的检索库。这样，开发者对旧版的反馈不会立即改变候选用到的材料。

![正式版和影子版读取同一变更，只有正式版发布评论，独立复核还要抽查共同漏检](https://unirain.github.io/llm-wiki-site/lessons/figures/agent-evaluation-shadow.png)

### 5.2 先找分歧，再抽查双方都同意的案例

**实践建议**　审查助手可先在旁路接收与旧版相同的实际请求，隔离候选的评论发布、审批和状态写入。由人工抽查同一请求下两版意见的可用性，同时比较时延、失败率和重大漏报。影子输出没有交给审查者，因此通过这一关后，再做小流量线上对照，让每个入组变更只展示分配版本的评论，以评估人与助手一起工作的结果。

先看两者不一致的请求。候选独自报告的问题，可能是发现了漏报，也可能是新增误报。要用原始代码和业务规则裁决。再从双方都没有意见的样本里随机抽一批，交给看不到两版结果的人员审查，否则两个助手一起漏掉的缺陷永远没有进入评测的机会。

如果经费只够复核几十个变更，把高风险变更和普通变更分别抽样，保留每层总体数与抽样数。刻意多抽高风险样本有助于找错，但不能把抽查结果不加权地解释成生产整体的缺陷率。

---

## 六、用户做到什么才算有效，验证要付出什么？

### 6.1 把验收终点放到开发者实际完成的动作上

得物的准入准出 Agent 案例分别验收结果到达、落库、页面显示和复跑四个环节。[^13]

**实践建议**　审查场景也可逐环节核对。先确认评论显示在正确的变更上，再请审查者核实应修问题是否在合并前得到处理。以纳入对照的全部变更为统计基础，抽样复核漏掉的问题，同时记录误报带来的复核时间。评论采纳情况可以帮助定位问题，但采纳本身只能说明有人采取了行动，仍须核实实际修正。

再看一个难例。助手指出了退款问题，作者点了采纳，却只改了全额退款路径。采纳记录证明用户看到了意见，并且愿意行动。要确认部分退款的风险消失，还需要复核更新后的分支和针对该触发条件的测试。把这一步写进验收记录，才有可能区分“意见说得好”和“缺陷修得对”。

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:20px 0;color:#e7e3f0;font-family:-apple-system,BlinkMacSystemFont,Segoe UI,sans-serif"><div style="flex:1 1 138px;border-top:3px solid #c9b8ff;border-radius:10px;padding:16px 15px;background:#1e1b2e;min-width:0;box-sizing:border-box"><div style="color:#c9b8ff;font-size:15px;font-weight:650;margin-bottom:6px">01　送达</div><div style="font-size:14px;line-height:1.75">评论关联正确变更</div></div><div style="flex:1 1 138px;border-top:3px solid #7fd0c0;border-radius:10px;padding:16px 15px;background:#2d2844;min-width:0;box-sizing:border-box"><div style="color:#7fd0c0;font-size:15px;font-weight:650;margin-bottom:6px">02　可见</div><div style="font-size:14px;line-height:1.75">界面显示并能重新打开</div></div><div style="flex:1 1 138px;border-top:3px solid #fbbf24;border-radius:10px;padding:16px 15px;background:#1e1b2e;min-width:0;box-sizing:border-box"><div style="color:#fbbf24;font-size:15px;font-weight:650;margin-bottom:6px">03　成立</div><div style="font-size:14px;line-height:1.75">复核定位与触发条件</div></div><div style="flex:1 1 138px;border-top:3px solid #c9b8ff;border-radius:10px;padding:16px 15px;background:#2d2844;min-width:0;box-sizing:border-box"><div style="color:#c9b8ff;font-size:15px;font-weight:650;margin-bottom:6px">04　修复</div><div style="font-size:14px;line-height:1.75">新提交通过针对性用例</div></div></div>

### 6.2 一份能决定放量范围的报告

按场景列出每一对请求的四个结果，分别是两版都好、只有新版好、只有旧版好和两版都差。总提升来自中间两组数量的差。如果新增的一条严重漏报集中在退款路径，几十条低风险风格改进不能替团队决定这个风险可以接受。

**实践建议**　重复运行和影子流量会增加调用成本，盲审和修正核验会占用人工时间。若罕见的高影响变更样本太少，普通变更上的改善只能支持相应范围内的发布判断。预先约定主要终点、允许的退步幅度和何时回退。若当前样本还无法区分可接受的波动与实质退步，应保留原有发布范围并继续观察。

对这个例子，我会把候选保留在只读旁路，先处理十个无法展示的请求，再验证同一批问题是否仍然存在。只有失败原因、覆盖率和高风险漏报都清楚，才有理由把“分数涨了”写成一个有范围、有停止条件的上线决定。

---

## 七、实践手册

### 7.1 按请求保留配对记录

```yaml
case: partial-refund-017
input_revision: sample-before-fix
risk_group: payment
evidence_cutoff: review-opened
scorer: rubric-v3
baseline:
  displayable: true
  finding_valid: false
candidate:
  displayable: true
  finding_valid: true
  location_verified: true
  action_verified: pending
exclusion_reason: none
```

这是一条尚未确认修复的示例记录。应把定位正确计入意见质量，但暂时不能计入已修复。用独立字段区分没有评分、评分失败、问题不成立、结论待定，避免在汇总时把空值悄悄过滤。

### 7.2 执行与验收

- **确定对照范围与通过条件**　将同一批留出变更配给两版，按仓库和变更风险分层。预先写下主要终点、最小可接受改善、时延与重大漏报上限、样本量和停止条件。
- **冻结输入与评分条件**　为每个变更保存审查时点快照、工具权限与人工判定依据，分开保存答案和助手可见输入。匿名抽查判分分歧，冻结评分规则后对两版采用相同口径。
- **拆开复评与重跑**　固定输出复评以估计判分波动，再固定评分规则独立重跑两版。逐例对照，汇报总请求数、可评分数、全量达标率、失败分类和分层差异，检查改善能否在重复运行中保持。
- **验证旁路与线上终点**　确认影子运行没有发布评论或修改业务状态。通过离线与影子门槛后，小流量随机分配旧版和候选版，核对合并前修正、重大漏报和人工复核耗时，达到预定条件再扩大范围。
- **保留逐次运行和复核记录**　记录任务编号、分层、输入时点、版本配置、评分器版本、分组、轮次、可见证据、分数、失败类型、排除理由、人工判定、时延、展示状态及合并前修正结果。

---

## 八、评价与适用边界

### 8.1 值得迁移的做法

最有用的评测报告能指出该修哪个环节。只改提示词就反复遇到空评论，应先定位在生成、解析、发布还是展示环节丢失。对每个环节建立一个容易重放的失败样例，通常比再跑一次完整榜单更快。

### 8.2 还缺少哪些证据

四题三轮的例子只用来解释口径，样本量不足以估计线上可靠性。支付路径的罕见错误也很难靠普通流量平均数发现。发布时仍需按风险准备专门反例和独立复核。

### 8.3 迁移练习

维修工单助手在能被评分的历史工单上得分更高，但偶尔不生成可提交的派单结果。现场允许调度员手工重试一次。怎样判断新版能否减少误派和返工？

> [!tip]- 参考思路
> 先按全部应派工单比较首轮达标率，再按真实的重试触发条件比较最终达标率，并计入重试耗时。用派单当时可见的材料成对回放，确认调度员能识别何时该重试。通过旁路验证后，再用小流量对照统计实际派错和返工情况，覆盖未成功派单的工单。

## Professor 整体判断

我最关心报告里“新版退步的那些请求”。逐条看完它们，具体说出哪一种退步可以接受、哪一种会触发回退，再决定要不要发布。

---

## 来源与参考

[^1]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-check-evaluation-63) · [大淘宝技术 · 淘宝AI购物助手在线评测落地实践](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650546388&idx=1&sn=9ccd19e3c6a8ee97a5ec6a963d2eb105) · 整体方案，迭代与协作分工段

[^2]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-prompt-example-regression-7) · [阿里技术 · 高分智能体为何反而更脆弱？阿里 Token Foundry 揭示「协同进化陷阱」，提出 CODA 可靠性评测协议](https://mp.weixin.qq.com/s?__biz=Mzg4NTczNzg2OA==&mid=2247512143&idx=1&sn=16294f252816161c648f6d5988c08032) · 第五节，一致率，正文第37行

[^3]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-check-evaluation-38) · [腾讯云开发者 · 年底绩效取数分析4小时缩到1小时：靠一套自检验Agent Loop](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698414&idx=1&sn=69d51a5dd31d65e7e435067248b4ba77) · 第 2.2 节，取数评测分母与结构不合规排除

[^4]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-check-evaluation-6) · [OpenAI · How OpenAI’s Performance Factory keeps ChatGPT fast](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/) · Evaluating investigations · 第 2 段（历史证据的可见范围）

[^5]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-repeat-success-1) · [OpenAI · How OpenAI’s Performance Factory keeps ChatGPT fast](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/) · Evaluating investigations · 第 2 段（历史证据的可见范围）

[^6]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-check-evaluation-10) · [千问AI平台 · 从辅助编码到 Agent 主导交付：“懂淘宝技术”的 AI 原生研发系统实战](https://mp.weixin.qq.com/s?__biz=MzIzOTU0NTQ0MA==&mid=2247563032&idx=1&sn=3e2e27550f737276d7b0819f5512e78d) · 第5.4节，证据与判定，稳定性实验设置

[^7]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-check-evaluation-11) · [千问AI平台 · 从辅助编码到 Agent 主导交付：“懂淘宝技术”的 AI 原生研发系统实战](https://mp.weixin.qq.com/s?__biz=MzIzOTU0NTQ0MA==&mid=2247563032&idx=1&sn=3e2e27550f737276d7b0819f5512e78d) · 第5.4节，证据与判定，多路聚合与单次评测对照

[^8]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-repeat-success-3) · [Anthropic · Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents) · How to think about non-determinism in evaluations for agents · pass@k 与 pass^k 的相邻定义段

[^9]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-shadow-validation-4) · [大淘宝技术 · 手猫推荐策略 Agent 的 RSI 框架设计与实践](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650547461&idx=1&sn=04f8fafafde012779c4cd08ec825370a) · 策略 Agent 架构与核心流程，影子评测段

[^10]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-shadow-validation-5) · [大淘宝技术 · 手猫推荐策略 Agent 的 RSI 框架设计与实践](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650547461&idx=1&sn=04f8fafafde012779c4cd08ec825370a) · 双循环，真实流量验证段

[^11]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-shadow-validation-8) · [得物技术 · 动态规则的 Agent 实践：用确定性工程驾驭 LLM 的资产智能验收](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547373&idx=1&sn=55dad3441454852aa5c3f57d97874d62) · 第三节第二部分，试跑与回测，旁路写入限制

[^12]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-shadow-validation-9) · [大淘宝技术 · 从 AI Friendly 架构到可复制的 AI 迁移能力 - 淘宝直播搜推在线架构升级实践](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650546649&idx=1&sn=2976d10c9e33ceab48cd6ba5a82ead51) · 第 10.2 节，固定外部输入，录制和回放段

[^13]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-verify-outcome-15) · [得物技术 · AI时代的CI/CD：准入准出Agent的工程实现与演进｜得物技术](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547918&idx=1&sn=cbb481f8553bb3f76fea9853971c0648) · 第5节，结果闭环，回读核验段
