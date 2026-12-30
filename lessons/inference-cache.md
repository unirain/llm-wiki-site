# 推理缓存命中，为什么请求还在等？

Wiki 3.0.39 · 2026-12-30

> [!abstract] 摘要
> 当长请求显示缓存命中却仍然等得久，先按首词元前后拆开计时，再核对命中的输入究竟省了哪段计算。比较优化效果时，把词元复用比例、输入吞吐和解码时延分别放回各自的基线和样本中。

假设你维护一个文档问答服务。同一个会话再次带上固定说明、多轮历史和一份长文档，请模型逐条解释合同中的例外。服务报告输入缓存命中，用户却发现开头迟迟不出现，开始输出之后也要很久才读到完整答案。

## 1. 缓存命中后，首个词元还在等什么？

**示例**　沿着这条合同请求走一遍：服务接收请求，等到可以处理它，查找并读取可复用的缓存，再处理剩余输入，生成并送出首个词元。这里把处理输入、形成后续生成所用键值状态的计算称为预填充，把这些状态称为 KV 缓存。实际计时时，查找、读取和计算可能有重叠。

UltraCache 描述的读路径给出了复用的边界：引擎使用连续命中的前缀，自第一处缺页开始重算余下内容。因此，看到命中记录后，还要知道第一个缺口在哪里，才能判断这条读路径上有多少输入需要重算。[^1]

**实践建议**　先对齐服务端接收、开始处理和送出首词元的时间。如果等候主要发生在开始处理之前，先按并发核对排队。如果剩余输入很少，仍要量缓存读到可用经历了多久。另记客户端收到首词元的时间，定位差距出现在服务里面还是发送之后。


## 2. 历史压短了，为什么重算可能更多？

在要求前缀相同的缓存里，改写一条历史消息会使从该消息开始的缓存无法复用。UltraCache 的四页示例展示了连续性约束：第三页缺失时，即使查到了第四页，也无法把它接到前两页后复用。[^2][^3]

**示例**　假设服务把靠前的一轮问答换成摘要，后面的长合同原样保留。旧版请求把整份合同放在可复用的连续前缀里，新版的连续匹配却在摘要处中断。这一轮输入变短的同时，合同仍可能落入待重算的后缀。

得物的 Live Compact 在历史前缀未变时会逐字节复用已经生成的摘录卡。该团队在六轮源码审计对照中仍报告，采用 Live Compact 的一组累计未命中的输入比对照组多近五万词元。这个差额对应六轮累计的未命中输入。[^4][^5]


## 3. 前缀断开以后，合同片段还有机会复用吗？

Nebula 先匹配前缀，再对尚未覆盖且可独立复用的片段做位置无关匹配。团队以只做前缀缓存的部署为基线，在报告的四组负载中，原本未命中的词元平均有 76.1％ 得以复用。[^6][^7]

**综合判断**　对合同请求，先把输入分成前缀已覆盖、额外片段可覆盖和仍需重算三部分。只有合同片段符合独立复用条件，新匹配才有机会挽回前缀中断造成的重算。要估计收益，分母应取只开前缀缓存时未命中的词元，再单独测首词元是否变快。[^6][^7][^1]


## 4. 输入吞吐变高，怎样判断请求等得是否更短？

据 Datawhale 转述，DeepSeek 披露的这批 V4.1 Flash 线上请求平均输入缓存命中率为 97.2%。同一批流量，仅统计未命中输入时，单卡吞吐约每秒 2.6 万词元，计入命中输入时约每秒 93 万词元。[^8][^9][^10]

UltraCache 第一组线上服务在连续十五小时处理了 34.66 亿个输入词元，其中 15.69 亿个复用了键值缓存，占 45.26%。同一前缀每次获复用都计数，统计覆盖本机和远端命中。[^11][^12]

**综合判断**　同一批流量的两个吞吐值反映的是每秒计入多少输入词元，十五小时的复用占比反映的是那组服务累计有多少输入被复用。排查这条合同请求时，把集群统计留作背景，按请求记录命中量、重算量和首词元时延，再比较同等条件下的冷缓存与热缓存。[^9][^10][^11][^12]


## 5. 答案已经开始输出，剩下的时间怎么查？

