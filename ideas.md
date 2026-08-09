# AAMAS Submission Ideas — Low-Compute, High-Acceptance-Odds

**Selection criteria used:** (a) the core contribution is *conceptual, theoretical, or protocol-level*, so the experiments are confirmatory rather than load-bearing; (b) everything runs on a laptop / single consumer GPU / a modest API budget; (c) the paper has a defensible "why is this a MAS paper, not an ML paper" answer, which is where most AAMAS rejections happen; (d) there is a clean baseline story so reviewers can see what was beaten.

**Caveat before you commit:** my literature knowledge has a cutoff, and these areas move fast. For each idea I list the specific prior work to check first — do that before writing, and be ready to sharpen the delta.

---

## Idea 1 — Distortion of Collective Decisions Under LLM Proxy Voters

**Track:** GTEP (primary) · COINE (secondary)

**Pitch.** People increasingly delegate preference reporting to LLM agents ("my assistant will rank the options for me"). Classical social choice assumes the ballot faithfully encodes the voter's latent utility. An LLM proxy inserts a *noisy, systematically biased, and correlated* map from a natural-language self-description to a ranking. Question: what does that do to the **distortion** of standard voting rules, and which rules are robust to it?

**Why it's a gap.** Distortion theory studies the utilitarian loss of ordinal rules given truthful ordinal ballots. Proxy/liquid democracy studies delegation to *other voters*. Nobody has properly formalized delegation to a *stochastic, correlated, shared* proxy — and the correlation is the interesting part: every voter using the same model means errors are not independent, which breaks the usual concentration arguments that make large electorates safe.

**Contribution shape.**
1. A proxy-voter model: latent utility `u_i` → NL description → proxy `π` → ranking `σ_i`, with a noise operator parameterized by (per-voter error rate, shared systematic bias `b`).
2. Theory: distortion bounds for plurality / Borda / Copeland / STV under this model. Key result to aim for — under *independent* proxy noise, distortion degrades gracefully with `n`; under *shared-model bias*, distortion does **not** vanish as `n → ∞`. That's a clean, quotable impossibility-flavored result.
3. A cheap mitigation: proxy diversification (assign voters to different models / prompts) or a bias-correcting aggregation rule, with a bound on how much diversity is needed.

**Experiments (cheap).** Standard preference datasets (PrefLib) + synthetic spatial-preference electorates. Give an LLM a short voter profile, get a ranking, measure realized distortion vs. the true utility ballot. ~5–20k short completions on a small/cheap model; a few dollars, or fully local with an 8B model. Sweep 2–4 models to *empirically show* the shared-bias effect.

**Baselines.** Truthful ordinal ballots (distortion floor), uniform-random rankings (ceiling), single-model proxy, diversified-proxy ensemble.

**Compute:** trivial. Theory is the paper; experiments are one afternoon of API calls.

**Check first:** Anshelevich et al. on metric distortion; liquid-democracy delegation literature (Kahng/Mackenzie/Procaccia); recent "LLMs as voters / preference elicitation" papers.

**Risk:** reviewers asking "is the noise model realistic?" — kill this by *fitting* the noise model to your measured LLM data rather than assuming it, and reporting the fit.

---

## Idea 2 — Does the Multi-Agent Scaffold Actually Help? A Compute-Matched Ablation Protocol

**Track:** GAAI (primary) · EMAS (secondary)

**Pitch.** Multi-agent LLM systems (debate, role-play teams, planner/critic/executor pipelines) are reported to beat single agents — but almost always against a single agent given *far fewer tokens*. Contribution: an evaluation protocol that holds **total token budget and wall-clock constant** and decomposes any gain into three sources: (i) extra compute, (ii) diversity of samples, (iii) genuine *structure* (role specialization + inter-agent information flow). Then apply it to the popular scaffolds and report which gains survive.

**Why it's a gap.** This is exactly the "Benchmarks, evaluation, and metrics for generative and agentic AI systems" bullet, and it is the methodological critique the subfield needs. A rigorous negative-or-nuanced result is very publishable at AAMAS, which historically rewards careful analysis over leaderboard deltas.

**Contribution shape.**
1. **Budget-matched comparison** definition: single agent with `k×` tokens, self-consistency with `k` samples, and the `k`-agent scaffold all at equal budget.
2. **Structure ablations** that isolate the MAS claim: shuffle role prompts; sever specific message edges; replace a peer's message with a same-length message from an unrelated run (a *placebo message*) — if performance holds, the information flow was decorative.
3. A **structure-gain metric**: performance above the best budget-matched non-structured control, with confidence intervals over seeds and tasks.
4. Findings + a decision rule for practitioners: what task properties predict a real structure gain (verifiability of subtasks, decomposability, asymmetric information).

**Experiments (cheap).** 3–4 scaffolds × 3–4 task suites × 2 model sizes, small open-weight models (7–14B) served locally + one cheap hosted model for external validity. Keep suites small (100–200 instances) and spend the savings on **seeds**, since the whole paper's credibility is variance estimation.

**Compute:** single consumer GPU (or modest API spend). This is the cheapest way into GAAI with a real contribution.

