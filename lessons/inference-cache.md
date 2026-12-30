---
title: "推理缓存命中，为什么请求还在等？"
tags: ["inference", "kv-cache", "latency", "performance", "evaluation"]
created: 2026-12-30
updated: 2026-12-30
source: "https://unirain.github.io/llm-wiki-site/lessons/inference-cache.html"
wiki_version: "3.0.39"
---

# 推理缓存命中，为什么请求还在等？

> [!abstract] 摘要
> 当长请求显示缓存命中却仍然等得久，先按首词元前后拆开计时，再核对命中的输入究竟省了哪段计算。比较优化效果时，把词元复用比例、输入吞吐和解码时延分别放回各自的基线和样本中。

假设你维护一个文档问答服务。同一个会话再次带上固定说明、多轮历史和一份长文档，请模型逐条解释合同中的例外。服务报告输入缓存命中，用户却发现开头迟迟不出现，开始输出之后也要很久才读到完整答案。

首次阅读从第一节开始。动手时可直接查 [[#7.1 单请求计时记录|模板]] 和 [[#7.2 执行与验收|检查步骤]]。实际案例的原文列在 [[#来源与参考|文末脚注]]。

---

## 一、缓存命中后，首个词元还在等什么？

### 1.1 从用户的秒表开始

想象屏幕上并排放着两个窗口。监控显示输入缓存命中率超过九成，旁边的合同助手已经转圈三秒。你能确定缓存出了问题吗？先确认两个窗口描述的是不是同一批请求。即便这条请求确实命中，命中了几页、什么时候读到、当时还有多少请求在排队，都会改变用户的等待。

**示例**　沿着这条合同请求走一遍：服务接收请求，等到可以处理它，查找并读取可复用的缓存，再处理剩余输入，生成并送出首个词元。这里把处理输入、形成后续生成所用键值状态的计算称为预填充，把这些状态称为 KV 缓存。实际计时时，查找、读取和计算可能有重叠。

UltraCache 描述的读路径给出了复用的边界：引擎使用连续命中的前缀，自第一处缺页开始重算余下内容。因此，看到命中记录后，还要知道第一个缺口在哪里，才能判断这条读路径上有多少输入需要重算。[^1]

下图把一次请求画成顺序消息，便于找测量点。时间轴只说明先后关系，箭头间距没有按真实耗时缩放。首词元延迟 TTFT 从客户端提交请求开始算，一直持续到客户端看到第一个有效输出词元，排队和取缓存也在里面。

![合同请求从发出到输出结束，首词元时延覆盖排队、缓存查找、剩余计算与传输](https://unirain.github.io/llm-wiki-site/lessons/figures/inference-cache-first-token.png)

### 1.2 把等待拆到同一条请求上

**实践建议**　先对齐服务端接收、开始处理和送出首词元的时间。如果等候主要发生在开始处理之前，先按并发核对排队。如果剩余输入很少，仍要量缓存读到可用经历了多久。另记客户端收到首词元的时间，定位差距出现在服务里面还是发送之后。

做一个不含并行重叠的教学算例。冷请求排队 100 毫秒，处理输入与首步生成共 900 毫秒，传输 50 毫秒，合计 1050 毫秒。热请求排队 600 毫秒，读远端缓存 270 毫秒，剩余计算 180 毫秒，传输 50 毫秒，合计 1100 毫秒。输入计算已经少了很多，用户却多等了 50 毫秒。

这个例子不能证明缓存拖慢了系统。它只暴露了两次请求的排队条件不同。若把热请求也放到相同的 100 毫秒排队条件下，按同一套假设计算，等待会降为 600 毫秒。实际实验中要对齐负载并保留每个阶段的起止时间，存在重叠时按真实经过的时间比较。

---

## 二、历史压短了，为什么重算可能更多？

### 2.1 把提示词拆成连续的页

在要求前缀相同的缓存里，改写一条历史消息会使从该消息开始的缓存无法复用。UltraCache 的四页示例展示了连续性约束：第三页缺失时，即使查到了第四页，也无法把它接到前两页后复用。[^2][^3]

**示例**　假设服务把靠前的一轮问答换成摘要，后面的长合同原样保留。旧版请求把整份合同放在可复用的连续前缀里，新版的连续匹配却在摘要处中断。这一轮输入变短的同时，合同仍可能落入待重算的后缀。

把旧输入写成四页 A、B、C、D。第一页是系统说明，第二页是问题历史，后两页是合同正文。现在把 B 改成摘要 B′，其后文字完全一样。在只支持连续前缀匹配的实现中，能直接沿用的是 A。即使存储层还记得旧的 C 和 D，它们对应的上文已经不同，不能直接拼接到 A、B′ 后面。

先按连续匹配的规则走一遍下面这张表。“同文重算”特意保留了原页名，用来区分文本相同与状态可复用。

**连续前缀示意｜只改第二页，后两页也可能重算**

| 请求 | 第一页 | 第二页 | 第三页 | 第四页 |
| --- | --- | --- | --- | --- |
| 原始输入 | A | B | C | D |
| 原样再问 | 复用 A | 复用 B | 复用 C | 复用 D |
| 改写历史 | 复用 A | 新算 B′ | 重算 C | 重算 D |
| 第三页缺失 | 复用 A | 复用 B | 重算 C | 重算 D |

### 2.2 在多轮任务中给压缩动作记账

得物的 Live Compact 在历史前缀未变时会逐字节复用已经生成的摘录卡。该团队在六轮源码审计对照中仍报告，采用 Live Compact 的一组累计未命中的输入比对照组多近五万词元。这个差额对应六轮累计的未命中输入。[^4][^5]

举一个更接近排查现场的例子。原先第二轮输入有 12000 个词元，其中 10000 个可复用，待处理 2000 个。改写历史之后输入减少到 9000 个，但连续可用的前缀只剩 1000 个，待处理量变成 8000 个。总长度降了四分之一，未复用输入却变成原来的四倍。

淘宝会场团队介绍，微压缩会保留已经加载的技能规则。重建历史或整段压缩后，系统再根据加载记录和预算恢复规则正文，空间不足时提示补读。[^6][^7]

因此要同时查两张记录。一张检查复用边界是否被提前打断，另一张检查回答合同例外所需的条款与任务规则还在不在。只有前者改善，仍可能交付一份更快却漏掉例外的答案。

---

## 三、前缀断开以后，合同片段还有机会复用吗？

### 3.1 将缺口之后的内容再分一次

合同正文在不同会话中经常重复。每次开头的请求说明和提问历史都不同，如果只有连续前缀复用，正文就容易被前面的差异拖入重算范围。能否另建一条路径，在连续匹配结束后，再找出具备独立复用条件的片段？

Nebula 先匹配前缀，再对尚未覆盖且可独立复用的片段做位置无关匹配。团队以只做前缀缓存的部署为基线，在报告的四组负载中，原本未命中的词元平均有 76.1％ 得以复用。[^8][^9]

先区分三个数。假设一条请求有一万个输入词元，前缀匹配覆盖六千，第二阶段从剩下四千中又覆盖三千。额外复用率是三千除以四千，即 75%。总复用率则是九千除以一万，即 90%。它们描述同一条请求，却不能把两个百分比直接相加。

下图给出一个便于分析的分流模型。能否走中间的片段路径，取决于系统是否支持这种复用，以及当前材料是否符合它要求的条件。

![前缀匹配、可独立复用的片段和仍需重算的输入如何汇合到生成阶段](https://unirain.github.io/llm-wiki-site/lessons/figures/inference-cache-fragment-reuse.png)

### 3.2 先看复用资格，再看业务正确性

**综合判断**　对合同请求，先把输入分成前缀已覆盖、额外片段可覆盖和仍需重算三部分。只有合同片段符合独立复用条件，新匹配才有机会挽回前缀中断造成的重算。要估计收益，分母应取只开前缀缓存时未命中的词元，再单独测首词元是否变快。[^8][^9][^1]

现在把合同正文中的“除外责任”挪到另一份合同后面。条款本身可能相同，“本协议”“上述情形”却可能指向不同定义。排查时可以先用一个保留全文计算结果的对照组，再检查复用版本能否找对定义、例外和适用对象。只有文字相同这个观察，还不足以保证生成结果可接受。

如果复用扩大了，但第一段答案反而更晚出现，应再问一次，复用结果从哪里来。记录本机取回和跨机取回的时间分布，配对比较相同输入、相同并发下的实际时间。分解成这些子问题，才能判断下一步该改匹配策略、放置策略，还是直接重算。

---

## 四、输入吞吐变高，怎样判断请求等得是否更短？

### 4.1 同一批请求为什么能报出两个吞吐值

据 Datawhale 转述，DeepSeek 披露的这批 V4.1 Flash 线上请求平均输入缓存命中率为 97.2%。同一批流量，仅统计未命中输入时，单卡吞吐约每秒 2.6 万词元，计入命中输入时约每秒 93 万词元。[^10][^11][^12]

把两种口径的计算写在一起。第一种只计本轮未命中的输入，回答设备每秒处理了多少待算的输入。第二种把已复用的部分也算作服务过的输入，回答应用每秒承接了多少输入需求。两者分子不同。用 93 除以 2.6 得到约 35.8，不能据此推断某个客户的回答快了 35.8 倍。

UltraCache 第一组线上服务在连续十五小时处理了 34.66 亿个输入词元，其中 15.69 亿个复用了键值缓存，占 45.26%。同一前缀每次获复用都计数，统计覆盖本机和远端命中。[^13][^14]

下面按问题对齐统计项。前两行对应同一批 Flash 请求，后两行对应另一组 UltraCache 服务。每一行只支持右侧那个范围的解释。

**两种吞吐和两种复用统计，先找分子与分母**

| 观察量 | 报告值 | 能够解释的范围 |
| --- | --- | --- |
| Flash 未命中输入 | 约 2.6 万词元/秒/卡 | 每秒计入待算输入 |
| Flash 全部输入 | 约 93 万词元/秒/卡 | 每秒承接的输入 |
| UltraCache 已复用量 | 15.69 亿词元 | 十五小时累计 |
| UltraCache 全部输入 | 34.66 亿词元 | 复用占比的分母 |

### 4.2 保留请求级样本，避免被总体平均值误导

**综合判断**　同一批流量的两个吞吐值反映的是每秒计入多少输入词元，十五小时的复用占比反映的是那组服务累计有多少输入被复用。排查这条合同请求时，把集群统计留作背景，按请求记录命中量、重算量和首词元时延，再比较同等条件下的冷缓存与热缓存。[^11][^12][^13][^14]

再考虑流量构成。假设小请求只占词元量的 10%，但占了请求数的 90%。长合同被缓存后，按词元加权的总体命中率可能急剧上升。绝大多数短请求的首词元体验却几乎没有变化。看板至少要并列请求数、输入词元数与各自权重，避免把一种平均方式当成另一种。

实际排查时可以分成三个维度。输入长度决定可能节省多少计算，并发等级影响排队，命中位置影响取回。每个分组同时保留样本量、延迟中位数和尾部延迟。某组样本很少时直接展示原始请求，不用单个极端值代表稳定表现。

---

## 五、答案已经开始输出，剩下的时间怎么查？

### 5.1 把第一步和后面的生成分开计时

**实践建议**　把合同答案的总生成时间与每输出词元时延一起看。若首词元已提前但末词元仍晚，先核对两次生成的词元数，再用首末词元时间差除以首词元之后的输出词元数，定位是答案较长，还是后续每步生成较慢。

例如，从请求发出到第一个词元到达用了 800 毫秒，此后又过了 2400 毫秒才收到第 201 个词元。首词元之后共有 200 个间隔，平均每个间隔 12 毫秒。把输入优化到 400 毫秒出首词元，如果后续输出增加到 401 个词元，同样的间隔会让总时间达到 5200 毫秒。

只有一个输出词元时，后续平均间隔没有定义。客户端若按整段批量刷新，也不能把两个网络消息之间的间隔当成模型的逐词元计算时间。要知道模型本身的解码表现，还需要服务端的生成记录。

得物将低并发解码中的内核下发、算子执行调用以及事件记录和等待列为主机侧主要开销。在其余参数固定、仅更换推理框架镜像的比较中，单并发的每输出词元延迟从 14.2 毫秒降至 12.0 毫秒。[^15][^16]

**教学算例｜相同的 12 毫秒平均间隔，不同的完整等待时间**

| 条件 | 首词元 | 输出长度 | 总耗时 |
| --- | --- | --- | --- |
| 原始请求 | 800 毫秒 | 201 词元 | 3200 毫秒 |
| 提前首词元 | 400 毫秒 | 201 词元 | 2800 毫秒 |
| 答案变长 | 400 毫秒 | 401 词元 | 5200 毫秒 |

### 5.2 生成提速，还要说明答案有没有变

DFly2 把缓存用在起草候选词元上：草稿模型读取目标模型的 KV 缓存，并使用稀疏索引选出的至多 2048 个位置。腾讯混元报告，Hy4 flash 搭配 DFly2 在该组智能体任务中单项加速达到 4.20 倍，四项平均约为 3.2 倍。[^17][^18]

**综合判断**　输入前缀复用省去重复处理已有输入的工作，DFly2 的缓存复用服务于解码阶段的起草，框架镜像对照则直接量了每输出词元延迟。要判断合同答案能否更快读完，应在同样的输入和可比的输出长度下实测，分别报告首词元和后续生成的变化。[^1][^17][^16]

另一个文档识别对照中，基线生成 343 个词元耗时 4.646 秒，开启 DSpark 后为 1.968 秒。报告的耗时比为 2.36，四组输出在这 343 个位置上与贪婪解码一致。[^19][^20][^21]

这个对照把性能和输出一致性分开记录，值得借鉴。对合同问答，“和基线相同”仍然没有回答“合同解释是否正确”。可以拿独立核实过的条款清单逐项检查，尤其核实例外的适用主体和时间范围。

---

## 六、多一种复用，什么时候值得保留？

### 6.1 什么时候重新计算反而更省时

**综合判断**　匹配范围扩大后，仍需判断额外匹配和取回缓存的代价能否被少做的预填充抵消。比较时保留本机与远端两个观测组，并单独记录部分命中时的重算起点。只看聚合复用率，无法回答这条长请求是否较早拿到了可用的缓存。[^8][^1][^14]

假设一段输入本地重新计算需要 80 毫秒。远端命中后要花 20 毫秒查找，95 毫秒传输，5 毫秒恢复可用状态。若这些步骤全部串行，取回要 120 毫秒，重算反而少用 40 毫秒。若传输能与其他必要计算重叠，则要改用真正落在关键路径上的时间来比较。

UltraCache 的主节点管理成员，客户端按键确定目标节点后直接访问。缓存节点随对应推理机上线而加入，也会随其下线而退出。[^22][^23]

这意味着线上对照还要记录节点变化。若一组实验恰好跨过扩缩容，把冷启动和重新分布产生的等待算进匹配算法本身，会引向错误的优化方向。

<div style="display:flex;flex-wrap:wrap;gap:12px;margin:20px 0;color:#e7e3f0;font-family:-apple-system,BlinkMacSystemFont,Segoe UI,sans-serif"><div style="flex:1 1 184px;border-top:3px solid #c9b8ff;border-radius:10px;padding:16px 15px;background:#1e1b2e;min-width:0;box-sizing:border-box"><div style="color:#c9b8ff;font-size:15px;font-weight:650;margin-bottom:6px">先排队</div><div style="font-size:14px;line-height:1.75">对齐并发与调度等待</div><div style="font-size:13px;color:#cbc6d8;line-height:1.65;margin-top:8px;padding-top:9px;border-top:1px solid #ffffff26">对比同等负载下的冷热请求</div></div><div style="flex:1 1 184px;border-top:3px solid #7fd0c0;border-radius:10px;padding:16px 15px;background:#2d2844;min-width:0;box-sizing:border-box"><div style="color:#7fd0c0;font-size:15px;font-weight:650;margin-bottom:6px">先取缓存</div><div style="font-size:14px;line-height:1.75">查找、跨机传输与恢复</div><div style="font-size:13px;color:#cbc6d8;line-height:1.65;margin-top:8px;padding-top:9px;border-top:1px solid #ffffff26">比较取回成本与重新计算</div></div><div style="flex:1 1 184px;border-top:3px solid #fbbf24;border-radius:10px;padding:16px 15px;background:#1e1b2e;min-width:0;box-sizing:border-box"><div style="color:#fbbf24;font-size:15px;font-weight:650;margin-bottom:6px">后续输出慢</div><div style="font-size:14px;line-height:1.75">对齐输出长度与解码间隔</div><div style="font-size:13px;color:#cbc6d8;line-height:1.65;margin-top:8px;padding-top:9px;border-top:1px solid #ffffff26">核验答案质量与完整耗时</div></div></div>

### 6.2 为不同请求保留不同的选择

**实践建议**　策略取舍以相近请求的实测为准。压缩历史时同时检查合同例外能否完整回答，并统计多轮累计重算量。启用片段复用时看高并发下的首词元尾延迟和缓存占用，最后核对完整回答耗时。把质量变化与资源代价一起记下，才能决定是否推广到别的请求。

最后给出一个能被证据改变的决定。若长合同重复请求的首词元尾延迟稳定下降，例外条款检查全部通过，且新增占用没有挤掉其他高价值请求，可以先在这类请求上保留策略。小输入与高并发场景另开对照，不直接套用同一个阈值。

对这个读者最初的问题，下一次先找一条慢请求的完整时间线。只要能确定它在等待第一个词元之前还是之后变慢，就能排除一批无关的调优动作。

---

## 七、实践手册

### 7.1 单请求计时记录

```yaml
request: contract-example-A
input_tokens: 10000
prefix_hits: 6000
extra_fragment_hits: 3000
remaining_input: 1000
client_clock_ms:
  sent: 0
  first_token: 800
  final_token: 3200
output_tokens: 201
quality_check: pending
```

示例按同一客户端时钟记录。先验证 6000 加 3000 加 1000 等于 10000。再算额外复用比 3000 除以 4000，平均输出间隔为 2400 除以 200。服务端的排队、取回、计算区间另表记录，跨机器的绝对时间未经对齐不要相减。

### 7.2 执行与验收

- **给请求标记时间点**　用同一请求标识串起服务端接收、开始处理、缓存可用、预填充结束、首末词元发出，并记录客户端首词元到达。存在重叠的阶段分别记区间，避免重复累加。
- **建立冷暖缓存对照**　固定模型、输入、生成设置和并发，分别运行目标前缀未缓存及已缓存的请求，确认实例已就绪。重复回放，按组报告首词元时延的中位数和第 95 百分位。
- **定位前缀中断并测片段复用**　比较追加新问题和改写早期历史两种输入的首个差异位置。再用同一批改写后的请求对照仅前缀缓存与开启片段复用，记录各自匹配量、实际重算量及缓存读取耗时。
- **单独测量解码**　保持输入和缓存状态一致，只切换一种解码优化。记录首末词元时刻和实际输出数，按相近输出长度比较后续每输出词元时延及总生成时间。仅有一个输出词元时只比较首词元。
- **按口径汇总并核对质量**　报告并发、样本数、输入输出长度、本机与远端命中量及吞吐是否计入命中词元。复核合同例外是否答全，比较首词元尾延迟、完整回答耗时和缓存占用。

---

## 八、评价与适用边界

### 8.1 值得迁移的做法

一个缓存方案的价值与输入的重复结构有关。连续重复与散落的固定长段落面对不同的匹配约束。只有在同样的业务目标下测量，才能判断新增的匹配路径是否值得。

### 8.2 还缺少哪些证据

文中的不同系统运行在不同负载上。公开的峰值、均值和单项加速比不足以推导自有服务的尾延迟，更不能直接相乘。部署前需要重新测量可复用比例和关键路径。

### 8.3 迁移练习

换成客服问答，每轮在知识库正文之前更新一段短会话摘要。上线位置无关的片段复用后，计入命中词元的输入吞吐提高，首词元尾延迟却变长。你会如何区分重算、取缓存和排队造成的影响？

> [!tip]- 参考思路
> 用同一批请求在各并发档位对照两种缓存策略。先量排队，再核对首个前缀差异、额外覆盖量和实际重算量，最后量缓存从匹配到可用的耗时。若重算下降而取回耗时上升，且后者处在首词元的关键路径上，吞吐提高仍可与尾延迟变长同时出现。

## Professor 整体判断

我会在每张缓存看板旁边保留一条可回放的慢请求。它把词元、设备和用户三种口径连在了一起。下一次命中率升高却有人投诉等待太久时，就从这条请求开始定位。

---

## 来源与参考

[^1]: 参考、引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-nebula-distributed-pic-6) · [腾讯技术工程 · UltraCache：高性能 KV Cache 架构实践](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649812481&idx=1&sn=35a790428648a30ce26a1753589f6406) · 第5节故障处理与弹性扩缩容，首段

[^2]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-live-compact-3) · [腾讯云开发者 · Agent上下文管理，90%的人第一步就做反了](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698329&idx=1&sn=9344300fdf8a73ac262a97e86f2a5ffa) · 第 03 节，压缩评价，前缀缓存改写段

[^3]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-nebula-distributed-pic-5) · [腾讯技术工程 · UltraCache：高性能 KV Cache 架构实践](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649812481&idx=1&sn=35a790428648a30ce26a1753589f6406) · 第4.1节内存淘汰，前缀中间页缺失示例

[^4]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-live-compact-1) · [得物技术 · AI Agent 上下文越聊越长？我给 Agent 腾出了 4 万 Token｜得物技术](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547976&idx=1&sn=5f5c6e6000aad71340e5d357a73894a2) · 第三节，内容指纹账本，逐字节回放段

