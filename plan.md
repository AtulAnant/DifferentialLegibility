# Research Plan — *When Is Differential Legibility Possible?*
### A Blackwell Characterization of Legible-to-Friends, Opaque-to-Adversaries Planning

*Plan date: 2026-08-10. Target: AAMAS 2027, SOPS primary / RR secondary. Companion docs: [ideas.md](ideas.md), [diff_legib.md](diff_legib.md).*

---

## 1. Verdict on the gap

**The gap is real, and it is now sharper than it was in the survey.** I extracted and read the four PDFs that failed to parse during the survey. Three findings changed the plan materially, one of them decisively in our favor.

### 1.1 The decisive find — MO-COPP's Footnote 1

Kulkarni, Srivastava & Kambhampati assume the observers have different sensor models, and dispose of the alternative in a footnote:

> "If the actor does not have access to the sensor models of the observers **or both the observers have the same sensor model**, then there is of course no question of balancing obfuscation and legibility." — MO-COPP, footnote 1

They handle only the **equality** case, and treat "different sensor models" as sufficient to be in business. **It is not.** Two channels can be different and still leave the problem impossible — namely whenever the adversary's channel *Blackwell-dominates* the teammate's. Equality is a measure-zero corner of a much larger infeasible region, and the entire boundary of that region is unclaimed. This is exactly the theorem we want, and the fact that the canonical paper waves at it in a footnote is the strongest possible evidence that nobody formalized it.

Also confirmed: MO-COPP stands for **mixed-observer** controlled observability planning problem (the survey said "multi-observer" — corrected).

### 1.2 MO-COPP's model is deterministic and set-based — ours is stochastic

Verified from the extracted text:
- Observation models are **deterministic many-to-one maps** from ⟨action, state⟩ pairs to observation symbols: `∀a,a′,s,s′ : Oᵢ(a,s) = Oᵢ(a′,s′)`. This is a **partition** of the action-state space, not a stochastic channel.
- Beliefs are **sets of states**, updated by set-valued filtering: `Bᵗᵢ = {ŝ | ∃â,s̄ : Γ(s̄,â)=ŝ, s̄ ∈ Bᵗ⁻¹ᵢ, Oᵢ(â,ŝ)=oᵗᵢ}`.
- Guarantees are **cardinality-based**: Proposition 4 gives "X can infer G_A with probability 1/k" from a *k*-sized belief set with equiprobable goals.

So their machinery is partition-refinement over sets. Blackwell's order is the correct generalization to **noisy** channels, and partition refinement falls out as the deterministic special case. This gives us a clean positioning sentence: *MO-COPP's feasibility question is trivial because its channels are deterministic partitions; under realistic noisy sensing the question becomes non-trivial and the answer is Blackwell dominance.*

### 1.3 Correction — the complexity contribution must be repurposed

Miura & Zilberstein (UAI 2021) is stronger than the survey assumed. Extracted verbatim structure:
- **Theorem 1:** finite-horizon value problem for OAMDP_BU is in PSPACE.
- **Theorem 2:** PSPACE-hard, by reduction from QSAT. Hence **PSPACE-complete**.
- **Theorem 3:** value problem for stationary policies in **deterministic** OAMDP_BU is **NP-hard**, by reduction from 3SAT.

The multi-observer problem inherits all of this by setting one observer's weight to zero. **A new hardness theorem here would be worthless.** Repurposed: our complexity contribution becomes a **separation** — *feasibility is easy even though optimization is PSPACE-complete* (§4, T3). That is a positive result, more useful and more surprising than another hardness proof.

### 1.4 Correction — Bernardini et al.'s "robust" means something else

Verified: their robustness is to **the observer learning the agent's strategy** ("the actor is guaranteed to achieve its chosen degree of obfuscation for any goal it might pick, even if these plans become known to the observer") — a Kerckhoffs-style assumption. It is *not* robustness to observer-model misspecification. Their observer model is also extremely restricted: it "can either fully observe the state of the actor after it performs an action or not at all." **Our robust extension (T5) survives**, and Bernardini et al. is the correct citation for the adjacent-but-different notion.

### 1.5 Correction — the AAMAS 2026 learnable-observer paper is not a Stackelberg analysis

The survey reported a Stackelberg framing from a partial extraction. Verified from the text: its theorems are **Theorem 4.1 (Surrogate Consistency)** and **Theorem 4.2 (Anticipation Mechanism)** — about a meta-gradient method against a two-layer LSTM observer fine-tuned online. It is a learning method with anticipation, not an equilibrium characterization, and it is single-observer. Cite it accurately as related work on adaptive observers; it does not touch feasibility.

