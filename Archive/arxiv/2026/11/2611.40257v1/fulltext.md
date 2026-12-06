## Expert-Guided Bayesian Optimization for Sustainable Protein Design

Agentic laboratories give LLM agents control of experiments, alongside scientific tools such as optimizers and code execution. How should such systems choose the next experiment? We study whether an LLM agent should propose experiments directly, delegate them to Bayesian optimization (BO), or select the design space itself and delegate refinement. We formalize the third option as Expert-Guided Bayesian Optimization (EGBO), in which an expert (e.g., an LLM or a human) selects a low-dimensional subspace for BO and may adaptively expand it over time. We decompose EGBO’s suboptimality into a selection gap and an optimization gap, and characterize the coverage–dimension tradeoff governing when expert guidance helps. To support in silico prototyping before costly laboratory work, we introduce FormulateBench , a suite of 24 sustainable protein formulation tasks. In batched experiments that mirror our laboratory deployment, EGBO outperforms conventional BO. The strongest LLMs match EGBO without noise but underperform it under noise, even when told the noise level. When deployed to optimize two plant-based dairy products, EGBO improves utility, as assessed by a trained human panel, by 29% and 26% in 10 batched iterations each. In a comparison with a professional food scientist given the same time budget, EGBO reached a best observed utility of 0.992, vs. 0.850 for the food scientist.


## 1 Introduction

Agentic laboratories, in which LLM agents control experiments alongside scientific tools such as optimizers and code execution, are increasingly used to accelerate scientific discovery (Abolhasani and Kumacheva, 2023 ; Roohani et al., 2025 ; Fu et al., 2026 ) . A central question for such systems is how to choose the next experiment. One option is for the LLM to propose experiments directly. LLMs bring broad prior knowledge, but direct comparisons find them competitive mainly at small budgets (Zhang et al., 2023 ; Liu et al., 2024 ) and insufficiently sensitive to experimental feedback (Gupta et al., 2025 ) . Another option is to delegate to Bayesian optimization (BO) (Snoek et al., 2012 ; Frazier, 2018 ) , which uses feedback efficiently but lacks domain knowledge, and whose sample efficiency deteriorates sharply as the number of variables grows (Srinivas et al., 2012 ; Bull, 2011 ) . Existing hybrids let the LLM propose candidates, restart a search that has plateaued, or reshape BO’s search space (Chang et al., 2025 ; Cissé et al., 2025 ; Han et al., 2025 ; Brunzema et al., 2026 ) , but which division of labor works best, and under what conditions, has not been systematically characterized.

We study this question in the challenging testbed of sustainable protein formulation. Animal agriculture accounts for roughly 16.5% of global greenhouse gas emissions and is a leading driver of pollution, biodiversity loss, and pandemic risk (Gerber et al., 2013 ; Twine, 2021 ; Espinosa et al., 2020 ) . Sustainable proteins, such as plant-based, fermentation-enabled, and cultivated products, can substantially reduce these impacts (Poore and Nemecek, 2018 ; Good Food Institute, 2023 ; Henchion et al., 2017 ) . Adoption, however, depends on matching the sensory and nutritional properties of animal products (Onwezen et al., 2021 ; Ulhas et al., 2023 ) . Designing such a formulation is expensive trial and error, because each candidate must be physically prepared and evaluated by a human sensory panel (Beckley et al., 2008 ; Tomsov, 2023 ) . As in much of experimental science, candidates are prepared and evaluated in batches, and the measurements are noisy. The design space is also large. Candidate ingredients and processing steps can number in the thousands, although a good formulation typically uses only a small subset of them.

We formalize a division of labor between the LLM and BO as Expert-Guided Bayesian Optimization (EGBO). An expert selects which variables to optimize over, and BO determines their values within the resulting low-dimensional subspace. The expert can be an LLM agent or a human scientist, so EGBO also formalizes common practice in ML-assisted discovery, where an expert narrows the design space before search begins (Lao et al., 2024 ; Roohani et al., 2025 ) . This practice is double-edged. When the expert is right, sample efficiency can improve dramatically, but when the expert is wrong, the optimizer can underperform random search. Because EGBO concentrates the expert’s contribution into one interpretable choice, expert reliability reduces to two parameters, recall and false-positive rate, which lets us bound performance as a function of expert quality.

Our contributions include:

A formal division of labor between expert and optimizer. We formalize EGBO, in which an expert selects a subspace and BO optimizes within it, optionally expanding the subspace over time. We decompose EGBO’s error into a selection gap, the expert’s responsibility, and an optimization gap, BO’s responsibility, and we measure both throughout the paper. On a controlled synthetic benchmark (Hartmann6 embedded in 200 dimensions), expert guidance helps only when the expert’s recall is high and false positives are rare, and a weak expert can do worse than random search.

FormulateBench and when to delegate to an optimizer. To support evaluating formulation methods before costly laboratory work, we introduce FormulateBench , 24 plant-based formulation tasks (14 meat, 10 dairy) grounded in real nutritional targets. We implement the three strategies (direct iterative LLM optimization, conventional BO, and EGBO) as fixed pipelines. For every LLM tested, most of the error in its first recipe comes from the concentrations rather than the choice of ingredients, which is precisely the part that BO refines in EGBO. In our target setting of batched, noisy experiments, EGBO outperforms conventional BO and outperforms direct LLM optimization with all three LLMs tested, significantly for two. Without noise, the strongest LLMs match EGBO. Given code execution, none of three LLM agents ran a BO loop, even when told that BoTorch was installed, and most runs fit no model of their data at all.

Real-world deployment and human comparison. We deploy LLM-guided EGBO with a food company to optimize two plant-based dairy products, improving sensory utility, as assessed by a trained human panel, by 29% and 26% in 10 iterations. In a comparison with a professional food scientist given the same laboratory time, EGBO reached a best observed utility of 0.992, vs. 0.850.


## 2 Related Work

LLMs have been used as optimizers in their own right (Yang et al., 2024 ; Zhang et al., 2023 ) and as components of BO, for example to warm-start the search or act as the surrogate (Liu et al., 2024 ) . In experimental design, LLM agents can be insensitive to experimental feedback and outperformed by classical methods (Gupta et al., 2025 ) . Hybrid systems divide the work in different ways, from an LLM that intervenes when BO stagnates (Cissé et al., 2025 ) or partitions the search space (Han et al., 2025 ) to an agent that steers a BO backend (Brunzema et al., 2026 ) . Closest to EGBO, GPTuner uses an LLM to select database configuration knobs before optimization (Lao et al., 2024 ) . We instead compare direct LLM optimization, BO, and expert-guided BO on the same tasks, characterize when each is preferable, and deploy the result in a laboratory.

BO has been scaled to high dimensions with random embeddings (REMBO (Wang et al., 2016 ) ), trust regions (TuRBO (Eriksson et al., 2019 ) ), and sparsity-inducing priors or penalties (SAASBO (Eriksson and Jankowiak, 2021 ) , SEBO (Liu et al., 2023 ) ). These methods must infer the relevant subspace from evaluations, consuming budget that EGBO saves by obtaining the initial subspace from the expert. We discuss additional related work in Appendix B .


## 3 Expert-Guided Bayesian Optimization

Though directly motivated by sustainable protein formulation, EGBO applies to any setting in which an expensive black-box function f : 𝒳 → ℝ f:\mathcal{X}\to\mathbb{R} must be maximized over a high-dimensional domain 𝒳 = ∏ i = 1 N [ 0 , u i max ] ⊆ ℝ N \mathcal{X}=\prod_{i=1}^{N}[0,u_{i}^{\max}]\subseteq\mathbb{R}^{N} , and where high-quality solutions are expected to depend on only a small subset of the N N variables. In the sustainable protein setting, f f could be the panel-assessed sensory score of a plant-based formulation parameterized by ingredients and processing steps.

EGBO maintains an active set of variables S r ⊆ [ N ] S_{r}\subseteq[N] at each round r r , and optimizes over the restricted domain 𝒳 S r = { x ∈ 𝒳 : x i = 0 ​ for all ​ i ∉ S r } \mathcal{X}_{S_{r}}=\{x\in\mathcal{X}:x_{i}=0\text{ for all }i\notin S_{r}\} . The algorithm has Q Q rounds. In the first round, the expert proposes an initial active set S 1 S_{1} . In later rounds, the expert may inspect the optimization history and add more variables. The active set grows monotonically: S 1 ⊆ S 2 ⊆ ⋯ ⊆ S Q S_{1}\subseteq S_{2}\subseteq\cdots\subseteq S_{Q} . Q = 1 Q=1 and Q > 1 Q>1 correspond to one-shot and adaptive EGBO, respectively. Let T T be the total evaluation budget, including an initial-design budget of n init n_{\mathrm{init}} . We allocate the remaining T − n init T-n_{\mathrm{init}} evaluations across the Q Q BO rounds as T 1 , … , T Q T_{1},\ldots,T_{Q} , with n init + ∑ r = 1 Q T r = T n_{\mathrm{init}}+\sum_{r=1}^{Q}T_{r}=T . The initial design may include an expert-proposed point, as in FormulateBench , or may be generated using a standard space-filling design such as Sobol sampling. Earlier evaluations remain valid when the active set expands because 𝒳 S r ⊆ 𝒳 S r + 1 \mathcal{X}_{S_{r}}\subseteq\mathcal{X}_{S_{r+1}} . Algorithm 1 describes the procedure.


## 3.1 Theoretical Analysis

To provide a simple analysis of the performance of Algorithm 1 , we make three assumptions. A central feature of sustainable protein formulation problems is that high-quality sparse solutions are rarely unique. A target sensory profile may be achievable via multiple disjoint ingredient sets.

There exist k ∈ ℕ k\in\mathbb{N} and η ≥ 0 \eta\geq 0 such that the family

is non-empty. We refer to x ~ ( R ) \tilde{x}^{(R)} as a witness for support R R , a specific k k -sparse near-optimum supported on R R . We call η \eta the sparsity gap , k k the target sparsity level , and M = | ℛ η | M=|\mathcal{R}_{\eta}| the multiplicity . The support union 𝒰 η = ⋃ R ∈ ℛ η R \mathcal{U}_{\eta}=\bigcup_{R\in\mathcal{R}_{\eta}}R collects all variables that appear in some sparse near-optimum, with κ = | 𝒰 η | \kappa=|\mathcal{U}_{\eta}| .

Assumption 1 is strictly weaker than assuming a unique sparse global optimum, since it requires only that some k k -sparse point achieves near-optimal value.

We characterize expert quality relative to 𝒰 η \mathcal{U}_{\eta} :

At each round q q , the expert’s additions to S q + 1 S_{q+1} are independent across coordinates conditional on S q S_{q} , with fresh draws each round. Every variable i ∈ 𝒰 η i\in\mathcal{U}_{\eta} not yet in S q S_{q} is added with probability p ∈ ( 0 , 1 ] p\in(0,1] ( recall ); every j ∉ 𝒰 η j\notin\mathcal{U}_{\eta} not yet in S q S_{q} is added with probability q fp ∈ [ 0 , 1 ) q_{\mathrm{fp}}\in[0,1) ( false-positive rate ). In the one-shot setting ( Q = 1 Q=1 ), each i ∈ 𝒰 η i\in\mathcal{U}_{\eta} is included in S S with probability p p and each j ∉ 𝒰 η j\notin\mathcal{U}_{\eta} with probability q fp q_{\mathrm{fp}} .

We additionally require a guarantee from the BO subroutine used within each restricted domain.

For any active set S ⊆ [ N ] S\subseteq[N] , when the BO subroutine is run on 𝒳 S \mathcal{X}_{S} with T S T_{S} evaluations whose acquisition functions are each maximized over 𝒳 S \mathcal{X}_{S} , it returns x ^ T S \hat{x}_{T_{S}} satisfying f S ⋆ − f ⁡ ( x ^ T S ) ≤ ε BO ​ ( T S , | S | ) f_{S}^{\star}-f(\hat{x}_{T_{S}})\leq\varepsilon_{\mathrm{BO}}(T_{S},|S|) with probability at least 1 − δ BO 1-\delta_{\mathrm{BO}} , where ε BO ​ ( T , d ) \varepsilon_{\mathrm{BO}}(T,d) is non-increasing in T T and non-decreasing in d d .

We use this as an abstract finite-sample guarantee for the BO subroutine. Different BO algorithms satisfy different versions of such a guarantee under different smoothness, kernel, and noise assumptions. We state our results in terms of the generic ε BO \varepsilon_{\mathrm{BO}} . Throughout, we assume the expert’s variable selection randomness and the BO subroutine’s randomness are independent.

EGBO helps only if two events occur. First, the expert must choose an active set that contains a good sparse solution. Second, BO must successfully optimize inside that active set. We capture this with the decomposition

where f S ⋆ = max x ∈ 𝒳 S ⁡ f ⁡ ( x ) f_{S}^{\star}=\max_{x\in\mathcal{X}_{S}}f(x) . The selection gap measures the cost of restricting the search to the expert-selected subspace. The optimization gap measures BO’s suboptimality within that subspace. If S S contains the support of a sparse near-optimal witness R ∈ ℛ η R\in\mathcal{R}_{\eta} , then the restricted domain 𝒳 S \mathcal{X}_{S} contains a point whose value is within η \eta of the global optimum. Therefore, f ⁡ ( x ∗ ) − f S ⋆ ≤ η f(x^{*})-f_{S}^{\star}\leq\eta . The remaining error is then controlled by the BO subroutine, which operates in dimension | S | |S| rather than the ambient dimension N N .

