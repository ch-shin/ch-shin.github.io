---
layout: post
title: "All Cognitive Models Are Wrong, Some Are Useful for LLMs"
description: "Why explicit—and imperfect—theories of mind are returning as synthetic teachers, reasoning scaffolds, and agent harnesses."
permalink: /blog/cog-models/
research_post: true
show_author: false
date: 2026-12-07 23:00:00 -0500
---

**Why explicit—and imperfect—theories of mind are returning as synthetic teachers, reasoning scaffolds, and agent harnesses.**

![](/assets/fig0-facing-each-other.png)

> **TL;DR:** Early AI *was* cognitive modeling, until statistical machine learning—and later deep learning—proved that learning from data beats hand-coding rules of thought. Today’s frontier LLMs solve Olympiad math and write production code without a single line of cognitive theory in their weights, making classical cognitive architectures look like relics. Yet as we push language models into human-facing domains and open-ended agency, scale alone hits a wall. Cognitive models do not need to be exact replicas of the human brain to be valuable; as George Box famously noted of statistical models, *"all models are wrong, but some are useful."* Used as **structured priors distilled into weights**, **scaffolds for test-time rollouts**, and **blueprints for agent harnesses**, simplified cognitive models give frontier LLMs what raw pretraining cannot.

---

## 1. The Pendulum Swings Back

For decades, artificial intelligence and cognitive science were nearly indistinguishable. Early AI systems—from Newell and Simon’s General Problem Solver to production-rule architectures like ACT-R and Soar—were built on a straightforward bet: to make machines intelligent, we first had to write down an explicit model of human thought.

That bet lost to data long before transformers even arrived. First, statistical machine learning (SVMs, graphical models, gradient-boosted trees) and then deep neural networks (CNNs, Seq2Seq) proved that learning patterns directly from noisy, real-world data beat hand-engineering brittle production rules. Frontier LLMs trained on internet-scale next-token prediction were simply the final nail in the coffin: today’s models write production software, prove theorems, and navigate multi-step tool loops with zero cognitive theory baked into their architecture. Against that backdrop, classical cognitive models—typically implemented as lightweight symbolic rules or small Bayesian programs—look hopelessly rigid.

And in one sense, critics are right: **cognitive models are wrong.** No set of production rules, mal-rules, or bounded-rational utility functions captures the full messy reality of biological cognition.

Yet dismissing cognitive models because they are approximations misses why models exist in the first place. When we try to make LLMs **simulate human behavior**, **reason reliably under uncertainty**, or **act as persistent agents**, pure scaling runs into stubborn bottlenecks. Human behavioral data is expensive, human thought processes are mostly hidden, and black-box models trained only on surface text struggle to generalize structurally.

In this new regime, cognitive models are no longer competing with statistical learners as end-to-end solvers. Instead, they are returning from the **inside out** across the modern LLM stack:

1. **Weights (Distillation & Behavioral Tuning):** Baking structured, human-like priors and error patterns into model parameters before fine-tuning on scarce human data.
2. **Rollout (Prompting & Test-Time Scaffolds):** Structuring single-pass reasoning around explicit cognitive behaviors (verification, backtracking, subgoal decomposition, assumption-challenging).
3. **System (Agent Harnesses):** Organizing memory, impasses, and control loops using battle-tested cognitive architectures rather than ad-hoc prompt chains.

Before looking at how each layer works in practice, it helps to answer a foundational question: *what do simplified models of the mind actually buy us that a frontier transformer does not already have?*

---

## 2. Why Bother? Three Structural Gains of Cognitive Models

### 2.1 Cheap Access to Latent Thought
Suppose you want an LLM to simulate a struggling middle-school math student, predict how a user will misinterpret an interface, or model how a human negotiates under ambiguity. You immediately hit a two-sided data bottleneck:

- **Human data is expensive:** Collecting fine-grained behavioral trajectories from real people—especially across edge cases or developmental stages—is slow and costly.
- **Human thought is latent:** Even when you have human data, you usually observe only the *surface output* (a final answer, a click, a wrong choice). The intermediate mental steps that produced that output—which subgoal was dropped, which misconception fired—remain hidden unless you run expensive think-aloud protocols.