**实践建议**　把合同答案的总生成时间与每输出词元时延一起看。若首词元已提前但末词元仍晚，先核对两次生成的词元数，再用首末词元时间差除以首词元之后的输出词元数，定位是答案较长，还是后续每步生成较慢。

得物将低并发解码中的内核下发、算子执行调用以及事件记录和等待列为主机侧主要开销。在其余参数固定、仅更换推理框架镜像的比较中，单并发的每输出词元延迟从 14.2 毫秒降至 12.0 毫秒。[^13][^14]

DFly2 把缓存用在起草候选词元上：草稿模型读取目标模型的 KV 缓存，并使用稀疏索引选出的至多 2048 个位置。腾讯混元报告，Hy4 flash 搭配 DFly2 在该组智能体任务中单项加速达到 4.20 倍，四项平均约为 3.2 倍。[^15][^16]

**综合判断**　输入前缀复用省去重复处理已有输入的工作，DFly2 的缓存复用服务于解码阶段的起草，框架镜像对照则直接量了每输出词元延迟。要判断合同答案能否更快读完，应在同样的输入和可比的输出长度下实测，分别报告首词元和后续生成的变化。[^1][^15][^14]


## 6. 多一种复用，什么时候值得保留？

**综合判断**　匹配范围扩大后，仍需判断额外匹配和取回缓存的代价能否被少做的预填充抵消。比较时保留本机与远端两个观测组，并单独记录部分命中时的重算起点。只看聚合复用率，无法回答这条长请求是否较早拿到了可用的缓存。[^6][^1][^12]

**实践建议**　策略取舍以相近请求的实测为准。压缩历史时同时检查合同例外能否完整回答，并统计多轮累计重算量。启用片段复用时看高并发下的首词元尾延迟和缓存占用，最后核对完整回答耗时。把质量变化与资源代价一起记下，才能决定是否推广到别的请求。

## 实践手册

- **给请求标记时间点**　用同一请求标识串起服务端接收、开始处理、缓存可用、预填充结束、首末词元发出，并记录客户端首词元到达。存在重叠的阶段分别记区间，避免重复累加。
- **建立冷暖缓存对照**　固定模型、输入、生成设置和并发，分别运行目标前缀未缓存及已缓存的请求，确认实例已就绪。重复回放，按组报告首词元时延的中位数和第 95 百分位。
- **定位前缀中断并测片段复用**　比较追加新问题和改写早期历史两种输入的首个差异位置。再用同一批改写后的请求对照仅前缀缓存与开启片段复用，记录各自匹配量、实际重算量及缓存读取耗时。
- **单独测量解码**　保持输入和缓存状态一致，只切换一种解码优化。记录首末词元时刻和实际输出数，按相近输出长度比较后续每输出词元时延及总生成时间。仅有一个输出词元时只比较首词元。
- **按口径汇总并核对质量**　报告并发、样本数、输入输出长度、本机与远端命中量及吞吐是否计入命中词元。复核合同例外是否答全，比较首词元尾延迟、完整回答耗时和缓存占用。

## 迁移练习

换成客服问答，每轮在知识库正文之前更新一段短会话摘要。上线位置无关的片段复用后，计入命中词元的输入吞吐提高，首词元尾延迟却变长。你会如何区分重算、取缓存和排队造成的影响？

> [!tip]- 参考思路
> 用同一批请求在各并发档位对照两种缓存策略。先量排队，再核对首个前缀差异、额外覆盖量和实际重算量，最后量缓存从匹配到可用的耗时。若重算下降而取回耗时上升，且后者处在首词元的关键路径上，吞吐提高仍可与尾延迟变长同时出现。

## 来源与参考

[^1]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-nebula-distributed-pic-6) · [腾讯技术工程 · UltraCache：高性能 KV Cache 架构实践](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649812481&idx=1&sn=35a790428648a30ce26a1753589f6406) · 第5节故障处理与弹性扩缩容，首段

[^2]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-live-compact-3) · [腾讯云开发者 · Agent上下文管理，90%的人第一步就做反了](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698329&idx=1&sn=9344300fdf8a73ac262a97e86f2a5ffa) · 第 03 节，压缩评价，前缀缓存改写段

[^3]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-nebula-distributed-pic-5) · [腾讯技术工程 · UltraCache：高性能 KV Cache 架构实践](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649812481&idx=1&sn=35a790428648a30ce26a1753589f6406) · 第4.1节内存淘汰，前缀中间页缺失示例