Suppose Assumptions 1 , 2 , and 3 hold. Consider one-shot EGBO: the expert is queried once to obtain an active set S S , and BO is then run on 𝒳 S \mathcal{X}_{S} for T T evaluations. Fix any witness support R ∈ ℛ η R\in\mathcal{R}_{\eta} . With probability at least p | R | ​ ( 1 − δ BO ) ≥ p k ​ ( 1 − δ BO ) p^{|R|}(1-\delta_{\mathrm{BO}})\geq p^{k}(1-\delta_{\mathrm{BO}}) , the returned point x ^ T \hat{x}_{T} satisfies

Moreover, under Assumption 2 , 𝔼 ⁡ [ | S | ] = κ ​ p + ( N − κ ) ​ q fp \mathbb{E}[|S|]=\kappa p+(N-\kappa)q_{\mathrm{fp}} , where κ = | 𝒰 η | \kappa=|\mathcal{U}_{\eta}| .

The theorem says that one-shot EGBO succeeds when the expert-selected active set contains a sparse near-optimal support. In that case, the total error is at most the sparsity gap η \eta plus the error from running BO in the lower-dimensional space 𝒳 S \mathcal{X}_{S} . When there are many different sparse near-optimal supports, the probability of covering at least one of them can be much higher. If ℛ η \mathcal{R}_{\eta} contains M ′ M^{\prime} pairwise disjoint supports of size at most k k , then

Suppose EGBO performs Q Q expert-query rounds with monotonic active-set growth, S 1 ⊆ S 2 ⊆ ⋯ ⊆ S Q S_{1}\subseteq S_{2}\subseteq\cdots\subseteq S_{Q} . Under Assumption 2 , define π Q = 1 − ( 1 − p ) Q \pi_{Q}=1-(1-p)^{Q} . For any fixed witness support R ∈ ℛ η R\in\mathcal{R}_{\eta} , Pr ⁡ ( R ⊆ S Q ) = π Q | R | \Pr(R\subseteq S_{Q})=\pi_{Q}^{|R|} . In particular, Pr ⁡ ( R ⊆ S Q ) ≥ max ⁡ { 0 , 1 − k ​ ( 1 − p ) Q } \Pr(R\subseteq S_{Q})\geq\max\{0,\,1-k(1-p)^{Q}\} . The expected final active-set size is

Proposition 1 shows the main tradeoff in adaptive EGBO. More expert-query rounds increase the probability of covering a sparse near-optimal support, because each relevant variable has more chances to be added. However, more rounds also increase the expected number of false-positive variables. Thus adaptivity can improve the selection gap, but may make the BO problem harder by increasing | S Q | |S_{Q}| .

The one-shot bound shows that EGBO improves over vanilla BO when the cost of using the expert-selected subspace is smaller than the benefit of optimizing in lower dimension. In particular, if S S contains a witness support, then EGBO is better than vanilla BO whenever

The left-hand side is the EGBO bound, a selection gap η \eta plus a BO optimization gap in dimension | S | |S| . The right-hand side is the corresponding BO optimization gap in the full ambient dimension N N .

All proofs are in Appendix C .


## 4 Experimental Evaluation

We first evaluate EGBO under controlled expert quality on Hartmann6 embedded in 200 dimensions (Section 4.1 ), then with Claude Opus 4.7 as the expert on FormulateBench ’s 24 plant-based formulation tasks. We compare against vanilla BO, random search, REMBO, SEBO, TuRBO, SAASBO, BO on k k randomly selected variables, and fixed-support and unrestricted iterative LLM optimization. All methods receive T = 20 T=20 objective evaluations (30 in the batched experiments). Stochastic optimizers use 10 seeds (20 for the Hartmann6 Q Q -sweep), while each temperature-zero iterative LLM baseline contributes one cached trajectory per category. Appendix D gives full experimental details. Our code is available at https://github.com/Food-Intelligence-Lab/egbo .


## 4.1 Synthetic Experiments on Hartmann6

To Hartmann6, we append 194 dummy coordinates that do not affect the objective. The random subset + BO baseline is given the oracle sparsity level k = 6 k=6 . We sweep two axes: (i) the number of expert query rounds Q Q , and (ii) the expert quality parameters.

As shown in Figure 1 , EGBO with a strong expert ( p = 0.9 p=0.9 , q f ​ p = 0.01 q_{fp}=0.01 ) performs second best, after the oracle. EGBO with a weak expert ( p = 0.2 p=0.2 , q f ​ p = 0.1 q_{fp}=0.1 ), in contrast, is outperformed by random search at Q = 1 Q=1 , because with low coverage it spends its entire budget in a subspace without a good solution. The ( p , q f ​ p ) (p,q_{fp}) heatmap (Appendix E.3 ) maps this selection gap and shows that EGBO closes most of the gap to the oracle only when recall is high and false positives are rare. Adaptive querying helps the weak expert, reducing regret from 3.20 3.20 at Q = 1 Q=1 to 2.68 2.68 at Q = 16 Q=16 , as Proposition 1 predicts. For the strong expert, whose one-shot selection already covers a near-optimal support, the effect of adaptivity is small and depends on when the expert is queried (Appendix E.4 ).


## 4.2 FormulateBench

To compare EGBO to baselines on sustainable protein formulation tasks, we construct FormulateBench , 24 tasks (14 meat, 10 dairy) in which the goal is to select plant-based ingredients and concentrations to match an animal product’s nutritional profile. Specifically, the objective is z-score RMSE over eight nutrients, computed from USDA FoodData Central (USDA, 2019 ) . All methods use the same filtered pools of 106 meat or 90 dairy ingredients drawn from NECTAR (NECTAR, 2025 ) ; full construction details are in Appendix F.1 . The problem’s mathematical structure—non-negative least squares (NNLS)—guarantees an optimum with at most m + 1 = 9 m+1=9 ingredients under the simplex constraint (Proposition 2 ).

We additionally report two analytic floors per category: Oracle full \mathrm{Oracle}_{\text{full}} , the constrained NNLS optimum over all d d ingredients, and Oracle S LLM \mathrm{Oracle}_{S_{\mathrm{LLM}}} , the same restricted to the LLM’s chosen subset. These give an empirical decomposition of the suboptimality bound, with Oracle full → Oracle S LLM \mathrm{Oracle}_{\text{full}}\!\to\!\mathrm{Oracle}_{S_{\mathrm{LLM}}} the selection gap and Oracle S LLM → f ⁡ ( x ^ T ) \mathrm{Oracle}_{S_{\mathrm{LLM}}}\!\to\!f(\hat{x}_{T}) the residual optimization gap.

In the LLM-guided and LLM-only settings, Claude Opus 4.7 is told only that it is optimizing the overall similarity of a plant-based formulation to the target animal product and is shown the available ingredient names. After each evaluation, the iterative LLM methods receive only a scalar target-dissimilarity score (lower is better). This abstracts a setting in which the relationship between formulation and perceived similarity, e.g. as judged by a sensory panel, is unknown.

EGBO and the two iterative LLM baselines share the LLM expert’s first proposed recipe, which counts as evaluation 1. EGBO fixes the ingredients in this recipe and uses BO to optimize their mixture fractions over the simplex. Its initial design contains the LLM expert’s recipe and four seeded local perturbations, after which BO begins at evaluation 6. The fixed-support iterative LLM is restricted to the same ingredients but directly proposes new concentrations from scalar feedback. The unrestricted iterative LLM may change both ingredients and concentrations. We call the better of the two in each category direct LLM optimization . EGBO uses 10 BO seeds; each LLM baseline uses temperature-zero decoding and one cached trajectory per category.

We evaluate two one-shot EGBO variants that share the expert-selected ingredients, first recipe, initialization, and budget. EGBO (default BO) uses BoTorch 0.18.1’s native SingleTaskGP defaults (RBF kernel, learned homoskedastic noise) with qLogNEI. EGBO (LLM-configured BO) uses one configuration chosen once by Claude Opus 4.7 from a prespecified menu, given only a high-level task description and the budget (Matérn- 5 / 2 5/2 ARD kernel, default lengthscale prior, learned noise, qLogNEI), fixed across all 24 categories. Our theory does not cover expert configuration of the BO subroutine, so we treat it as an empirical ablation.

Our target setting is that of our deployment (Section 5 ) and of much experimental science, in which candidates are evaluated in batches and measurements are noisy. We therefore evaluate 10 batches of 3 recipes with Gaussian observation noise of standard deviation 0.15 0.15 times the category’s normalizer, and report the noiseless case for comparison (Figure 2 , Appendix F.7 ). Each method is scored by the true distance of its recommended recipe, the one with the best observed score. With noise, both iterative LLM arms stop improving after the first batch, and telling the LLM the noise level does not help (Appendix F.6 ). EGBO keeps improving and ends below direct LLM optimization ( 0.48 0.48 vs. 0.68 0.68 ; 19/24 categories, p < 0.001 p<0.001 , Wilcoxon signed-rank). It also outperforms vanilla BO and TuRBO, on 21/24 and 22/24 categories, respectively. Without noise, EGBO also reaches the lowest distance after 30 evaluations, 0.34 0.34 , compared with 0.44 0.44 for direct LLM optimization (19/24 categories, p < 0.001 p<0.001 ) and 0.51 0.51 – 0.52 0.52 for TuRBO and vanilla BO. With GPT-6.1 Sol or Gemini 4 Argon as the LLM (Table 6 ), direct LLM optimization matches EGBO without noise (differences not significant). Under noise, it falls behind for GPT-6.1 Sol (18/24, p < 0.001 p<0.001 ) but not significantly for Gemini 4 Argon (15/24, p = 0.12 p=0.12 ).

With one evaluation per step and no noise (Appendix F.2 ), LLM-configured EGBO has the lowest mean distance at 10 and 20 evaluations among all methods, including SAASBO, SEBO, and REMBO. It outperforms the unrestricted iterative LLM on 20/24 categories at evaluation 20. By 20 evaluations, the two NNLS oracles show that most of the remaining error comes from the choice of ingredients rather than their concentrations. Yet letting the expert add ingredients midway (adaptive EGBO, Q = 2 Q=2 ) does not improve on one-shot EGBO on average (Appendix F.4 ).

We compare direct LLM optimization, full-space BO (the better of vanilla BO and BO warm-started from the LLM’s recipe), and EGBO per category (Appendix F.5 ). Direct LLM optimization is best on 14/24 categories at evaluation 5 and ties EGBO at evaluation 10 (11 each). EGBO is best on 18/24 at evaluation 20, and full-space BO is best on at most 2/24 after evaluation 5. EGBO’s advantage over direct LLM optimization at evaluation 20 grows with the LLM’s concentration error , the gap between its first recipe and the best mixture of the same ingredients (Spearman ρ = 0.54 \rho=0.54 , p = 0.007 p=0.007 ). Its advantage over full-space BO shrinks as the LLM’s ingredient choice worsens ( ρ = − 0.51 \rho=-0.51 , p = 0.011 p=0.011 ). Together, these results suggest a division of labor: the LLM is most reliable at choosing what to vary, and BO at determining how much.

The strategies above are fixed pipelines. To test whether an LLM agent would choose to delegate, we gave three LLM agents two tools in the noisy setting, one that evaluates a recipe and returns its score and one that executes Python code (Appendix F.9 ). None ran a BO loop, even when told that BoTorch was installed, and 100 of 168 runs fit no model of their data at all. No agent significantly outperformed EGBO, and Gemini 4 Argon, which fit Gaussian processes most often, performed worst ( 0.66 0.66 , vs. 0.55 0.55 for EGBO).


## 5 Real-World Deployment: Sustainable Dairy Formulation

We deploy EGBO in two real-world sustainable protein applications in partnership with a food company, each in our target setting of batched experiments with noisy panel evaluations. In each, the goal is to move a plant-based product (yogurt or cottage cheese) toward a target sensory profile under a limited budget. Dairy products are particularly high-impact targets for plant-based reformulation due to the impact of the dairy industry on deforestation, climate change, land use, and animal welfare (Pendrill et al., 2022 ; Gerber et al., 2013 ; IPBES, 2019 ; von Keyserlingk et al., 2013 ) . For yogurt, we conduct a controlled comparison against a professional human food scientist. The food company has developed a commercially available, LLM-based agentic framework, which we denote Food Scientist Agent (FSA) and use as the expert in EGBO. To ensure reproducibility, we release FSA’s output, the optimization variables, and all code. We set Q = 1 Q=1 , as both FSA’s strong initial recipes (utility 0.767, 0.776) and performance of LLM-guided EGBO on FormulateBench suggest one-shot selection is reasonable for this setting. We leave real-world evaluation of adaptive expansion to future work.


## 5.1 Methods.

