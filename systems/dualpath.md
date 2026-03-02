# DualPath

- **Authors:** Yongtong Wu, Shaoyuan Chen, Yinmin Zhong + 10 co-authors (Peking University, Tsinghua University, DeepSeek-AI)
- **Link:** [arxiv](https://arxiv.org/abs/2602.21548)
- **Date:** 2026-02-25
- **Category:** systems
- **Source:** [@TheAITimeline tweet thread](https://x.com/TheAITimeline/status/2027825346012205554)

---

### ⚡ One-Line Verdict

A beautifully simple systems insight from DeepSeek's production infrastructure — decode engines' storage NICs are idle during agentic workloads, so use them as a second KV-cache loading path via RDMA — yielding up to 1.87x offline and 1.96x online throughput with performance approaching the theoretical zero-I/O-overhead ceiling, validated on DeepSeek-V3.2 (660B), DS-27B, and Qwen2.5-32B with cumulative ablations confirming each component's contribution.

### 🧠 Prerequisites — Know These First

- **Disaggregated (PD-separated) LLM inference** — Production architecture where prefill engines (PEs, compute-intensive prompt processing) and decode engines (DEs, memory-bandwidth-intensive token generation) run on separate GPU clusters. Standard at DeepSeek, Google, and other large-scale serving providers. The key property: PE and DE have fundamentally different resource utilization profiles.
- **KV-Cache persistence and storage I/O** — In multi-turn agentic workloads, the KV-cache from previous conversation turns must be persisted to external storage (not just GPU HBM) and reloaded when the next turn begins. With agents maintaining long context windows (32K-128K+), these KV-caches can be gigabytes per request. Loading them from storage saturates the Storage NIC (SNIC) bandwidth on prefill engines, creating the primary throughput bottleneck.
- **Storage NIC vs. Compute NIC** — Modern inference nodes have two types of network interfaces: Storage NICs (SNICs) connected to the storage network for loading/saving KV-caches, and Compute NICs (CNICs) connected to the compute network for inter-GPU communication (tensor parallelism, pipeline parallelism). DualPath's insight is that these two networks have complementary utilization patterns.
- **RDMA (Remote Direct Memory Access)** — Zero-copy, kernel-bypass networking that transfers data directly between GPU memory on different machines without CPU involvement. Used here to shuttle KV-cache from decode engines to prefill engines over the compute network with minimal latency overhead.
- **TTFT / TBT** — Time To First Token (latency from request arrival to first generated token) and Token-to-Token delay (inter-token latency during generation). These are the standard SLO metrics for online LLM serving.

### 🔑 Key Contributions

- **Bandwidth asymmetry identification:** The foundational observation that in disaggregated architectures serving agentic workloads, prefill engines' SNICs are saturated (loading KV-caches) while decode engines' SNICs sit completely idle (token generation is HBM-bandwidth bound, not storage-IO bound). This asymmetry is specific to the multi-turn agentic workload pattern and was not previously exploited.
- **Dual-path KV-cache loading:** A second loading path: storage → decode engine (via idle SNIC) → prefill engine (via RDMA over compute network). This effectively doubles the available storage bandwidth without any new hardware.
- **Three-component architecture:** (1) Layerwise prefill that hides HBM transfer overhead, (2) dual-path loading that doubles storage bandwidth, (3) adaptive global scheduler that dynamically balances load across both paths.
- **Ablation-confirmed contributions:** On DS-660B with 64K context / 2048 agents: layerwise prefill alone → 17% JCT reduction; + dual-path loading → 38% total; + adaptive scheduler → 46% total. Each component contributes independently.
- **Near-theoretical-ceiling performance:** On DS-660B, DualPath performance approaches the theoretical upper bound assuming zero I/O overhead — meaning the system nearly eliminates storage I/O as a bottleneck entirely.
- **Production validation:** Tested on DeepSeek's in-house inference system with real agentic workloads, not synthetic benchmarks.

### 🧬 Core Method

**The Problem — Bandwidth Asymmetry (Section 2-3):**

In disaggregated inference serving agentic workloads:
- Prefill engines receive a request, load the KV-cache from external storage via SNIC, process the new tokens, and send the updated KV-cache back.
- Decode engines receive transfer-in KV-cache from prefill engines via CNIC, generate tokens autoregressively, and send output tokens back.

The critical asymmetry: PE's SNIC is saturated (loading/saving multi-GB KV-caches), but DE's SNIC is completely idle (autoregressive generation doesn't use storage). Meanwhile, the compute network (CNIC) has spare capacity during KV-cache loading phases because it's only busy during the actual model execution.

**DualPath Architecture (Section 4):**

Three components, each contributing independently:

**Component 1 — Layerwise Prefill:** Instead of loading the entire KV-cache into GPU HBM before starting prefill computation, DualPath loads KV-cache layer-by-layer and overlaps loading with computation. This hides HBM transfer overhead within the compute time. Contribution: 17% JCT reduction.

**Component 2 — Dual-Path Loading:** The core innovation. KV-cache loading is split across two paths:
- **Path A (traditional):** Storage → PE via PE's SNIC
- **Path B (new):** Storage → DE via DE's idle SNIC → PE via RDMA over compute network

Path B works because: (a) DE's SNIC has zero utilization during agentic workloads, (b) RDMA over the compute network is zero-copy and doesn't interfere with latency-critical model execution traffic, (c) the compute network has spare capacity during KV-cache loading phases. Contribution: additional 21% JCT reduction (38% cumulative).

**Component 3 — Adaptive Global Scheduler:** A central scheduler monitors real-time bandwidth utilization on both paths and dynamically routes each KV-cache load request to whichever path has available bandwidth. This handles load imbalances, transient congestion, and varying request sizes. Contribution: additional 8% JCT reduction (46% cumulative).

**Models & Evaluation (Section 5):**

Three models tested on DeepSeek's in-house inference system:
- **DeepSeek-V3.2 (660B):** The flagship model. DualPath achieves up to 1.87x offline throughput improvement. Performance approaches the theoretical zero-I/O-overhead upper bound.
- **DS-27B (downscaled 660B):** Up to 1.78x throughput improvement.
- **Qwen2.5-32B:** Validates generalization beyond DeepSeek models.

**Offline results:** Up to 1.87x throughput improvement across models.
**Online results:** Average 1.96x throughput improvement without violating SLO constraints. TTFT remains stable as load increases (baseline TTFT spikes due to SNIC saturation). TBT (token-to-token) latency remains extremely stable — DualPath does not degrade generation latency.

### 🌳 Lineage & Positioning

- **Disaggregated inference:** Builds directly on Splitwise, DistServe, and Mooncake — the systems that established PD-separation as the production architecture for LLM serving. DualPath is the first to exploit the bandwidth asymmetry created by this separation.
- **KV-cache management:** Orthogonal to KV-cache compression (GQA, quantization, eviction) and KV-cache-aware scheduling (vLLM, SGLang). DualPath works at the storage/networking layer, not the algorithmic layer — it's complementary to compression techniques.
- **DeepSeek systems work:** Follows DeepSeek's pattern of infrastructure innovation (FlashMLA, DeepEP, etc.) — identifying specific bottlenecks in their production stack and engineering targeted solutions.
- **RDMA for ML:** Joins a growing literature on using RDMA for ML workloads (InfiniBand for training, RDMA for KV-cache transfer in inference). The specific insight of using the compute network for storage-like transfers is novel.
- **Agentic workload specificity:** The asymmetry only exists for multi-turn agentic workloads where KV-caches are large and persistent. Single-turn inference doesn't benefit because there's no KV-cache to reload.

### 📊 Evaluation Audit

**Strengths of the evaluation:**
- Three models tested (660B, 27B, 32B) — including DeepSeek's production flagship, providing genuine real-world validation
- Both offline (throughput-maximizing) and online (SLO-constrained) settings evaluated — the right thing to do for a systems paper
- Comparison against theoretical zero-I/O ceiling shows DualPath nearly closes the gap — this is the most convincing way to demonstrate the system's effectiveness
- Cumulative ablation study (layerwise prefill: 17%, + dual-path: 38%, + scheduler: 46%) cleanly decomposes the contributions
- Real agentic workloads, not synthetic benchmarks — production traces from DeepSeek's inference system

**Limitations of the evaluation:**
- **Proprietary infrastructure:** All evaluation on DeepSeek's in-house inference system — impossible to reproduce externally. The gains may depend on DeepSeek-specific networking topology, storage architecture, or scheduling decisions.
- **No open-source validation:** Results on vLLM, SGLang, or other open-source serving frameworks would dramatically increase the paper's impact and reproducibility.
- **Limited workload characterization:** What is the distribution of KV-cache sizes, context lengths, and inter-turn delays in the agentic workloads? How sensitive are the gains to these characteristics?
- **No comparison with alternative solutions:** What about KV-cache compression that reduces storage I/O? Or prefetching strategies that load KV-caches speculatively? These are complementary but competing approaches.
- **RDMA requirement:** The approach fundamentally requires RDMA-capable networking between DE and PE clusters. Many deployments (especially cloud-based) may not have this.

### 🔍 Strengths & Weaknesses

**Strengths:**
- The core observation (idle DE storage bandwidth) is simple, elegant, and clearly correct — this is the kind of insight that seems obvious in hindsight but nobody exploited before
- Near-theoretical-ceiling performance on DS-660B means the system nearly eliminates storage I/O as a bottleneck entirely
- Clean three-component decomposition with cumulative ablation (17% → 38% → 46%) is exemplary systems paper methodology
- ~2x throughput improvement on a 660B model translates to massive cost savings at DeepSeek's scale
- Pure systems optimization — no model changes required, no accuracy impact, no additional hardware
- TTFT stability under load (vs. baseline spike) is critical for production SLO compliance

**Weaknesses:**
- Entirely proprietary evaluation — zero reproducibility for anyone outside DeepSeek
- RDMA requirement limits deployment to high-end infrastructure (InfiniBand or RoCE)
- The global scheduler is a potential single point of failure and scaling bottleneck — centralized scheduling doesn't scale indefinitely
- Specific to disaggregated architectures with agentic workloads — the applicability domain is narrow (though growing rapidly)
- No comparison with complementary approaches (KV-cache compression, speculative prefetching, mixed-precision KV-cache)
- The compute network "spare capacity" assumption may not hold under high model-parallelism traffic — what happens when both DualPath and model parallel communication compete for CNIC bandwidth?

### 📐 Significance Rating

**Strong contribution** — The insight is simple and elegant, the execution is clean, and the results are impressive (near-theoretical-ceiling on a 660B model). The cumulative ablation is exemplary systems paper methodology. The main limitation is reproducibility — the evaluation is entirely on DeepSeek's proprietary infrastructure, so the community must take the results on trust. However, the observation about bandwidth asymmetry is fundamental and will influence how disaggregated inference systems are designed going forward. As agentic workloads become the dominant inference pattern, this type of optimization becomes increasingly important.

### 💡 Key Takeaway for Practitioners

If you're running disaggregated LLM inference at scale with agentic (multi-turn, long-context) workloads, DualPath's insight is immediately actionable: **your decode engines' storage NICs are sitting idle — use them.** The implementation requires: (1) RDMA-capable networking between your DE and PE clusters (InfiniBand or RoCE), (2) a KV-cache loading scheduler that can route loads to either PE's SNIC or DE's SNIC → PE's CNIC path, and (3) layerwise prefill to overlap I/O with computation. The cumulative ablation tells you where the value is: dual-path loading (21% JCT reduction) > layerwise prefill (17%) > adaptive scheduling (8%). Even if you can't implement the full system, the layerwise prefill alone is a free 17% improvement. For infrastructure planners: when designing your next inference cluster, provision the compute network with enough headroom for both model-parallel traffic AND KV-cache shuttle traffic. The bandwidth asymmetry will only worsen as context windows grow and agentic workloads proliferate. For non-disaggregated or non-RDMA setups, this paper's specific technique is not applicable, but the insight that storage I/O is the dominant bottleneck in agentic inference should inform your architecture decisions.