### 1.6 Blackwell has not been applied to this problem

Checked directly. The nearest hits and why each is not us:
- **arXiv:2605.06028**, *Multi-agent decision making: A Blackwell's informativeness approach* (2026) — applies Blackwell to **aggregating LLM agents' posteriors** (voting/debate are no more informative than pooled private information). No observers, no planning, no legibility. Unrelated.
- **Bergemann & Morris**, *Bayes Correlated Equilibrium and the Comparison of Information Structures in Games* — the multi-player generalization of Blackwell ("individual sufficiency"), about how information shrinks the BCE set. **Closest formal object; must be cited and distinguished.** It is about equilibrium sets in a fixed game, not about a planning agent choosing a policy to separate two observers' posteriors over its own goal.
- An economics thread models institutional **opacity as Blackwell garbling** of a public channel — disclosure-policy choice, not sequential planning.
- The DES/opacity literature uses **partition refinement and "incomparable observations"** but never Blackwell, and never with a simultaneous legibility requirement.

**Conclusion: proceed.** The contribution is the feasibility theory, not another solver.

---

## 2. Verification log

| # | Claim to check | Verdict | Evidence |
|---|---|---|---|
| 1 | MO-COPP states a feasibility/existence condition | **No — footnote only, equality case** | Extracted footnote 1; only Props 1–4, all about solution *quality* (GD bounds), none about existence |
| 2 | MO-COPP uses stochastic channels | **No — deterministic many-to-one maps, set beliefs** | Extracted §2 definitions |
| 3 | Miura & Zilberstein already prove hardness | **Yes — PSPACE-complete + NP-hard** | Thms 1–3, QSAT and 3SAT reductions |
| 4 | Miura & Zilberstein handle multiple observers | **No — single observer** | Framework is one observer's belief; multi-observer never appears |
| 5 | Bernardini's "robust" = observer-model robustness | **No — robust to strategy disclosure** | Abstract + §1 extracted |
| 6 | AAMAS 2026 learnable observer is a Stackelberg equilibrium result | **No — meta-gradient vs. LSTM observer** | Thms 4.1, 4.2 extracted |
| 7 | Blackwell applied to legibility/obfuscation/observer-aware planning | **No** | Direct search; nearest = LLM aggregation, Bergemann–Morris, econ opacity |
| 8 | Anyone gives a feasibility characterization for two-sided observer planning | **No** | Only parameter-dependent conditional feasibility (Wang/Guralnik/Dixon 2026, single observer, tracking envelope vs. privacy) |
| 9 | DUBIOUS handles observer collusion | **No — listed as an explicit limitation** | Verified in survey (clean HTML fetch) |

**Still unverified — do before writing (§8):** (a) Anagha Kulkarni's PhD thesis, which may contain a fuller MO-COPP treatment; (b) the AAMAS 2026 proceedings once fully indexed on OpenReview; (c) whether any DES paper states a Blackwell-style condition under a different name (search Jie Fu's and Lafortune's recent output specifically).

---

## 3. Thesis of the paper

> Every existing method for two-sided observer planning optimizes a weighted sum of a legibility term and an obfuscation term and reports success on the instances where it worked. None can say which instances admit a solution at all. We show the feasibility boundary is exactly Blackwell dominance between the two observers' observation channels; that testing it is polynomial-time even though optimizing the plan is PSPACE-complete; that the achievable separation is governed by a reachability-weighted separation capacity; and that against a colluding adversary coalition there is a computable critical coalition size beyond which the problem becomes infeasible regardless of budget. The practical consequence is a cheap screening test that tells you not to run the expensive solver.

**One-line hook for the intro:** *every signal you send your friend is a signal you send your enemy — unless the asymmetry is structural, and we characterize exactly which asymmetries are structural enough.*

---

## 4. Formal setup

Fix a planning domain with states `S`, actions `A`, transition `Γ`, initial state `I`, and a candidate goal set `G` with prior `p` over `G`. The agent commits to a policy/plan `π`; the true goal is `g*`.