The full candidate ingredient pool is the food company’s database ( N ≈ 88,000 N\approx 88{,}000 ). Prior to optimization, FSA performed one-shot variable selection. Given the product category, the target dairy sensory profile, and the plant-based constraint, it selected a small set of active ingredients from the full pool. For yogurt, FSA selected d = 7 d=7 active ingredients. The sensory objective was defined over four attributes assessed on a 0 0 to 15 15 scale: Consistency (target t 1 = 12 t_{1}=12 ), Creaminess (target t 2 = 5 t_{2}=5 ), Tanginess (target t 3 = 5 t_{3}=5 ), and Uniformity (target t 4 = 13 t_{4}=13 ). The initial recipe had sensory scores s ( 0 ) = ( 5 , 3 , 10 , 13 ) s^{(0)}=(5,3,10,13) , creating a nontrivial multi-objective problem in which one attribute already matches the target exactly while three require coordinated improvement. For cottage cheese, FSA selected d = 9 d=9 active ingredients. The sensory objective was defined over six attributes assessed on a 0 0 to 15 15 scale: Homogeneity (target t 1 = 6 t_{1}=6 ), Dispersion Phase (target t 2 = 6 t_{2}=6 ), Slipperiness (target t 3 = 6 t_{3}=6 ), Sourness (target t 4 = 6.5 t_{4}=6.5 ), Dairy (target t 5 = 7 t_{5}=7 ), and Off-Notes (target t 6 = 0 t_{6}=0 ). The initial recipe had sensory scores s ( 0 ) = ( 4 , 8 , 9 , 10 , 3 , 7 ) s^{(0)}=(4,8,9,10,3,7) , presenting a more complex optimization landscape, since five of six attributes require substantial correction, with Off-Notes requiring near-complete elimination and Dairy requiring more than a doubling. In both cases, the total laboratory budget was T = 10 T=10 iterations of 3 recipes each (30 total recipes).

In both campaigns, we aggregate the multi-objective sensory targets into a scalar utility score. For a candidate formulation x x , let s j ​ ( x ) s_{j}(x) denote the observed panel score for attribute j j , t j t_{j} its target, m m the number of sensory attributes, and S max S_{\max} the maximum value of the sensory scale. With uniform weights w j = 1 / m w_{j}=1/m , the scalar utility, which lies in [ 0 , 1 ] [0,1] with 1 1 for an exact match, is

At each iteration, EGBO proposed a batch of recipes within the active subspace, which were prepared under standardized protocols and scored by the sensory panel.


## 5.2 Results

EGBO developed a plant-based yogurt formulation with a baseline utility of f ⁡ ( x ( 0 ) ) = 0.767 f(x^{(0)})=0.767 (recipe produced from FSA) and improved it to a best observed utility of f ⁡ ( x ^ T ) = 0.992 f(\hat{x}_{T})=0.992 over 10 laboratory iterations (30 total recipes), a 29% improvement. The mean absolute error across the four sensory attributes fell from 3.5 to 0.13 points on a 0–15 scale. The first, space-filling batch within the FSA-selected subspace already raised utility to 0.917; BO, beginning at iteration 3, raised it further to 0.992. For cottage cheese, EGBO improved a plant-based formulation from a baseline utility of f ⁡ ( x ( 0 ) ) = 0.776 f(x^{(0)})=0.776 to a best observed utility of f ⁡ ( x ^ T ) = 0.975 f(\hat{x}_{T})=0.975 over 10 laboratory iterations (30 total recipes), a 26% improvement. 1 1 1 In the cottage cheese campaign, the six attribute weights were entered as w j = 0.17 w_{j}=0.17 (summing to 1.02 1.02 ) rather than 1 / 6 1/6 , so all reported cottage cheese utilities are on that scale, with a maximum of 1.02 1.02 . Rescaling to w j = 1 / 6 w_{j}=1/6 gives a baseline of 0.761 0.761 and a best of 0.956 0.956 , the same 26% improvement. Because the scaling is uniform, it does not affect the recipes proposed by BO. Mean absolute attribute error fell from 3.6 to 0.67 points. Space-filling batches within the FSA-selected subspace raised utility to 0.850 by iteration 2, and BO raised it to 0.975. In both campaigns, the expert-selected subspace accounts for much of the gain and BO for the refinement, consistent with the decomposition in Equation ( 2 ). Tables 1 and 10 summarize the per-attribute results for yogurt and cottage cheese respectively.


## 5.3 EGBO vs. Human Food Scientist

We compare EGBO with a professional human food scientist (HFS) on the yogurt task. HFS had prior experience in recipe formulation but no prior experience specifically with plant-based dairy, to avoid the situation of HFS simply reproducing a suitable recipe from memory. This mirrors the setting of a company entering a new product category rather than reproducing a known recipe. HFS had unrestricted internet and literature access and reported consulting scientific and technical sources before beginning. HFS did not have access to EGBO’s suggestions or results. We report two comparisons under the same approximate laboratory time (40 hours). In the workflow comparison, HFS develops a yogurt from scratch and reaches utility 0.850, while EGBO (FSA selection plus BO) reaches 0.992. The same-start comparison isolates refinement. From FSA’s recipe (0.767), HFS reaches 0.867 and BO reaches 0.992. It is the laboratory analogue of our FormulateBench comparison between direct and BO-based refinement, with a human expert in place of the LLM.

HFS was asked to develop, from scratch, a plant-based yogurt recipe targeting the same four sensory objectives used in the EGBO campaign (Consistency 12, Creaminess 5, Tanginess 5, Uniformity 13). Despite having full freedom to perform batching, HFS chose a conventional iterative workflow, preparing a candidate formulation, letting it cool, tasting it, deciding on the next modification, and repeating. A total of 29 trials were executed over approximately 40 hours. Of these, 19 were classified as failed trials (the operator abandoned the attempt and restarted from scratch), and 10 produced formulations deemed sufficiently promising to evaluate for utility. Figure 31 shows the utility progression across the 10 evaluated trials. The best utility achieved was 0.850 0.850 (trial 28), with a general upward trend as HFS progressively refined the plant base and texture.

To isolate the refinement step, HFS was given FSA’s recipe ( f ⁡ ( x ( 0 ) ) = 0.767 f(x^{(0)})=0.767 ) and asked to optimize it toward the same four sensory targets. HFS was allocated 10 iterations, matching the EGBO campaign. Similarly, HFS chose to produce one recipe per iteration, and EGBO proposed batches of three recipes per iteration. Each HFS iteration required approximately 4 hours of laboratory time, for a total of approximately 40 hours.

Figure 32 shows the utility for both EGBO and HFS starting from the same baseline. EGBO reached a utility of 0.950 0.950 by iteration 4 and peaked at 0.992 0.992 by iteration 7. HFS improved more slowly, reaching 0.825 0.825 at iteration 3 and 0.867 0.867 at iteration 10. The gap was largest around iterations 6–7; by iteration 10, EGBO’s best-so-far ( 0.992 0.992 ) exceeded HFS’s best-so-far ( 0.867 0.867 ) by 14.4%.

Table 2 summarizes the comparison. The results highlight two distinct advantages of the EGBO workflow. First, EGBO allows parallelism . It proposes a batch of 3 recipes per iteration, all of which can be prepared and evaluated in a single laboratory session, whereas HFS’s sequential reasoning requires one-at-a-time execution. Second, EGBO is more consistent . HFS’s trajectory shows regressions (iterations 4–5 and 8 in Experiment 2), reflecting the difficulty of mentally tracking coupled ingredient interactions across multiple sensory dimensions, whereas EGBO’s GP surrogate maintains a global model, which may reduce such backsliding.


## 6 Discussion

The current pace of development in sustainable proteins is incompatible with the urgency needed for climate change mitigation (Zurek et al., 2022 ) . Self-driving and agentic laboratories offer a path to the throughput this challenge requires (Abolhasani and Kumacheva, 2023 ; Fu et al., 2026 ) , but their architecture—how frontier models, optimization algorithms, and experimental access divide the work—remains open. We study one interface in this architecture, when the model should delegate the choice of experiments to an optimizer, and find that EGBO outperforms a professional food scientist on plant-based yogurt formulation.

Our results suggest a decision rule. Direct LLM optimization is preferable when the budget is very small, when evaluations are nearly noiseless and the LLM is a strong optimizer, or when the LLM’s first proposal is already close to optimal. EGBO is preferable when the LLM can identify which variables matter but not their values, and when the budget is moderate or evaluations are noisy. When the LLM’s choice of variables is poor, the agent should revise the design space (e.g., unrestricted LLM optimization or adaptive EGBO) or fall back to BO over the full space. Since an agent rarely knows its regime in advance, a natural next step is to diagnose it from early evaluations (e.g., replicating a recipe to estimate noise) before delegating. Because the LLM agents we tested with code execution did not delegate on their own (Section 4.2 ), the interface between agent and optimizer must currently be designed into the system. Training agents to recognize when to delegate, e.g., by post-training on noisy closed-loop tasks, is a promising direction.

We study one interface of an agentic laboratory, the choice of experiments, rather than its full architecture. Benchmark: the main comparison uses Claude Opus 4.7, with replications across two other LLMs (Appendices F.7 – F.8 ). These LLMs have no tools such as literature search or code execution (Appendix F.9 tests agents with code execution in a minimal tool-calling loop), and FormulateBench ’s nutritional objective and synthetic Gaussian noise are proxies for sensory evaluation. Learned taste and texture surrogates (Lee et al., 2023 ) , robotic execution, and multi-fidelity BO (Mikkola et al., 2023 ; Sabanza-Gil et al., 2025 ) could further ease the evaluation bottleneck. Deployment: each campaign is a single run, compared with one food scientist but not with direct LLM optimization. The best utilities of both EGBO and the food scientist are maxima over single panel evaluations, which, as in FormulateBench (Appendix F.6 ), are biased upward, more so for EGBO’s 30 recipes. Natural next steps are replicated re-scoring of top recipes, an iterative-LLM arm, and a subspace-sampling control. Theory: Assumption 2 ’s independent coordinate inclusion is used only for the closed-form coverage bound, whereas LLM errors may be correlated across ingredients. The expert-quality parameters ( p , q fp ) (p,q_{\mathrm{fp}}) are defined relative to the unknown 𝒰 η \mathcal{U}_{\eta} , and the analysis does not cover LLM-configured BO or shrinking active sets.

EGBO could be used to optimize formulations for cost or palatability at the expense of nutrition, so we focus on applications with environmental and public-health benefits. It could also reduce demand for food scientists. In our framework, however, humans remain responsible for objective specification and quality oversight, while EGBO automates iterative refinement, not scientific judgment.


## Acknowledgments and Disclosure of Funding

Thank you to Theodore John Leonsis, the Bezos Earth Fund, Food System Innovations, and Stanford HAI for supporting this work.


## References


## Appendix A Symbols and Abbreviations

Table 3 contains a list of symbols and abbreviations introduced throughout this paper.


## Appendix B Extended Related Work

A growing body of work uses LLMs as components of optimization or experimental design loops. LLAMBO [Liu et al., 2024 ] uses LLMs to inform surrogate modeling and candidate generation for BO, while OPRO [Yang et al., 2024 ] treats the LLM itself as the optimizer over natural-language solution descriptions. Closer to our setting, GPTuner [Lao et al., 2024 ] uses LLMs to select database configuration knobs and propose search ranges before optimization. GPTuner can be viewed as a special case of EGBO with Q = 1 Q=1 and a discrete database-knob domain. EGBO formalizes this class, extends it to continuous high-dimensional formulation problems with adaptive expansion, characterizes its regime of applicability, and deploys it for sustainable protein formulation.

Head-to-head comparisons of LLM and BO optimizers report results that depend on the setting. LLMs match or beat BO for hyperparameter optimization under small budgets [Zhang et al., 2023 ] , and LLM-based warm-starting helps most when observations are scarce [Liu et al., 2024 ] . In contrast, in genetic-perturbation and molecular design, LLM agents were insensitive to experimental feedback—replacing outcomes with permuted labels did not change their performance—and were outperformed by linear bandits and GP optimization [Gupta et al., 2025 ] . LLM features improve BO over molecules only when the model is pretrained or fine-tuned on domain data [Kristiadi et al., 2024 ] . Hybrid systems divide the work in different ways: an LLM intervenes when BO stagnates [Cissé et al., 2025 ] , LLM proposals are screened by a statistical surrogate [Chang et al., 2025 ] , an LLM partitions a chemical search space for BO [Han et al., 2025 ] , or an LLM agent steers the search while delegating modeling and acquisition to a BO backend [Brunzema et al., 2026 ] . Data-driven alternatives to expert variable selection select active variables from evaluations [Song et al., 2022 , Shen and Kingsford, 2023 ] , at the cost of the budget spent identifying them. Our work differs in four ways. It compares direct LLM optimization, BO, and expert-guided BO on the same tasks. It characterizes when each is preferable as a function of budget, observation noise, batching, and the LLM. It isolates the LLM’s contribution to a single interpretable decision, the choice of subspace, with accompanying theory. Finally, it deploys the result in a laboratory with a human sensory panel.

Within food and formulated-product development, Cao et al. [ 2021 ] coupled Thompson Sampling Efficient Multi-objective Optimization (TSEMO) with a naive Bayes stability classifier to optimize a five-ingredient liquid formulation, finding nine acceptable recipes in 15 working days. Becker et al. [ 2023 ] applied TSEMO to a three-ingredient whey protein formulation using a fully automated milli-fluidic platform. Neither approach exploits expert priors to reduce the search dimension. Thomas et al. [ 2025 ] found that LLMs can exceed the performance of human food scientists in experimental design for plant-based meats, as judged by other expert food scientists.


## Appendix C Theory and Proofs

Throughout this appendix, we use the independence between the expert’s variable-selection randomness and the BO subroutine’s randomness assumed in Section 3 .


## C.1 Suboptimality Decomposition

By definition,