Cognitive models invert this problem. Because a cognitive model is an **executable specification of latent thought**, it lets us sample step-by-step reasoning trajectories—including realistic, systematic human errors—at near-zero marginal cost. In practice, these executable models usually take symbolic or probabilistic-program form—not because the brain is a LISP machine, but because symbolic abstractions are the cleanest way to write down an explicit hypothesis about hidden mental states. Unlike classic neurosymbolic systems—which outsource truth to a formal solver—these models act as approximate theories of mind whose value lies in structural priors rather than logical perfection.

### 2.2 Explicit Process and Mechanistic Legibility
Unlike an opaque neural network that maps inputs to tokens through dense matrix multiplications, a cognitive model enforces an **explicit process bottleneck**: discrete mental states, working-memory buffers, belief updates, or utility trade-offs. Even when simplified, that explicit structure gives cognitive models **mechanistic legibility** and turns black-box guesswork into **compositional thought experiments**.

With a cognitive model, you can isolate and toggle a single mechanism—such as dropping a carry digit under working-memory load, shifting a listener's cost prior, or forcing a verification step before branching—and observe whether that specific mechanism drives the behavior you care about. With an end-to-end neural network, you cannot cleanly ablate an individual cognitive step without retraining or guessing at prompt phrasing.

### 2.3 Introspective Plausibility and Face Validity
Every cognitive model is an idealization—a Bayesian concept-learning model assumes neat hypothesis spaces, and a production system reduces working memory to discrete slots. Yet those primitives—goals, working-memory limits, beliefs, utilities—align closely with how we experience our own thinking.

That alignment gives cognitive models **face validity** and **introspective plausibility**. When we inspect a cognitive model's trace, its steps make immediate human sense. Even when the model is only an approximation, that shared conceptual vocabulary helps researchers spot failure modes quickly, design targeted interventions, and explain why a system behaves the way it does.

---

## 3. The Inside-Out Stack: Three Layers of Cognitive Integration

If cognitive models are no longer end-to-end solvers, where do they plug into a modern LLM stack? Moving from the inside of the model outward—from **weights**, to the **inference rollout**, to the **outer system harness**—cognitive models shape behavior at three distinct layers.

### Layer 1: Weights — Cognitive Distillation & Behavioral Tuning
At the deepest layer, we use cognitive models to reshape the model's **parameter priors** before it ever sees a user prompt.

Frontier models aligned via RLHF are heavily biased toward acting like a single, hyper-competent assistant. When a task requires inhabiting a **non-standard cognitive distribution**—such as normative belief updating under uncertainty or simulating how a novice makes systematic mistakes—prompting alone rarely overrides those baked-in defaults. The solution is a two-stage training recipe: **use a cognitive model as a synthetic teacher first, then fine-tune on real human data.**

- **Bayesian Teaching:** Qiu et al. [1] show that LLMs often fall short of normative Bayesian belief updating in multi-turn interactive settings, defaulting to crude heuristics. By training LLMs to mimic the probabilistic belief-updating trajectories of an optimal Bayesian model on synthetic tasks, models internalize structured probabilistic reasoning that generalizes out-of-domain to new interactive tasks.
- **Bayesian Distillation with Behavioral Tuning (BBT):** Lake, Jagadish, and Jiang [2] formalize the middle ground between rigid Bayesian models and overly flexible neural networks. In BBT, a neural network is first trained on synthetic data sampled from a Bayesian cognitive model—instilling structured hypothesis spaces and inductive biases—and then fine-tuned on empirical human behavior to capture the heuristics and systematic deviations that break simple modeling assumptions.
- **Cognitive-Prior Student Simulation:** We see the same dynamic in educational AI. In *Modeling Student Arithmetic Reasoning by Distilling Cognitive Priors into Language Models* [3], distilling explicit symbolic cognitive traces—capturing step-by-step arithmetic procedures and classic student mal-rules—into an LLM prior to fine-tuning on real student responses substantially improves the model's ability to simulate authentic student errors when human data is scarce. Even though the symbolic cognitive model is an idealized approximation, it supplies the structural scaffolding that real behavioral data refines.

### Layer 2: Rollout — Prompting & Test-Time Cognitive Scaffolds
Moving outward from weights to **single-pass inference**, we can treat cognitive process theories as structural templates for test-time token rollouts.

Chain-of-Thought [4] and Tree of Thoughts [5] were early steps in this direction, approximating serial working memory and deliberate search over intermediate states. More recent work shows that *which* cognitive behaviors appear inside a rollout matters far more than raw token count:

- **Specific Cognitive Habits Drive Self-Improvement:** In *Cognitive Behaviors that Enable Self-Improving Reasoners* ("Four Habits of Highly Effective STaRs"), Gandhi et al. [6] show that base models improve under reinforcement learning when their traces exhibit four classic problem-solving behaviors: **verification**, **backtracking**, **subgoal setting**, and **backward chaining**. Remarkably, priming models with traces that exhibit proper cognitive structure *even when the final answer is wrong* unlocks RL gains comparable to training on correct solutions—proving that explicit cognitive process scaffolds generalization.
- **Metacognitive Interventions ("Think Again"):** Humans rarely solve hard problems in a single uncritical pass; we monitor our own assumptions and deliberately challenge premature hypotheses. Recent agentic harnesses operationalize this metacognitive loop directly: Gupta, Ma, and Bhathal [7] introduce *Think Again*, a harness that periodically interrupts autonomous ML research agents to challenge a central assumption in their current approach and implement an alternative architecture, breaking local-optima fixation and broadening exploration.
- **Pragmatic Recursive Reasoning:** In multi-turn dialogue and collaborative tasks, **Rational Speech Acts (RSA)** [8] formalizes how speakers and listeners recursively model each other's beliefs and utterance costs—a framework increasingly adapted into pragmatic prompting and reranking pipelines to resolve underspecified user intent.

### Layer 3: System — Agent Harnesses & Cognitive Architectures
At the outermost layer, modern "harness engineering" is quietly rediscovering 40 years of cognitive architecture research.

When developers wrap an LLM in a persistent agent loop—adding scratchpads, vector stores, reflection triggers, and tool routers—they are building ad-hoc versions of **ACT-R** or **Soar**. Sumers et al. [9] made this lineage explicit with **CoALA (Cognitive Architectures for Language Agents)**, mapping LLM agents onto classic production-system components:

- **Modular Memory:** Separating **working memory** (the active context window) from **long-term memory**—partitioned into **episodic** (past interaction trajectories), **semantic** (world facts and retrieved knowledge), and **procedural** (code, prompts, and learned skills).
- **Structured Action Space:** Distinguishing *internal* cognitive actions (retrieval, reasoning, planning) from *external* grounding actions (API calls, environment execution).
- **Decision-Making Cycles:** Framing agent execution as an explicit propose–evaluate–select loop with impasse detection rather than an unstructured stream of tokens.

As agent harness benchmarks increasingly show, swapping the outer control semantics often moves task performance as much as upgrading the underlying foundation model. Cognitive architectures give us a principled design vocabulary for building those harnesses instead of reinventing memory and control loops from scratch.

---

## 4. Looking Ahead: Four Frontier Problems

Researchers are already building early prototypes across human simulation, budget-aware reasoning, and test-time scaling—yet each area hits a concrete bottleneck where cognitive models provide the missing structure:

### 1. Breaking the Fidelity–Diversity Trade-off in Human Simulation
Persona prompting and demographic conditioning can make an LLM sound plausible in single turns, yet population-level evaluations reveal a stubborn **fidelity–diversity trade-off**: pushing a model to match individual persona traits more closely often collapses population-wide variance into caricatures, while simulated novices still suffer from *competence leakage*—accidentally deploying frontier-level knowledge they are supposed to lack. Separating persona priors, latent knowledge states, and surface style without collapsing distributional variance remains an open problem.

### 2. Bridging Cognitive Asymmetry in Human–AI Interaction and Scalable Oversight
Why should we explicitly model human cognitive constraints when frontier LLMs are no longer bound by them? The answer lies in **cognitive asymmetry**—every time a frontier model collaborates with a person or submits work for human review, two radically mismatched minds have to interface. Humans have narrow working-memory capacity, finite attention, and systematic judgment biases, whereas AI systems can generate sprawling plans, dense codebases, and multi-page arguments in seconds. In **human–AI interaction**, ignoring the human's cognitive bottleneck produces information overload and cognitive off-loading rather than genuine complementarity. In **scalable oversight**, that same asymmetry is dangerous: a human judge cannot reliably verify or catch subtle flaws in a superhuman output that exceeds their working-memory budget. Explicitly modeling human cognitive limits lets AI systems adaptively decompose explanations, surface load-bearing assumptions, and structure outputs into human-verifiable steps.

