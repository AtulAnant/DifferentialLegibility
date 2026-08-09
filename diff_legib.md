# Differential Legibility — Literature Survey and Revised Positioning

*Survey date: 2026-08-09. Target venue: AAMAS 2027 (SOPS primary, RR secondary).*

---

## 0. Bottom line up front

**The idea as originally stated in `ideas.md` is not novel.** Two papers already do "legible to friends, obfuscated to adversaries, simultaneously":

1. **Kulkarni, Srivastava & Kambhampati (2019/2020)** — *Signaling Friends and Head-Faking Enemies Simultaneously: Balancing Goal Obfuscation and Goal Legibility* ([arXiv:1905.10672](https://arxiv.org/abs/1905.10672)). Task-planning formulation (MO-COPP, the multi-observer extension of their Controlled Observability Planning Problem). Optimal IP-based solution plus a satisficing heuristic forward search. Their abstract already states the key structural insight: the problem "is solvable when cooperative entities and adversarial entities use different types of sensors and/or prior knowledge."
2. **Yammanuru, Lusardi, Amato & Driggs-Campbell (2026)** — *From Legible to Inscrutable Trajectories: (Il)legible Motion Planning Accounting for Multiple Observers* ([arXiv:2602.09227](https://arxiv.org/abs/2602.09227)). Motion-planning formulation with multiple *simultaneous* observers, each with a motive in [-1,1] and a geometric visibility region; STOMP-based solver ("DUBIOUS") with decoy and ambiguity strategies.

So "multiple observers with conflicting objectives" is taken, in both the task-planning and motion-planning halves of the field.

**What survives, and is worth writing.** Neither paper — nor anything else I found — answers the *feasibility* question:

> Given two observation channels, when is differential legibility **possible at all**, and what is the achievable frontier?

Both existing works assume a solution exists and go looking for it with an optimizer. Kulkarni et al. noticed the sufficient condition informally ("different sensors and/or prior knowledge") and never formalized it. Nobody has the **necessity** direction, which I believe is a clean impossibility theorem via **Blackwell's informativeness ordering**: if the adversary's observation channel Blackwell-dominates the teammate's, no policy at any cost achieves differential legibility. Details in §6. That reframes the contribution from "another solver" (crowded, incremental) to "the characterization that says when solvers can work" (open, theoretical, cheap to evaluate).

A second live gap, explicitly flagged as a limitation by the 2026 paper: **observers who pool observations**. The formal-methods community solved the analogous problem for opacity (joint vs. decentralized opacity, colluded opponents) but never with a simultaneous *legibility* requirement. See §5 and §6.

A third gap, and a genuine threat to the whole line: a **human study (HRI 2026) found obfuscatory planning strategies no better than plain optimal planning** at confusing real human observers. Any new paper here should engage with that rather than ignore it. See §7.

---

## 1. Terminology map

The field's vocabulary is a mess; [Chakraborti, Kulkarni, Sreedharan, Smith & Kambhampati, ICAPS 2019](https://arxiv.org/abs/1811.09722) is the canonical disambiguation and should be cited early in any paper here. Their taxonomy is built on the gap between the agent's model and the observer's model of the agent:

| Concept | Roughly | Observer's role |
|---|---|---|
| **Predictability** | Behavior matches expectation *given* the goal is known | Passive, goal known |
| **Explicability** | Behavior matches the observer's model of what a rational agent would do | Passive, judges rationality |
| **Legibility** | Behavior makes the *goal* easy to infer early | Active inferrer, goal unknown |
| **Transparency** | Behavior reveals internal state/model, not just goal | Active inferrer |
| **Privacy / obfuscation** | Behavior *prevents* inference of the goal | Adversarial inferrer |
| **Security** | Behavior prevents inference and resists an adaptive adversary | Strategic adversary |
| **Opacity** (control theory) | A secret trajectory is observation-equivalent to a non-secret one | Passive intruder with an observation map |
| **Deception** | Behavior induces a *false* belief (simulation), vs. merely hiding (dissimulation) | Adversarial inferrer |

Note the terminological split: the planning/HRI community says *legibility/obfuscation*; the control and formal-methods community says *transparency/opacity*. They study nearly the same object with disjoint citation graphs. **This is exploitable** — the opacity side has the theory (decidability, complexity, coalition structure) and the planning side has the multi-observer motivation. Bridging them is a defensible contribution in itself.

---

## 2. Thread A — Foundations of legibility

- **[Dragan, Lee & Srinivasa, HRI 2013](https://dl.acm.org/doi/10.5555/2447556.2447672)** — *Legibility and Predictability of Robot Motion*. The origin. Formalizes legibility as trajectory optimization maximizing the observer's probability of correctly inferring the goal, using an inverse-planning observer model. Establishes that legibility and predictability are **distinct and sometimes conflicting** objectives — exaggeration emerges naturally.
- **[Dragan & Srinivasa, RSS 2013](https://www.roboticsproceedings.org/rss09/p24.pdf)** — *Generating Legible Motion*. The trajectory optimizer.
- **[Faria, Melo & Paiva, AIJ 2024](https://www.sciencedirect.com/science/article/abs/pii/S0004370224000432)** — *"Guess what I'm doing": Extending legibility to sequential decision tasks*. **PoL-MDP** — legibility under uncertainty, tractable, and they show legible policies are better IRL demonstrations than optimal ones. This is the current best "legibility in MDPs" reference.
- **[SLOT-V (arXiv:2210.01412)](https://arxiv.org/pdf/2210.01412)** — supervised *learning* of observer models for legible manipulation. Relevant because it concedes the observer model is not known a priori — which is exactly the soft underbelly discussed in §7.
- **[Active Legibility in MARL (arXiv:2410.20954)](https://arxiv.org/pdf/2410.20954), AIJ 2025** — MAAL, legibility as reward shaping in MARL using KL divergence of the observer's belief. The multi-agent-learning wing of the same idea.

**Takeaway:** legibility is mature, formalized in deterministic, stochastic, and learning settings. Do not attempt a "better legibility objective" paper.

---

## 3. Thread B — Observer-aware planning as the unifying formalism

This is the line to build on formally; it is the closest thing to a standard model.

- **[Miura & Zilberstein, UAI 2021](https://proceedings.mlr.press/v161/miura21a/miura21a.pdf)** — *A Unifying Framework for Observer-Aware Planning and its Complexity*. **OAMDPs**: the agent's reward depends on the observer's belief, which is a function of the observed history. Unifies legibility, explicability, predictability, and (per secondary sources) goal obfuscation as instances. Contains the complexity results for the single-observer case. **Read this in full before writing — it is the single most important reference for a theory paper here, and my automated fetch of the PDF failed (see §10).**
- **Miura, Cohen & Zilberstein (2021)** — *Maximizing Legibility in Stochastic Environments*.
- **[Miura & Zilberstein, AAMAS 2024](https://www.ifaamas.org/Proceedings/aamas2024/pdfs/p1409.pdf)** — *Observer-Aware Planning with Implicit and Explicit Communication*. Adds explicit messages alongside intent-revealing actions. **Directly relevant to the coalition gap:** an explicit message to a teammate is exactly the kind of signal an eavesdropping adversary would intercept.
- **[Miura & Zilberstein, UAI 2024](https://dl.acm.org/doi/10.5555/3702676.3702799)** — *Approximation Algorithms for Observer-Aware MDPs*.
- **[Lepers, Thomas & Buffet (arXiv:2502.10568)](https://arxiv.org/abs/2502.10568), AAMAS 2025 extended abstract** — **PO-OAMDPs**, observer-aware planning under partial observability, with HSVI-based solution and complexity results paralleling OAMDPs.

**Takeaway:** OAMDP is the right formal substrate. A multi-observer OAMDP (call it **MO-OAMDP**) is the natural object, and to my knowledge the complexity of the *multi-observer* case is not characterized.

---

## 4. Thread C — The concealment side

- **[Masters & Sardina, IJCAI 2017](https://www.ijcai.org/proceedings/2017/0610.pdf)** — *Deceptive Path-Planning*. Foundational. Introduces the **last deceptive point (LDP)** and the simulation/dissimulation distinction (showing the false vs. hiding the true). Also proves the path-planning goal-recognition result that the posterior depends only on source and current location, not the full history — a fact worth reusing.
- **[Kulkarni, Srivastava & Kambhampati, AAAI 2019](https://ojs.aaai.org/index.php/AAAI/article/view/4093)** — *A Unified Framework for Planning in Adversarial and Cooperative Environments*. **COPP** — controlled observability planning. Observers know the model and candidate goals but see only ambiguous observations emitted by actions; the agent orders tasks so observations stay consistent with **at least k goals** (adversarial: *k*-ambiguity) or **at most j goals** (cooperative: *j*-legibility). The k/j formulation is the cleanest existing handle on the two-sided problem.
- **[Price et al., AAMAS 2023](https://www.southampton.ac.uk/~eg/AAMAS2023/pdfs/p95.pdf)** — *Domain-Independent Deceptive Planning*.
- **[Masters & Sardina, AAMAS 2021](https://www.ifaamas.org/Proceedings/aamas2021/pdfs/p871.pdf)** — *Extended Goal Recognition: A Planning-Based Model for Strategic Deception*.
- **[Bernardini et al., KR 2020](https://proceedings.kr.org/2020/13/kr2020-0013-bernardini-et-al.pdf)** — *An Optimization Approach to Robust Goal Obfuscation*. **Check what "robust" means here** — if it already means robustness to observer-model uncertainty, it partially pre-empts §6's robust variant. My fetch did not parse (§10).
- **[Takahashi & Fukunaga, AAMAS 2024](https://www.ifaamas.org/Proceedings/aamas2024/pdfs/p1809.pdf)** — *On the Transit Obfuscation Problem*. Conceals a *transit point* rather than a goal, and — importantly — offers **transit anonymity**, a quantitative guarantee against an adversary with full knowledge of the planning algorithm. A good model for how to state a guarantee that a reviewer will respect.
- **[Repeated Deceptive Path Planning against Learnable Observer (arXiv:2605.07174)](https://arxiv.org/pdf/2605.07174), AAMAS 2026** — Stackelberg formulation, agent as leader, observer learns across repeated episodes. **This closes the "adaptive observer" extension I had listed in `ideas.md`** for the single-observer case.
- **[Online Learning of Deceptive Policies under Intermittent Observation (arXiv:2509.14453)](https://arxiv.org/pdf/2509.14453)** — intermittent observability.
- RL-based variants: [Deceptive Path Planning via RL with GNNs (arXiv:2402.06552)](https://arxiv.org/html/2402.06552v1); *Deceptive Reinforcement Learning for Privacy-Preserving Planning*.

**Takeaway:** the concealment side is saturated for the single-observer case, including the adaptive-observer extension as of AAMAS 2026.

---

## 5. Thread D — The formal-methods twin: opacity

This literature is where the structural questions have actually been answered, and the planning community largely does not cite it.

- **[Synthesis of Insertion Functions to Enforce Decentralized and Joint Opacity (arXiv:1802.05728)](https://arxiv.org/pdf/1802.05728)** — **the key reference for the collusion gap.** Multiple intruders, each with partial observation of the system. Studies **two regimes**: no coordination among intruders (decentralized opacity) and coordination (joint opacity), with different enforcement constructions for each. This is precisely the distinction the planning-side multi-observer papers lack.
- **[Opacity Enforcement by Edit Functions Under Incomparable Observations (arXiv:2410.08471)](https://arxiv.org/pdf/2410.08471)** — "incomparable observations" is the live technical term for the asymmetry my proposed theorem is about. Note they use it for opacity only, with no simultaneous legibility requirement.
- **[Shi, Kulkarni, Rahmani & Fu (arXiv:2304.01286)](https://arxiv.org/abs/2304.01286)** — *Synthesis of Opacity-Enforcing Winning Strategies Against Colluded Opponent*. A two-player game where the observer **colludes with the opponent**. Reduces to a reachability game over observer belief states; proves a trade-off — winning may require sacrificing opacity when no opacity-preserving winning strategy exists. This is an *impossibility-flavored* result of the kind I want, but for opacity alone.
- **[Udupa & Fu (arXiv:2405.05408)](https://arxiv.org/abs/2405.05408)** — *Planning with Probabilistic Opacity and Transparency*. Treats opacity and transparency as dual notions in one framework, reduced to constrained planning on an augmented MDP. **Single observer only** — this is the closest formal-methods analogue to differential legibility, and the fact that it stops at one observer is informative.
- **[Information-Theoretic Opacity-Enforcement in MDPs (arXiv:2405.00157)](https://arxiv.org/pdf/2405.00157)** — entropy-based opacity measures in MDPs; the natural quantitative vocabulary for a frontier result.
- **[Opacity with Orwellian Observers and Intransitive Non-interference (arXiv:1312.6426)](https://arxiv.org/abs/1312.6426)** — connects opacity to information-flow security and non-interference.
- Supervisory-control work notes the intruder and supervisor "may observe different sets of events where neither set need be contained in the other" — i.e., the incomparability condition is standard there.

**Takeaway:** the opacity community has (a) the multi-intruder collusion distinction, (b) decidability/synthesis results, (c) information-theoretic measures. The planning community has the two-sided legibility/obfuscation motivation. **Importing (a)–(c) into the differential-legibility setting is the single most defensible move available.**

---

## 6. Thread E — Adjacent formalisms worth citing

- **Goal recognition design.** [Keren, Gal & Karpas, ICAPS 2014](https://groups.csail.mit.edu/mers/publication_uploads/Publications/2014/keren2014icaps/7814-36999-1-PB.pdf) introduced **worst-case distinctiveness (wcd)** — the longest prefix an agent can take before its goal is revealed — and the design problem of minimizing it. Extensions cover non-optimal agents, partial observability, non-observable actions, stochastic settings; see the [JAIR article](https://www.jair.org/index.php/jair/article/view/11551), [Active GRD (IJCAI 2021)](https://www.ijcai.org/proceedings/2021/0559.pdf), and the [IJCAI 2020 survey](https://dl.acm.org/doi/abs/10.5555/3491440.3492115). **This is the design-side dual of your problem** — GRD modifies the environment to help recognition; differential legibility modifies behavior to help one observer and hinder another. A "differential GRD" (design an environment legible to one class of agents and opaque to another) is a further-out variant.
- **[Keren, Xu, Kwapong, Parkes & Grosz, AAAI 2020](https://ojs.aaai.org/index.php/AAAI/article/view/6545)** — *Information Shaping for Enhanced Goal Recognition of Partially-Informed Agents*. Modifies the **actor's sensor model** to make its behavior more distinguishable, with the counterintuitive finding that more information revelation does not always help recognition. Directly relevant: it is a designer manipulating an observation channel.
- **Epistemic planning.** [Bolander & Andersen](https://arxiv.org/abs/1703.02192); [Bolander, IJCAI 2015 complexity results](https://www.ijcai.org/Proceedings/15/Papers/395.pdf). DEL expresses differential-knowledge goals natively — "*a* knows *p* and *b* does not know that *a* knows *p*" is a standard example. General DEL planning is undecidable with decidable fragments; plan verification is PSPACE-hard. **Cite as the expressive upper bound** and argue your restricted formulation buys tractability. Also [Shvo et al., *Epistemic Plan Recognition*, AAMAS 2020](https://www.ifaamas.org/Proceedings/aamas2020/pdfs/p1251.pdf).
- **Privacy-preserving multi-agent planning.** Brafman's privacy-preserving MAP; Tožička et al. on [the limits of strong privacy preserving MAP](https://cdn.aaai.org/ojs/13828/13828-40-17346-1-2-20201228.pdf), which shows **privacy, completeness and efficiency are hard to achieve simultaneously** — a template for the kind of impossibility result to aim for; [Shani's IJCAI 2018 survey](https://www.ijcai.org/proceedings/2018/0816.pdf). And [Privacy Preserving Multi-Agent Path Finding (arXiv:2605.14119), AAMAS 2026](https://arxiv.org/abs/2605.14119), which separates **planning-level** from **execution-level** privacy — a useful distinction to borrow.
- **Bayesian persuasion / information design.** The economics analogue of "different observers, different information." [Dughmi & Xu on algorithmic persuasion with no externalities](https://www.haifeng-xu.com/files/private_persuasion_ec17.pdf) study **private signaling to multiple receivers** and prove hardness (no PTAS even with binary action spaces, unless P=NP; NP-hardness of constant-factor approximation for public persuasion). **This is the natural place to borrow hardness reductions from** — private-vs-public signaling is structurally the same as private-vs-public observation channels, and it gives GTEP-fluent reviewers a familiar anchor.
- **Model reconciliation with multiple explainees.** [Sreedharan, Chakraborti & Kambhampati, ICAPS 2018](https://rakaposhi.eas.asu.edu/icaps18.pdf) — explanations that must be valid across multiple human models simultaneously; explanations computed per-model independently need not be jointly consistent. Same multi-audience structure, in the explanation rather than behavior channel.

---

## 7. Thread F — The empirical validity problem (read this before committing)

**[Sullivan, Porfirio, Mutlu & Hiatt, HRI 2026 Companion](https://doi.org/10.1145/3776734.3794469)** — *Examining the Effectiveness of Obfuscatory Planning Strategies through Human Observation*. Three obfuscatory task-planning strategies from the literature, evaluated with **N = 160** human observers. Finding: **observers identified the robot's goal at similar rates whether obfuscatory or plain optimal planning was used.** The authors explicitly "call into question the purported benefits of many obfuscatory task planning strategies."

This matters for three reasons:
1. It is a live, citable critique that a reviewer may well raise against a purely theoretical obfuscation paper.
2. It suggests the field's observer models (inverse-planning / Boltzmann-rational) are misspecified relative to real human inference. Supporting evidence: [LESS is More: Rethinking Probabilistic Models of Human Behavior (arXiv:2001.04465)](https://arxiv.org/pdf/2001.04465); [Misspecification in IRL (arXiv:2212.03201)](https://arxiv.org/pdf/2212.03201), which finds the optimality model is *not robust to any* misspecification while Boltzmann-rationality is robust to several classes, but neither survives a misspecified inverse temperature or discount factor.
3. **It is an opportunity.** A theory that treats the observer model as a *set* rather than a point, and gives guarantees uniform over that set, is directly motivated by a fresh negative empirical result. That is a much stronger motivation section than "obfuscation is useful for security."

Note the asymmetry that makes this especially interesting in the differential setting: misspecifying the **teammate** model costs you coordination; misspecifying the **adversary** model costs you the secret. These are not symmetric risks, and a robust formulation should not treat them as such.

---

## 8. Gap analysis

| Question | Status | Where |
|---|---|---|
| Legibility for one cooperative observer | **Closed** | Dragan; Faria et al.; Miura et al. |
| Obfuscation/deception for one adversarial observer | **Closed** | Masters & Sardina; Kulkarni et al.; Bernardini et al. |
| Unified single-observer framework + complexity | **Closed** | Miura & Zilberstein UAI 2021; Lepers et al. PO-OAMDP |
| Both objectives, two observers, task planning | **Closed** | Kulkarni et al. MO-COPP (arXiv:1905.10672) |
| Both objectives, many observers, motion planning | **Closed (2026)** | Yammanuru et al., DUBIOUS |
| Adaptive/learning observer, repeated play | **Closed (2026)** | Repeated DPP against Learnable Observer |
| **Feasibility: when does a differentially legible plan exist?** | **OPEN** | — Kulkarni et al. state the sufficient condition informally, never formalize |
| **Complexity of the multi-observer differential problem** | **OPEN** | — single-observer only in OAMDP line |
| **Quantitative achievable frontier (legibility × obfuscation × cost)** | **OPEN** | — both existing works optimize a weighted sum with no frontier characterization |
| **Colluding / observation-pooling adversaries** | **OPEN in planning; solved for opacity** | DUBIOUS lists it as a limitation; DES has joint opacity + colluded opponent |
| **The teammate channel as an attack surface** (adversary eavesdrops the signal meant for the friend) | **OPEN** | — Miura & Zilberstein AAMAS 2024 adds explicit messages but no eavesdropper |
| **Robustness to observer-model misspecification** | **OPEN (check Bernardini)** | motivated by HRI 2026 null result |
| Human validation of differential legibility | **OPEN but expensive** | HRI 2026 did the single-sided version |

---

## 9. Recommended contribution

### Title (working)
**"When Is Differential Legibility Possible? A Blackwell Characterization of Legible-to-Friends, Opaque-to-Adversaries Planning"**

### The core claim

Every existing method optimizes a weighted sum of a legibility term and an obfuscation term and reports that it works on some instances. None says *which* instances admit a solution. The characterization is, I believe, an instance of **Blackwell's informativeness ordering** (Blackwell 1953) applied to observation channels:

> **Theorem 1 (Impossibility).** Let `O_A` and `O_T` be the adversary's and teammate's observation channels. If `O_T` is a garbling of `O_A` — i.e. `O_A` is Blackwell-more-informative — then for every policy π and every prior, the adversary's posterior over goals is at least as informative as the teammate's. Consequently no policy achieves positive differential legibility at any cost budget.

This is the **necessity** counterpart to Kulkarni et al.'s informal sufficiency remark, and it makes precise what "different types of sensors and/or prior knowledge" has to mean. Immediate corollaries:

- Differential legibility requires **Blackwell-incomparable channels**, a **prior asymmetry**, or a **computational/rationality asymmetry** between the observers. These are the only three doors, and naming them exhaustively is itself a contribution.
- Any weighted-sum solver applied to a Blackwell-comparable instance is optimizing over an empty feasible region for positive separation — it will return low-cost plans that look fine on a scalarized objective and are worthless. **This is a testable prediction about the existing baselines**, and re-running MO-COPP-style and DUBIOUS-style solvers on comparable-channel instances to show exactly this is a cheap and damaging experiment.

> **Theorem 2 (Achievability / frontier).** For incomparable channels, the achievable separation between the teammate's and adversary's posteriors is bounded above by a **separation capacity** of the channel pair — a max over reachable observation distributions of a divergence gap — and a policy approaching it can be constructed by belief-space search over the product of the two observers' belief automata.

> **Theorem 3 (Hardness).** Deciding whether a plan exists achieving teammate-legibility ≥ α, adversary-ambiguity ≥ β, and cost ≤ (1+δ)·optimal is NP-hard for deterministic domains and PSPACE-hard under partial observability.

For Theorem 3, the cleanest reductions to attempt are from **private Bayesian persuasion with multiple receivers** (Dughmi & Xu — same private-vs-public information structure) or a direct construction over the belief-product automaton in the style of the opacity synthesis papers.

### Extension 1 — Colluding observers (the DES import)

Following [decentralized vs. joint opacity](https://arxiv.org/pdf/1802.05728), define two adversary regimes: **independent** adversaries each reasoning from their own channel, and a **coalition** pooling observations into the join of their channels. Then:

- A **monotonicity result**: the achievable frontier under a coalition of size *k* is non-increasing in *k*, with the collapse point given by Theorem 1 applied to the joined channel. So there is a **critical coalition size** beyond which differential legibility becomes impossible — a phase-transition-flavored result that plots beautifully and costs nothing to compute.
- The sharpest special case, and the one I would lead the introduction with: **the teammate's channel is itself the attack surface.** If the adversary can eavesdrop on whatever the teammate observes, the joined channel dominates the teammate's by construction and Theorem 1 fires. Every signal you send your friend is a signal you send your enemy — unless the asymmetry is structural. This directly generalizes Miura & Zilberstein's [implicit/explicit communication model](https://www.ifaamas.org/Proceedings/aamas2024/pdfs/p1409.pdf) to the presence of an eavesdropper, and it is the intuition that makes the whole paper memorable.

### Extension 2 — Robustness to observer-model misspecification

Motivated by the [HRI 2026 null result](https://doi.org/10.1145/3776734.3794469). Replace point observer models with ambiguity sets `Θ_T`, `Θ_A` and require the guarantee uniformly:

`max_π  min_{θ_T ∈ Θ_T} Leg(π, θ_T)  s.t.  max_{θ_A ∈ Θ_A} Info(π, θ_A) ≤ β,  cost(π) ≤ (1+δ)·c*`

The asymmetry matters and should be stated explicitly: teammate misspecification degrades coordination gracefully; adversary misspecification breaks the secret. Report the **price of robustness** — the frontier gap between point-model and set-model planning — as an empirical headline. Check [Bernardini et al. KR 2020](https://proceedings.kr.org/2020/13/kr2020-0013-bernardini-et-al.pdf) first; if their "robust" already means this, restrict this extension to the *differential* (two-sided) case, where it is certainly new.

### Experiments (all CPU, laptop-scale)

- **Domains:** grid navigation with configurable sensor footprints (the channel-asymmetry knob is a first-class experimental variable, not an afterthought); a logistics/warehouse domain with action-emitted observations following COPP's observation model; optionally a small MAPF-flavored domain to connect with [AAMAS 2026 MAPF privacy](https://arxiv.org/abs/2605.14119).
- **Instance generator organized around the theory:** sample channel pairs that are (a) adversary-dominant, (b) incomparable, (c) teammate-dominant, and show the frontier behaves exactly as Theorems 1–2 predict. This is the experiment that turns theory into a paper.
- **Baselines:** MO-COPP-style IP formulation; a DUBIOUS-style weighted-sum trajectory/policy optimizer; single-observer legible planning; single-observer obfuscated planning; cost-optimal planning. Show all of them fail *predictably* in regime (a).
- **Metrics:** teammate belief-convergence time (analogue of wcd), adversary max posterior on the true goal, cost overhead, and coalition size at frontier collapse.
- **Compute:** classical planners / tabular value iteration; minutes per instance; hundreds of seeds affordable. No GPU.

### Track fit

**SOPS** primary — the contribution is a planning-problem characterization and algorithm. **RR** secondary if the epistemic-logic framing is emphasized. ICAPS is the natural alternative venue; AAMAS is the better fit given the multi-observer/multi-agent framing and the AAMAS-native citation base (Takahashi & Fukunaga, Miura & Zilberstein, MAPF privacy, deceptive planning).

---

## 10. Risks, and what I could not verify

**Novelty risks, ranked.**
1. **Miura & Zilberstein's UAI 2021 complexity results may already cover more than I think.** Their framework unifies several interpretability notions; if the multi-observer case is a corollary of their construction, Theorem 3 shrinks to an exercise. **Verify by reading the paper in full before writing.**
2. **Bernardini et al.'s "robust" goal obfuscation** may pre-empt Extension 2 for the single-sided case.
3. **Anagha Kulkarni's PhD thesis** almost certainly contains a fuller MO-COPP treatment than the arXiv paper, possibly including feasibility conditions. Check it — [her page](https://anaghak.github.io/) is the entry point.
4. Someone in the DES/opacity community may have written "opacity to one observer, transparency to another" in automata terms. [Udupa & Fu](https://arxiv.org/abs/2405.05408) is single-observer, which is mild evidence it has not been done, but search Jie Fu's group's recent output specifically.
5. AAMAS 2026 proceedings were not fully indexed at survey time. Re-check OpenReview and the IFAAMAS proceedings before submitting.

**Reviewer objections to pre-empt.**
- *"Blackwell's theorem is 1953, so this is an application, not a result."* Fair; the defense is that the sequential-decision version is not immediate — the channels act on trajectories generated by the agent's own policy, so the agent partially *chooses* the experiment. The non-trivial content is Theorem 2's separation capacity and the coalition monotonicity, not Theorem 1 itself. Make sure Theorem 1 is framed as the setup and Theorems 2–3 as the contribution.
- *"Does this matter, given HRI 2026 showed obfuscation doesn't work on humans?"* Answer head-on in the introduction: there are two distinct failure modes — **structural infeasibility** (Theorem 1) and **model misspecification** (Extension 2) — and the paper addresses both. Do not claim the theory explains the human-study result; they are different mechanisms, and conflating them is the kind of overreach reviewers punish.
- *"Yet another planning-with-observers paper."* Counter with the gap table in §8 and the fact that both prior multi-observer works optimize without knowing when a solution exists.

**Verification status of this survey.** Search results and abstract pages were reliable. **Four PDF fetches failed to parse and their contents are therefore unconfirmed:** Kulkarni et al. arXiv:1905.10672 (first fetch returned a garbled and incorrect expansion of the MO-COPP acronym — the title, authors, abstract, and solution methods quoted above come from the arXiv abstract page and are sound, but the internal formalization is not verified); Miura & Zilberstein UAI 2021; Bernardini et al. KR 2020; and the AAMAS 2026 learnable-observer paper (its Stackelberg framing came from a partial extraction and should be re-confirmed). Read those four by hand. Everything attributed to Yammanuru et al. 2026 came from a clean HTML fetch and is reliable, including the limitations list.

---

## 11. Bibliography

**Legibility foundations**
- Dragan, Lee & Srinivasa. *Legibility and Predictability of Robot Motion.* HRI 2013. https://publications.ri.cmu.edu/storage/publications/pub_files/2013/3/legiilitypredictabilityIEEE.pdf
- Dragan & Srinivasa. *Generating Legible Motion.* RSS 2013. https://www.roboticsproceedings.org/rss09/p24.pdf
- Faria, Melo & Paiva. *"Guess what I'm doing": Extending legibility to sequential decision tasks.* AIJ 2024. https://www.sciencedirect.com/science/article/abs/pii/S0004370224000432
- *SLOT-V: Supervised Learning of Observer Models for Legible Robot Motion Planning.* arXiv:2210.01412. https://arxiv.org/pdf/2210.01412
- *Active Legibility in Multiagent Reinforcement Learning.* arXiv:2410.20954. https://arxiv.org/pdf/2410.20954

**Observer-aware planning**
- Miura & Zilberstein. *A Unifying Framework for Observer-Aware Planning and its Complexity.* UAI 2021. https://proceedings.mlr.press/v161/miura21a/miura21a.pdf
- Miura & Zilberstein. *Observer-Aware Planning with Implicit and Explicit Communication.* AAMAS 2024. https://www.ifaamas.org/Proceedings/aamas2024/pdfs/p1409.pdf
- Miura & Zilberstein. *Approximation Algorithms for Observer-Aware MDPs.* UAI 2024. https://dl.acm.org/doi/10.5555/3702676.3702799
- Lepers, Thomas & Buffet. *Observer-Aware Probabilistic Planning Under Partial Observability.* arXiv:2502.10568 / AAMAS 2025. https://arxiv.org/abs/2502.10568

**Deception, obfuscation, controlled observability**
- Masters & Sardina. *Deceptive Path-Planning.* IJCAI 2017. https://www.ijcai.org/proceedings/2017/0610.pdf
- Masters & Sardina. *Extended Goal Recognition.* AAMAS 2021. https://www.ifaamas.org/Proceedings/aamas2021/pdfs/p871.pdf
- Kulkarni, Srivastava & Kambhampati. *A Unified Framework for Planning in Adversarial and Cooperative Environments.* AAAI 2019. https://ojs.aaai.org/index.php/AAAI/article/view/4093
- **Kulkarni, Srivastava & Kambhampati. *Signaling Friends and Head-Faking Enemies Simultaneously.* arXiv:1905.10672. https://arxiv.org/abs/1905.10672**
- **Yammanuru, Lusardi, Amato & Driggs-Campbell. *From Legible to Inscrutable Trajectories.* arXiv:2602.09227 (2026). https://arxiv.org/abs/2602.09227**
- Price et al. *Domain-Independent Deceptive Planning.* AAMAS 2023. https://www.southampton.ac.uk/~eg/AAMAS2023/pdfs/p95.pdf
- Bernardini et al. *An Optimization Approach to Robust Goal Obfuscation.* KR 2020. https://proceedings.kr.org/2020/13/kr2020-0013-bernardini-et-al.pdf
- Takahashi & Fukunaga. *On the Transit Obfuscation Problem.* AAMAS 2024. https://www.ifaamas.org/Proceedings/aamas2024/pdfs/p1809.pdf
- *Repeated Deceptive Path Planning against Learnable Observer.* AAMAS 2026. https://arxiv.org/pdf/2605.07174
- *Online Learning of Deceptive Policies under Intermittent Observation.* arXiv:2509.14453. https://arxiv.org/pdf/2509.14453

**Opacity / formal methods**
- *Synthesis of Insertion Functions to Enforce Decentralized and Joint Opacity.* arXiv:1802.05728. https://arxiv.org/pdf/1802.05728
- *Opacity Enforcement by Edit Functions Under Incomparable Observations.* arXiv:2410.08471. https://arxiv.org/pdf/2410.08471
- Shi, Kulkarni, Rahmani & Fu. *Opacity-Enforcing Winning Strategies Against Colluded Opponent.* arXiv:2304.01286. https://arxiv.org/abs/2304.01286
- Udupa & Fu. *Planning with Probabilistic Opacity and Transparency.* arXiv:2405.05408. https://arxiv.org/abs/2405.05408
- *Information-Theoretic Opacity-Enforcement in MDPs.* arXiv:2405.00157. https://arxiv.org/pdf/2405.00157
- *Opacity with Orwellian Observers and Intransitive Non-interference.* arXiv:1312.6426. https://arxiv.org/abs/1312.6426

**Goal recognition design & information shaping**
- Keren, Gal & Karpas. *Goal Recognition Design.* ICAPS 2014. https://groups.csail.mit.edu/mers/publication_uploads/Publications/2014/keren2014icaps/7814-36999-1-PB.pdf
- Keren, Gal & Karpas. *Goal Recognition Design in Deterministic Environments.* JAIR. https://www.jair.org/index.php/jair/article/view/11551
- *Active Goal Recognition Design.* IJCAI 2021. https://www.ijcai.org/proceedings/2021/0559.pdf
- Keren, Xu, Kwapong, Parkes & Grosz. *Information Shaping for Enhanced Goal Recognition of Partially-Informed Agents.* AAAI 2020. https://ojs.aaai.org/index.php/AAAI/article/view/6545

**Taxonomy, privacy, epistemics, persuasion**
- Chakraborti, Kulkarni, Sreedharan, Smith & Kambhampati. *Explicability? Legibility? Predictability? Transparency? Privacy? Security?* ICAPS 2019. https://arxiv.org/abs/1811.09722
- Sreedharan, Chakraborti & Kambhampati. *Handling Model Uncertainty and Multiplicity in Explanations via Model Reconciliation.* ICAPS 2018. https://rakaposhi.eas.asu.edu/icaps18.pdf
- Tožička et al. *The Limits of Strong Privacy Preserving Multi-Agent Planning.* https://cdn.aaai.org/ojs/13828/13828-40-17346-1-2-20201228.pdf
- Shani. *Advances and Challenges in Privacy Preserving Planning.* IJCAI 2018. https://www.ijcai.org/proceedings/2018/0816.pdf
- *Privacy Preserving Multi-Agent Path Finding.* AAMAS 2026. https://arxiv.org/abs/2605.14119
- Bolander & Andersen. *A Gentle Introduction to Epistemic Planning: The DEL Approach.* arXiv:1703.02192. https://arxiv.org/abs/1703.02192
- Bolander et al. *Complexity Results in Epistemic Planning.* IJCAI 2015. https://www.ijcai.org/Proceedings/15/Papers/395.pdf
- Shvo et al. *Epistemic Plan Recognition.* AAMAS 2020. https://www.ifaamas.org/Proceedings/aamas2020/pdfs/p1251.pdf
- Dughmi & Xu. *Algorithmic Persuasion with No Externalities.* EC 2017. https://www.haifeng-xu.com/files/private_persuasion_ec17.pdf

**Empirical validity**
- Sullivan, Porfirio, Mutlu & Hiatt. *Examining the Effectiveness of Obfuscatory Planning Strategies through Human Observation.* HRI 2026 Companion. https://doi.org/10.1145/3776734.3794469
- *LESS is More: Rethinking Probabilistic Models of Human Behavior.* arXiv:2001.04465. https://arxiv.org/pdf/2001.04465
- *Misspecification in Inverse Reinforcement Learning.* arXiv:2212.03201. https://arxiv.org/pdf/2212.03201