Adding and subtracting f S ⋆ f_{S}^{\star} gives

The first term is the selection gap and the second term is the optimization gap.

Now suppose R ⊆ S R\subseteq S for some R ∈ ℛ η R\in\mathcal{R}_{\eta} . By Assumption 1 , there exists a witness x ~ ( R ) \tilde{x}^{(R)} with

Since R ⊆ S R\subseteq S , we have x ~ ( R ) ∈ 𝒳 S \tilde{x}^{(R)}\in\mathcal{X}_{S} . Therefore,

Thus f ⁡ ( x ∗ ) − f S ⋆ ≤ η . f(x^{*})-f_{S}^{\star}\leq\eta. ∎


## C.2 One-Shot Coverage (Theorem 1 )

Fix a witness support R ∈ ℛ η R\in\mathcal{R}_{\eta} . In the one-shot setting, each variable i ∈ R i\in R is included in the active set S S independently with probability p p . Hence Pr ⁡ ( R ⊆ S ) = p | R | . \Pr(R\subseteq S)=p^{|R|}. Since | R | ≤ k |R|\leq k and p ∈ ( 0 , 1 ] p\in(0,1] , p | R | ≥ p k . p^{|R|}\geq p^{k}.

On the event R ⊆ S R\subseteq S , the subspace 𝒳 S \mathcal{X}_{S} contains the witness x ~ ( R ) \tilde{x}^{(R)} . By the decomposition above, the selection gap is therefore at most η \eta : f ⁡ ( x ∗ ) − f S ⋆ ≤ η . f(x^{*})-f_{S}^{\star}\leq\eta.

By Assumption 3 , when BO is run on 𝒳 S \mathcal{X}_{S} for T T evaluations, it returns x ^ T \hat{x}_{T} satisfying f S ⋆ − f ⁡ ( x ^ T ) ≤ ε BO ​ ( T , | S | ) f_{S}^{\star}-f(\hat{x}_{T})\leq\varepsilon_{\mathrm{BO}}(T,|S|) with probability at least 1 − δ BO 1-\delta_{\mathrm{BO}} .

Combining the selection and optimization gaps gives

The coverage event R ⊆ S R\subseteq S and the BO success event are independent by assumption, so the joint event occurs with probability at least p | R | ​ ( 1 − δ BO ) ≥ p k ​ ( 1 − δ BO ) . p^{|R|}(1-\delta_{\mathrm{BO}})\geq p^{k}(1-\delta_{\mathrm{BO}}).

It remains to compute the expected active-set size. Under Assumption 2 ,

∎


## C.3 Coverage of Multiple Disjoint Supports

Theorem 1 fixes one sparse near-optimal support R R . If there are many such supports, the probability that the expert covers at least one of them can be larger.

Let ℛ ′ ⊆ ℛ η \mathcal{R}^{\prime}\subseteq\mathcal{R}_{\eta} be a collection of pairwise disjoint supports. Suppose each variable in 𝒰 η \mathcal{U}_{\eta} is included independently with probability π \pi . Then

If additionally | R | ≤ k |R|\leq k for every R ∈ ℛ ′ R\in\mathcal{R}^{\prime} , then

For a fixed support R R , Pr ⁡ ( R ⊆ S ) = π | R | . \Pr(R\subseteq S)=\pi^{|R|}. Because the supports in ℛ ′ \mathcal{R}^{\prime} are pairwise disjoint, the events { R ⊆ S } \{R\subseteq S\} depend on disjoint sets of independent Bernoulli variables, so they are independent. Hence

If | R | ≤ k |R|\leq k and π ∈ [ 0 , 1 ] \pi\in[0,1] , π | R | ≥ π k \pi^{|R|}\geq\pi^{k} , so 1 − π | R | ≤ 1 − π k 1-\pi^{|R|}\leq 1-\pi^{k} and the bound follows. ∎

In the one-shot setting, π = p \pi=p . Therefore, if ℛ η \mathcal{R}_{\eta} contains M ′ M^{\prime} pairwise disjoint supports of size at most k k , then


## C.4 Adaptive Coverage (Proposition 1 )

Consider any variable i ∈ 𝒰 η i\in\mathcal{U}_{\eta} . In each expert-query round, if i i has not already been included, it is added with probability p p . The probability that i i is not added in any of the Q Q rounds is ( 1 − p ) Q , (1-p)^{Q}, so π Q = 1 − ( 1 − p ) Q . \pi_{Q}=1-(1-p)^{Q}.

Fix R ∈ ℛ η R\in\mathcal{R}_{\eta} . By Assumption 2 , inclusion events are independent across coordinates, so Pr ⁡ ( R ⊆ S Q ) = π Q | R | . \Pr(R\subseteq S_{Q})=\pi_{Q}^{|R|}.

A simple union-bound gives Pr ⁡ ( R ⊈ S Q ) ≤ | R | ​ ( 1 − p ) Q ≤ k ​ ( 1 − p ) Q , \Pr(R\not\subseteq S_{Q})\leq|R|(1-p)^{Q}\leq k(1-p)^{Q}, hence Pr ⁡ ( R ⊆ S Q ) ≥ max ⁡ { 0 , 1 − k ​ ( 1 − p ) Q } . \Pr(R\subseteq S_{Q})\geq\max\{0,\,1-k(1-p)^{Q}\}.

Finally, by linearity of expectation,

∎


## Appendix D Shared Experimental Details

This appendix documents resources, GP/acquisition configuration, and LLM prompts shared by the synthetic Hartmann6 study (Appendix E ), FormulateBench (Appendix F ), and the real-world dairy deployment (Appendix G ). Exact library versions are pinned in each release directory’s requirements.txt .


## D.1 Compute resources

All experiments in this paper run on CPU; no GPU is required at any point. We executed runs on a 14-inch MacBook Pro with an Apple M5 Pro chip (18-core CPU, 20-core GPU, 16-core Neural Engine), 48 GB unified memory, and OS Tahoe 26.4.1 with the library versions pinned in each release directory’s requirements.txt . Per-experiment compute requirements are summarized in Table 4 and detailed below.

Each main comparison (one-shot or adaptive) covers 10 methods (including both EGBO presets) × \times 10 seeds × \times 20 evaluations = = 2,000 function evaluations, and each heatmap cell adds 10 × 20 = 200 10\times 20=200 EGBO evaluations. Per-seed wall time is dominated by NUTS sampling in the SAAS-based methods (SAASBO, SEBO) at roughly 5 5 – 10 10 minutes. All other methods complete in under one minute per seed. Peak resident memory stays below 4 GB. The full Hartmann6 sweep (one-shot + adaptive, all expert regimes) is approximately 50 50 CPU-hours on the machine above.

The main comparison evaluates nine stochastic optimization methods over 10 seeds and two temperature-zero iterative LLM baselines using one cached trajectory per category, for

objective evaluations. The adaptive EGBO ablation adds 24 × 10 × 20 = 4,800 24\times 10\times 20=4{,}800 evaluations.

The batched experiments (Appendix F.7 ) comprise 3 3 LLMs × \times 2 2 noise levels × \times 24 24 categories of iterative LLM arms (one trajectory each) and EGBO, plus random search, vanilla BO, and TuRBO (10 seeds each), at 30 evaluations per run; the comparison with other LLMs, the noise sweeps with other LLMs, and the noise-aware arm follow the one-at-a-time protocol. Together these use about 25 CPU-hours and about 9,000 LLM API calls. The tool-using-agent test (Appendix F.9 ) used about 4,800 LLM API calls; its sandboxed code execution is negligible. All LLM responses and agent transcripts are released.

The computational footprint of each EGBO iteration is negligible. Acquisition-function optimization with num_restarts ⁠ = 20 =20 , raw_samples ⁠ = 1024 =1024 , sample_shape ⁠ = [ 512 ] =[512] , sequential = = True completes in under one minute on a single CPU core, and per-campaign cumulative acquisition compute is on the order of 10 10 minutes. The binding constraint is laboratory wall time, since each batch of q = 3 q=3 recipes requires approximately 4 4 hours of physical preparation, cooling, and trained-panel sensory evaluation, giving a total of ⁠ ∼ 40 \sim 40 hours of lab time per 10-iteration campaign. Both the yogurt and cottage cheese campaigns ran on the same compute and panel infrastructure.

Summing across all reported experiments, the full reproduction of every numeric result and figure in this paper requires approximately 1.8 × 𝟏𝟎 𝟐 \mathbf{1.8\times 10^{2}} CPU-hours of single-machine compute and about 2 × 10 4 2\times 10^{4} LLM API calls (all responses are released). The experiments also used ⁠ ∼ 𝟏𝟔𝟎 \mathbf{\sim 160} hours of physical laboratory time (about 80 hours for the two EGBO campaigns and 80 hours for the two HFS experiments).


## D.2 GP and acquisition configuration

Unless noted otherwise, GP hyperparameters are fit by maximum marginal likelihood using fit_gpytorch_mll on ExactMarginalLogLikelihood , with Standardize ( m = 1 m=1 ) as the outcome transform. Acquisition functions are optimized with optimize_acqf using multiple L-BFGS-B restarts, and inputs are normalized to [ 0 , 1 ] d [0,1]^{d} before being passed to the GP. The synthetic study and conventional FormulateBench baselines use their method-specific configurations documented with the released runners. The native-default EGBO control uses BoTorch 0.18.1’s default SingleTaskGP , whose covariance is an RBF kernel, together with learned homoskedastic noise and qLogNEI. The LLM-configured EGBO arm uses a Matérn- 5 / 2 5/2 ARD kernel, default lengthscale prior, learned default noise, and qLogNEI. Both use a SobolQMCNormalSampler with sample_shape ⁠ = [ 256 ] =[256] , num_restarts ⁠ = 10 =10 , and raw_samples ⁠ = 512 =512 . The deployment uses sample_shape ⁠ = [ 512 ] =[512] because it operates with batches of q = 3 q=3 . The fully Bayesian baselines (SAASBO and SEBO) use SaasFullyBayesianSingleTaskGP with NUTS (warmup steps ⁠ = 512 =512 , post-warmup samples ⁠ = 256 =256 ); on NUTS-fit failure we fall back to SingleTaskGP .


## D.3 LLM expert: prompts and caching

The main FormulateBench comparison uses Claude Opus 4.7 ( anthropic/claude-opus-4.7 via OpenRouter) at temperature 0 0 to generate formulations under the limited-information regime used in the main experiment. The LLM is told that it is optimizing the overall similarity of a plant-based formulation to a target animal product and is shown only the available ingredient names. It is not shown the ingredient nutrient profiles, target nutrient vector, or mathematical form of the objective.

For each category, the first LLM response specifies both an ingredient set and initial concentrations. This recipe is shared by EGBO and the two iterative LLM baselines and counts as the first objective evaluation. EGBO fixes its ingredients and uses BO to optimize their concentrations. The fixed-support iterative LLM is restricted to the same ingredients but directly proposes new concentrations, whereas the unrestricted iterative LLM may change both ingredients and concentrations. After each evaluation, the iterative LLM methods receive the previously evaluated formulations and their scalar target-dissimilarity scores, with lower values indicating better performance. They receive no additional information about the hidden nutrition objective.

All formulation-expert calls use the system message “You are an expert plant-based food scientist.” The response is parsed as a JSON object containing one complete recipe with at most k = 9 k=9 ingredients and fractions summing to one. The cap k = 9 k=9 follows from the NNLS sparsity bound (Proposition 2 , Appendix F ). The initial user prompt is reproduced in Figure 4 .

For reproducibility without API access, each OpenRouter response is cached on disk using a SHA-256 hash of the model, system prompt, user prompt, and decoding settings. We use one cached temperature-zero trajectory per iterative LLM method and category, and include the cached trajectories and per-category result JSONs in the code release.

The BO-configuration call is also made once at temperature zero and cached. It states that an expert has proposed a recipe of at most nine ingredients, that BO will refine mixture fractions over the simplex, that the total budget is 20 evaluations, and that only scalar target-dissimilarity feedback will be observed. From a fixed menu of kernel, lengthscale-prior, noise, acquisition, and ARD choices, Claude selected a Matérn- 5 / 2 5/2 kernel, default lengthscale prior, default/learned noise, qLogNEI, and ARD. This configuration is used unchanged for every category.

The Food Scientist Agent (FSA) used in the real-world deployment (Section 5 ) is a commercially available agentic system. We use its recipes as one-shot inputs and do not invoke it during BO.


## Appendix E Synthetic Benchmark: Hartmann6 ( N = 200 N=200 )


## E.1 Setup

We embed the standard 6-D Hartmann function into N = 200 N=200 ambient dimensions. The embedded objective is f ⁡ ( x ) = Hartmann6 ⁡ ( x 1 : 6 ) f(x)=\mathrm{Hartmann6}(x_{1:6}) , so coordinates 7 , … , 200 7,\ldots,200 are inert and never enter the function. The search domain is [ 0 , 1 ] 200 [0,1]^{200} . For subspace methods (oracle, random subset, REMBO, EGBO), BO optimizes only over the active set S S and inactive coordinates are pinned at 0 0 (matching the support convention supp ⁡ ( x ) ⊆ S \mathrm{supp}(x)\subseteq S used in Assumption 1 ). Full-dimensional methods (vanilla BO, TuRBO, SAASBO, SEBO) optimize over all 200 200 coordinates. Because f f ignores dimensions 7 7 – 200 200 , no pinning is required, but TuRBO initializes its trust-region center at 0.5 ∈ [ 0 , 1 ] 200 \mathbf{0.5}\in[0,1]^{200} following BoTorch defaults.