[^4]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-live-compact-1) · [得物技术 · AI Agent 上下文越聊越长？我给 Agent 腾出了 4 万 Token｜得物技术](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547976&idx=1&sn=5f5c6e6000aad71340e5d357a73894a2) · 第三节，内容指纹账本，逐字节回放段

[^5]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-live-compact-2) · [得物技术 · AI Agent 上下文越聊越长？我给 Agent 腾出了 4 万 Token｜得物技术](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547976&idx=1&sn=5f5c6e6000aad71340e5d357a73894a2) · 第四节，真实实测，六轮累计与单轮开销段

[^6]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-nebula-distributed-pic-1) · [小红书技术REDtech · 回收76%前缀未命中Token！小红书开源分布式PIC，开启KV复用新范式](https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247497296&idx=1&sn=9eadfba445533f35e3156b215bbdc2f4) · 第 2 节，围绕 PIC 片段统一管理集群资源，请求匹配段

[^7]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-nebula-distributed-pic-2) · [小红书技术REDtech · 回收76%前缀未命中Token！小红书开源分布式PIC，开启KV复用新范式](https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247497296&idx=1&sn=9eadfba445533f35e3156b215bbdc2f4) · 第 3.2 节，前缀缓存基线，回收率定义及结果段

[^8]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-live-compact-9) · [Datawhale · DeepSeek重磅开源！一张卡年入百万的秘诀](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247730971&idx=1&sn=a737469962fd198bb470f6c62cdf1ba8) · 第一节，前缀复用，正文第10行

[^9]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-live-compact-10) · [Datawhale · DeepSeek重磅开源！一张卡年入百万的秘诀](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247730971&idx=1&sn=a737469962fd198bb470f6c62cdf1ba8) · 第一节，输入吞吐的两种统计，正文第11行

[^10]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-live-compact-11) · [Datawhale · DeepSeek重磅开源！一张卡年入百万的秘诀](https://mp.weixin.qq.com/s?__biz=MzIyNjM2MzQyNg==&mid=2247730971&idx=1&sn=a737469962fd198bb470f6c62cdf1ba8) · 第一节，含命中输入的吞吐，正文第11行

[^11]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-nebula-distributed-pic-7) · [腾讯技术工程 · UltraCache：高性能 KV Cache 架构实践](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649812481&idx=1&sn=35a790428648a30ce26a1753589f6406) · 第6.1节推理服务的前缀复用，连续十五小时统计

[^12]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-nebula-distributed-pic-8) · [腾讯技术工程 · UltraCache：高性能 KV Cache 架构实践](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649812481&idx=1&sn=35a790428648a30ce26a1753589f6406) · 第6.1节图9说明，复用计数范围

[^13]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-ascend-decode-latency-tuning-3) · [得物技术 · 国产算力·昇腾 910C 大模型推理优化（上）：镜像更新与参数调优，提速 40%｜得物技术](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547397&idx=1&sn=07d58827badbc78b58ea3e9e247e21b6) · 第三节，性能剖析，主机侧调度开销段

[^14]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-ascend-decode-latency-tuning-4) · [得物技术 · 国产算力·昇腾 910C 大模型推理优化（上）：镜像更新与参数调优，提速 40%｜得物技术](https://mp.weixin.qq.com/s?__biz=MzkxNTE3ODU0NA==&mid=2247547397&idx=1&sn=07d58827badbc78b58ea3e9e247e21b6) · 第四节第一部分，推理框架版本升级，固定参数比较段

[^15]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-dfly-draft-cache-sharing-1) · [腾讯技术工程 · 最高提速4.2倍！腾讯混元开源新一代草稿模型DFly2](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649810004&idx=1&sn=b35ba02a3ba02c7204c12a483b58e9a8) · DFly2 架构，目标模型缓存和稀疏索引复用

[^16]: [Wiki 陈述](https://unirain.github.io/llm-wiki-site/#claim-dfly-draft-cache-sharing-2) · [腾讯技术工程 · 最高提速4.2倍！腾讯混元开源新一代草稿模型DFly2](https://mp.weixin.qq.com/s?__biz=MjM5ODYwMjI2MA==&mid=2649810004&idx=1&sn=b35ba02a3ba02c7204c12a483b58e9a8) · 实测对比，同等训练条件下的智能体任务
