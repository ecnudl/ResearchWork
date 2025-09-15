# MemoCue: Empowering LLM-Based Agents for Human Memory Recall via Strategy-Guided Querying (2025)

- **作者**: Qian Zhao, Zhuo Sun, Bin Guo, Zhiwen Yu  
- **机构**: Northwestern Polytechnical University  
- **来源**: arXiv (2025-07-31)  
- **链接**: [arXiv 摘要页](https://arxiv.org/abs/2507.23633) | [PDF](https://arxiv.org/pdf/2507.23633)  

---

## 简要描述
提出一种**策略引导的记忆召回**框架，让 Agent 在用户遗忘场景下，不再只靠被动检索已有记忆，而是**把原始提问转化为富含线索的提示式问题（cue query）**，以主动激活用户记忆。核心包括：
- **5W Recall Map**：用 *What/Who/Where/When/Why* 映射 5 类遗忘情景，并为每类定义 **15 种召回策略**；
- **SGR-MCTS**：把选策略 & 生成提示问题建模成层级 MDP，用 **MCTS** 搜索高质量策略路径，并设计 **细粒度奖励**（准确度、聚焦度、深度）；
- **MemoStrategy 数据集**：从上面流程收集指令调优样本（\~5.8k），微调得到 **MemoCue**；
- **评测**：在 **PerLTQA / LoCoMo / MemoryBank** 上，相比 Zero-shot/Few-shot/CoT 等基线，**BRS**（平衡新颖度 vs 回答准确的指标）显著提升；人评也显示在启发性、智能性、一致性等维度更优。  

> 以上要点均来自你给的 PDF。:contentReference[oaicite:0]{index=0}

---

## 关键词 / Tags
\Agent Memory\, \Strategy-Guided Recall\, \5W Map\, \MCTS\, \MemoStrategy\, \PerLTQA\, \LoCoMo\, \MemoryBank\

## 我的笔记
- **亮点**：把记忆召回从存量够不够转成提示是否有效，降低对完整记忆库的依赖；MCTS + 细粒度奖励很贴合应用。  
- **可能的放置位置**：既可归入 *参数化记忆/Agent 记忆策略*，也可在 *Agent Memory* 单独分栏。  
- **待观察**：真实用户长期 A/B（不同人群、不同设备）与安全/隐私策略。