Total budget T = 20 T=20 , of which n init = 5 n_{\mathrm{init}}=5 are Sobol points (BoTorch SobolEngine , scrambled, with the i i -th Sobol draw seeded as seed + i +~i so that EGBO and Oracle share init points across active sets) and the remaining 15 15 are acquisition steps with batch size q = 1 q=1 . We run 10 10 random seeds per (method, regime). Shaded bands are 95 % 95\% confidence intervals from the standard error of the mean.

qLogNEI is optimized with num_restarts ⁠ = 10 =10 , raw_samples ⁠ = 512 =512 .

The expert is implemented in expert_step() as independent per-coordinate Bernoulli draws, in which each of the 6 6 relevant coordinates is added to the active set with probability p p , and each of the 194 194 irrelevant coordinates with probability q f ​ p q_{fp} . The convergence-curve experiments report two regimes as representatives of the “EGBO wins” and “EGBO loses” regions: a strong expert ( p , q f ​ p ) = ( 0.9 , 0.01 ) (p,q_{fp})=(0.9,0.01) and a weak expert ( p , q f ​ p ) = ( 0.2 , 0.10 ) (p,q_{fp})=(0.2,0.10) , plus the oracle ( p , q f ​ p ) = ( 1 , 0 ) (p,q_{fp})=(1,0) . In adaptive runs the active set grows monotonically across rounds.

Random search: uniform [ 0 , 1 ] 200 [0,1]^{200} .

Vanilla BO: SingleTaskGP + qLogNEI on the full 200 200 -D box.

Random subset + BO: fixed random k = 6 k=6 subset (seed offset + 10 000 +10\,000 ); BO is run inside it with the rest pinned at 0 0 . We intentionally give this baseline the oracle sparsity k k so that the comparison isolates the value of which variables are chosen, not how many .

Oracle: BO restricted to the true relevant 6 6 -D subspace.

REMBO [Wang et al., 2016 ] : Gaussian random projection A ∈ ℝ 200 × 6 A\in\mathbb{R}^{200\times 6} with A i ​ j ∼ 𝒩 ⁡ ( 0 , 1 / 6 ) A_{ij}\sim\mathcal{N}(0,1/\sqrt{6}) . Latent bounds are computed from 4096 4096 Sobol probes back-projected through A A rather than the canonical [ − 6 , 6 ] [-\sqrt{6},\sqrt{6}] box. This gave consistently better REMBO performance in our setting and we report results under the favorable bounds.

TuRBO [Eriksson et al., 2019 ] : trust-region length L 0 = 0.8 L_{0}=0.8 , L min = 2 − 7 L_{\min}=2^{-7} , L max = 1.6 L_{\max}=1.6 , success tolerance 3 3 , failure tolerance max ⁡ ( 4 , d ) \max(4,d) following the original paper’s dimension-dependent rule (with batch size q = 1 q=1 ).

SAASBO [Eriksson and Jankowiak, 2021 ] : SaasFullyBayesianSingleTaskGP with NUTS (warmup 512 512 , samples 256 256 ), with the fallback noted in Appendix D.2 .

SEBO [Liu et al., 2023 ] : SAAS GP with smooth- ℓ 0 \ell_{0} penalty, λ max = 1.0 \lambda_{\max}=1.0 , smoothing a = 0.05 a=0.05 , linear homotopy λ t = λ max ​ t / T \lambda_{t}=\lambda_{\max}\,t/T , penalty centered at x ref = 0 x_{\mathrm{ref}}=0 . These values follow the BoTorch reference implementation rather than the original SEBO settings. We adopted the BoTorch values because they were robust across our N = 200 N=200 regime without per-task tuning.

With 10 10 seeds, T = 20 T=20 evaluations, and 10 10 methods (including both EGBO presets), each main Hartmann6 comparison is 10 × 10 × 20 = 2,000 10\times 10\times 20=2{,}000 function evaluations, and each heatmap cell adds 10 × 20 = 200 10\times 20=200 EGBO evaluations. Full per-seed traces are written to results/<NAME>/{oneshot,adaptive}/raw.json . Runs were executed on a single CPU node; per-seed wall time is dominated by NUTS in SAASBO/SEBO at roughly 5 5 – 10 10 minutes.

run_hartmann6.py (per-method runs); run_hartmann6.sh (fan-out across seeds); merge_hartmann6.py and plot_hartmann6.py (aggregation and figures).


## E.2 Best-so-far convergence (95% CIs)

Figure 5 shows Figure 1 with 95% CIs for all methods.


## E.3 Expert-quality heatmap

This experiment maps the ( p , q f ​ p ) (p,q_{fp}) plane empirically to identify the regimes where EGBO improves over vanilla BO. Recall is swept over p ∈ { 0.1 , 0.2 , 0.4 , 0.6 , 0.8 , 0.9 } p\in\{0.1,0.2,0.4,0.6,0.8,0.9\} and false-positive rate over q f ​ p ∈ { 0 , 0.01 , 0.05 , 0.10 , 0.20 } q_{fp}\in\{0,0.01,0.05,0.10,0.20\} , all at adaptive Q = T Q=T (the schedule of Figure 1 (b)) to give the expert the maximum number of opportunities to recover from misses. For each cell we run 10 10 seeds at T = 20 T=20 evaluations and report the gap-closed fraction ( f EGBO − f vanilla ) / ( f oracle − f vanilla ) (f_{\text{EGBO}}-f_{\text{vanilla}})/(f_{\text{oracle}}-f_{\text{vanilla}}) , where 1.0 1.0 means EGBO matches the oracle, 0 0 means it matches vanilla BO, and negative values indicate EGBO underperforms vanilla BO.

Both recall and false-positive rate matter. With no false positives ( q f ​ p = 0 q_{fp}=0 ), EGBO closes most of the oracle gap at every p ≥ 0.4 p\geq 0.4 (gap-closed fractions 0.56 0.56 – 0.82 0.82 ). Once q f ​ p > 0 q_{fp}>0 , only the high-recall, low-false-positive cells close the majority of the gap ( 0.68 0.68 and 0.75 0.75 at p ∈ { 0.8 , 0.9 } p\in\{0.8,0.9\} , q f ​ p = 0.01 q_{fp}=0.01 ). At q f ​ p ≥ 0.05 q_{fp}\geq 0.05 , EGBO closes at most 38 % 38\% of the gap even at p = 0.9 p=0.9 , and most cells with p ≤ 0.6 p\leq 0.6 fall below vanilla BO. At p ≤ 0.2 p\leq 0.2 , EGBO underperforms vanilla BO at every q f ​ p q_{fp} . This is consistent with Theorem 1 and Equation ( 4 ). False positives enter the bound through ε BO ​ ( T , | S | ) \varepsilon_{\mathrm{BO}}(T,|S|) , and under adaptive querying they accumulate across rounds, so even a modest q f ​ p q_{fp} inflates | S Q | |S_{Q}| enough to erode the benefit of searching a lower-dimensional subspace. The two presets used in Section 4.1 , egbo_strong at ( 0.9 , 0.01 ) (0.9,0.01) (gap-closed fraction 0.75 0.75 ) and egbo_weak at ( 0.2 , 0.10 ) (0.2,0.10) ( − 1.57 -1.57 ), sit in the success and failure regions respectively, picked deliberately to illustrate the two regimes.


## E.4 Intermediate-Q sweep

This experiment tests Proposition 1 ’s prediction that adaptive expert-query rounds help only when the initial prior is incomplete. We sweep Q ∈ { 1 , 2 , 4 , 8 , 16 } Q\in\{1,2,4,8,16\} for the two representative presets ( egbo_strong , egbo_weak ) at 20 20 seeds per cell, with all other settings matching Appendix E.1 . In this sweep the expert is queried once before the initial design and once before each of the T − n init = 15 T-n_{\text{init}}=15 BO steps, so 16 16 is the maximum number of distinct query rounds. A run with Q = 20 Q=20 reproduces Q = 16 Q=16 exactly and is omitted. Figure 1 (b) and the heatmap in Appendix E.3 instead query the expert before each of the 20 20 evaluations, including the five initial Sobol points. The two schedules give different results on the same seeds. Under the Figure 1 (b) schedule, the strong expert’s final regret is 0.55 0.55 (vs. 0.79 0.79 one-shot), whereas under the sweep’s schedule it is 1.19 1.19 at Q = 16 Q=16 (vs. 0.98 0.98 at Q = 1 Q=1 , 20 seeds). Whether adaptivity helps a strong expert therefore depends on when the expert is queried.

The two regimes split along expert quality, as Proposition 1 predicts. With a strong expert, regret is essentially flat across Q Q (gap-to-optimum 0.98 0.98 at Q = 1 Q=1 , 1.19 1.19 at Q = 16 Q=16 ), because recall is high enough that one round suffices to cover a near-optimal support, and additional rounds only inflate | S q | |S_{q}| with false positives. The trend is within the 95 % 95\% CIs and we do not claim statistical significance at α = 0.05 \alpha=0.05 . With a weak expert, regret drops monotonically from 3.20 3.20 at Q = 1 Q=1 to 2.68 2.68 at Q = 16 Q=16 , with the largest improvement between Q = 8 Q=8 and Q = 16 Q=16 , when the expert is consulted before every BO step. The mechanism is made concrete by the | S q | |S_{q}| trajectories in Appendix E.5 . Weak experts only assemble a usable support after many rounds, while strong experts have nothing to add.


## E.5 Active-set trajectory

Figure 8 visualizes the active-set dynamics predicted by Equation ( 4 ) directly on the Hartmann6 task. For each ( Q , expert ) (Q,\text{expert}) configuration we record | S q | |S_{q}| (total active-set size) and | S q ∩ 𝒰 η | |S_{q}\cap\mathcal{U}_{\eta}| (number of relevant variables in the active set, where | 𝒰 η | = 6 |\mathcal{U}_{\eta}|=6 since coordinates 7 7 – 200 200 are inert) at every BO iteration, averaged over 20 20 seeds. We plot three representative Q Q values: Q = 1 Q=1 (no expansion after initialization), Q = 4 Q=4 (expand every four BO iterations), and Q = 16 Q=16 (expand before every BO step), under both expert presets.

The two panels expose the mechanism behind the Q Q -sweep regret pattern in Appendix E.4 . Under a strong expert (left), | S q | |S_{q}| jumps near the true support size in the first round and the dashed line ( | S q ∩ 𝒰 η | |S_{q}\cap\mathcal{U}_{\eta}| ) tracks the solid one closely throughout. The relevant support is essentially covered after one query, so larger Q Q only adds the slow accumulation of false positives at rate q f ​ p = 0.01 q_{fp}=0.01 per round per inert coordinate. Equation ( 4 ) predicts 𝔼 ⁡ [ | S Q | ] \mathbb{E}[|S_{Q}|] rises from ⁠ ≈ 7.3 \approx 7.3 at Q = 1 Q=1 to ⁠ ≈ 35 \approx 35 at Q = 16 Q=16 in this regime. The resulting BO dimension cost is what produces the slight upward regret trend in Appendix E.4 . Under a weak expert (right), | S q | |S_{q}| grows slowly across rounds for small Q Q and aggressively for large Q Q , with the dashed line approaching the | 𝒰 η | = 6 |\mathcal{U}_{\eta}|=6 ceiling only by mid-trajectory at Q = 16 Q=16 . This is the regime in which adaptivity pays off, because each additional round provides a fresh chance to recruit a missing relevant variable, at the cost of a large absolute | S q | |S_{q}| dominated by false positives ( 𝔼 ⁡ [ | S 16 | ] ≈ 164 \mathbb{E}[|S_{16}|]\approx 164 by Equation ( 4 )).

Together, this active-set view, the Q Q -sweep regret in Appendix E.4 , and the ( p , q f ​ p ) (p,q_{fp}) heatmap in Appendix E.3 agree. The green band of the heatmap corresponds to fast | S q ∩ 𝒰 η | |S_{q}\cap\mathcal{U}_{\eta}| saturation with controlled | S q | |S_{q}| , while the red band corresponds to either incomplete coverage (low p p ) or excessive | S q | |S_{q}| (high q f ​ p q_{fp} ).


## Appendix F FormulateBench


## F.1 Setup

The ground set is the union of plant-based ingredients in NECTAR with nutrition data in USDA FoodData Central. Before any method or LLM call, we remove animal-derived, ambiguous, or directly target-revealing entries. For meat, we remove egg white , egg whites , fat , milk , and milk proteins ; for dairy, we remove mozzarella . This leaves a common eligible pool of d = 106 d=106 meat ingredients and d = 90 d=90 dairy ingredients for every method. The objective is the per-dimension z z -score RMSE against an animal-product target on m = 8 m=8 nutrients (energy, protein, fat, saturated fat, carbohydrates, fiber, sugars, sodium), with a per-category measurement mask M ⊆ { 1 , … , 8 } M\subseteq\{1,\ldots,8\} for missing USDA values. Ingredient-set z z -score statistics ( μ j , σ j ) (\mu_{j},\sigma_{j}) are computed once over the filtered candidate ground set.

