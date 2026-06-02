# LLM Learning Map

## LLM 入门（基础概念与理论）

[LLM 的原理及应用](https://bytedance.feishu.cn/docx/E3KKdL5xbo2JYgxHooMcZHztnDg)

### 概览

[大模型原理入门](https://bytedance.larkoffice.com/docx/WdGTduK4uo57f0xoD95cmc3gndq)

#### 发展历程

[大模型预言记忆发展阶段分享](https://bytedance.feishu.cn/docx/ZrGtdzFfvoe8sBxsbnSc1Bl2nqh)

##### 早期语言基础

[RNN 语言模型](https://zhuanlan.zhihu.com/p/55884752)

##### 预训练语言模型时代

[图解 BERT、ELMo](https://jalammar.github.io/illustrated-bert/)

##### 大语言模型时代

[大语言模型综述](https://arxiv.org/html/2303.18223v16)

#### 基础概念

##### 规模定律

[解析大模型中的 Scaling Law](https://zhuanlan.zhihu.com/p/667489780)

##### 涌现能力

[Emergent Abilities of Large Language Models](https://ar5iv.labs.arxiv.org/html/2206.07682)

#### 主要类型
- 纯文本 LLM
- 代码 LLM
- 多模态 LLM [多模态大预言模型入门](https://bytedance.larkoffice.com/docx/NRspdySSAobI2YxbVsMcLM32nMe)

### AI / ML / NLP 基础

[NLP 基础与 Transformer 合集](https://space.bilibili.com/1369507485/lists/788485?type=season)

#### 人工智能基础

[Python 人工智能入门课](https://pll.harvard.edu/course/cs50s-introduction-artificial-intelligence-python)

##### 搜索与规划

[搜索算法](https://yey.world/2020/03/12/COMP90054-03/)

[规划导论](https://yey.world/2020/03/12/COMP90054-04/)

##### 知识表示

[知识表示](https://www.geeksforgeeks.org/artificial-intelligence/knowledge-representation-in-ai/)

[语义网络](https://www.geeksforgeeks.org/artificial-intelligence/semantic-networks-in-artificial-intelligence/)

[知识表示技术](https://www.scaler.com/topics/artificial-intelligence-tutorial/techniques-of-knowledge-representation/)

##### 推理系统

[专家知识驱动的规划系统](https://www.geeksforgeeks.org/artificial-intelligence/rule-based-system-in-ai/)

[人工智能中的概率推理](https://www.geeksforgeeks.org/artificial-intelligence/probabilistic-reasoning-in-artificial-intelligence/)

##### 贝叶斯概率

[通俗理解贝叶斯](https://blog.csdn.net/u011426016/article/details/90904799)

[三门问题](https://betterexplained.com/articles/understanding-the-monty-hall-problem/)

[频率学派与贝叶斯学派](https://zhuanlan.zhihu.com/p/337637096)

#### 机器学习基础

[机器学习工程科普](https://bytedance.feishu.cn/docx/IQVrdj2fDoVjVqxJ6hIcauYqnfe)

##### 监督学习

[监督学习](https://blog.csdn.net/2301_80744520/article/details/142600669)

##### 自监督学习

[The self-supervised learning cookbook](https://ai.meta.com/blog/self-supervised-learning-practical-guide/)

[Contrastive Representation Learning](https://lilianweng.github.io/posts/2021-05-31-contrastive/)

[Self-Supervised Learning: Blending Essence of Biological Intelligence into Machines](https://medium.com/albert-health/self-supervised-learning-blending-essence-of-biological-intelligence-into-machines-1be7a270eb47)

##### 无监督学习

[Introduction to Unsupervised Learning](https://www.datacamp.com/blog/introduction-to-unsupervised-learning)

[Unsupervised Learning Algorithms: Machine Learning Series for Beginners](https://anilpise7.medium.com/unsupervised-learning-algorithms-machine-learning-series-for-beginners-d95e54aeeea3)

##### 强化学习

[强化学习入门](https://blog.csdn.net/CltCj/article/details/119445005)

[强化学习](https://spinningup.readthedocs.io/zh-cn/latest/spinningup/rl_intro.html)

[A (Long) Peek into Reinforcement Learning](https://lilianweng.github.io/posts/2018-02-19-rl-overview/)

#### 深度学习基础

[深度学习入门](https://bytetech.info/videos/set/6912354131474645000/6886017089241513992)

[动手学深度学习](https://bytedance.larkoffice.com/file/MmA7bQxNmo9mgnxaefncU5menGc)

##### 神经网络基础

[从逻辑回归到神经网络](https://bytetech.info/videos/set/7424435096536580122/7426273047810129972?to=llm)

##### 反向传播

[实现一个简单的神经网络](https://bytetech.info/subject/7425934514143248399/7424074744275664931?to=llm)

##### 激活函数

[激活函数](https://arxiv.org/abs/2402.09092)

##### 优化算法

[Deep Learning Tuning Playbook](https://github.com/google-research/tuning_playbook)

[A Recipe for Training Neural Networks](https://karpathy.github.io/2019/04/25/recipe/)

##### 评估方法

[Evaluation metrics and statistical tests for machine learning](https://www.nature.com/articles/s41598-024-56706-x)

#### 自然语言处理基础

[自然语言处理现状及应用](https://bytetech.info/articles/6940076210374311972)

[Speech and Language Processing](https://web.stanford.edu/~jurafsky/slp3/)

##### 向量词技术

[一文理解 Embedding](https://bytedance.larkoffice.com/docx/VR2kdH3nOoMrVqxATzFc8omwnyc)

##### 序列标注

[序列模型与循环神经网络](https://bytetech.info/subject/7425934514143248399/7427008510065868826?to=llm)

##### 预训练语言模型

[RoBERTa: A Robustly Optimized BERT Pretraining Approach](https://ar5iv.labs.arxiv.org/html/1907.11692)

[Improving Language Understanding by Generative Pre-Training](https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf)

### Transformer 架构基础

[Transfor 原理剖析](https://bytedance.larkoffice.com/docx/CGo0dnN3Io49RdxNKsTcl2SKn0e)

[Attention Is All You Need](https://arxiv.org/html/1706.03762)

#### 整体结构

#### 结构拆解分析

[The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)

[Transformer 系列模型原理及应用](https://bytetech.info/articles/6921231678946050056)

#### 可一步步运行的源码学习

Tensorflow: [理解语言的 Transformer 模型](https://www.tensorflow.org/tutorials/text/transformer?hl=zh-cn)

PyTorch: [Tutorial 6: Transformers and Multi-Head Attention](https://uvadlc-notebooks.readthedocs.io/en/latest/tutorial_notebooks/tutorial6/Transformers_and_MHAttention.html)

#### 核心组件

##### 注意力机制

[注意力机制介绍](https://zhuanlan.zhihu.com/p/105335191)

稀疏注意力机制

[Generative modeling with sparse transformers](https://openai.com/index/sparse-transformer/)

[Generating Long Sequences with Sparse Transformers](https://ar5iv.labs.arxiv.org/html/1904.10509)

局部注意力

[Demystifying Sparse Attention: A Comprehensive Guide from Scratch](https://medium.com/%40vishal09vns/sparse-attention-dad17691478c)

低秩近似

[Linformer: Self-Attention with Linear Complexity](https://ar5iv.labs.arxiv.org/html/2006.04768)

##### 位置编码

[Positional Encoding in Transformer-Based Time Series Models: A Survey](https://arxiv.org/html/2502.12370v1)

##### 层化归一

[Normalization (machine learning)](https://en.wikipedia.org/wiki/Normalization_(machine_learning))

##### 残差连接

[Why are residual connections needed in transformer architectures?](https://stats.stackexchange.com/questions/565196/why-are-residual-connections-needed-in-transformer-architectures)

[Attention in Transformers: residual connection layer, a shortcut that makes it work](https://medium.com/@mariaprokofieva/attention-in-transformers-residual-connection-layer-a-shortcut-that-makes-it-work-165b52566167)

##### 激活函数

[Transformer Activation Functions and their Details](https://sathvikjoel.github.io/posts/tech/05032024_activationfunctions/)

#### 架构扩展

##### 编码器架构变体

- BERT
- RoBERTa
- DeBERTa
- ALBERT
- ELECTRA
- Longformer
- Reformer
- Performer
- Linformer
- BigBird
- ModernBERT

##### 解码器架构变体

- GPT-2/3/4
- LLaMA
- Mistral
- GPT-Neo/X
- Phi-2
- BLOOM
- ChatGLM

##### 混合架构变体

- T5/UL2/BART
- Pointer-Generator
- Switch Transformer
- PerceiverIO
- RETRO
- MoE-Hybird

## LLM 初阶（核心技术和开发工具）

### 开发工具与框架

#### 基础开发环境

[开发机部署模型](https://bytedance.feishu.cn/docx/OWk8dTo4JoLTXJxJJcVc8rfInPi)

#### LLM 应用框架

[常用框架对比](https://bytedance.larkoffice.com/docx/EK4LdrckaoagFsxUU2icRNdsnNe)

- LangChain
- LangGraph
- LlamaIndex
- Semantic Kernel

#### 部署与服务框架

[大模型推理部署](https://bytetech.info/subject/7425934514143248399/7428148627115409434?to=llm)

##### 推理服务框架

[LLM推理导论](https://bytedance.larkoffice.com/docx/ZDPgdjniJoqsmrxNWGzcQ9xEnch)

- [vLLM](https://vllm.hyper.ai/docs/getting-started/quickstart/)
- [sglang](https://www.aidoczh.com/sglang/)
- [Ollama](https://www.runoob.com/ollama/ollama-tutorial.html)

##### 模型压缩工具

- [llmc](https://llmc-zhcn.readthedocs.io/en/latest/)

#### LLM Ops 工具

[LLMOps：工程师的入门实践](https://bytedance.larkoffice.com/docx/XWWJdcQaeoe138xaeB8cZ2C6nNg)

实验追踪工具

- [wandb](https://github.com/wandb/wandb)

日志与监控工具

- LangSmith
- Fornax

评估工具

- [PromptBench](https://github.com/microsoftarchive/promptbench)

### 应用开发基础

[零基础入门大模型应用开发](https://bytedance.larkoffice.com/docx/MrdUdA7Q1oTWytx9CCIcNLDnnZg)

#### 提示工程基础

- [Prompt Engineering](https://bytetech.info/videos/set/7389467288091000851/7389567931216363572?to=LLM)
- [Prompt Engineering 指北](https://bytetech.info/articles/7376493001487351817?to=llm#ZRtbdm67mopr2dxtd00ciGfPnee)

提示设计原则
[Best practices for prompt engineering with the OpenAI API](https://help.openai.com/en/articles/6654000-best-practices-for-prompt-engineering-with-the-openai-api)
提示模板
[LangChain PromptTemplates 提示词模板](https://zhuanlan.zhihu.com/p/717305938)
Few-Shot
[The Few Shot Prompting Guide](https://www.prompthub.us/blog/the-few-shot-prompting-guide)

#### 检索生成增强基础

- [检索增强(RAG)的LLM生成技术](https://bytedance.larkoffice.com/docx/ZtnMdUSsQo4iGTxRZHTcpUkmnqb?bk_entity_id=enterprise_7234391867344093212)
- [一文完全读懂RAG](https://bytedance.larkoffice.com/docx/KUuvdiNR0oYPYrxshAYcikDGnwb)

向量数据库
[What Exactly is a Vector Database and How Does It Work](https://milvus.io/zh/blog/what-is-a-vector-database.md)
[一文科普AI时代的技术基座：向量数据库](aifun.cc/yiwenkepuaishidaidejishujizuoxiangliangshuju.html)
文档处理
检索策略
[ByteES 文档检索](https://bytedance.larkoffice.com/docx/ULgMdTh2ioivWVxejm5clNyBnde)

#### 评估与优化

[LLM 模型效果评估](https://bytedance.feishu.cn/docx/Cz9KdoeZNoSQfqxT1j9cuB6Fnig)

评估指标
[大模型评测指标全解析：如何精准衡量AI模型的性能](https://zhuanlan.zhihu.com/p/730823849)
人工评估方法
[FlagEval大模型评测平台](https://flageval.baai.ac.cn/#/home)


#### 应用场景

- 对话系统
[客服对话大模型-算法落地与探索](https://bytedance.larkoffice.com/docx/ME16dih9KoQqn1xlYL7cnvYUnoE)
- 搜索系统
[搜广推模型 Scaling Up](https://bytetech.info/activity/7480829732118380598)
- 推荐系统
[推荐系统下的超长序列建模](https://bytetech.info/activity/7502341077065023498)
- 广告系统
[LLM 在广告落地页场景的应用](https://bytedance.larkoffice.com/docx/PVBMd1bGpouRuDxWo9CcmgHtnMc)
- 企业信息
[大模型应用在采购寻源场景的落地实践](https://bytedance.larkoffice.com/docx/NdpIdbkgWoMQUJxoWY9cHVlcnud?)

### 模型微调

[一个外行的大模型微调心得](https://bytedance.larkoffice.com/docx/MG4KdaY4XoF4wEx8JUUcPUNlnhc)

[如何微调大模型并部署](https://bytedance.larkoffice.com/docx/Wb0cdqZZIo5NzgxTYNPcHynhn2c)

[本地部署不够用？教你低成本微调，打造私人大模型进阶版本！](https://bytedance.larkoffice.com/docx/XhRJdk5aIoumJFx5khucb4U7njf)

#### 参数高效微调技术

[PEFT - 参数高效微调](https://bytedance.larkoffice.com/docx/OnRpdN80JoiUC6xgbbEcHPhHnIf)

- LoRA [LLM - 图说 Transformer 数说 LoRA](https://bytedance.sg.larkoffice.com/docx/KWCmdOgN0o0c7nx3RH7lfNQfgIg)
- Prefix Tuning [深入理解Prefix Tuning](https://zhuanlan.zhihu.com/p/639685912)
- Prompt Tuning [Prompt Tuning：深度解读一种新的微调范式](https://developer.volcengine.com/articles/7382289947434156070)
- RL [LLM 强化学习浅析 - RLHF / PPO、DPO、KTO、CPO、ORPO](https://bytedance.sg.larkoffice.com/docx/Jq4kda9MConTGdxIdgllSVeCgWh?)
- 指令微调 [大语言模型指令调优综述](https://hub.baai.ac.cn/view/31193)
- RLPH [大模型RLHF方法一文通](https://bytedance.larkoffice.com/docx/CSukd8r0ho9aIyxx1d0cPjknngf)

#### 对齐技术

[LLMDA - 基于LLM的通用风险样本增强模型](https://bytedance.larkoffice.com/docx/V3xOdde9mokbQSxvgcOcmHNgn8d)

[Large Language Model Alignment: A Survey](https://arxiv.org/abs/2309.15025)

##### 价值观对齐

[价值观罗盘：如何让大模型与人类价值观对齐?](https://hub.baai.ac.cn/view/36742)

##### 偏好对齐

[大模型偏好对齐全家桶 - RL侧](https://developer.volcengine.com/articles/7382406620367552521)

##### 安全对齐

[How Alignment and Jailbreak Work: Explain LLM Safety through Intermediate Hidden States](https://arxiv.org/abs/2406.05644)

### 内部开发平台

[TODO]

### AI Coding

#### 原理解析

- [AI Coding 原理浅析](https://bytedance.larkoffice.com/docx/MzKYdPsx9onKSCxP0tkc6zKMngg)
- [AI Coding 原理浅析2](https://bytedance.larkoffice.com/docx/Cyc3dvnvDogj9lxKSLRchxLqnhd?)

#### 工具与模型

[TODO]

#### 工程范式

- 提示工程 [Context工程实战：通往Coding Agent之路](https://bytedance.larkoffice.com/docx/IGJodlHS6oZjF4xmZM3c6kwUnvc)
- AI Coding 评测指标 [AI Coding 上下文工程体系怎么搞？试试三层架构设计](https://bytedance.larkoffice.com/docx/MCCEdjZ5Kou6AJx1M7OciJyWnAS)

#### 最佳实践

[TODO]

## LLM 进阶（高级技术和优化方法）

[大预言模型从理论到实践](https://bytedance.larkoffice.com/file/RQPjb1Zi6oHHzixB9l2cwQVGnTc)

### 推理增强

#### 高级提示工程

[提示工程的艺术1](https://bytedance.larkoffice.com/docx/Eni3dwZjxopWbAxUESAc2Iupn8g)
[提示工程的艺术2](https://bytedance.larkoffice.com/docx/W5PJdcRENoOkPpxWTv2cZUa0nnf)

- 提示优化技术
- 动态提示生成
- 多伦提示策略

#### 高级 RAG 技术

[基于 RAG 的 AI 知识增强](https://bytetech.info/videos/set/7389467288091000851/7390341835447042088?to=LLM)
[解决RAGの七宗罪](https://bytedance.larkoffice.com/docx/BWg2djb8toVcNSxjz8GcUbOonAf)

- 混合检索策略
- 语义缓存
- 知识图谱增强

#### 工具增强推理

- 函数调用 [大型语言模型的新突破：函数调用功能（Function calling）及其应用](https://bytetech.info/articles/7428645953185251343)
- MCP [字节云MCP: 让模型如虎添翼](https://bytedance.larkoffice.com/wiki/WtOUwGG2jigEnVkubWYcrf1En6e)
- API 集成
- 外部工具使用

#### 思维链与推理框架

[从o1到ThinkingClaude，浅谈大模型思维链](https://bytedance.larkoffice.com/docx/LdAndkWsWo2YEIxUlGKcDmb8n6c)
[大模型推理框架及优化](https://bytetech.info/videos/set/7439203142644400178/7457518290366119976)

- 思维链方法 
- 自我反思
- 迭代推理框架

### Agent 与多模态

[AI Agent 实践指北](https://bytedance.larkoffice.com/docx/I0M1dbCb4oqhTwxO9qPc5XT9nvb?)

#### Agent 架构设计

[聊聊 Agent 架构 - Single Agent / MCP / Multi-Agent](https://bytedance.larkoffice.com/docx/Blp8dAthAoY2HJxOIaXcGiisnWh)
[Agent 架构浅析](https://bytedance.larkoffice.com/docx/B438dFpinob19axwO2LcpZv9nqf)

- 目标规划能力
- 行动执行框架
- 反馈学习机制

#### 多模态融合（视觉-语言模型等）

[MultiModal：视频多模态分类自研框架](https://bytetech.info/articles/7135288498063409183)

- 跨模态对齐
- 多模态表示学习
- 多模态推理

#### 记忆与规划能力

[Agent技术解读：Planning（规划）模块](https://bytedance.larkoffice.com/docx/MnsPd0tUBoykyBxQhIEc8io8nig)
[Agent技术解读：Memory记忆模块](https://bytedance.larkoffice.com/docx/YV1Hd0xnXorAmdxyQ1TcY6qMnuf)

- 长期记忆机制
- 复杂任务规划
- 目标分解

#### 多 Agent 协作

[大模型 Agent 之间的通讯协议 A2A](https://bytedance.larkoffice.com/docx/ENtudYHHJoSLBBxnP3qcCE77nhC)
[A2A 协议：Agent 开发与协作实践](https://bytedance.sg.larkoffice.com/docx/CE74dOaRXoHHj4xR68vlZS2ygWg)

- Agent 通信协议
- 协作决策框架
- 角色分配策略

### 模型训练与定制

[零基础学模型 - GPT训练实践](https://bytedance.larkoffice.com/docx/H9pHdqTkbotK6ExuOJEcLbggnXg)

#### 预训练技术

[大模型训练流程概述](https://bytedance.larkoffice.com/docx/SEdddCEyYoM8nnx2qS4chDupnEf)

- 自监督学习方法
- 预训练目标函数
- 数据处理技术

#### 数据准备与增强

[LLM 数据处理方法](https://bytedance.larkoffice.com/docx/N4SFdKsGkoB7BsxLwC8c401bnqd)

- 数据标注策略
- 合成数据生成
- 数据增强技术

#### 领域适应与特化

- 领域知识注入
- 专业能力增强
- 行业术语学习

#### 微调评估与迭代

- 错误分析方法
- 持续学习策略
- 性能监控

#### 分布式训练

[分布式训练简介与选型](https://bytetech.info/videos/set/7439203142644400178/7452171988920959003)
[A rapid guide about LLM’s training in parallelism](https://medium.com/@yananchen1116/a-rapid-guide-about-llms-training-in-parallelism-d6edf0dba876)
[huggingface: ultrascale-playbook](https://huggingface.co/spaces/nanotron/ultrascale-playbook)

- 数据并行 [PyTorch Distributed: Experiences on Accelerating Data Parallel Training](https://ar5iv.labs.arxiv.org/html/2006.15704)
- 模型并行 [Model Parallelism on Distributed Infrastructure: A Literature Review from Theory to LLM Case-Studies](https://arxiv.org/html/2403.03699v1)
- 流水线并行 [Pipeline Parallelism](https://www.deepspeed.ai/tutorials/pipeline/)
- 专家并行
- 混合策略并行 [Parallelism methods](https://huggingface.co/docs/transformers/en/perf_train_gpu_many)

#### 强化学习

[图解大模型算法](https://github.com/changyeyu/LLM-RL-Visualized)

- 训练框架 - verl
  [VeRL 强化学习训练实践](https://bytedance.larkoffice.com/docx/S9E8dKLDMoTW66xnnwZcViq4nyc)
  [verl训练](https://bytedance.larkoffice.com/docx/GaufdiiBIoTuVHxdMIEc8ljTnEf)
- 开源框架
    - TRL
    - Colossal-AI
    - OpenRLHF

### 推理优化

[LLM推理加速方案介绍和实验总结](https://bytedance.larkoffice.com/docx/KbCOd1SrVo92EKxGnUDcfezUnx5)
[https://bytedance.larkoffice.com/docx/SFvxdmxXhoKrcPxHsiKcLa5Ensh](https://bytedance.larkoffice.com/docx/SFvxdmxXhoKrcPxHsiKcLa5Ensh)

#### 离线优化策略

[https://bytedance.larkoffice.com/docx/S3gMd9ahVopQ0gxC9X0cMR5nnVe](https://bytedance.larkoffice.com/docx/S3gMd9ahVopQ0gxC9X0cMR5nnVe)

- 量化技术
    [模型量化技术简介](https://bytedance.larkoffice.com/docx/MnXRd8Xg2ou4JYxm5aAc040kngg)
    [QLoRa](https://bytedance.larkoffice.com/docx/GhAFdxeJCo8OHFxby2DcuwI9nRe)
- 剪枝技术
- 知识蒸馏 [知识蒸馏简单介绍](https://bytedance.larkoffice.com/docx/TQ8Pdt574oqeM5x7CnEc2OWbnfc)

#### 在线优化策略

[vLLM推理加速设计与实现](https://bytedance.larkoffice.com/docx/C8ntdfgUeovFQIxxJh9cuwZnnvd)

- 推理加速算法 [LLM 推理加速技术分享](https://bytedance.larkoffice.com/docx/HH5JdjMYzop1C7xkiAbcjY0nnje)
- 内存优化技术
- 批处理优化

#### 系统层优化

[大模型推理优化和质量保障](https://bytedance.larkoffice.com/docx/WkaTdtMDsoR329x2Z4bcglV3n8f)

- 硬件加速方案
- 分布式推理
- 边缘部署优化