[^5]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-live-compact-2) · [得物技术 · AI Agent 上下文越聊越长？我给 Agent 腾出了 4 万 Token｜得物技术](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547976&idx=1&sn=5f5c6e6000aad71340e5d357a73894a2) · 第四节，真实实测，六轮累计与单轮开销段

[^6]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-live-compact-6) · [大淘宝技术 · 告别 AI Demo 页面：构建支持淘内货品运营、可C端投放的会场 Agent Harness](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650546485&idx=1&sn=b679cea45f2b32788e0c3eb2d3568cac) · 视觉规则延续，微压缩，正文第60行

[^7]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-live-compact-7) · [大淘宝技术 · 告别 AI Demo 页面：构建支持淘内货品运营、可C端投放的会场 Agent Harness](https://mp.weixin.qq.com/s?__biz=MzAxNDEwNjk5OQ==&mid=2650546485&idx=1&sn=b679cea45f2b32788e0c3eb2d3568cac) · 视觉规则延续，完整压缩，正文第61行

[^8]: 参考、引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-nebula-distributed-pic-1) · [小红书技术REDtech · 回收76%前缀未命中Token！小红书开源分布式PIC，开启KV复用新范式](https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247497296&idx=1&sn=9eadfba445533f35e3156b215bbdc2f4) · 第 2 节，围绕 PIC 片段统一管理集群资源，请求匹配段