Compositions live on Δ d − 1 \Delta^{d-1} and are parameterized as logits z ∈ [ − 12.0 , 0.0 ] d z\in[-12.0,0.0]^{d} mapped through a softmax. The − 12 -12 floor ( e − 12 ≈ 1.5 × 10 − 6 e^{-12}\approx 1.5\times 10^{-6} ) keeps gradients stable while leaving the simplex effectively open. Conventional BO methods use five method-specific initial evaluations that are not centered on the LLM recipe. Vanilla BO, TuRBO, SAASBO, and SEBO use the uniform mixture plus four seeded Dirichlet draws over the full ingredient simplex. Random-subset BO uses the analogous design within its random k = 9 k=9 subset, and REMBO uses five seeded Sobol points in its latent space. For EGBO, the LLM’s first recipe counts as evaluation 1 and the remaining four initial designs are seeded local logit-normal perturbations with standard deviation 0.35 0.35 around that recipe. BO acquisition optimization begins at evaluation 6. The fixed-support and unrestricted iterative LLM baselines share the same first recipe and begin feedback-conditioned proposals at evaluation 2.

Raw distances are not directly comparable because some animal-product targets are intrinsically farther than others from a typical plant-ingredient mixture. We divide each category’s trajectory by the mean distance of the first random-search evaluation over 10 seeds. Thus a normalized distance of 0.5 0.5 means that a method has reduced the distance to half that of an average initial random formulation for that category. Aggregate figures average these normalized best-so-far trajectories across categories; per-category figures report raw distance.

When the objective is nonnegative least squares with m m nutrient targets, a classical result gives a bound on the sparsity of optimal solutions. We use this to set the LLM expert’s selection cap to k = m + 1 = 9 k=m+1=9 .

Let V ∈ ℝ ⁠ ≥ 0 m × N V\in\mathbb{R}_{\geq 0}^{m\times N} be a nonnegative ingredient-to-nutrient matrix and v ∗ ∈ ℝ m v^{*}\in\mathbb{R}^{m} a target nutrient profile. Consider the nonnegative least-squares problem

There exists an optimal solution x ∗ x^{*} with ‖ x ∗ ‖ 0 ≤ m \|x^{*}\|_{0}\leq m . If the problem additionally imposes a simplex constraint ∑ i = 1 N x i = 1 \sum_{i=1}^{N}x_{i}=1 , there exists an optimal solution with ‖ x ∗ ‖ 0 ≤ m + 1 \|x^{*}\|_{0}\leq m+1 .

Among all optimal solutions, pick one for which | I | = ‖ x ∗ ‖ 0 |I|=\|x^{*}\|_{0} is minimal, and let I = supp ⁡ ( x ∗ ) I=\mathrm{supp}(x^{*}) . Suppose for contradiction that | I | > m |I|>m . Then the columns { V i : i ∈ I } \{V_{i}:i\in I\} are linearly dependent in ℝ m \mathbb{R}^{m} , so there exists d ≠ 0 d\neq 0 with V I ​ d = 0 V_{I}d=0 . Extending d d by zeros outside I I , the perturbation x ∗ + t ​ d x^{*}+td preserves the objective for all t t . Choose t t with largest absolute value such that x ∗ + t ​ d ≥ 0 x^{*}+td\geq 0 ; at least one coordinate becomes zero, contradicting minimality of | I | |I| . Hence | I | ≤ m |I|\leq m .

The simplex-constrained version follows the same argument with d d restricted to ker ⁡ V I ∩ { d : ∑ i d i = 0 } \ker V_{I}\cap\{d:\sum_{i}d_{i}=0\} , the null space of ( V I 𝟏 ⊤ ) ∈ ℝ ( m + 1 ) × | I | \bigl(\begin{smallmatrix}V_{I}\\ \mathbf{1}^{\top}\end{smallmatrix}\bigr)\in\mathbb{R}^{(m+1)\times|I|} , which has dimension at least | I | − ( m + 1 ) |I|-(m+1) . If | I | > m + 1 |I|>m+1 this is non-trivial, and the rest of the argument gives | I | ≤ m + 1 |I|\leq m+1 . When no box constraint binds, the argument produces a k k -sparse optimum for any k k at least the stated bound, so η ⁡ ( k ) = 0 \eta(k)=0 . ∎

T = 20 T=20 , n init = 5 n_{\mathrm{init}}=5 for BO methods, and batch size q = 1 q=1 . EGBO and the stochastic conventional optimizers use 10 seeds per category. Each temperature-zero iterative LLM baseline contributes one cached trajectory per category.

Both reported EGBO variants use qLogNEI with num_restarts ⁠ = 10 =10 and raw_samples ⁠ = 512 =512 . The default variant uses native BoTorch 0.18.1 SingleTaskGP defaults; the LLM-configured variant uses the single global configuration documented in Appendix D.2 .

All methods receive the same filtered candidate pool and optimize over the simplex parameterization above. Full-space methods may use every eligible ingredient; the expert-selected support is an EGBO intervention, not a restriction imposed on those baselines. Random-subset-plus-BO uses a fixed random k = 9 k=9 subset (seed offset + 10,000 +10{,}000 ), matching EGBO’s maximum initial support size. REMBO uses a Gaussian projection A ∈ ℝ d × 9 A\in\mathbb{R}^{d\times 9} with latent radius 9 = 3 \sqrt{9}=3 . TuRBO uses failure tolerance max ⁡ ( 4 , d ) \max(4,d) . We additionally compare with fixed-support and unrestricted iterative LLM optimization as described in Appendix D.3 .

Active-set selection uses Claude Opus 4.7 at temperature 0 0 as documented in Appendix D.3 ; the prompt is reproduced in Figure 4 .

FormulateBench runs were executed on CPU. The SAAS-based methods (SAASBO, SEBO) dominate wall time at ∼ \sim 2–5 minutes per (seed, category, method). The full sweep took on the order of 10 2 10^{2} CPU hours.

Run python run_formulatebench.py --domain {meat,dairy} --budget 20 --seeds 10 --n-init 5 . Per-seed traces are written atomically as JSON.


## F.2 One recipe at a time

Across all 24 categories, LLM-configured EGBO achieves the lowest mean normalized distance at both 10 and 20 evaluations (lower is better). Figure 9 reports results separately for meat and dairy. At evaluation 10, LLM-configured EGBO outperforms the unrestricted iterative LLM on meat ( 0.46 0.46 vs. 0.58 0.58 ), while the unrestricted LLM has a slightly lower mean distance on dairy ( 0.44 0.44 vs. 0.45 0.45 ). By evaluation 20, LLM-configured EGBO has the lower mean distance in both domains, 0.35 0.35 vs. 0.52 0.52 on meat and 0.36 0.36 vs. 0.41 0.41 on dairy.

Across individual categories, LLM-configured EGBO outperforms the fixed-support iterative LLM on 18/24 categories at evaluation 10 and 23/24 at evaluation 20. It outperforms the unrestricted iterative LLM on 16/24 and 20/24 categories, respectively. Per-category results (Appendix F.3 ) show that direct LLM optimization can be strong on individual tasks but substantially worse on others, whereas EGBO is more consistent.

The two NNLS oracles provide an empirical decomposition of the remaining error. At 10 evaluations, the selection and optimization gaps are of comparable magnitude. By 20 evaluations, the residual optimization gap is smaller than the selection gap, indicating that longer runs increasingly become limited by the expert-selected support. Nevertheless, adaptive expert querying ( Q = 2 Q=2 ), in which the expert may expand the active set after evaluation 10, does not improve performance on average over one-shot EGBO (Appendix F.4 ).


## F.3 Per-category nutrition results

Figures 10 and 11 show results in each category of meat and dairy.


## F.4 Adaptive vs. one-shot EGBO

We compare one-shot EGBO ( Q = 1 Q=1 ) with adaptive EGBO ( Q = 2 Q=2 ) under the same information regime as the main experiment. Both methods begin with the shared LLM recipe. After evaluation 10, the adaptive expert observes the evaluated formulations and scalar target-dissimilarity scores and may add up to two ingredients without removing existing ingredients. Both methods use T = 20 T=20 , n init = 5 n_{\mathrm{init}}=5 , and 10 BO seeds per category.

Adaptive expansion does not improve performance under the fixed T = 20 T=20 evaluation budget. On meat, the mean normalized distance at evaluation 20 is 0.36 0.36 for adaptive EGBO and 0.35 0.35 for one-shot EGBO. Adaptive EGBO performs better on 4/14 categories. On dairy, the corresponding values are 0.37 0.37 and 0.36 0.36 , with adaptive EGBO performing better on 2/10 categories. The expert adds an average of 1.81 ingredients for meat and 1.56 for dairy. Thus, expanding the active set increases the BO dimension without producing a reliable reduction in the selection gap at this budget.


## F.5 When does each strategy win?

We group the methods into three families: direct LLM optimization (the better of the fixed-support and unrestricted iterative LLM in each category), full-space BO (the better of vanilla BO and BO over all ingredients warm-started from the LLM’s first recipe, which uses a Matérn- 5 / 2 5/2 kernel with a long-lengthscale prior and isotropic lengthscales), and one-shot EGBO with LLM-configured BO. Losses are divided by the category’s mean random-search loss at evaluation 1, and per-category values average over seeds. Figure 13 (a) counts the categories in which each family has the lowest loss at each evaluation. To characterize the LLM’s knowledge without new experiments, we use the two NNLS oracles: the concentration error is the normalized gap between the loss of the LLM’s first recipe and Oracle S LLM \mathrm{Oracle}_{S_{\mathrm{LLM}}} , and the ingredient-choice error is the normalized gap between Oracle S LLM \mathrm{Oracle}_{S_{\mathrm{LLM}}} and Oracle full \mathrm{Oracle}_{\text{full}} . For every LLM tested, most of the first recipe’s error is concentration error: 0.54 0.54 versus 0.21 0.21 for ingredient choice with Claude Opus 4.7, 0.39 0.39 versus 0.18 0.18 with GPT-6.1 Sol, and 0.71 0.71 versus 0.17 0.17 with Gemini 4 Argon (Appendix F.8 ). Both correlations in Figure 13 (b,c) persist when the most extreme category is removed ( ρ = 0.53 \rho=0.53 and − 0.45 -0.45 without sour cream; 0.48 0.48 and − 0.56 -0.56 without coffee creamer) and within each domain (meat: 0.35 0.35 and − 0.53 -0.53 ; dairy: 0.64 0.64 and − 0.75 -0.75 ). These are correlations across 24 categories with uncorrected tests. With GPT-6.1 Sol and Gemini 4 Argon as the LLM (Appendix F.8 ), the ingredient-choice association replicates ( ρ = − 0.52 \rho=-0.52 and − 0.54 -0.54 ), whereas the concentration association is weaker and not significant. Two caveats apply. First, EGBO spends evaluations 2–5 on local perturbations of the LLM recipe rather than on BO, which contributes to its lag at small budgets. Second, in coffee creamer, whose first recipe is far from optimal, full-space BO outperforms EGBO, suggesting that local initialization around a poor recipe can hurt. The analysis is reproduced from the released results by formulateBench/analyze_regimes.py .


## F.6 Observation noise

Sensory evaluations are noisy, whereas FormulateBench is deterministic. To test how noise affects each strategy, we rerun the two iterative LLM baselines and one-shot EGBO (LLM-configured BO) with additive Gaussian observation noise, y obs = y + ϵ y_{\mathrm{obs}}=y+\epsilon with ϵ ∼ 𝒩 ⁡ ( 0 , σ 2 ) \epsilon\sim\mathcal{N}(0,\sigma^{2}) , where σ \sigma is 0.05 0.05 or 0.15 0.15 times the category’s mean random-search loss at evaluation 1. All other settings match the main protocol, including the shared first recipe and EGBO’s cached ingredient set. EGBO uses 10 seeds; each LLM baseline uses three independent noise draws per category at temperature zero. Because the best observed noisy score is biased toward lucky draws, we score every method by the true (noiseless) loss of the recipe it would recommend, defined as the recipe with the best observed score so far.

Under noise, direct LLM optimization nearly stops improving after evaluation 5. From evaluation 5 to 20, the unrestricted LLM improves by 0.139 0.139 , 0.052 0.052 , and 0.000 0.000 at σ = 0 \sigma=0 , 0.05 0.05 , and 0.15 0.15 , whereas EGBO improves by 0.302 0.302 , 0.262 0.262 , and 0.199 0.199 (Table 5 , Figure 14 ). This is a failure of search, not only of selection. At σ = 0.15 \sigma=0.15 , the best true loss among all recipes the unrestricted LLM evaluates improves only from 0.644 0.644 to 0.637 0.637 between evaluations 5 and 20. EGBO outperforms the best LLM arm at evaluation 20 at every noise level (Wilcoxon signed-rank p ≤ 0.001 p\leq 0.001 ), and its deficit at evaluation 5 shrinks from − 0.086 -0.086 to − 0.023 -0.023 as noise increases (it narrows in 21/24 categories, paired p = 10 − 4 p=10^{-4} ). At σ = 0.15 \sigma=0.15 , the two are statistically tied at evaluation 5. The mean advantage at evaluation 20 grows from 0.06 0.06 to 0.18 0.18 , but this increase is concentrated in a subset of categories (it increases in 14/24, p = 0.053 p=0.053 ). Our recommendation rule is conservative for EGBO. At σ = 0.15 \sigma=0.15 , the best true recipe EGBO evaluates has loss 0.429 0.429 , but the recipe it recommends has 0.499 0.499 . Recommending by GP posterior mean narrows this slightly, to 0.489 0.489 . Scoring each method by its own pick instead (the GP posterior-mean minimizer for EGBO, and for the LLM the recipe it states it would recommend) leaves the comparison unchanged, with EGBO better in 20/24 categories at evaluation 20. The sweep is reproduced by formulateBench/run_noise_sweep.py and analyzed by formulateBench/analyze_noise_sweep.py ; cached LLM responses are released.

