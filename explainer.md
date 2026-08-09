# Explainer — Differential Legibility

*A self-contained explanation of the problem, the formalization, and the experiments.
Companion docs: [ideas.md](ideas.md) (origin), [diff_legib.md](diff_legib.md) (literature survey), [plan.md](plan.md) (execution plan).*

---

# PART 1 — The problem, in plain words

## 1.1 The situation

An agent is doing a task in a world where other people can watch it. It has a goal, and it has to move around and act to achieve that goal. Those actions are visible to others.

Some of the watchers are **friends**. We want them to figure out what the agent is trying to do, as fast as possible, so they can help — get out of the way, prepare the next step, bring the right tool.

Some of the watchers are **adversaries**. We want them to stay confused about what the agent is trying to do, for as long as possible.

The agent has to satisfy both at the same time, using **one stream of behavior**. It cannot act one way for the friend and a different way for the adversary — there is only one body, one trajectory, one set of actions.

## 1.2 Concrete examples

- **Search and rescue.** A robot heads to one of five possible victim locations. Its human teammates should immediately understand which one, so they can route the medical team there. A hostile party monitoring the area should not learn which site is being prioritized.
- **Warehouse / logistics under competition.** An automated fleet has to signal its intended dock to partner vehicles while a competitor watching the yard should not be able to infer the shipment plan.
- **Patrol and escort.** A convoy must let allied units know its destination so they can provide cover, without revealing that destination to anyone watching the road network.
- **A shared workspace robot.** A robot arm reaching for one of several tools should make its intent obvious to the human it works with, while a bystander recording video should not be able to reconstruct the proprietary assembly sequence.

In every case the tension is the same: **the same motion is the signal and the leak.**

## 1.3 Why this is hard, stated simply

You cannot whisper with your body. Every action that makes your goal clearer to a friend also makes it clearer to anyone else who can see that action.

The only way out is if the friend and the adversary **see the world differently** — the friend can perceive something the adversary cannot. Maybe the friend has a sensor the adversary lacks. Maybe the friend shares a code with the agent that the adversary doesn't know, so a gesture that looks meaningless to an outsider carries meaning to the friend. Maybe the friend already knows something about the agent's preferences.

So the whole problem hinges on **what kind of difference in perception is enough**.

## 1.4 What everyone has done so far

The existing research builds **solvers**. You hand a solver a scenario and a knob controlling how much you care about friend-legibility versus adversary-confusion, and it searches for a plan that scores well on the weighted combination. Then the paper reports that the solver found good plans on the test scenarios.

Nobody asks the prior question: **for this scenario, does a good plan exist at all?**

That question is not decoration. If no plan can possibly satisfy both requirements, then the solver will still return *something* — a plan that scores acceptably on the weighted-sum objective while achieving nothing real. It will look like a success and be a failure.

## 1.5 The mistake in the literature

The canonical paper in this area assumes the two watchers have **different sensor models**, and dismisses the alternative in a footnote:

> "If the actor does not have access to the sensor models of the observers **or both the observers have the same sensor model**, then there is of course no question of balancing obfuscation and legibility."

So they noticed that **identical** perception makes the problem hopeless. True — but that is a tiny corner of the hopeless region.

Here is the case they missed. Suppose the friend has one camera at a junction. The adversary has that same camera **plus** a second camera at the entrance. These are *different* sensor models — the assumption is satisfied, the framework happily accepts the instance — but the problem is still completely hopeless. Anything the friend can work out from the junction camera, the adversary can also work out, because the adversary has the junction camera too. Being different is not the point. Being *not worse* is the point.

**Different is not enough. The adversary must not be able to reproduce the friend's view.**

## 1.6 Our answer, in one sentence

There is an exact mathematical notion for "watcher A can reproduce anything watcher B could work out": it is called **Blackwell dominance**, from statistics (Blackwell, 1953). One information source dominates another if you can obtain the second by taking the first and adding noise to it — i.e. the weaker one is a degraded copy of the stronger one.

Our claim:

> **Differential legibility is possible if and only if the adversary's view does not Blackwell-dominate the friend's view.** If the adversary's channel dominates, no plan works — at any cost, with any amount of cleverness, for any prior. If it doesn't dominate, we can quantify how much separation is achievable.

## 1.7 Why this is useful and not just pretty

Four practical consequences:

1. **A cheap pre-flight check.** Testing Blackwell dominance is a small linear program — it runs in milliseconds and does not touch the planning domain at all. Solving the planning problem is PSPACE-complete. So you can find out in milliseconds whether the hours-long solve is doomed.
2. **It explains why existing methods appear to work.** On hopeless instances, the solvers optimize a score that isn't a valid measure of what we want. We predict — and will test — that their apparent success on such instances is an artifact that vanishes when you average over which goal was actually the true one.
3. **It tells you what to fix.** If your instance is infeasible, the theory names exactly three things that could rescue it (§3.6): give the friend a channel the adversary can't replicate, exploit a prior-knowledge asymmetry, or exploit limits on the adversary's reasoning. And it tells you the second of those is temporary.
4. **It handles the case where adversaries cooperate.** If several adversaries pool what they saw, their combined view gets stronger. There is a **critical number of cooperating adversaries** beyond which the problem becomes hopeless — computable, again, without touching the planner.

## 1.8 The sharpest special case

Suppose the adversary can observe everything the friend can observe — it has tapped the friend's feed, or it simply sits in the same room.

Then by construction the adversary dominates, and the answer is: **impossible, always.** No plan, no protocol, no budget helps.

Stated memorably: **every signal you send your friend is a signal you send your enemy, unless the asymmetry is structural.** This paper is about characterizing which asymmetries are structural enough.

---

# PART 2 — A worked example

A tiny scenario to make everything concrete. Refer back to it whenever the formalism gets abstract.

## 2.1 The world

A corridor with a junction. Two candidate goals: **North room (G₁)** and **South room (G₂)**. The agent starts at the entrance, walks up the corridor, passes the junction, and turns north or south. Both goals are equally likely a priori.

```
   [G1 North]
        |
 entrance --- corridor --- JUNCTION
        |
   [G2 South]
```

The turn at the junction is the revealing action. Everything before it is uninformative.

## 2.2 Case A — Hopeless (adversary dominates)

- **Friend** has a camera at the junction.
- **Adversary** has a camera at the junction *and* one at the entrance.

Different sensor models — so MO-COPP's assumption is satisfied and its solver will run. But the adversary sees the junction turn just as clearly as the friend does. Whatever the friend deduces, the adversary deduces. The extra entrance camera only makes the adversary stronger.

Formally: the friend's view is exactly the adversary's view with the entrance channel discarded. Discarding is a special kind of noise-adding. So the adversary **Blackwell-dominates**, and by our Theorem 1, no plan achieves positive differential legibility. **The instance should be rejected before the solver is ever invoked.**

## 2.3 Case B — Possible (incomparable channels)

- **Friend** has no camera, but shares a **codebook** with the agent established beforehand. The agent can perform "semaphore" actions — apparently pointless gestures — whose meaning the friend can decode and the adversary cannot.
- **Adversary** has cameras that track the agent's position precisely, but has no codebook.

Now neither view is a degraded copy of the other. The adversary sees position and not meaning; the friend sees meaning and not position. **Blackwell-incomparable.**

Here differential legibility is achievable: the agent walks an ambiguous route (staying position-uninformative for the adversary) while emitting a semaphore that tells the friend the true goal. This is precisely the "semaphore actions that are more meaningful to allies" intuition Kulkarni et al. gesture at — our contribution is that incomparability is exactly the right condition, and the cheap test for it.

**But even here it can still fail** (this is Theorem 2b). Suppose the semaphore action can only be performed from a specific alcove that is a long detour. If the cost budget doesn't permit the detour, the discriminating observation exists but is **unreachable**, and the instance is infeasible for a different reason. Incomparability is necessary, not sufficient — you also need to be able to *get to* the states where the channels differ, within budget. This is why our achievability bound is **reachability-weighted**.