[^9]: 参考、引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-nebula-distributed-pic-2) · [小红书技术REDtech · 回收76%前缀未命中Token！小红书开源分布式PIC，开启KV复用新范式](https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247497296&idx=1&sn=9eadfba445533f35e3156b215bbdc2f4) · 第 3.2 节，前缀缓存基线，回收率定义及结果段

[^10]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-live-compact-9) · [Datawhale · DeepSeek重磅开源！一张卡年入百万的秘诀](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247730971&idx=1&sn=a737469962fd198bb470f6c62cdf1ba8) · 第一节，前缀复用，正文第10行

[^11]: 参考、引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-live-compact-10) · [Datawhale · DeepSeek重磅开源！一张卡年入百万的秘诀](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247730971&idx=1&sn=a737469962fd198bb470f6c62cdf1ba8) · 第一节，输入吞吐的两种统计，正文第11行

[^12]: 参考、引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-live-compact-11) · [Datawhale · DeepSeek重磅开源！一张卡年入百万的秘诀](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247730971&idx=1&sn=a737469962fd198bb470f6c62cdf1ba8) · 第一节，含命中输入的吞吐，正文第11行

[^13]: 参考、引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-nebula-distributed-pic-7) · [腾讯技术工程 · UltraCache：高性能 KV Cache 架构实践](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649812481&idx=1&sn=35a790428648a30ce26a1753589f6406) · 第6.1节推理服务的前缀复用，连续十五小时统计

