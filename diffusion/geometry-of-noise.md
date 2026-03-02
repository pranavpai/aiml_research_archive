# The Geometry of Noise

- **Authors:** Mojtaba Sahraee-Ardakan et al.
- **Link:** [arxiv](https://arxiv.org/abs/2602.18250)
- **Date:** 2026-02-25
- **Category:** diffusion
- **Source:** [@TheAITimeline tweet thread](https://x.com/TheAITimeline/status/2027825346012205554)

---

### ⚡ One-Line Verdict

A rigorous theoretical paper from Google that resolves the central paradox of autonomous (noise-blind) generative models: the Marginal Energy landscape has a 1/t^p singularity near the data manifold, yet bounded networks remain stable because they implicitly implement Riemannian gradient flow with a conformal metric that perfectly preconditions this singularity — with the stability analysis cleanly explaining why noise-prediction parameterizations catastrophically fail (DDIM blind: FID 40.90) while velocity-based ones succeed (Flow Matching blind: FID 2.61).

### 🧠 Prerequisites — Know These First

- **Autonomous/noise-agnostic generative models** — Models like Equilibrium Matching (EqM) and blind diffusion that use a single, time-invariant vector field f*(u) *without* explicit noise-level conditioning. Standard models (DDPM, EDM) condition on t via ε_θ(u, t) or v_θ(u, t). Autonomous models learn f*_θ(u) alone — the noise level t is treated as a random variable marginalized out.
- **Marginal Energy** — E_marg(u) = −log p(u), where p(u) = ∫ p(u|t)p(t)dt is the marginal density of noisy data integrated over all noise levels with prior p(t). This is the energy landscape that autonomous models implicitly descend. Its gradient is the posterior expectation of conditional scores: ∇_u E_marg(u) = E_{t|u}[−∇_u log p(u|t)].
- **Tweedie's formula** — Connects the score function to the optimal denoiser: ∇_u log p(u|t) = (a(t)D*_t(u) − u) / b(t)², where D*_t(u) is the MMSE denoiser. This is the bridge between the energy landscape and the learned vector field.
- **Effective gradient gain λ(t)** — Defined as λ(t) = b(t)/a(t) · (d(t)a(t) − c(t)b(t)), where a(t), b(t), c(t), d(t) are schedule-dependent coefficients. This gain acts as the Riemannian metric's conformal factor. It vanishes at exactly the rate needed to counteract the energy gradient's divergence — the "perfect preconditioner."
- **Jensen Gap** — For a convex f, E[f(X)] ≥ f(E[X]). In autonomous noise-prediction models, the gain ν(t) ∝ 1/b(t) diverges as t→0, amplifying the mismatch between the harmonic mean of noise levels and the true noise level. This creates a structural instability that cannot be trained away.
- **Drift Perturbation Error** — Δv(u,t) = |ν(t)| · |f*(u) − f*_t(u)|, decomposing into Gain × Estimation Error. Stability requires this product to remain bounded as t→0. The race between gain divergence and error convergence determines whether a parameterization is structurally stable for autonomous generation.

### 🔑 Key Contributions

- **Marginal Energy formalization (Section 4):** Proves the gradient of the marginal energy is the posterior expectation of conditional scores (Eq. 9), and through Tweedie's formula derives the explicit form ∇_u E_marg(u) = E_{t|u}[(u − a(t)D*_t(u)) / b(t)²] (Eq. 11). Demonstrates this landscape has a 1/t^p singularity normal to the data manifold (Eq. 12: lim_{u→x_k} ||∇_u E_marg(u)|| = ∞).
- **Energy-Aligned Decomposition (Section 5, Eq. 14):** Decomposes the optimal autonomous field into three geometric components: (1) λ̄(u) ∇E_marg(u) — the natural gradient (Riemannian gradient flow with effective gain as metric), (2) a Transport Correction term involving the deviation of λ(t) from its posterior mean — vanishes under concentration, (3) a Linear Drift term c_scale(u)u. This is the paper's central technical result.
- **Two concentration regimes (Sections 5.2–5.3):** Shows the Transport Correction vanishes in two limits: (a) global high-dimensional concentration (D ≫ 1, data on low-dimensional manifold d ≪ D, noise distribution concentrates on a thin spherical shell), and (b) local near-manifold proximity (as u approaches the data manifold, posterior p(t|u) concentrates on small t). In both cases, the dynamics simplify to pure preconditioned natural gradient flow.
- **Stability analysis via Drift Perturbation Error (Section 6):** Analyzes three parameterizations — Noise Prediction (DDPM/DDIM): ν(t) ∝ 1/b(t), singularity amplifies Jensen Gap → lim Δv → ∞ (STRUCTURALLY UNSTABLE); Signal Prediction (EDM): ν(t) ∝ 1/b(t)² (stronger singularity) but error vanishes exponentially → lim Δv → 0 (STABLE); Velocity Prediction (Flow Matching): ν(t) = 1 (bounded gain) → inherently stable, no singular coefficients.
- **Empirical verification (Section 7):** Experiments on CIFAR-10, SVHN, Fashion MNIST with ResNet U-Net. DDIM Blind (noise-prediction, autonomous): FID 40.90 — catastrophic failure with high-frequency artifacts. Flow Matching Blind (velocity, autonomous): FID 2.61 — sharp samples matching conditional quality. uEDM (velocity, autonomous): FID 2.23 — state-of-the-art for autonomous models.

### 🧬 Core Method

**Section 3 (Unified Schedule Formulation):** Establishes a general framework covering DDPM, EDM, Flow Matching, and EqM under a single affine noise schedule u = a(t)x + b(t)ε, with schedule coefficients a(t), b(t), c(t) = ȧ(t)/a(t), d(t) = ḃ(t)/b(t). The optimal autonomous field is f*(u) = E_{t|u}[d(t)/b(t) · u + (c(t)b(t) − d(t)a(t))/b(t) · D*_t(u)] (Eq. 13). This is driven by two competing forces: a Repulsive Expansion (d(t)/b(t) · u, pushing trajectories outward) and a Relative Restoration (denoising term pulling toward data).

**Section 4 (Marginal Energy Geometry):** The marginal energy E_marg(u) = −log ∫ p(u|t)p(t)dt has gradient equal to the posterior expectation of conditional scores. Near the data manifold, the posterior p(t|u) collapses, the expectation in Eq. 11 develops a singularity as b(t)² → 0, and E_marg → −∞. This creates an infinitely deep potential well — the Energy Paradox: how can a bounded network learn a field aligned with a divergent gradient?

**Section 5 (Resolution via Riemannian Flow):** The energy-aligned decomposition (Eq. 14) shows f*(u) = λ̄(u)∇E_marg(u) + [Transport Correction] + [Linear Drift]. The effective gradient gain λ(t) = b(t)/a(t) · (d(t)a(t) − c(t)b(t)) acts as a perfect preconditioner — it vanishes at exactly the rate that counteracts the divergence of ∇E_marg(u), keeping the product λ̄(u)∇E_marg(u) bounded everywhere. This is a Riemannian gradient flow with the conformal metric implicitly defined by λ(t). The Transport Correction term E_{t|u}[(λ(t) − λ̄(u))(∇E_t(u) − ∇E_marg(u))] measures "how much the field deviates from pure natural gradient flow" and vanishes under two concentration regimes.

**Section 6 (Stability via Drift Perturbation):** The sampling ODE du/dt = v_aut(u,t) = μ(t)u + ν(t)f*(u) decomposes the drift perturbation error as Δv = |ν(t)| · |f*(u) − f*_t(u)|. This is a race condition as t→0: the estimation error |f*(u) − f*_t(u)| naturally tends to zero (posterior concentrates), but the gain |ν(t)| may diverge depending on the parameterization. Noise prediction loses this race (gain diverges faster than error shrinks). Velocity prediction wins trivially (gain is bounded). Signal prediction wins non-trivially (error shrinks exponentially fast, overcoming the polynomial gain divergence).

### 🌳 Lineage & Positioning

- Directly explains the theoretical underpinnings of Equilibrium Matching (Heitz et al., 2023; Sun et al. [30]) and blind diffusion (Delbracio & Milanfar, 2023 [4]).
- The natural gradient / Riemannian structure connects to Amari (1998) [2] on natural gradient methods and Ambrosio et al. (2005) [3] on gradient flows in metric spaces.
- Extends score-based theory (Song & Ermon, 2019; Song et al., 2021) and the stochastic interpolants framework (Albergo et al., 2025 [1]) to the noise-marginalized setting.
- The Drift Perturbation Error framework is novel and could become a standard tool for analyzing stability of new generative model parameterizations.
- Notably, two of the three authors (Delbracio & Milanfar) are co-inventors of the blind diffusion framework [4] — this paper provides the theoretical foundations for their own prior empirical work.

### 📊 Evaluation Audit

**Theoretical rigor:** The paper provides formal theorem statements with proofs (main text + appendices A–F). Key results: Lemma 3 (gradient of marginal energy = posterior expectation of conditional scores), the energy-aligned decomposition (Eq. 14), concentration analysis (Sections 5.2–5.3), and the stability table (Table 2). The mathematical framework is self-consistent and builds on well-established tools from differential geometry and probability theory.

**Empirical verification (Section 7):** ResNet-based U-Net architecture on CIFAR-10, SVHN, and Fashion MNIST. All models trained for 10,000 steps with EMA=0.999 and batch size=128. Four configurations tested: DDPM Blind, DDPM Conditional, Flow Matching Blind, Flow Matching Conditional. Quantitative results reported only on CIFAR-10 (Table 3, citing Sun et al. [30] numbers): DDIM blind FID=40.90 (catastrophic), Flow Matching blind FID=2.61, uEDM FID=2.23. Visual samples on all three datasets confirm the pattern.

**Limitations of experiments:** Only 10K training steps (not trained to convergence). FID numbers in Table 3 are from Sun et al. [30], not computed by this paper's own experiments — the paper's own experiments are qualitative (visual samples only). No IS/FID table from their own trained models. The experiments serve as validation of the theory's qualitative predictions rather than as standalone benchmarks. CIFAR-10/SVHN/Fashion MNIST are small-scale — no experiments on ImageNet or higher resolutions where the theory would be more impactful to validate.

### 🔍 Strengths & Weaknesses

**Strengths:**
- Resolves a genuine paradox: how bounded networks handle divergent energy gradients, through a clean and elegant Riemannian gradient flow construction
- The energy-aligned decomposition (Eq. 14) is a powerful technical tool that separates the problem into three interpretable components
- The stability analysis via Drift Perturbation Error is practically actionable and clean: noise prediction fails structurally, velocity prediction succeeds, signal prediction succeeds non-trivially
- The two concentration regimes (high-dimensional and near-manifold) explain why autonomous models work well empirically despite the theoretical singularity
- The Jensen Gap identification as the specific failure mechanism for noise-prediction is precise and testable
- Well-calibrated framing — the paper accurately describes what it proves and doesn't overclaim
- CIFAR-10 FID numbers (2.23 for uEDM vs. 40.90 for DDIM blind) are a striking empirical confirmation

**Weaknesses:**
- The quantitative FID results in Table 3 are from Sun et al. [30], not from this paper's own experiments — the paper's own experiments only provide qualitative visual evidence
- Experiments are at small scale (CIFAR-10 32×32) — the theory's predictions at higher resolutions (256×256+, ImageNet) remain unverified
- The practical recommendation (use velocity-based parameterizations for autonomous models) was already the empirical consensus — the theory explains *why* but doesn't predict anything new
- The assumption of a specific affine noise schedule u = a(t)x + b(t)ε covers the main cases but excludes more exotic schedules
- The concentration analysis (Sections 5.2–5.3) relies on the data being on a low-dimensional manifold (d ≪ D), which while common is an assumption
- No analysis of the practical gap between the theoretical optimal f*(u) and what finite-capacity networks actually learn — the stability results are about the target field, not the learned approximation
- The paper doesn't address whether the Riemannian structure can be explicitly leveraged for faster/better training (missed opportunity for constructive application)

### 📐 Significance Rating

**Strong contribution** — This is exactly the kind of theory paper the diffusion/flow matching community needs. The energy-aligned decomposition and Drift Perturbation Error framework are genuine contributions that will become standard analytical tools. The clean separation between stable (velocity, signal) and unstable (noise) parameterizations, grounded in the Riemannian geometry, provides lasting theoretical foundations for autonomous generative models. The practical impact is confirmatory rather than predictive, but the conceptual clarity is high.

### 💡 Key Takeaway for Practitioners

If you're building generative models without explicit noise conditioning (autonomous/blind models, or any setting where the noise level is uncertain/marginalized), this paper gives you the definitive answer on parameterization choice: **never use noise-prediction (ε-parameterization) in autonomous settings** — it is structurally unstable with FID degradation of ~20x (40.90 vs. 2.23). Use velocity-based parameterizations (v-parameterization, Flow Matching) which have bounded gain and inherent stability, or signal prediction (EDM-style) which is non-trivially stable. The deeper insight is that autonomous models aren't just "approximately conditioned" — they implement a fundamentally different geometric object (Riemannian gradient flow on marginal energy with a learned conformal metric). For researchers: the Drift Perturbation Error framework (Eq. 22) is a ready-made tool for analyzing stability of any new autonomous parameterization you might design.