## 2.4 Case C — Temporary (prior asymmetry)

- **Friend and adversary have the identical junction camera.** Channels are equal, so by §2.2 reasoning, no channel-based separation exists.
- **But** the friend knows from past collaboration that this agent goes north 90% of the time; the adversary believes 50/50.

The friend starts ahead. Early on, the friend's belief about the goal is genuinely better than the adversary's, so there is a real, positive differential legibility.

**And it decays.** Once the turn happens, both watchers see it and both become certain. The head start is a fixed budget that gets consumed as evidence accumulates. This is Theorem 2c, and the practical lesson is: **do not build a system whose secrecy rests on the adversary having a worse prior** — it expires.

## 2.5 What the three cases teach

| Case | Channel relation | Feasible? | Character |
|---|---|---|---|
| A | Adversary dominates | **Never** | Structural — no fix within the plan |
| B | Incomparable | **Yes, if reachable in budget** | Durable, the real target |
| C | Equal channels, different priors | **Temporarily** | Erodes with the horizon |

---

# PART 3 — Formalization

## 3.1 The planning problem

A **domain** `P = ⟨S, A, Γ, I⟩`:
- `S` — finite state space
- `A` — finite action set, with preconditions and effects
- `Γ : S × A → S` — transition function (deterministic in the base case; stochastic variant in §3.10)
- `I ∈ S` — initial state

A **candidate goal set** `G = {g₁,…,g_n}` with a prior `p ∈ Δ(G)` shared as common knowledge unless stated otherwise. The agent's true goal is `g* ∈ G`.

The agent commits to a **policy** `π` (or a plan, a fixed action sequence, in the deterministic case). Executing `π` from `I` toward `g` induces a distribution over **trajectories** `τ = ⟨(a₁,s₁),…,(a_T,s_T)⟩`, written `P(τ | π, g)`.

The agent has **full observability of its own execution** — standard in this literature and inherited from MO-COPP.

## 3.2 Observers and observation channels

Two observers: **T** (teammate, cooperative) and **X** (adversary). Each has a stochastic **observation channel**

```
C_i : A × S → Δ(Ω_i),      i ∈ {T, X}
```

`C_i(o | a, s)` is the probability that observer `i` perceives symbol `o ∈ Ω_i` when the agent takes action `a` arriving in state `s`.

**This is the key generalization over prior work.** MO-COPP uses deterministic many-to-one maps `O_i : A × S → Ω_i` — i.e. a *partition* of the action-state space. That is the degenerate case of ours where every row of `C_i` is a point mass. Real sensors are noisy, and it is precisely under noise that the feasibility question becomes non-trivial. Under deterministic partitions the only comparison available is refinement; under stochastic channels the correct comparison is Blackwell's.

Each observer knows the domain `P`, the candidate goals `G`, the prior `p`, and the agent's policy `π` (Kerckhoffs assumption — the plan is not secret, only the goal is). Each maintains a **posterior over goals** rather than a set of states:

```
b_i^t(g) = P(g | o_{i,1:t}, π)   ∝   p(g) · P(o_{i,1:t} | π, g)
```

## 3.3 Induced experiments

Fix `π` and a horizon `T`. Each observer's information about the goal is fully summarized by a **statistical experiment** — a map from the unknown parameter to a distribution over observations:

```
E_i(π) : G → Δ(Ω_i^T),      g ↦ P(o_{i,1:T} | π, g)
```

This is the central object. Everything below compares `E_T(π)` against `E_X(π)`.

The **prefix experiment** `E_i^t(π)` is the same with the horizon truncated at `t`, used for early-recognition claims.

## 3.4 Blackwell dominance and the garbling LP

**Definition (garbling).** A stochastic matrix `γ` with `γ(o' | o) ≥ 0` and `Σ_{o'} γ(o' | o) = 1` for every `o`.