### 3. Efficiency Through Bounded Rationality
Frontier reasoning models and long-context agents are extraordinarily energy- and compute-hungry, routinely burning thousands of tokens "overthinking" routine steps or dragging irrelevant context through every forward pass. Yet we do not want efficiency that simply makes models less capable—we want **frontier capability under strict compute budgets**. Biological intelligence solved this exact problem under severe metabolic constraints: rather than brute-forcing every branch, human cognition relies on **resource-rational** mechanisms—satisficing stopping rules, selective attention, chunking, and forgetting curves—that allocate deep deliberation only when expected utility outweighs computational cost. Importing those bounded-rational control policies into LLMs offers a principled path to slashing token and energy consumption while preserving—or even improving—peak accuracy.

### 4. Scaling Cumulative Discovery and Long-Arc Epistemic Cognition
Single-episode cognitive habits—step-by-step decomposition, local verification, and short-horizon backtracking—have largely already been absorbed into modern reasoning models. The real frontier lies beyond isolated tasks: **scaling the cognitive processes behind multi-month research programs, paradigm shifts, and cumulative knowledge building**. In science and engineering, human progress depends on higher-order epistemic habits—distilling dead ends into structured negative results, recognizing when an entire framing has stagnated, recombining concepts across distant subfields, and ratcheting discoveries across generations of inquiry. Yet individual humans are severely bottlenecked by reading bandwidth, memory decay, and entrenched disciplinary priors. Formalizing those cumulative, hypothesis-driven cognitive processes inside AI agents opens up a qualitatively new scale: systems that do not just solve one benchmark prompt at a time, but maintain a living intellectual history and drive coherent, long-arc research directions.

---

## Closing

Early AI researchers tried to build intelligence by writing down complete theories of the mind by hand, and data-driven machine learning proved them wrong. Today, it is tempting to swing to the opposite extreme—assuming that scale alone eliminates any need for explicit models of cognition.

We do not need cognitive models to be complete or exact for them to matter. Because they make latent thought explicit, encode human inductive biases, and formalize the control loops of bounded agents, simplified cognitive models remain one of our sharpest tools for shaping how frontier LLMs think, learn, and interact with people.

---

## References

[1] Qiu, L., Sha, F., Allen, K., Kim, Y., Linzen, T., & van Steenkiste, S. (2026). Bayesian teaching enables probabilistic reasoning in large language models. *Nature Communications*, 17, 1238. `arXiv:2503.17523`

[2] Lake, B. M., Jagadish, A. K., & Jiang, G. (2026). More accurate behavioral predictions with hybrid Bayesian-connectionist models. *arXiv preprint* `arXiv:2608.22154`.

[3] Gupta, M., Shin, C., Lake, B. M., & Kwan, T. (2026). Modeling Student Arithmetic Reasoning by Distilling Cognitive Priors into Language Models. *Preprint*.

[4] Wei, J., Wang, X., Schuurmans, D., Bosma, M., Ichter, B., Xia, F., Chi, E., Le, Q., & Zhou, D. (2022). Chain-of-Thought Prompting Elicits Reasoning in Large Language Models. *Advances in Neural Information Processing Systems (NeurIPS)*.

[5] Yao, S., Yu, D., Zhao, J., Shafran, I., Griffiths, T. L., Cao, Y., & Narasimhan, K. (2023). Tree of Thoughts: Deliberate Problem Solving with Large Language Models. *Advances in Neural Information Processing Systems (NeurIPS)* / `arXiv:2305.10601`.

[6] Gandhi, K., Chakravarthy, A., Singh, A., Lile, N., & Goodman, N. D. (2025). Cognitive Behaviors that Enable Self-Improving Reasoners, or, Four Habits of Highly Effective STaRs. *arXiv preprint* `arXiv:2503.01307`.

[7] Gupta, U., Ma, A., & Bhathal, T. (2026). Think Again: Self-challenging Interventions for Autonomous ML Research. *arXiv preprint* `arXiv:2612.01040`.

[8] Frank, M. C., & Goodman, N. D. (2012). Predicting pragmatic reasoning in language games. *Science*, 336(6084), 998.

[9] Sumers, T. R., Yao, S., Narasimhan, K., & Griffiths, T. L. (2024). Cognitive Architectures for Language Agents. *Transactions on Machine Learning Research (TMLR)* / `arXiv:2309.02427`.