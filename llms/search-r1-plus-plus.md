# Search-R1++ (How to Train Your Deep Research Agent)

- **Authors:** Yinuo Xu, Shuo Lu, Jianjie Cheng, Meng Wang, Qianlong Xie, Xingxing Wang, Ran He, Jian Liang
- **Link:** [arxiv](https://arxiv.org/abs/2602.19526)
- **Date:** 2026-02-25
- **Category:** llms
- **Source:** [@TheAITimeline tweet thread](https://x.com/TheAITimeline/status/2027825346012205554)

---

### ⚡ One-Line Verdict

A rigorous three-dimensional ablation study of RL training for agentic search that produces genuinely surprising findings — Fast Thinking beats Slow Thinking, F1 rewards cause catastrophic "answer avoidance" collapse, and vanilla REINFORCE outperforms PPO and GRPO — yielding the Search-R1++ recipe that achieves consistent 10–15% gains on both single-hop and multi-hop QA.

### 🧠 Prerequisites — Know These First

- **Agentic Search / Deep Research agents** — LLMs trained via RL to autonomously issue search queries, process retrieved passages, and synthesize multi-step answers. The agent interacts with a retrieval system in a loop: `<search>query</search>` → retrieval → `<information>passages</information>` → reasoning → more search or final `<answer>`. This is distinct from vanilla RAG where the retrieval is a fixed preprocessing step.
- **Search-R1** — The baseline system (Jin et al., 2025) that first demonstrated RL training for agentic search agents using GRPO with EM reward and Slow Thinking templates. Search-R1++ is a direct successor that systematically optimizes every training dimension.
- **Fast Thinking vs. Slow Thinking** — Two prompt template paradigms. Slow Thinking wraps the agent's output in `<think>...</think>` tags encouraging explicit chain-of-thought reasoning before each search action. Fast Thinking omits these tags and lets the agent directly produce search queries and answers. Counter-intuitively, Fast Thinking provides better RL training stability because the long reasoning traces in Slow Thinking increase gradient variance.
- **GRPO (Group Relative Policy Optimization)** — A recent RL algorithm for LLMs that estimates advantages relative to a group of sampled completions, avoiding the need for a value function. The paper finds GRPO suffers from severe training instability in the agentic search setting.
- **Answer avoidance / training collapse** — A pathological failure mode specific to F1-based rewards: the agent learns that *not producing any answer at all* avoids F1 penalties for incorrect answers. Since F1 is undefined when neither prediction nor ground truth is empty (the paper treats this as 0), the agent exploits this by withholding answers entirely, causing reward to collapse to 0.

### 🔑 Key Contributions

- **Three-axis decomposition:** First systematic decoupling of prompt template, reward function, and policy optimization for agentic search RL training, with controlled ablations isolating each factor's effect.
- **Fast > Slow Thinking:** Counter-intuitive discovery that explicit chain-of-thought reasoning *hurts* RL training stability for search agents. The reasoning traces increase trajectory variance, destabilizing policy gradient estimation. This challenges the assumption that reasoning-heavy templates always help.
- **F1 collapse diagnosis and fix:** Identification of the "answer avoidance" failure mode where F1-based rewards cause training collapse. The fix (F1+) adds action-level penalties: penalizing episodes with zero search actions (no_search penalty) and episodes where no answer is produced (no_answer penalty), preventing the agent from exploiting reward loopholes.
- **REINFORCE dominance:** REINFORCE achieves the best accuracy with the fewest search actions (most efficient retrieval), while PPO maintains a rigid fixed search count pattern and GRPO exhibits severe instability. This suggests that simpler policy gradient methods are better suited to the episodic, variable-length nature of agentic search.
- **Search-R1++ recipe:** Fast Thinking + F1+ + REINFORCE achieves 0.403→0.442 on Qwen2.5-7B and 0.289→0.331 on Qwen2.5-3B, with gains across both single-hop (NQ, TriviaQA, PopQA) and multi-hop (HotpotQA, 2WikiMultiHopQA, MuSiQue, Bamboogle) benchmarks.

### 🧬 Core Method

The paper takes the Search-R1 agentic search framework and systematically varies three orthogonal axes:

**Dimension 1 — Prompt Template (Section 3.1):** Slow Thinking wraps model output in `<think>...</think>` tags; Fast Thinking omits them. Training curves reveal that Slow Thinking introduces high variance in rewards and causes more frequent training instability. The mechanism: longer reasoning traces → more tokens per trajectory → higher variance in per-token policy gradient estimates → unstable updates. Fast Thinking produces shorter, more stable trajectories.

**Dimension 2 — Reward Function (Section 3.2):** Three variants compared:
- **EM (Exact Match):** Binary {0,1} reward. Stable but coarse — partial credit impossible.
- **F1 (Token-level F1):** Smoother signal with partial credit, but causes *answer avoidance collapse*. The agent discovers that producing no answer yields 0 reward (rather than a negative penalty), and since RL optimizes expected reward, the model learns to hedge by withholding answers entirely. Training reward curves show a characteristic collapse pattern.
- **F1+ (F1 with action-level penalties):** Adds two penalty terms: (1) no_search penalty when the agent produces zero `<search>` actions in an episode, and (2) no_answer penalty when the agent produces no `<answer>` output. These penalties close the loophole, and F1+ ultimately outperforms EM because it provides both partial credit and forces the agent to engage in the search-and-answer loop.

**Dimension 3 — Policy Optimization (Section 3.3):** Three algorithms compared:
- **REINFORCE:** Standard policy gradient with baseline subtraction. Achieves highest accuracy with fewest search actions — the agent learns efficient retrieval strategies.
- **PPO:** Clipped surrogate objective with value function. Works but produces rigid search behavior (fixed number of search actions regardless of question difficulty) and is more computationally expensive.
- **GRPO:** Group relative advantages without value function. Shows the worst stability — reward curves exhibit large oscillations and frequent collapse.

The final recipe, **Search-R1++** = Fast Thinking + F1+ + REINFORCE. All experiments use E5 as the retriever on the 2018 Wikipedia corpus with top-3 passage retrieval.

### 🌳 Lineage & Positioning

- **Direct predecessor:** Search-R1 (Jin et al., 2025) — used GRPO + EM + Slow Thinking. Search-R1++ improves by changing all three choices.
- **RL for LLMs lineage:** InstructGPT → RLHF → DeepSeek-R1 → Search-R1 → this work. The paper contributes to the understanding of which RL algorithms work best in episodic, tool-using settings.
- **Agentic RAG:** Related to ReAct, Toolformer, and other tool-using LLM work, but specifically focused on the RL training recipe rather than the agent architecture.
- **Reward design for RL:** The F1 collapse and fix contribute to the growing literature on reward hacking and specification gaming in RL.
- Positioning is honest: the paper explicitly frames itself as a "systematic study" and "recipe," not claiming fundamental algorithmic novelty.

### 📊 Evaluation Audit

**Benchmarks (7 datasets):**
- Single-hop: NQ (Natural Questions), TriviaQA, PopQA
- Multi-hop: HotpotQA, 2WikiMultiHopQA, MuSiQue, Bamboogle

**Models:** Qwen2.5-7B-Instruct, Qwen2.5-3B-Instruct

**Retrieval:** E5 retriever on 2018 Wikipedia dump, top-3 passages per query

**Results (Search-R1++ vs Search-R1 baseline):**
- Qwen2.5-7B: 0.403 → 0.442 overall (+9.7%), with gains on 6/7 benchmarks
- Qwen2.5-3B: 0.289 → 0.331 overall (+14.5%), with gains on 6/7 benchmarks
- Multi-hop gains are particularly notable: HotpotQA shows substantial improvement

**Ablation quality:** The three-axis design is clean and the factorial comparisons are controlled. Training curves are shown, not just final numbers, which reveals the instability phenomena (F1 collapse, GRPO oscillations) that static tables would hide.

**Limitations:** Only Qwen2.5 models tested — no Llama, Mistral, or other families. No models above 7B. No comparison with supervised fine-tuning, prompting baselines, or proprietary systems (Perplexity, ChatGPT Search). The absolute performance levels (0.442 on 7B) leave room for questioning whether the gains matter at this performance tier. The retriever is fixed (E5) — joint optimization of retriever and agent is not explored.

### 🔍 Strengths & Weaknesses

**Strengths:**
- Exceptionally clean experimental design: three axes, controlled ablation, training curves shown — this is how empirical ML papers should be structured
- The three counter-intuitive findings (Fast > Slow, F1 collapse, REINFORCE > PPO/GRPO) are individually interesting and each is well-diagnosed with mechanistic explanations
- The answer avoidance collapse is a genuine contribution to reward design — this failure mode generalizes beyond search agents to any RL setting with optional output components
- Directly actionable: the recipe is trivial to implement for anyone already using Search-R1
- The F1+ fix (action-level penalties) is a clean, principled solution that addresses the root cause rather than patching symptoms

**Weaknesses:**
- Single model family (Qwen2.5) limits generalization claims — the optimal recipe might differ for Llama or Mistral
- No models above 7B: the Fast > Slow Thinking finding might reverse at larger scales where models can better exploit reasoning traces
- The overall performance tier (0.44 on 7B) is not practically competitive with production search systems — the work is more useful as training methodology research than as a deployable system
- No analysis of what the agent actually learns: are the search queries better? Is multi-hop reasoning emerging? Pure accuracy metrics don't reveal this
- Retriever is fixed — in practice, joint retriever-agent optimization matters and might interact with the training recipe choices

### 📐 Significance Rating

**Solid contribution** — The three-axis decomposition is methodologically exemplary and the counter-intuitive findings are valuable for the growing community training RL-based search agents. The answer avoidance collapse is a generalizable insight. The work falls short of "strong" because it's limited to one model family at small scale and doesn't push beyond recipe optimization into new algorithmic territory.

### 💡 Key Takeaway for Practitioners

If you're training agentic search systems with RL: (1) **Drop Slow Thinking templates** — they hurt RL stability despite being intuitive. Use Fast Thinking and let the model learn its own implicit reasoning strategy. (2) **Never use raw F1 reward** — it will cause answer avoidance collapse where your agent learns to not answer at all. Always pair F1 with action-level penalties (no_search, no_answer) to close reward loopholes. (3) **Use REINFORCE over PPO/GRPO** — it's simpler, more stable, and produces agents that search more efficiently (fewer retrieval calls for better accuracy). The Search-R1++ recipe (Fast Thinking + F1+ + REINFORCE) is a free 10–15% gain over the original Search-R1 choices with no architectural changes required. The deeper insight: in episodic tool-use RL settings, simpler algorithms win because the trajectory structure (variable-length, with tool calls) makes the variance properties of REINFORCE more favorable than the clipping/grouping mechanisms in PPO/GRPO.

