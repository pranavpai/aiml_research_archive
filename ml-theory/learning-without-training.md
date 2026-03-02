# Learning Without Training

- **Authors:** Ryan O'Dowd (PhD Dissertation, Claremont Graduate University; advised by H.N. Mhaskar)
- **Link:** [arxiv](https://arxiv.org/abs/2602.17985)
- **Date:** 2026-02-24
- **Category:** ml-theory
- **Source:** [@TheAITimeline tweet thread](https://x.com/TheAITimeline/status/2027825346012205554)

---

### ⚡ One-Line Verdict

A mathematics PhD dissertation containing three analytically-driven projects that replace gradient-based optimization with constructive approximation on manifolds, function liftings for transfer learning, and a graph-based active learning algorithm (MASC) — solid theoretical work with niche experimental validation on small datasets, but far from mainstream ML relevance.

### 🧠 Prerequisites — Know These First

- **Constructive approximation** — Building an explicit approximation formula directly from data (no optimization loop). The dissertation's central thesis is that you can bypass gradient descent entirely by constructing approximants from mathematical theory.
- **Localized kernels on spheres (Φ_{n,q})** — Specially designed univariate kernels that are spherical polynomials of degree < n on SS^q. The key ingredient in Chapter 2: they localize the approximation so that faraway data points don't pollute the estimate, without needing to first learn the manifold.
- **Function liftings** — Extending a function known on part of a domain to the full domain while controlling smoothness. Chapter 3 studies when this is possible and how smoothness degrades — relevant to transfer learning.
- **MASC (Manifold Approximation via Signal Classification)** — The novel active learning algorithm in Chapter 4. It builds a graph via distance-thresholding, identifies clusters, queries a modal point per cluster, extends labels, then iteratively increases the threshold η.
- **Fine structure condition** — An assumption on the data distribution requiring that class supports have well-separated support sets. It's what allows the signal-separation-to-classification reduction to work theoretically.

### 🔑 Key Contributions

- A constructive (non-optimized) function approximation method on unknown manifolds that projects data to a sphere SS^q and applies localized kernels, achieving approximation rate O((log M / M)^{γ/(q+2γ)}) without manifold learning as a preprocessing step (Theorem 2.1.2). This bypasses the traditional two-step pipeline of "learn manifold, then approximate."
- Theory for local transfer learning via function liftings on "joint data spaces," characterizing which subsets of the target domain admit smooth liftings and how local smoothness is preserved.
- MASC: a graph-based active learning algorithm grounded in signal separation theory, which unifies point-source signal separation with classification under a fine-structure condition (Theorem 4.5.1).
- Empirical demonstration that MASC achieves 84.4% accuracy in 15.5s on Indian Pines (vs. LAND 79.5%/19.6s and LEND 82.8%/97.6s) and 97.1% in 110.8s on Salinas (vs. LEND 99.2%/669.1s).

### 🧬 Core Method

**Chapter 2 (Manifold Approximation):** Given data D = {(y_j, z_j)} on an unknown q-dimensional manifold X ⊂ ℝ^Q, project X to the sphere SS^Q via inverse stereographic projection. Construct an approximant F_n(D; x) = (1/M) Σ z_j Φ_{n,1}(x · y_j), where Φ_{n,q} are localized spherical polynomial kernels. The localization property means only nearby data points contribute, automatically adapting to the manifold geometry without ever learning X explicitly. The main theorem gives error bounds depending on the smoothness class W_γ of the target function and the number of samples M, with high-probability guarantees.

**Chapter 3 (Transfer Learning):** Defines "joint data spaces" that formalize the relationship between source and target domains through a generalized distance. Shows that function liftings from partial domains preserve local smoothness under controlled conditions, with the key parameters being the smoothness of the original function and the geometric structure of the joint data space.

**Chapter 4 (MASC):** Projects data onto SS^q, builds a graph by connecting points within geodesic distance η. Clusters emerge as connected components. For each cluster of size ≥ p, queries the modal point (highest density). Labels are extended within clusters. η is iteratively increased from small to large. When clusters merge, checks for label conflicts. Residual unlabeled points get k-nearest-neighbor imputation. The algorithm's speed comes from the graph construction being O(M²) in the worst case but fast in practice due to sparsity.

### 🌳 Lineage & Positioning

- Chapter 2 directly extends Mhaskar's 2020 work on "learning on manifolds without manifold learning" (published in *Neural Networks*), adding a new kernel construction that eliminates the previous method's instability far from the origin and dependence on the approximation point x.
- Chapter 3 is published in a Festschrift volume (*Inverse Problems, Regularization Methods and Related Topics*), positioning it in the classical approximation theory community.
- Chapter 4's MASC is compared against LAND (Murphy & Maggioni) and LEND — both graph-based active learning methods. The comparison is limited to these two baselines on two hyperspectral datasets.
- The framing "Learning Without Training" accurately describes the thesis: replacing optimization-based learning with direct construction. However, this framing overpromises — the methods are limited to settings where the mathematical structure (manifold smoothness, fine structure) is well-behaved.

### 📊 Evaluation Audit

**Chapter 2 experiments:** Three synthetic/semi-synthetic examples: piecewise differentiable function on an ellipse, MRI relaxometry (inverse Laplace transform), and a differential equations example. All are 1D or low-dimensional manifolds with M ≤ 2^13 = 8192 points. No comparison with neural network baselines on the same tasks. The examples demonstrate the theory but are far from the scale where manifold learning matters in practice.

**Chapter 4 experiments:** MASC is tested on Circle+Ellipse (synthetic, 2000 points), a document dataset, Salinas and Indian Pines (hyperspectral imaging, standard benchmarks in remote sensing). Comparisons against LAND and LEND only — no comparison with modern deep active learning methods (e.g., BADGE, CoreSet, or neural network-based approaches). Hyperparameters are selected via "near-best-possible" grid search rather than cross-validation, which the authors honestly acknowledge means results show near-best rather than generalizable performance. On Salinas, LEND beats MASC by 2.1% accuracy (99.2% vs 97.1%) but takes 6x longer. On Indian Pines, MASC wins on both metrics.

**Red flags:** No standard ML benchmarks (MNIST, CIFAR, etc.). No comparison with any neural-network-based method. Hyperparameter selection is generous. The datasets are small by modern standards (thousands, not millions of points).

### 🔍 Strengths & Weaknesses

**Strengths:**
- Mathematically rigorous with clean theorem statements and proofs
- The manifold approximation bypassing manifold learning is a genuine theoretical insight
- MASC's signal-separation-to-classification bridge is creative and novel
- Honest about limitations — the author explicitly notes the comparisons are not exhaustive
- The speed advantage of MASC (15.5s vs 97.6s on Indian Pines) is real and significant

**Weaknesses:**
- Experiments are exclusively on small, low-dimensional datasets — no evidence any of these methods scale
- Only two active learning baselines (LAND, LEND), both from the same mathematical community; modern deep active learning is ignored entirely
- The fine structure condition for MASC is restrictive and may not hold for real-world data with overlapping classes
- Chapter 3 (transfer learning) has no experiments at all — purely theoretical
- The "without training" framing is misleading: the methods still require O(M²) computation for kernel evaluation or graph construction, just not iterative optimization
- As a dissertation, these are three separate papers stapled together — no unified method or system

### 📐 Significance Rating

**Incremental** — Solid mathematics within the constructive approximation community, but disconnected from the scale and methodology of modern ML. The MASC algorithm is the most practically interesting piece, but its evaluation against only two niche baselines on two small datasets makes it impossible to assess real-world competitiveness.

### 💡 Key Takeaway for Practitioners

This dissertation is primarily relevant to researchers in approximation theory and mathematical foundations of ML, not practitioners building systems. The manifold approximation result (Chapter 2) is theoretically elegant but untested at scale. MASC (Chapter 4) could be interesting for active learning in low-data scientific domains (e.g., hyperspectral imaging, remote sensing) where its speed advantage matters and the fine-structure condition roughly holds. For mainstream ML applications, this work is not actionable.