[^14]: 参考、引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-nebula-distributed-pic-8) · [腾讯技术工程 · UltraCache：高性能 KV Cache 架构实践](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649812481&idx=1&sn=35a790428648a30ce26a1753589f6406) · 第6.1节图9说明，复用计数范围

[^15]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-ascend-decode-latency-tuning-3) · [得物技术 · 国产算力·昇腾 910C 大模型推理优化（上）：镜像更新与参数调优，提速 40%｜得物技术](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547397&idx=1&sn=07d58827badbc78b58ea3e9e247e21b6) · 第三节，性能剖析，主机侧调度开销段

[^16]: 参考、引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-ascend-decode-latency-tuning-4) · [得物技术 · 国产算力·昇腾 910C 大模型推理优化（上）：镜像更新与参数调优，提速 40%｜得物技术](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547397&idx=1&sn=07d58827badbc78b58ea3e9e247e21b6) · 第四节第一部分，推理框架版本升级，固定参数比较段

[^17]: 参考、引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-dfly-draft-cache-sharing-1) · [腾讯技术工程 · 最高提速4.2倍！腾讯混元开源新一代草稿模型DFly2](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649810004&idx=1&sn=b35ba02a3ba02c7204c12a483b58e9a8) · DFly2 架构，目标模型缓存和稀疏索引复用