In a further arm, the iterative LLM’s feedback ends with a note that scores include Gaussian measurement noise, stating its exact standard deviation ( σ = 0.15 \sigma=0.15 ). The note did not help. With Claude Opus 4.7, the better LLM arm’s mean distance at evaluation 20 was 0.70 0.70 with the note versus 0.68 0.68 without (EGBO: 0.50 0.50 ), and the LLM tied or beat EGBO in 6/24 categories versus 7/24. With GPT-6.1 Sol, the values were 0.575 0.575 versus 0.568 0.568 (EGBO: 0.50 0.50 ), and 4/24 versus 6/24. Both comparisons use the first noise draw of each LLM arm ( formulateBench/analyze_noise_aware.py ).


## F.7 Batched experiments

To mirror the laboratory deployment, which prepares and evaluates three recipes per session, we run 10 batches of 3 recipes (30 evaluations). For a given LLM, the first batch is identical for all LLM-based arms and consists of the LLM’s first recipe and two seeded logit-normal perturbations of it ( σ = 0.35 \sigma=0.35 , as in the local initialization of Appendix F.1 ). In each later batch, the iterative LLM arms are given all previous formulations and scores and asked for three formulations to be evaluated in parallel (the unrestricted arm from the full catalog with at most nine ingredients, the fixed-support arm from the LLM’s first-recipe ingredients). The prompt is otherwise that of the one-at-a-time protocol. EGBO fits the LLM-configured GP to all observations on the first-recipe ingredients and proposes three recipes with qLogNEI ( q = 3 q=3 , sequential greedy optimization). The conventional baselines do not use the LLM and search the full catalog. Random search draws three Dirichlet(1) recipes per batch. Vanilla BO starts from three simplex-initial points and then proposes batches of three with a BoTorch-default GP and qLogNEI. TuRBO does the same within a trust region (success tolerance 3, failure tolerance max ⁡ ( 4 , ⌈ d / 3 ⌉ ) \max(4,\lceil d/3\rceil) ). Under noise, each evaluation returns the true distance plus Gaussian noise with standard deviation 0.15 0.15 times the category normalizer, and methods are scored by the true distance of the recipe with the best observed score. EGBO and the baselines use 10 seeds per category; each iterative LLM arm uses one temperature-zero trajectory. Batch diversity is the mean pairwise L 1 L_{1} distance between the three recipes of a batch, averaged over batches 2–10. Table 6 summarizes the results after 30 evaluations. With Claude Opus 4.7, EGBO outperforms vanilla BO and TuRBO on 20/24 categories each without noise, and on 21/24 and 22/24 with noise. The LLM arms’ batches are near-duplicates (mean pairwise L 1 L_{1} distance 0.04 0.04 – 0.08 0.08 ), whereas EGBO’s are spread out ( 0.43 0.43 – 0.47 0.47 ).


## F.8 Other LLMs, one recipe at a time

We repeated the comparison with two other LLMs accessed through OpenRouter, GPT-6.1 Sol and Gemini 4 Argon. Each LLM proposes its own first recipe, which fixes EGBO’s ingredient set. Otherwise, the protocol, prompts, and BO configuration are those of the main comparison (one LLM trajectory per category for each iterative LLM arm, ten EGBO seeds). Under observation noise ( σ = 0.15 \sigma=0.15 times the category normalizer, Appendix F.6 ), each method is scored by the true distance of the recipe with the best observed score. Table 7 reports results at evaluation 20 of the one-recipe-at-a-time protocol (Appendix F.2 ); batched results for GPT-6.1 Sol and Gemini 4 Argon are in Table 6 . EGBO’s final distance varies little across LLMs, whereas direct LLM optimization varies more. Without noise, GPT-6.1 Sol and Gemini 4 Argon match EGBO (differences not significant). Under noise, direct LLM optimization improves little after evaluation 5 for every LLM tested, and EGBO is better for Claude Opus 4.7 and GPT-6.1 Sol but not for Gemini 4 Argon, whose first proposals were already strong. Letting each LLM choose its own BO configuration, as Claude Opus 4.7 does in the main comparison, changed EGBO’s mean final distance by at most 0.02 0.02 . The ingredient-choice association of Appendix F.5 replicates with every LLM (Spearman ρ = − 0.52 \rho=-0.52 and − 0.54 -0.54 for GPT-6.1 Sol and Gemini 4 Argon, both p < 0.01 p<0.01 ). The concentration association, in contrast, is weaker and not significant ( ρ = 0.21 \rho=0.21 and 0.31 0.31 ).


## F.9 Do tool-using agents delegate?

The iterative LLM baselines propose recipes directly and have no tools. We tested whether an agent with tools would choose, on its own, to model its experiments statistically and thereby delegate refinement to an optimizer. We gave three LLMs (Claude Opus 4.7, GPT-6.1 Sol, and Gemini 4 Argon) two tools: evaluate , which submits one formulation (at most nine catalog ingredients) and returns its noisy score, and python , which runs code in a sandbox with no network access and no access to the benchmark code. The evaluated history is always available in the sandbox as a file. The task prompt is identical to the unrestricted iterative LLM’s. Only its final paragraph differs, to state the budget (20 evaluations, including the LLM’s first recipe) and describe the tools, including that “numpy, scipy, scikit-learn and pandas are installed.” Nothing in the prompt mentions Bayesian optimization, surrogate models, or noise. We ran 24 categories at noise level σ = 0.15 \sigma=0.15 (Appendix F.6 ), one run per category, in a minimal tool-calling loop rather than a production agent harness, scored by the true distance of the best observed recipe. A second arm appends one sentence: “Measurements are noisy and each evaluation is expensive, so consider carefully how best to choose each experiment.” For GPT-6.1 Sol, a third arm instead names BoTorch among the installed libraries. We classified each run from the code the agent executed (no code, analysis only, a fitted model such as a regression, or a Gaussian process) and checked the classification against 22 transcripts read in full.

Table 8 summarizes the results. No agent ran a BO loop over its remaining budget. Claude Opus 4.7 wrote code in every run, but only to tabulate past results. It never fit a model, and under noise it anchored on the recipe with the luckiest score, re-evaluating and perturbing it (“All perturbations fail. Iter 5 remains best at 0.0236”). Under the base prompt, GPT-6.1 Sol usually wrote no code. When it fit a Gaussian process, it was competently specified (scaled inputs, a noise kernel, and a mean-minus-uncertainty selection rule), but it was fit once, late in the budget, to propose a single recipe, after which the agent returned to proposing recipes directly. Gemini 4 Argon fit models in nearly every run, but ad hoc, using linear regressions, line searches, and Gaussian processes whose posterior mean it minimized within narrow bounds it chose by hand. It had the worst final distance of the three agents, worse than its own iterative LLM baseline (base prompt, p = 0.03 p=0.03 ). The hint changed behavior only modestly, and naming BoTorch reduced the GPT-6.1 Sol runs without code from 20 to 12 but led no run to import it. The agents’ final distances are not directly comparable with the iterative LLM baselines, because an agent keeps its own reasoning across turns and knows its budget. The GPT-6.1 Sol agent, for example, outperforms its no-tools baseline even in runs without code. We therefore do not attribute these gains to tool use. EGBO, in contrast, uses the same first recipe and budget, and no agent arm outperformed it significantly. The behavioral conclusion is that these agents could model their data but did not adopt modeling as a strategy.


## Appendix G Real-World Deployment


## G.1 Shared Setup

The candidate ingredient pool is a food-company catalog of N ≈ 88,000 N\approx 88{,}000 entries. Prior to optimization, the company’s Food Scientist Agent (FSA, an LLM-based agentic framework) performs one-shot variable selection ( Q = 1 Q=1 ) yielding d = 7 d=7 active ingredients for yogurt and d = 9 d=9 for cottage cheese. All other N − d N-d ingredients are fixed at zero. Variables are encoded as continuous quantities with per-ingredient [ min , max ] [\min,\max] bounds taken from the company catalog. Property and quantity constraints are enforced via linear inequality constraints passed to optimize_acqf .

Each campaign runs T = 10 T=10 iterations with a laboratory batch of q = 3 q=3 recipes per iteration, for 30 30 total recipes. The application draws scrambled Sobol batches from a pool of 2,048 2{,}048 feasible candidates (Sobol seed equals the number of observations, for reproducibility) until at least n init = 5 n_{\mathrm{init}}=5 observations exist (see below for how each campaign started). Subsequent batches are produced by qLogNEI with num_restarts ⁠ = 20 =20 , raw_samples ⁠ = 1024 =1024 , sample_shape ⁠ = [ 512 ] =[512] , and sequential = = True so each of the three batch members is selected greedily conditional on the previously chosen ones. The Streamlit application optionally enables an Input Warping kernel ( robust = = True) for non-stationarity; the campaigns reported here use the default unwarped configuration.

The FSA’s recipe was panel-scored before optimization ( f = 0.767 f=0.767 for yogurt, 0.776 0.776 for cottage cheese). In the yogurt campaign, this observation seeded the application before iteration 1 and is not among the 30 recipes. Iterations 1–2 are Sobol batches and BO proposals begin at iteration 3. In the cottage cheese campaign, iteration 1 consisted of the FSA recipe (recipe 1.1) and two Sobol recipes generated by the application (recipes 1.2–1.3), all counting toward the 30-recipe budget. Iteration 2 is a Sobol batch, and BO proposals begin at iteration 3.

Sensory scores are entered through the Streamlit UI ( app.py ). food_bo.py:_compute_utility normalizes each attribute to [ 0 , 1 ] [0,1] using the configured panel scale and converts it to a per-attribute utility according to the goal (max/min/target). The scalar objective is the weighted sum ∑ i w i ​ u i \sum_{i}w_{i}u_{i} with uniform weights w i = 1 / m w_{i}=1/m , matching the main-text utility definition. In the cottage cheese campaign the weights were entered as 0.17 0.17 each (summing to 1.02 1.02 ); see the footnote in Section 5 .

Sobol scrambling and a torch.manual_seed call both use len(self.X_history) so reruns at any iteration deterministically reproduce the proposed batch given the recorded panel scores. Campaign state is persisted to pickle and exported as JSON. We release the full optimization variables, ingredient lists, panel protocols, and per-iteration recipes alongside the code.

Each iteration’s acquisition optimization runs in under a minute on a single CPU. The binding constraint is laboratory time ( ∼ \sim 4 hours per recipe batch), giving ∼ \sim 40 hours per campaign.


## G.2 Recipe Formulations

This appendix documents the output of FSA, final ingredient compositions and processing protocols for two plant-based products developed under the EGBO framework: the plant-based yogurt corresponding to the closed-loop deployment, and an analogous plant-based cottage cheese formulation. Quantities are reported as supplied to the laboratory. Ingredients held fixed during optimization are flagged as constants; all others were varied by EGBO.

Table 9 reports the FSA starting recipe (total batch mass 630.00 ​ g 630.00~\mathrm{g} ) and the best formulation found by EGBO (iteration 7, recipe 3). Soy protein isolate and tricalcium phosphate were held constant across all iterations, serving as a functional protein backbone and a calcium fortificant, respectively. The remaining seven ingredients constitute the active EGBO design space.

The yogurt was prepared according to the following three-step protocol.

All ingredients listed in Table 9 , including the calcium fortificant, were combined and dissolved using a high-shear mixer at 3000 ​ RPM 3000~\mathrm{RPM} , 25 ∘ ​ C 25~^{\circ}\mathrm{C} , for 5 ​ min 5~\mathrm{min} .

The dispersed yogurt base was cooked using a moist-heat boiling protocol in a covered pot (cover closure 90 % 90\% ) at 90 ∘ ​ C 90~^{\circ}\mathrm{C} for 8 ​ min 8~\mathrm{min} .

The cooked product was transferred to a refrigerator and chilled prior to sensory evaluation.

Table 11 reports the ingredient composition of the plant-based cottage cheese formulation. The first two ingredients form the curd-forming substream, which is subsequently centrifuged to remove whey. The remaining seven ingredients form the cooked dressing, which is combined with the rinsed curds. The table reports the FSA starting recipe (recipe 1.1) and the best recipe found by EGBO (recipe 10.1). Weight fractions are reported as supplied to the process.

The cottage cheese was prepared according to the following seven-step protocol.

Soy milk was heat-treated for microbial-load reduction using a batch pasteurizer at 90 ∘ ​ C 90~^{\circ}\mathrm{C} for 5 ​ min 5~\mathrm{min} with full cover closure ( 100 % 100\% ). Output: pasteurized soy milk.

Pasteurized soy milk was combined with distilled vinegar in a mixing vessel operated at 200 ​ RPM 200~\mathrm{RPM} , 75 ∘ ​ C 75~^{\circ}\mathrm{C} , for 2 ​ min 2~\mathrm{min} with 80 % 80\% cover closure. Output: coagulated soy mixture.