**Check first:** critiques of LLM debate/self-consistency; "agents don't beat a strong single baseline" papers; recent AAMAS/NeurIPS benchmark-methodology work.

**Risk:** reads as "just an eval paper." Fix: lead with the placebo-message ablation as a *new instrument*, not just a study, and give the decision rule as a positive deliverable.

---

## Idea 3 — How Many Episodes to Recognize a Teammate? Sample Complexity of Convention Identification in Ad Hoc Teamwork

**Track:** LEARN (primary) · SOPS (secondary)

**Pitch.** Ad hoc teamwork agents must identify which partner type / convention they face before they can coordinate. Existing work reports empirical adaptation curves. This paper asks the *identification* question directly: given a known library of `K` partner policies, what is the minimum number of interaction steps to identify the partner to confidence `1−δ`, and how much does *active* behavior (deliberately steering to states where partner types disagree) reduce it?

**Why it's a gap.** It reframes partner modeling as a **best-arm-identification / active hypothesis-testing** problem with a MAS-specific twist: the "arms" are states you must *plan to reach*, and reaching a discriminative state itself costs coordination reward. That exploration-vs-coordination tension is the novel object, and it yields a clean regret/complexity tradeoff.

**Contribution shape.**
1. Formalization: partner identification as active hypothesis testing where the experiment design is a policy, not a free choice.
2. A **discriminative-state value** quantity (KL between partner types' action distributions at a state, discounted by reachability cost) and an algorithm that plans toward high-value states.
3. Lower bound on identification steps as a function of the library's pairwise divergences; upper bound for the algorithm.
4. Empirics on small benchmarks: repeated matrix games, level-based foraging, small Overcooked-style layouts, with handcrafted + lightly-trained partner libraries.

**Experiments (cheap).** Partner libraries are handcrafted or trained once with tabular/tiny-net methods; the paper's runs are *inference-time* only. Everything is CPU-feasible; hundreds of seeds are affordable, which makes the plots convincing.

**Baselines.** Bayesian type inference on the passive/greedy-coordination trajectory; ε-greedy probing; PLASTIC-style methods.

**Compute:** laptop CPU, hours not days.

**Check first:** PLASTIC-Policy/Model, AATEAM, ODITS; best-arm identification and active hypothesis testing literature; Bayes-adaptive MDP work on type identification.

**Risk:** the lower bound may be a straightforward reduction to known active-testing bounds. That's fine — the *reachability-weighted* version is the contribution; make sure the bound has the reachability term in it or the novelty is thin.

---

## Idea 4 — Enforcement Budgets and Principled Disobedience: When Does a Normative System Need to Be Contestable?

**Track:** COINE (primary) · SIM (secondary)

**Pitch.** Normative MAS usually assume enforcement is available and disobedience is a failure. In reality enforcement capacity is a scarce budget, and *some* disobedience is welfare-improving when norms are misspecified for a local context. Study the joint design space: (enforcement budget `β`, sanction severity `s`, agent right-to-contest) → (compliance, collective welfare, robustness to norm misspecification). Target result: a **phase diagram** showing a regime where adding a contestation channel strictly dominates raising the enforcement budget.

**Why it's a gap.** "Rebellion and disobedience in AI" is an explicit COINE topic and is under-formalized. Framing disobedience as *information* — the disobeying agent reveals that the norm is locally miscalibrated — turns it from a safety liability into an institutional design primitive. That reframe is the paper.

**Contribution shape.**
1. A model with a norm-governed environment, a misspecification parameter (fraction of states where norm compliance is welfare-negative), agents with private local observations, a monitor with capacity `β`, and an optional contest/appeal channel with a filing cost.
2. Analysis of the regimes: pure enforcement, pure trust, mixed; identify the threshold misspecification above which contestability beats enforcement for *any* budget.
3. An institutional mechanism: cost-of-appeal calibrated so that only agents with genuine private evidence contest (a screening argument) — this is where a small game-theoretic result lives.
4. Sensitivity analysis: adversarial agents abusing the appeal channel; what fraction breaks it.

**Experiments (cheap).** Agent-based simulation — resource-harvesting commons, traffic/intersection norms, or a warehouse task-allocation domain. Pure ABM, thousands of runs on a laptop. Optional flourish: a small LLM-agent variant where norms are natural language and misspecification is semantic, to connect to the LLM-governance topic (a few thousand cheap calls).

**Baselines.** Fixed-norm + full enforcement; no norms; norm revision by central designer with delay; existing sanctioning schemes from norm-emergence literature.

**Compute:** essentially free. Very high figures-per-CPU-hour, which is great for a deadline.

**Check first:** norm emergence and sanctioning (Savarimuthu, Villatoro, Sen); institutional/Ostrom-inspired MAS work; "rebel agents"/Coman & Aha; recent LLM-agent norm-compliance papers.

**Risk:** ABM papers get dinged for arbitrary parameters. Preempt with a stated invariance claim: show the *phase boundary* is qualitatively stable across two structurally different domains, and report the parameter sweep, not one setting.

---

## Idea 5 — Differential Legibility: Plans That Are Transparent to Teammates and Ambiguous to Observers

**Track:** SOPS (primary) · HAI / RR (secondary)

**Pitch.** Legible planning makes an agent's goal easy to infer; deceptive/obfuscated planning makes it hard. Real settings need *both at once*, against **different observers with different observation models**: a teammate who sees a rich channel should infer the goal fast, while an adversary on a coarser channel should stay uncertain. Formalize this as a planning problem over a pair (or set) of observer models and characterize when a differentially legible plan exists at bounded cost.

**Why it's a gap.** Legibility and goal obfuscation are each well studied, but almost always against a *single* observer. The multi-observer version is where the interesting structure is: feasibility depends on whether the observers' observation partitions are *distinguishable* — and that gives you a crisp existence condition, which is exactly the kind of result SOPS/RR reviewers like.

**Contribution shape.**
1. Formalization: observers `O_1..O_m` with observation functions and priors; objectives are per-observer target belief trajectories (fast convergence for teammates, bounded belief for adversaries); plan cost budget `δ` above optimal.
2. **Existence theorem**: a differentially legible plan exists iff there is a discriminating action sequence separable under the observers' partitions — plus a hardness result for the general case (likely NP-hard; the reduction is a nice compact contribution).
3. Algorithm: cost-bounded search / compilation to a planning problem with belief-tracking, or a heuristic over the observation-partition quotient graph.
4. Optional strong extension: the adversary *adapts* its observation model — a Stackelberg version, which raises the ceiling of the paper considerably.

**Experiments (cheap).** Classical planning benchmarks (grid navigation, logistics, blocksworld variants) with synthesized observer models; small domains, classical planners, CPU-only. Metrics: teammate belief-convergence time, adversary max belief in the true goal, cost overhead vs. optimal.

**Baselines.** Optimal plan (no legibility term), single-observer legible planning, single-observer obfuscated planning, and the naive alternate-between-the-two heuristic.

**Compute:** CPU-only, minutes per instance.

**Check first:** Dragan's legibility; Keren/Gal/Karpas goal recognition design; Kulkarni/Kambhampati on obfuscation and controlled observability planning; MacNally et al. deceptive path planning.

**Risk:** "controlled observability planning" may already cover part of this. The defensible core is *multiple simultaneous observers with conflicting objectives* and the existence/hardness characterization — make that the title claim, and cite the single-observer line as the special case your framework recovers.

---

## Ranking, if You Can Only Write One

| # | Idea | Novelty risk | Compute | Reviewer appeal | Effort |
|---|------|--------------|---------|-----------------|--------|
| 4 | Enforcement budgets & disobedience | Low | Lowest | High (explicit topic, under-served) | Medium |
| 2 | Compute-matched MAS-scaffold ablation | Medium | Low | High (timely, needed) | Medium |
| 1 | Distortion under LLM proxy voters | Low-Med | Lowest | High (theory + timely) | High (proofs) |
| 5 | Differential legibility | Medium-High | Lowest | Medium-High | High (proofs) |
| 3 | Convention identification complexity | Medium | Low | Medium-High | High |

**Recommendation:** Idea 4 if you want the highest probability of a finished, defensible paper on a deadline — it is nearly compute-free, the topic is explicitly solicited, and the phase-diagram result is visually convincing. Idea 2 if you want the most citations, since a careful budget-matched critique gets used by everyone building agent scaffolds. Ideas 1 and 5 are the strongest *papers* if you are comfortable carrying a real proof, and they age better than the LLM-flavored ones.

**Pairing note:** 1 and 4 share a machinery base (institutions + preference/norm misspecification) and 2 and 4 share the LLM-agent simulation harness — pick two from the same pair if you intend to submit more than one.

## Runners-Up (kept short)

- **Runtime verification of agentic workflows (RR/EMAS).** Synthesize monitors from LTL specs over an agent's tool-call trace; contribution is the trace abstraction that makes NL-emitting agents monitorable, plus a study of which failures are catchable online vs. only post hoc. Cheap; risk is that it reads as engineering unless the abstraction has a formal guarantee.
- **Emergent-communication protocols under a bandwidth *budget* (LEARN).** Tiny referential games are the cheapest MAS experiments that exist, but the area is crowded — needs a genuinely new axis (e.g., cost-of-speaking as a mechanism-design lever) to clear the bar.
- **Trust calibration in human-agent delegation (HAI).** Low compute but high *human-study* cost and IRB latency; only viable if you already have participant access.

## Practical Notes

- Verify the AAMAS deadline and page limit on the official site before planning — the cycle typically has an abstract deadline about a week before the full-paper deadline, and full papers are followed by a rebuttal phase you should budget time for.
- For every idea above, the abstract should name the MAS object explicitly (norms, mechanisms, teammates, observers). Papers that read as "an LLM/ML paper with agents mentioned" are the most common desk-reject pattern in GAAI and LEARN.
- Budget roughly: 2 weeks formalization, 2 weeks implementation, 2 weeks experiments + seeds, 2 weeks writing. The low-compute choice is what makes the last four weeks survivable.