**Observation channels.** Each observer `i ∈ {T, X}` (Teammate, adversary X) has a stochastic channel `Cᵢ : (A × S) → Δ(Ωᵢ)`. Deterministic many-to-one maps (MO-COPP's model) are the degenerate case. Over a horizon, `π` and `g` induce a trajectory distribution, and hence an **experiment** `Eᵢ(π) : G → Δ(Ωᵢᵀ)`, `g ↦ P(oᵢ,₁:ᵀ | π, g)`.

**Blackwell order.** `E ⪰_B E′` iff `E′ = γ ∘ E` for some stochastic garbling `γ`. Equivalently, `E` yields weakly higher value in every statistical decision problem.

**Belief-informativeness functional.** `Φ : Δ(G)-valued experiments → ℝ`, required **Blackwell-monotone** (mutual information `I(g; oᵢ)`, expected max posterior, any Bayes risk, negative entropy of the posterior). Legibility to `T` is high `Φ(E_T(π))`; obfuscation from `X` is low `Φ(E_X(π))`.

**Differential legibility.** `DL(π) := Φ(E_T(π)) − Φ(E_X(π))`. A **δ-budgeted differentially legible plan** achieves `DL(π) ≥ ε` with `cost(π) ≤ (1+δ)·c*`.

**Time-indexed variant** (for wcd-style early-recognition claims): apply `Φ` to the length-`t` prefix experiment `Eᵢᵗ(π)` for each `t`.

---

## 5. Theorem program

Ordered by dependency. Each entry carries a fallback so no single failure sinks the paper.

### Lemma 0 — Lifting (per-step ⇒ trajectory-level)
> If `C_T = γ ∘ C_X` pointwise for a fixed garbling `γ`, then `E_X(π) ⪰_B E_T(π)` for **every** policy `π` and every horizon.

*Proof strategy:* `g → τ → o_X → o_T` is a Markov chain for each `π`; apply the garbling composition per time step and induct over the horizon. **Difficulty: low.** This is the technical workhorse — the point is that dominance holds *uniformly over policies*, so the agent cannot escape it by planning cleverly.
*Risk:* per-step garbling must be policy-independent; if `γ` may depend on state, the induction needs care. *Fallback:* state it for stationary channels and note the extension.

### Theorem 1 — Impossibility
> If `E_X(π) ⪰_B E_T(π)` for all `π` (in particular under the hypothesis of Lemma 0), then `DL(π) ≤ 0` for every policy `π`, every prior `p`, every cost budget `δ`, and every Blackwell-monotone `Φ`.

*Proof strategy:* immediate from Blackwell monotonicity of `Φ`. **Difficulty: low once set up.**
*Honest scope limit — state this explicitly in the paper:* Blackwell monotonicity is a **prior-expected** property. Metrics used in the legibility literature are often **pointwise in the realized true goal** (e.g. "posterior mass on `g*` at time `t`"), and such metrics are *not* Blackwell-monotone. So dominance does not forbid a plan that looks differentially legible for a particular realized goal while failing in expectation.
*This limitation is an opportunity, not a hole:* it yields **Corollary 1.1** — under channel dominance, any apparent differential legibility is realization-specific and vanishes in expectation over goals. That is a directly testable claim (see E2) and it explains why weighted-sum solvers report success on dominated instances: they are optimizing a non-monotone surrogate.

### Theorem 2 — The three doors, and achievability
> `DL(π) > 0` is possible only via (i) **Blackwell-incomparable channels**, (ii) **prior asymmetry** `B⁰_T ≠ B⁰_X`, or (iii) **bounded rationality / computational asymmetry** in the adversary's inference. These are exhaustive.

Plus the quantitative half:

> **(2a) Separation capacity.** For incomparable channels, `sup_π DL(π) ≤ SC(C_T, C_X)`, a channel-pair functional given by a max over reachable action-state occupancy measures of the divergence gap the two channels can induce.
>
> **(2b) Reachability gap — the converse fails.** Incomparability is **necessary but not sufficient** at a bounded cost budget: there exist instances where discriminating observations exist but are only reachable at cost `> (1+δ)c*`. Construct an explicit counterexample family.
>
> **(2c) Prior asymmetry is transient.** Differential legibility arising from door (ii) alone is bounded by the initial KL gap and decays as observations accumulate — both posteriors are eventually swamped by data. Give the decay rate.

*Difficulty:* 2a medium (define `SC` so the bound is tight enough to be meaningful and computable), 2b low (construction), 2c medium (a merging-of-opinions argument).
**2c is the sleeper result** — it says the "prior knowledge" half of Kulkarni et al.'s informal condition buys only a finite, eroding budget, which no one has noted and which is easy to demonstrate empirically.
*Fallback:* if a tight `SC` proves elusive, ship 2b and 2c plus a computable *upper* bound and label the tight characterization as open.

### Theorem 3 — Complexity separation *(the headline complexity result)*
> **Feasibility is easy; optimization is hard.** Deciding whether `E_X ⪰_B E_T` (hence whether the instance is structurally infeasible) is decidable in **polynomial time** by a linear program testing for the existence of a garbling matrix. Deciding whether a δ-budgeted differentially legible plan exists is **PSPACE-complete**, and **NP-hard** for stationary policies in deterministic domains (both inherited from Miura & Zilberstein by weight-zeroing one observer).

*Proof strategy:* existence of `γ ≥ 0` with `C_T = γ C_X` and column sums 1 is a feasibility LP in `|Ω_T|·|Ω_X|` variables. Hardness by explicit reduction from OAMDP_BU. **Difficulty: low-medium.**
*Why it matters:* this is the practically useful theorem. A screening test costing one LP saves an IP solve that would have been hopeless. **E1 is designed to quantify exactly that saving.**
*Risk:* the LP tests the *channel-level* condition, which is sufficient for infeasibility but not necessary at the trajectory level (an instance can be channel-incomparable yet trajectory-dominated for all reachable policies). Be scrupulous about this asymmetry — state it as a one-sided test and measure its false-negative rate empirically in E1.

### Theorem 4 — Coalition monotonicity and critical coalition size
> For adversaries `X₁…X_m` who pool observations, the joined channel `C_{∪S}` is Blackwell-monotone increasing in `S`. Hence `sup_π DL` is non-increasing in coalition size, and there is a **critical coalition size** `k* = min{|S| : C_{∪S} ⪰_B C_T}` beyond which the instance is infeasible at any cost. `k*` is computable by `O(2^m)` LPs, or greedily with a submodularity argument if one holds.

*Corollary 4.1 (the eavesdropper).* If the adversary can observe everything the teammate observes, then `C_{∪S} ⪰_B C_T` by construction and Theorem 1 fires. **Explicit communication to a teammate in the presence of an eavesdropper is never differentially legible** — this generalizes Miura & Zilberstein's implicit/explicit communication model to an adversarial channel and is the sharpest single sentence in the paper.
*Difficulty: medium.* Monotonicity is easy; submodularity of `Φ` in the coalition is the risky part. *Fallback:* report `k*` by exhaustive LP for small `m` and leave submodularity open.

### Theorem 5 — Robust differential legibility *(extension; cut first if space-constrained)*
> With observer inference models drawn from ambiguity sets `Θ_T, Θ_X`, solve
> `max_π min_{θ_T ∈ Θ_T} Φ(E_T(π; θ_T))` s.t. `max_{θ_X ∈ Θ_X} Φ(E_X(π; θ_X)) ≤ β`, `cost(π) ≤ (1+δ)c*`.
> The feasibility boundary becomes a **robust Blackwell condition**: infeasible if *some* `θ_X ∈ Θ_X` dominates *every* `θ_T ∈ Θ_T`.

*Motivation:* the HRI 2026 null result (N=160) that obfuscatory planning is no better than optimal planning at confusing real humans, plus the IRL-misspecification literature. **State the asymmetry explicitly:** teammate misspecification degrades coordination gracefully; adversary misspecification loses the secret outright. The two sides warrant different robustness treatments, which no existing formulation does.
*Deliverable:* the **price of robustness** — the frontier gap between point-model and set-model planning.
*Difficulty: medium-high.* Cut to a discussion section if the theory program runs long.

---

## 6. Experiment program

All CPU, tabular/classical planning, laptop-scale. No GPU. Experiments are **confirmatory** — the theory is the contribution — but E1 and E2 carry real weight and must be strong.

### E1 — The screening test pays for itself *(headline experiment)*
**Purpose:** show the P-time LP test detects infeasible instances that existing solvers waste effort on.
**Design:** generate instances across three channel regimes — (a) adversary-dominant, (b) incomparable, (c) teammate-dominant. Run the LP screen, then run an MO-COPP-style IP (Gurobi) and a DUBIOUS-style weighted-sum optimizer to convergence on all of them.
**Metrics:** LP screen wall-clock vs. solver wall-clock; fraction of regime-(a) instances where solvers return a plan with `DL ≤ 0` while reporting a "good" scalarized objective; **false-negative rate of the one-sided test** (instances passing the channel-level screen but trajectory-infeasible) — report this honestly, it is the test's main weakness.
**Falsifier:** if solvers already fail fast and cheaply on dominated instances, the practical claim evaporates. *Mitigation:* the theoretical claim stands regardless; reframe the contribution as diagnostic rather than compute-saving.

### E2 — Corollary 1.1: apparent success is realization-specific
**Purpose:** demonstrate that on dominated channels, per-realization legibility gaps exist but vanish in expectation over goals.
**Design:** on regime-(a) instances, measure `DL` both pointwise (posterior on the realized `g*`) and prior-expected, over many sampled true goals.
**Predicted result:** pointwise `DL` is positive on a substantial fraction of realizations; expected `DL ≤ 0` always. This is the experiment that explains *why the literature's methods appear to work* — potentially the most quotable finding in the paper.

### E3 — The frontier and separation capacity
**Purpose:** validate Theorem 2a's bound.
**Design:** sweep channel-incomparability (a first-class experimental knob: parameterize sensor footprints/noise so incomparability varies continuously) and plot achieved `sup_π DL` against the computed `SC` bound. Sweep the cost budget `δ` to expose the reachability gap of 2b.
**Metrics:** bound tightness (achieved/bound ratio); frontier shape in (legibility, obfuscation, cost).

### E4 — Coalition collapse
**Purpose:** Theorem 4's critical coalition size.
**Design:** `m ∈ {1..6}` adversaries with partial channels; compute `k*` by LP; verify empirically that achieved `DL` collapses at `k*`. Include the eavesdropper case (Corollary 4.1) as a degenerate point.
**Deliverable:** a phase-diagram figure — cheap to compute, highly legible to reviewers.

### E5 — Prior asymmetry erodes
**Purpose:** Theorem 2c.
**Design:** identical channels, differing initial beliefs; plot `DL` against horizon.
**Predicted result:** monotone decay to zero at the predicted rate. Direct rebuttal to any "just give the teammate a better prior" objection.

### E6 — Price of robustness *(only if T5 survives)*
**Design:** ambiguity sets over observer rationality (Boltzmann temperature, discount factor — the two parameters the IRL-misspecification literature identifies as fatal); compare point-model vs. robust frontiers.

**Domains (all three, for the invariance claim):** grid navigation with configurable sensor footprints; a logistics/warehouse domain using MO-COPP's action-emitted observation model (enables direct baseline comparison); a small MAPF-flavored domain to connect with the AAMAS 2026 MAPF-privacy work.

**Baselines:** MO-COPP IP; MO-COPP heuristic search; DUBIOUS-style weighted-sum optimizer; single-observer legible planning; single-observer obfuscated planning; cost-optimal planning.

**Statistical hygiene:** hundreds of seeds (affordable at this scale — spend the saved compute here); report CIs on every plotted quantity; pre-register the regime definitions so regime assignment cannot be tuned post hoc.

---

## 7. Kill criteria

Check these **before** investing in the full theory program. Any one firing means stop or substantially re-scope.

1. **Lemma 0 fails to hold uniformly over policies.** If the agent can escape dominance by policy choice, Theorem 1 collapses and the paper has no spine. *Check first — it is a half-day of work on paper.*
2. **No natural legibility metric is Blackwell-monotone.** If every metric the community actually uses is pointwise, Theorem 1 becomes a statement about a metric nobody cares about. *Mitigation:* Corollary 1.1 reframes this as the finding rather than the flaw — but verify early that at least mutual information and expected-max-posterior are defensible as legibility measures with citations.
3. **Kulkarni's thesis already contains the feasibility characterization.** *Check within the first week.*
4. **The channel-level LP test has a high false-negative rate** (most instances are channel-incomparable but trajectory-dominated). Then the screening test is useless in practice and only E2/E4 survive. *Pilot E1 on 50 instances before committing.*
5. **Separation capacity `SC` is unboundedly loose.** Then Theorem 2a is vacuous; ship 2b/2c and downgrade.

---

## 8. Remaining verification checklist

- [ ] Read Anagha Kulkarni's PhD thesis (entry point: her page) for a fuller MO-COPP treatment — **highest-priority residual risk**
- [ ] Miura & Zilberstein UAI 2021 in full: confirm the exact OAMDP_BU definition so the weight-zeroing reduction in T3 is airtight
- [ ] AAMAS 2026 proceedings / OpenReview once fully indexed — check for any multi-observer feasibility work
- [ ] Search Jie Fu's and Lafortune's groups for a Blackwell-style condition under another name (e.g. "observation refinement", "sufficiency")
- [ ] Bergemann & Morris "individual sufficiency" in full — write the paragraph distinguishing it before drafting the intro
- [ ] Confirm at least two Blackwell-monotone functionals have precedent as legibility measures in the planning/HRI literature
- [ ] Check ICAPS 2026 proceedings for late-breaking feasibility work

---

## 9. Work plan

| Phase | Duration | Output | Gate |
|---|---|---|---|
| **0. Verification** | 1 week | §8 checklist cleared; kill criteria 1–3 checked on paper | **Stop-or-go decision** |
| **1. Core theory** | 2 weeks | Lemma 0, Thm 1 + Cor 1.1, Thm 3 | If Lemma 0 fails, stop |
| **2. Quantitative theory** | 2 weeks | Thm 2 (a/b/c), Thm 4 + Cor 4.1 | Pilot E1 in parallel (kill criterion 4) |
| **3. Implementation** | 2 weeks | Domains, instance generator, LP screen, baselines | — |
| **4. Experiments** | 2 weeks | E1–E5 with seeds and CIs | — |
| **5. Robust extension** | 1 week | Thm 5 + E6 | **Cut this first if behind** |
| **6. Writing** | 2 weeks | Full draft + appendix proofs | — |

Total ≈ 10–12 weeks with a cuttable week. Phases 2 and 3 overlap.

## 10. Paper skeleton

1. **Intro** — the eavesdropper hook; the footnote-1 observation; the three contributions
2. **Related work** — legibility / obfuscation / observer-aware planning / opacity (make the DES bridge explicit; this is a differentiator reviewers will notice)
3. **Setup** — channels, experiments, `Φ`, `DL`; deterministic partitions as the special case
4. **Feasibility** — Lemma 0, Thm 1, Cor 1.1, the three doors
5. **How much is achievable** — Thm 2 a/b/c
6. **Complexity separation** — Thm 3
7. **Colluding observers** — Thm 4, Cor 4.1
8. **Experiments** — E1 (screening), E2 (realization-specific), E3 (frontier), E4 (collapse), E5 (erosion)
9. **Robustness** — Thm 5 / discussion, HRI 2026 engagement
10. **Conclusion**

## 11. Reviewer objections, pre-loaded

| Objection | Response |
|---|---|
| "Blackwell is from 1953 — this is an application." | Agreed for Thm 1; frame it as setup. The contributions are the uniform-over-policies lifting (Lemma 0), the P-vs-PSPACE separation (T3), the reachability gap (T2b), prior erosion (T2c), and coalition collapse (T4). Never oversell Thm 1. |
| "Kulkarni et al. already said different sensors are needed." | They said it in a footnote, for the **equality** case only, under **deterministic partition** channels. Different-but-dominated is a large infeasible region their framework accepts. Quote the footnote in the intro. |
| "Hardness is already known." | Yes — we cite Miura & Zilberstein and **inherit** it deliberately. Our complexity contribution is the separation, not new hardness. Say this explicitly in §6 to avoid appearing ignorant of it. |
| "HRI 2026 shows this whole line doesn't work on humans." | Engage head-on. Two **distinct** failure modes: structural infeasibility (Thm 1) and model misspecification (Thm 5). Do **not** claim the theory explains the human-study result — different mechanisms, and conflating them invites the reviewer to catch us overreaching. |
| "Just an existence result — where's the algorithm?" | The LP screen *is* the algorithm, and E1 quantifies what it saves. Plus the frontier computation in E3. |
| "Only toy domains." | Standard for a theory paper in this area; MO-COPP itself used 8×8 gridworld, 5×5 box-pushing, and 5-block blocksworld, and their IP did not scale to the IPC domains. Match their domains for comparability and say so. |

## 12. Positioning sentence for the abstract

> Existing methods for planning that is legible to cooperative observers and opaque to adversarial ones assume a solution exists and search for it. We show the feasibility boundary is exactly Blackwell dominance between the observers' observation channels: differential legibility is impossible whenever the adversary's channel garbles to the teammate's, achievable only through channel incomparability, prior asymmetry, or bounded adversary rationality — and prior asymmetry alone buys only a budget that erodes with the horizon. Testing feasibility is polynomial-time although computing an optimal plan is PSPACE-complete, giving a cheap screening test; and against colluding adversaries there is a computable critical coalition size beyond which no budget suffices.