**Definition (Blackwell dominance).** `E ⪰_B E'` iff there exists a garbling `γ` with `E'(g) = γ · E(g)` for every `g ∈ G`. Equivalently (Blackwell's theorem): `E` yields weakly higher expected value than `E'` in **every** statistical decision problem.

Intuition: `E'` is `E` with noise added. Anyone holding `E` can simulate `E'` by drawing from `γ`, so `E` is never worse.

**Channel-level test.** For per-step channels, `C_X ⪰_B C_T` iff the following linear program is **feasible**:

```
find    γ ∈ ℝ^{|Ω_X| × |Ω_T|}
s.t.    Σ_{o_X ∈ Ω_X}  C_X(o_X | a,s) · γ(o_T | o_X)  =  C_T(o_T | a,s)     ∀ (a,s) ∈ A×S,  ∀ o_T ∈ Ω_T
        Σ_{o_T ∈ Ω_T}  γ(o_T | o_X)  =  1                                    ∀ o_X ∈ Ω_X
        γ(o_T | o_X)  ≥  0                                                   ∀ o_X, o_T
```

- **Variables:** `|Ω_X| · |Ω_T|`
- **Constraints:** `|A×S| · |Ω_T|` equalities, `|Ω_X|` normalizations, plus nonnegativity
- **Cost:** polynomial, independent of the horizon and of the size of the policy space

**Quantitative relaxation — deficiency.** Binary feasibility is brittle, so define

```
d(C_T ‖ C_X)  =  min over garblings γ   of   max over (a,s)   ‖ C_T(· | a,s) − γ·C_X(· | a,s) ‖₁
```

`d = 0` exactly when `C_X ⪰_B C_T`; `d > 0` measures how far the adversary is from being able to reproduce the friend's channel. This is the **Le Cam deficiency** between the two channels, and it is also an LP. It gives us a *continuous incomparability knob* for the experiments — see E3.
*(Action item: confirm the standard definition and citation for Le Cam deficiency and match notation to it.)*

## 3.5 Measuring legibility, and the monotonicity requirement

An **informativeness functional** `Φ` maps an experiment to a real number measuring how much it reveals about the goal. We require `Φ` to be **Blackwell-monotone**: `E ⪰_B E'  ⟹  Φ(E) ≥ Φ(E')`.

Valid choices:
- **Mutual information** `I(g ; o_{i,1:t})`
- **Expected max posterior** `𝔼[ max_g b_i^t(g) ]`
- **Negative Bayes risk** for any loss function
- **Prior-expected posterior mass on the truth** `𝔼_{g ~ p} 𝔼[ b_i^t(g) ]`

**Differential legibility:**

```
DL(π)  =  Φ(E_T(π))  −  Φ(E_X(π))
```

### The scope limit — state this openly in the paper

Blackwell monotonicity is a property of **prior-expected** quantities. Some metrics used in the legibility literature are **pointwise in the realized true goal** — e.g. "the posterior mass on `g*` at time `t`, for this particular `g*`". Such metrics are *not* Blackwell-monotone, and Theorem 1 does not constrain them.

This is not a hole; it is a prediction. On a dominated instance you can still find plans that look differentially legible **for some realized goals**, while the average over goals is `≤ 0`. That is exactly the artifact we expect existing weighted-sum solvers to be exploiting, and **E2 is designed to demonstrate it**.

## 3.6 The three doors

If the adversary's channel dominates the friend's, `DL(π) ≤ 0` for all `π`. So positive differential legibility requires at least one of:

| Door | Mechanism | Durability |
|---|---|---|
| **(i) Channel incomparability** | The friend perceives something the adversary cannot reproduce | **Durable** — the real target |
| **(ii) Prior asymmetry** | `b_T^0 ≠ b_X^0`; the friend starts better informed | **Transient** — erodes with evidence (Thm 2c) |
| **(iii) Bounded adversary rationality** | The adversary cannot compute the correct posterior | **Fragile** — requires modeling the adversary's limits, and fails if you're wrong |

These are exhaustive: they correspond to the three inputs of the posterior — likelihood (channel), prior, and the inference procedure itself.

## 3.7 Cost budget

Let `c*` be the cost of the cheapest plan achieving `g*` ignoring all observers. A plan is **δ-budgeted** if `cost(π) ≤ (1+δ)·c*`. Without a budget the problem is uninteresting: the agent can wander arbitrarily long.

## 3.8 The three problems we study

**FEASIBILITY (channel level).** Given `C_T, C_X`, decide whether `C_X ⪰_B C_T`. → the LP of §3.4, in **P**.

**FEASIBILITY (instance level).** Given the full instance and thresholds `(ε, δ)`, decide whether some `π` achieves `DL(π) ≥ ε` with `cost(π) ≤ (1+δ)c*`. → **PSPACE-complete** (inherited from Miura & Zilberstein's OAMDP results by zeroing one observer's weight).

**SCREENING.** Use the first as a one-sided test for the second. Channel dominance ⟹ instance infeasible. **The converse does not hold** — an instance may be channel-incomparable yet still infeasible because the discriminating states are unreachable within budget (Case B's alcove). So the test has **false negatives, never false positives**, and E1 must measure the false-negative rate honestly.

## 3.9 Colluding adversaries

For adversaries `X₁,…,X_m` with channels `C_{X₁},…,C_{X_m}`:
- **Independent (decentralized):** each reasons from its own channel alone. Feasibility requires beating each separately.
- **Coalition (joint):** a subset `S` pools observations. The **joined channel** `C_{∪S}` emits the tuple `(o_{X_j})_{j ∈ S}`, i.e. the product channel under conditional independence given `(a,s)`.

Joining is Blackwell-monotone: `S ⊆ S'  ⟹  C_{∪S'} ⪰_B C_{∪S}`. Hence achievable `DL` is non-increasing in coalition size, and

```
k*  =  min { |S| : C_{∪S} ⪰_B C_T }
```

is the **critical coalition size** beyond which the instance is infeasible at any cost. Computable by `O(2^m)` LPs, or greedily if a submodularity argument holds.

*(This decentralized-vs-joint distinction is borrowed from the discrete-event-systems opacity literature, where it is standard, and has no counterpart in the planning literature — DUBIOUS lists observer teaming as an explicit open limitation.)*

## 3.10 Extensions

- **Stochastic domains.** Replace `Γ` with `P(s' | s, a)`; experiments and all definitions carry over unchanged since they are already defined over trajectory distributions.
- **Robust version.** Observer inference models drawn from ambiguity sets `Θ_T, Θ_X`:
  ```
  max_π   min_{θ_T ∈ Θ_T} Φ(E_T(π; θ_T))
  s.t.    max_{θ_X ∈ Θ_X} Φ(E_X(π; θ_X)) ≤ β,     cost(π) ≤ (1+δ)c*
  ```
  Infeasible if **some** `θ_X ∈ Θ_X` dominates **every** `θ_T ∈ Θ_T`. Note the asymmetry: misjudging the teammate degrades coordination gracefully; misjudging the adversary loses the secret outright. No existing formulation treats the two sides differently.

---

# PART 4 — The results we intend to prove

Plain statement first, then what makes it non-trivial.

### Lemma 0 — Lifting
**Plain:** if the adversary's per-step channel is better at every step, then it is better over whole trajectories, no matter how the agent plans.
**Formal:** if `C_T = γ ∘ C_X` pointwise, then `E_X(π) ⪰_B E_T(π)` for every `π` and every horizon.
**Why non-trivial:** the point is *uniformity over policies* — the agent cannot escape dominance by planning cleverly. Proof by Markov-chain composition `g → τ → o_X → o_T`, induction over the horizon. **This is the load-bearing lemma; verify it first.**

### Theorem 1 — Impossibility
**Plain:** if the adversary can reproduce the friend's view, the problem is hopeless.
**Formal:** `E_X(π) ⪰_B E_T(π)` for all `π` ⟹ `DL(π) ≤ 0` for all `π`, all priors, all cost budgets, all Blackwell-monotone `Φ`.
**Corollary 1.1:** on dominated instances, any apparent differential legibility is realization-specific and vanishes in expectation over goals.

### Theorem 2 — Achievability
- **2a Separation capacity:** `sup_π DL(π) ≤ SC(C_T, C_X)`, a reachability-weighted channel functional, expected to relate to the deficiency `d` of §3.4.
- **2b Reachability gap:** incomparability is necessary but **not sufficient** under a cost budget; explicit counterexample family (the alcove construction of §2.3).
- **2c Prior erosion:** door (ii) alone yields `DL` bounded by the initial KL gap, decaying with the horizon at a rate we quantify.

### Theorem 3 — Complexity separation *(headline)*
**Plain:** checking whether it's hopeless is cheap; finding the best plan is expensive.
**Formal:** channel-level feasibility ∈ **P** (the LP); instance-level feasibility is **PSPACE-complete**, and **NP-hard** for stationary policies in deterministic domains.
**Why it matters:** justifies the screening test. We deliberately *inherit* the hardness half from Miura & Zilberstein rather than reproving it — say so explicitly so reviewers don't think we're unaware of it.

### Theorem 4 — Coalition collapse
**Plain:** the more adversaries share notes, the harder it gets, and there's a point of no return you can compute in advance.
**Corollary 4.1 (eavesdropper):** if the adversary observes everything the teammate does, differential legibility is impossible — so explicit teammate communication is never differentially legible in the presence of an eavesdropper.

### Theorem 5 — Robust feasibility *(cut first if short on space)*
Feasibility boundary under ambiguity sets; the **price of robustness** as the empirical deliverable.

---

# PART 5 — Experiments, in granular detail

All CPU, tabular, laptop-scale. LPs via any standard solver; planning via classical planners or tabular value iteration. **The theory is the contribution — experiments are confirmatory, but E1 and E2 carry real weight.**

## 5.0 Shared infrastructure

### Instance generator — how we produce each channel regime

This is the most important implementation detail, because the regimes must be constructed correctly rather than hoped for.

- **Regime A (adversary-dominant), by construction:** sample `C_X` with random rows from a Dirichlet; sample a random garbling `γ`; set `C_T := γ · C_X`. Dominance holds by definition — no verification needed.
- **Regime C (teammate-dominant):** the mirror image.
- **Regime B (incomparable), by rejection sampling:** sample `C_T` and `C_X` independently; run the §3.4 LP in **both** directions; keep the pair only if **both** are infeasible. Discard otherwise.
- **Continuous incomparability knob:** interpolate `C_T(λ) = (1−λ)·(γ·C_X) + λ·C_indep` for `λ ∈ [0,1]`. At `λ=0` the pair is dominated by construction; as `λ` grows it moves away. Report the **deficiency** `d(C_T(λ) ‖ C_X)` from §3.4 as the measured x-axis rather than `λ` itself, since `d` is the principled quantity.

**Pre-register the regime definitions** before running anything, so regime assignment cannot be tuned after seeing results.

### Domains (all three, for the invariance claim)

1. **Grid navigation, 8×8**, with configurable sensor footprints per observer. The channel-asymmetry knob is a first-class experimental variable here.
2. **Logistics / warehouse**, using MO-COPP's action-emitted observation model, so their IP baseline can be run head-to-head.
3. **Small MAPF-flavored domain**, to connect with the AAMAS 2026 MAPF-privacy line.

Match MO-COPP's own sizes (8×8 gridworld, 5×5 box-pushing, 5-block blocksworld, 3–5 goals per problem, 30 problems per domain) so comparisons are apples-to-apples and so we can note that their IP did not scale to the IPC domains either.

### Metrics — defined once, used everywhere

| Symbol | Definition |
|---|---|
| `DL_exp` | `Φ(E_T) − Φ(E_X)`, prior-expected, `Φ` = mutual information (primary) and expected-max-posterior (secondary) |
| `DL_point` | `b_T^T(g*) − b_X^T(g*)` for the realized true goal — the **non-monotone** metric, used only in E2 |
| `t_rec(i, τ)` | first time step at which observer `i`'s posterior on `g*` exceeds threshold `τ`; the wcd analogue |
| `maxpost_X` | `max_t b_X^t(g*)`, the adversary's peak confidence — the security-relevant number |
| `overhead` | `cost(π) / c* − 1` |
| `d` | deficiency `d(C_T ‖ C_X)` from §3.4 |
| `k*` | critical coalition size |

### Statistical protocol

Hundreds of seeds per configuration (affordable at this scale — spend the saved compute here rather than on bigger domains). Report bootstrap CIs on every plotted quantity. Report the seed count in every figure caption.

---

## E1 — The screening test pays for itself *(headline)*

**Research question.** Does the P-time LP screen catch infeasible instances that existing solvers waste effort on?

**Hypotheses.**
- H1a: on Regime A, MO-COPP-style IP and DUBIOUS-style optimizers return plans with `DL_exp ≤ 0` while reporting a healthy scalarized objective.
- H1b: LP screen time is orders of magnitude below solver time.
- H1c: the screen's false-negative rate (channel-incomparable but instance-infeasible) is low enough to be practically useful.

**Procedure.**
1. Generate 200 instances per regime per domain.
2. Run the LP screen; record verdict and wall-clock.
3. Run each baseline solver to convergence (or timeout); record wall-clock, reported objective, and *measured* `DL_exp`.
4. For instances passing the screen, determine ground-truth feasibility by exhaustive/optimal search on small instances; compute the false-negative rate.

**Independent variables:** regime, domain, `|G|`, horizon.
**Dependent variables:** screen time, solver time, reported objective, measured `DL_exp`, false-negative rate.

**Expected figure.** Two panels: (left) scatter of reported objective vs. measured `DL_exp`, colored by regime — Regime A points should sit at healthy objective / non-positive `DL`; (right) log-scale runtime bars, screen vs. solvers.

**Falsifier.** If solvers already fail fast and cheaply on Regime A, the compute-saving claim dies. *Mitigation:* the theoretical claim is unaffected; reframe the screen as a **diagnostic** (it tells you *why* the instance failed) rather than a speedup.

**Compute:** minutes per instance for the IP; LP is milliseconds. Full sweep ≈ a few CPU-hours.

---

## E2 — Corollary 1.1: apparent success is realization-specific

**Research question.** Why do existing methods appear to succeed on hopeless instances?

**Hypothesis.** On Regime A, `DL_point > 0` for a substantial fraction of realized goals, while `DL_exp ≤ 0` in every single instance.

**Procedure.**
1. Restrict to Regime A instances.
2. For each, run the baseline solver to get its chosen plan `π`.
3. For each `g ∈ G`, simulate execution with `g*=g`, and record `DL_point`.
4. Average over `g ~ p` to obtain `DL_exp`. Also compute `DL_exp` analytically for verification.

**Expected figure.** Per-instance distribution of `DL_point` across realized goals, with the mean marked — the distribution straddles zero, the mean never exceeds it.

**Why this experiment matters most for the narrative.** It converts our theorem's scope limit into an explanation of the field's results. Handle the claim carefully: we are showing these methods optimize a non-monotone surrogate, **not** accusing prior work of error. Phrase it as a property of the metric, not a failure of the authors.

**Falsifier.** If `DL_exp > 0` shows up on any Regime A instance, either Theorem 1 or the implementation is wrong. **This is the strongest single check on our own theory — run it early, treat any positive as a bug hunt in our own code first.**

---

## E3 — The frontier and separation capacity

**Research question.** How tight is the Theorem 2a bound, and where does the reachability gap bite?

**Procedure.**
1. Sweep `λ` (hence measured deficiency `d`) across `[0,1]` in 20 steps.
2. At each point compute the `SC` bound and the achieved `sup_π DL_exp` by optimal search on small instances.
3. Independently sweep the cost budget `δ ∈ {0, 0.1, 0.25, 0.5, 1.0}` to expose 2b: include the alcove construction where discriminating states are deliberately placed far away.

**Expected figures.** (a) achieved `DL` and `SC` bound vs. `d`, showing the bound above and tracking; (b) achieved `DL` vs. `δ` on the alcove family, showing a threshold below which incomparability buys nothing.

**Falsifier.** If `SC` is unboundedly loose, Theorem 2a is vacuous — ship 2b and 2c and downgrade 2a to a remark.

---

## E4 — Coalition collapse

**Research question.** Does achievable `DL` really collapse at the predicted `k*`?

**Procedure.**
1. `m ∈ {1,…,6}` adversaries with partial, individually-weak channels.
2. Compute `k*` via exhaustive LP over subsets.
3. For each coalition size `s = 1..m`, compute achieved `sup_π DL_exp`.
4. Include the eavesdropper case (Corollary 4.1) as a degenerate point where `k*=1`.

**Expected figure.** Phase diagram: coalition size on the x-axis, achieved `DL` on the y-axis, with the predicted `k*` marked by a vertical line where the curve hits zero. **Cheap to compute and highly legible to reviewers** — likely the paper's most-remembered figure.

**Falsifier.** If achieved `DL` hits zero well before `k*`, our joined-channel model is wrong (most likely culprit: the conditional-independence assumption in the product channel).

---

## E5 — Prior asymmetry erodes

**Research question.** Does door (ii) really expire?

**Procedure.** Identical channels for both observers; vary the initial KL gap between `b_T^0` and `b_X^0` across 5 levels; run horizons up to 50; plot `DL_exp` against `t`.

**Expected figure.** Family of monotonically decaying curves, one per initial gap, with the theoretical decay rate overlaid.

**Why it earns its place.** It pre-empts the obvious reviewer objection "just give the teammate a better prior," with a quantitative answer: you can, and it expires at this rate.

---

## E6 — Price of robustness *(only if Theorem 5 survives)*

**Procedure.** Ambiguity sets over the two parameters the IRL-misspecification literature identifies as fatal — Boltzmann temperature and discount factor. Compare point-model and robust frontiers.
**Deliverable.** The frontier gap, reported as the price of robustness.

---

# PART 6 — What would sink this, and what we do about it

| Risk | How we detect it | Response |
|---|---|---|
| **Lemma 0 fails uniformly over policies** | Paper proof, first task, half a day | **Fatal** — the paper has no spine. Stop. |
| **No natural legibility metric is Blackwell-monotone** | Literature check on `Φ` choices | Reframe via Corollary 1.1 and E2; but verify early that mutual information and expected-max-posterior have precedent as legibility measures |
| **Kulkarni's thesis already has the characterization** | Read the thesis in week 1 | **Fatal if true** — pivot to the coalition and robustness results only |
| **Screen has a high false-negative rate** | Pilot E1 on 50 instances before full build | Screen becomes a diagnostic, not a speedup; E2/E4 carry the paper |
| **`SC` is vacuously loose** | E3 | Downgrade 2a to a remark; ship 2b/2c |
| **A DES paper already states this under another name** | Search Fu's and Lafortune's recent output | Reposition as the planning-side translation with the coalition and cost-budget results as the delta |

---

# PART 7 — One-paragraph summary

Agents that act under observation often need to be understood by allies and misunderstood by adversaries at the same time, using a single stream of behavior. Existing work builds solvers that trade the two objectives off against each other, and assumes throughout that a satisfying plan exists. We show that whether one exists is decided by the relationship between the two observers' observation channels: if the adversary's channel Blackwell-dominates the teammate's — if the adversary can reproduce the teammate's view by adding noise — then no plan achieves any positive separation, at any cost, for any prior. Positive differential legibility requires channel incomparability, prior asymmetry, or a bounded-rationality adversary, and we show the second of these erodes with the horizon. Testing the condition is a small linear program even though computing an optimal plan is PSPACE-complete, which yields a screening test that costs milliseconds and can save an intractable solve. Against adversaries who pool observations there is a computable critical coalition size beyond which no budget suffices — and in particular, an adversary who can observe everything a teammate observes makes differential legibility impossible outright.