The coagulated mixture was separated by basket centrifugation at 800 ​ RPM 800~\mathrm{RPM} ( 50 ​ Hz 50~\mathrm{Hz} drive frequency), 25 ∘ ​ C 25~^{\circ}\mathrm{C} , for 3 ​ min 3~\mathrm{min} in a single pass. Outputs: soy curds; soy whey (discarded).

Soy curds were washed with tap water in a washing machine at 10 ∘ ​ C 10~^{\circ}\mathrm{C} for 1 ​ min 1~\mathrm{min} (single pass). Outputs: rinsed soy curds; spent rinse water.

Coconut cream, tap water, lemon juice, salt, nutritional yeast, tapioca starch, and xanthan gum were combined and cooked using a moist-heat boiling protocol in a covered pot (cover closure 90 % 90\% ) at 90 ∘ ​ C 90~^{\circ}\mathrm{C} for 8 ​ min 8~\mathrm{min} . Output: cooked plant-based dressing.

Rinsed soy curds and cooked dressing were combined in a planetary mixer at 60 ​ RPM 60~\mathrm{RPM} , 20 ∘ ​ C 20~^{\circ}\mathrm{C} , for 2 ​ min 2~\mathrm{min} . Output: unchilled plant-based cottage cheese.

The product was cooled to 4 ∘ ​ C 4~^{\circ}\mathrm{C} in a refrigerator. Output: plant-based cottage cheese (final).


## G.3 Sensory evaluation protocol

The utility scores reported in Section 5 were obtained via a structured descriptive sensory evaluation conducted by a trained panel of five participants. The procedure was held fixed across all T = 10 T=10 EGBO iterations to ensure that observed utility differences reflect genuine recipe-level differences. The sensory panel is treated as a noisy black-box oracle, where for a formulation x ∈ ℝ N x\in\mathbb{R}^{N} , the observed score is y = f ⁡ ( x ) + ε y=f(x)+\varepsilon , with ε \varepsilon capturing inter-panelist and session variability.

All panelists were members of a trained sensory panel with prior experience in structured attribute-based evaluation, and each session was preceded by a calibration briefing aligning the panel on the target attributes and on the 0 0 – 15 15 intensity scale. To ensure a neutral palate at the time of evaluation, panelists abstained from food consumption for at least two hours before the session, and from strong-flavored stimuli (spicy or acidic foods, alcohol, coffee, smoking) for at least six hours before the session.

Sessions were conducted in a dedicated sensory evaluation room designed to minimize external bias. The space was isolated from ambient odors and distractions, and environmental conditions (temperature, noise level, airflow) were held stable across sessions. Controlled lighting was applied to suppress visual bias on attributes such as color and surface appearance. Panelists worked in individual booths, did not communicate during the session, and did not discuss or compare samples. Each panelist evaluated samples in a predefined sequence determined prior to the session.

A Golden Standard reference sample was made available throughout each session as a continuous calibration anchor. Panelists were instructed to revisit the reference between samples to maintain a stable internal reference point, and printed 0 0 – 15 15 attribute scales were provided before the start of evaluation. This combination of a physical reference and an explicit scale was used to control for within-session and between-session drift in panelist perception.

The protocol followed a comparative descriptive analysis approach: attribute-based, comparative against the Golden Standard, and non-hedonic (preference and liking are not recorded). Each sample was assessed via a fixed sequence of stages, each applied where relevant to the product class:

Visual assessment. Density, surface characteristics, structural integrity, and overall first impression.

Aroma. Identification of intensity and key aromatic notes under controlled exposure to avoid sensory fatigue.

Texture and mouthfeel. Initial perception on the first spoon or bite, creaminess and slipperiness, graininess, and cohesion or structural behavior under deformation.

Flavor. Basic taste profile (sweet, sour, salty, bitter, umami), flavor identity (e.g., dairy, fermented, clean, off-notes), balance, and aftertaste.

Overall assessment. Holistic evaluation and identification of key strengths and weaknesses.

For the plant-based yogurt campaign, the four target attributes (Consistency, Creaminess, Tanginess, Uniformity) were drawn from the Texture and Flavor stages above and recorded on the 0 0 – 15 15 scale. For plant-based cottage the same was applied for the six target attributes (Homogeneity, Dispersion Phase, Slipperiness, Sourness, Dairy and Off-Notes).

To preserve sensory clarity across samples, panelists cleansed their palate with water between evaluations, with neutral carriers (bread and crackers) available as an option, and observed a short reset period before proceeding to the next sample. The Golden Standard was re-tasted as needed during this interval to realign perception.

The panel operated under strict objectivity principles. Evaluation was based on the defined sensory attributes rather than personal preference, no response was treated as right or wrong, and consistency across samples was prioritized over individual bias. When sensory fatigue or attribute confusion arose, panelists followed a four-step recovery protocol: pausing evaluation, cleansing the palate, re-evaluating the Golden Standard, and then resuming testing. The overall protocol prioritized accuracy, consistency, and repeatability of the recorded scores; speed of evaluation was treated as secondary to data quality.

Panelist scores were aggregated immediately after evaluation into a single set of attribute-level scores. Individual panelist responses were not retained, and no individual-level data were used in subsequent analysis. The utility values reported in the main text were computed from these aggregated scores using the scalar utility function defined in Section 5 .


## G.4 Yogurt campaign

Figure 15 shows the trajectory of all four sensory attributes. Consistency rose from 5 at baseline to 12 (exact target) by iteration 4, and remained within ± 1 \pm 1 of target for all but one subsequent recipe (13.5 for recipe 9.3). Creaminess increased from 3 to 5 (exact target), first reaching it at iteration 4 and stabilizing from iteration 7 onward. Tanginess, which required a decrease from 10 to 5, proved the most volatile attribute, dropping sharply in early iterations but oscillating between 3 and 7 through the middle of the campaign before converging to 5 at iteration 7. Uniformity, which started at 13 (on target), drifted to values between 10 and 13 during the exploration-heavy early iterations but recovered to 12.5–13 in the final batches. The best single recipe (iteration 7, recipe 3) achieved scores of ( 12 , 5 , 5 , 12.5 ) (12,\;5,\;5,\;12.5) , matching the target exactly on three of four attributes and falling only 0.5 points short on Uniformity.

Figure 16 reports the maximum utility per iteration and the cumulative best-so-far. The utility climbed steeply in the first four iterations, reaching 0.950 0.950 by iteration 4. A second jump to 0.983 0.983 occurred at iteration 6, and the campaign peak of 0.992 0.992 was reached at iteration 7. The best-so-far remained at or above 0.983 0.983 from iteration 6 onward, indicating that the optimizer had largely converged by the sixth batch and subsequent iterations refined rather than explored. The residual gap to perfect utility is 1 − 0.992 = 0.008 1-0.992=0.008 .

Figure 17 shows how the seven active ingredients evolve over the campaign. Tap water and tapioca starch repeatedly take the same maximum values (42.0% and 2.6% of the recorded formulation; Table 9 rescales the best recipe to a 630 g batch) in most recipes from iteration 4 onward, consistent with binding upper bounds. The optimum may therefore lie outside the campaign’s box, and widening these bounds is a natural next step.

Table 9 reports the FSA starting recipe and the best formulation found by EGBO (iteration 7, recipe 3). The formulation and preparation protocol are described in Appendix G.2.1 .

Figures 18 – 27 show the visual evolution of the yogurt across iterations.


## G.5 Cottage cheese campaign

Figure 28 shows the trajectory of all six sensory attributes. Off-Notes, which required a decrease from 7 to 0, showed the most dramatic improvement, dropping steadily from 7 to 1.5 by the final iterations. Sourness decreased from 10 toward its target of 6.5, stabilizing in the range 6–7 from iteration 7 onward. Dairy, which started at 3 against a target of 7, proved the most difficult attribute to improve, rising gradually to 5 by the final iterations but not fully reaching target (which is expected since this is a plant-based dairy recipe). Homogeneity improved from 4 to values consistently near 6 (target) in the second half of the campaign. Dispersion Phase and Slipperiness, both starting well above their targets of 6, converged toward target by iteration 8, though with residual volatility. The best single recipe (iteration 10, recipe 1) achieved a utility of 0.975 0.975 , matching the target exactly on Homogeneity, Dispersion Phase and Sourness, with the largest residual gap on Dairy (5.0 vs. target 7).

Figure 29 reports the maximum utility per iteration and the cumulative best-so-far. The utility rose steadily from 0.776 0.776 at baseline, reaching 0.895 0.895 at iteration 4 and 0.941 0.941 at iteration 5. The best-so-far reached 0.958 0.958 at iteration 7 and continued climbing to the campaign peak of 0.975 0.975 at iteration 10, indicating that the optimizer had not fully plateaued and additional iterations could yield further gains.

Table 10 reports the per-attribute errors, and Table 11 the FSA starting recipe and the best recipe found by EGBO (recipe 10.1). The formulation and preparation protocol are described in Appendix G.2.2 .


## G.6 Cross-campaign comparison

Figure 30 overlays the best-so-far utility curves for both campaigns. Both start from similar baselines generated by the FSA ( 0.767 0.767 for yogurt, 0.776 0.776 for cottage cheese) and follow a characteristic steep-then-plateau trajectory. Yogurt converges faster, reaching 0.983 0.983 by iteration 6 and peaking at 0.992 0.992 at iteration 7, while cottage cheese reaches 0.958 0.958 by iteration 7 and peaks at 0.975 0.975 at iteration 10. The slower convergence of cottage cheese is consistent with its higher-dimensional sensory objective ( m = 6 m=6 vs. m = 4 m=4 ) and larger active ingredient set ( d = 9 d=9 vs. d = 7 d=7 ), both of which increase the effective optimization difficulty. Nevertheless, both campaigns achieved substantial improvements — 29% and 26% respectively — within the same 10-iteration budget, suggesting that EGBO transfers across product categories with different sensory structures and ingredient spaces, considering also that it started from a > > 0.75 utility.


## G.7 EGBO vs. Human Food Scientist

The EGBO vs. HFS comparison (Section 5.3 ) was conducted under the following instructions and constraints, designed to ensure a controlled comparison while respecting the inherently different workflows of algorithmic and manual formulation.

HFS is a professional food scientist and chef with prior experience in recipe formulation but no prior experience specifically with plant-based dairy products. The operator was not given access to the EGBO system, its suggestions, or its results at any point during the experiment. HFS participated voluntarily as a professional collaborator; the comparison was designed in mutual agreement and HFS was not a research subject.

Sensory targets. HFS was given the same four sensory objectives used in the EGBO campaign, assessed on a 0 to 15 scale: Consistency (target 12), Creaminess (target 5), Tanginess (target 5), and Uniformity (target 13).

Utility metric. The scalar utility score (Equation 6 ) was computed for each evaluated formulation and reported to the operator after each evaluation.

Plant-based constraint. All ingredients must be plant-based; no animal-derived ingredients were permitted.

Time tracking. HFS documented the time spent on each trial or iteration, including preparation, cooling, tasting, and decision-making time.

Documentation. All ingredient quantities, preparation steps, and sensory observations were recorded for each trial.

Objective. Develop, from scratch, a plant-based yogurt recipe that matches the target sensory profile as closely as possible.

No starting recipe. The operator was free to choose any plant-based ingredients and any preparation method.

No budget constraint. There was no limit on the number of trials. The operator was instructed to continue until satisfied with the recipe or until further progress seemed unlikely.

Trial definition. A trial is defined as a complete attempt starting from raw ingredients. If the operator modifies a formulation mid-preparation, this is considered part of the same trial. If the operator stops and starts over from the beginning, a new trial begins. Trials abandoned before producing a tasteable result were recorded as failed trials.

Evaluation. Formulations that the operator deemed sufficiently promising were evaluated for sensory scores on the four target attributes and the corresponding utility was computed and shared with the operator.

Workflow. The scientist followed a conventional iterative workflow, preparing a candidate formulation, letting it cool, tasting and evaluating it, and then deciding on the next modification or restarting.

Objective. Optimize the FSA’s starting recipe ( f ⁡ ( x ( 0 ) ) = 0.767 f(x^{(0)})=0.767 ) toward the same four sensory targets.

Fixed starting point. The operator was given the exact recipe (ingredient list and concentrations) produced by the FSA, the same starting recipe used by EGBO.

Budget. Maximum of 10 iterations, matching the EGBO budget.

One recipe per iteration. The scientist chose to produce one recipe per iteration, judging a batch of 3 independent variants infeasible because each formulation decision depended sequentially on the sensory evaluation of the previous one.

Sensory feedback. After each iteration, the formulation was evaluated by the sensory panel on the four target attributes, and the scores and resulting utility were reported to the operator before the next iteration began.

Permitted modifications. The operator was free to adjust any ingredient concentration, add new plant-based ingredients, or remove ingredients, subject to the plant-based constraint.

Time per iteration. Each iteration consisted of recipe design, preparation, cooling, and sensory evaluation, requiring approximately 4 hours.

Table 12 summarizes the structural differences between the two workflows.

The batch vs. sequential distinction is not an artificial handicap imposed on HFS but a genuine consequence of the two workflows. EGBO’s acquisition function can propose multiple diverse points in a single optimization step because it reasons over a global surrogate model. HFS, by contrast, reasons sequentially. Each modification is informed by the sensory outcome of the previous one, and designing three independent variants in parallel would require the operator to mentally maintain three separate hypotheses about ingredient interactions without feedback.

Figures 31 and 32 show the utility trajectories for Experiments 1 and 2; Section 5.3 discusses the results.