[^18]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-dfly-draft-cache-sharing-2) · [腾讯技术工程 · 最高提速4.2倍！腾讯混元开源新一代草稿模型DFly2](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649810004&idx=1&sn=b35ba02a3ba02c7204c12a483b58e9a8) · 实测对比，同等训练条件下的智能体任务

[^19]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-dfly-draft-cache-sharing-7) · [Datawhale · 首个Jev版OCR模型发布，最全教程来了！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247729378&idx=1&sn=c637e87e32174e4409c8d280ca2b21aa) · 真机对比实验，未加速耗时，正文第49行

[^20]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-dfly-draft-cache-sharing-5) · [Datawhale · 首个Jev版OCR模型发布，最全教程来了！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247729378&idx=1&sn=c637e87e32174e4409c8d280ca2b21aa) · 真机对比实验，汇总耗时，正文第49行

[^21]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-dfly-draft-cache-sharing-6) · [Datawhale · 首个Jev版OCR模型发布，最全教程来了！](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247729378&idx=1&sn=c637e87e32174e4409c8d280ca2b21aa) · 真机对比实验，逐位置核对，正文第51行

[^22]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-nebula-distributed-pic-3) · [腾讯技术工程 · UltraCache：高性能 KV Cache 架构实践](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649812481&idx=1&sn=35a790428648a30ce26a1753589f6406) · 第1节背景，新增推理机分担索引压力段

[^23]: 引用 · [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-nebula-distributed-pic-4) · [腾讯技术工程 · UltraCache：高性能 KV Cache 架构实践](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649812481&idx=1&sn=35a790428648a30ce26a1753589f6406) · 第1节背景，同机部署与节点进退段
