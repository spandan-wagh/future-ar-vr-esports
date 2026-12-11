# Related-work verification ledger

Checked 7 Dec 2026 against primary full text where access permitted. This is a targeted mechanism review, not a systematic review. Publication status reflects retrieved versions; recheck before submission.

## DeMem

**Source/version:** Zou et al., *Remember the Decision, Not the Description: A Rate-Distortion Framework for Agent Memory*, arXiv:2605.10870v1, 11 May 2026, 51-page preprint. [PDF](https://arxiv.org/pdf/2605.10870). Inspected §§3–4, Appendix C, D.5–D.11, E, and F (scope/limitations).

**Actually proposes:** a decision-centric rate-distortion formulation and learner with K runtime states. Online history-query contexts route to slots; empirical reward/action statistics support UCB and confidence-certified decision conflict. At doubling epoch boundaries it constructs a cannot-link graph from lower bounds on pairwise decision distances and uses threshold search plus degeneracy-based greedy coloring to yield at most K colors. This relation is one-sided: missing edge does not certify whole-cluster compatibility. It also has a separate cluster-radius certificate. Synthetic setting is a decoupled bandit; conversation benchmarks use answer-conflict criteria.

**Demonstrates:** theoretical regret/distortion bounds under stated assumptions; empirical gains in its synthetic diagnostics and conversational benchmarks. It reports runtime slot budget, not a universal equal-byte or full update-compute accounting for unlike memory representations.

**Does not establish:** preservation of latent social intent, causal attribution, or belief revision under uncertain/correlated testimony; nor superiority over a purpose-built domain trust vector in this simulator.

**Overlap / implication:** decisional distinctions, bounded states, confidence-based separation, and online refinement are prior art. This is the strongest reactive decision-preservation baseline. Proposed implementation must be called a “DeMem-style adaptation,” not a reproduction: use the certificate/partition idea, but the social simulator's reward oracle and action set differ from their bandit/context settings. Fully faithful regret guarantees cannot be claimed. Primary text: §4 and App. C.2, C.4, D.11, E.1, F.

## MemAdapter

**Source/version:** Ning et al., *MemAdapter: Counterfactual Adaptation Against Memory-Induced Sycophancy*, arXiv:2610.05162v2, 16 Nov 2026, PDF labels it “Preprint.” [PDF](https://arxiv.org/pdf/2610.05162). Inspected abstract/intro, framework §§2–3, Appendix A, D and limitations/discussion.

**Actually proposes:** post-retrieval method: Counterfactual Induction discovers conditional risk of retrieved memories; Context-Aware Reflection calibrates influence given task/evidence; Evidence-Based Reasoning grounds generated response and support trace. It leaves upstream memory construction and retrieved set unchanged. LLM-based reflective components are not a compact persistent-memory representation.

**Demonstrates:** evaluates memory use on MemSyco-Bench, PersistBench, MemTrapBench and reports improved reliability; preliminary analysis gives examples where correct/relevant memories can still impair accuracy. It studies response use, not online social relationship state under byte caps.

**Does not establish:** bounded persistent memory, causal social belief updating, reliability under a deterministic Bayesian oracle, or cost parity with structured non-LLM methods. Its additional reasoning and latency are relevant cost dimensions.

**Overlap / implication:** conditional, counterfactual assessment of memory influence is already explicit; “context-dependent counterfactual memory use” is not new. Potential difference is when the system changes consolidated state under bounded bytes rather than post-retrieval response influence. That distinction needs direct experiments, not wording.

## COUNTERMEM

**Source/version:** Pu, Tang & Zhang, *COUNTERMEM: World-Model-Verified Counter-Factual Memory for Language Agents*, arXiv:2609.31874v1, 25 Sep 2026; PDF says “Published as a conference paper at ICLR 2027.” [PDF](https://arxiv.org/pdf/2609.31874). Inspected method, experiment, Appendix A limitations, B construction/retrieval, E.2 common budget.

**Actually proposes:** after a failed decision, proposes local alternatives and checks them from copied/reset state using executable world-model checks. Admits improved contrast records with evidence, scope/conditions and action contrast. A trained selector chooses one retrieved record or skips. Memory and policy are frozen for held-out evaluation.

**Demonstrates:** benchmark improvements across 12 settings/six domains as reported in the paper; component ablations show verification/persistence matter and mismatched records can reverse gains. Limitations explicitly require executable checks and reset/copy semantics; task-run tokens, calls, retrieval overhead are distinct and do not alone prove total training/runtime/financial cost.

**Does not establish:** epistemic truth for ambiguous social causes, unobservable intent verification, or NPC relationship calibration. Its executable outcome checks differ materially from social evidence inference.

**Overlap / implication:** counterfactual evaluation, verified corrections, applicability conditions, and held-out reuse already exist. Novelty cannot be “store counterfactual corrections with conditions.” Potential research asks how to represent uncertain social attribution where the simulator can score truth but a realistic NPC cannot observe it. App. E.2's common token budget is not directly comparable to exact serialized bytes; use its methodology as context, not proof of resource equivalence.

## MemDream

**Source/version:** Lu et al., *Remember Before You’re Asked: MemDream for Self-Probing Memory Evolution*, arXiv:2609.34545v1, 28 Sep 2026. [PDF](https://arxiv.org/pdf/2609.34545). Inspected framework §§3–4 and experiment section.

**Actually proposes:** offline dream cycles with Dreamer probes, Analyst diagnoses, Consolidator repairs a memory graph; learned GRPO repair choices; soft, reversible decay. The objective is improving retrieval/answer performance before real query failures.

**Demonstrates:** reports results on LoCoMo and MemoryAgentBench. It concerns information accessibility and graph repair, not a finite-state NPC belief system.

**Does not establish:** causal attribution or equal-byte comparison to scalar/vector state. Its offline LLM agents, learned adapters, and graph operations bring nontrivial compute/storage accounting.

**Overlap / implication:** proactive tests and repair before observed query failure are prior art. Any CTM distinction must be the decision-relevant social causal/belief task and budgeted quantitative benefit, not “proactive memory validation.”

## Active Dreaming Memory

**Source/status:** Vali, *Active Dreaming Memory: Biologically-Inspired Episodic Consolidation for Lifelong Learning in Autonomous Agents*, EngrXiv preprint DOI 10.31224/5919, posted Dec 2025. [EngrXiv record](https://engrxiv.org/preprint/5919). The publisher PDF endpoint was inaccessible in this review; secondary indexed text is not an adequate substitute for method verification.

**Verified:** existence/title/preprint status and abstract-level claim of synthetic-scenario counterfactual verification before long-term rule insertion.

**Not verified:** algorithm, exact validation trigger/procedure, experiments, baselines, costs, limitations, or reported effect sizes. Do not repeat performance claims or assert detailed mechanism as fact until primary full text is obtained and reviewed.

**Overlap / implication:** even abstract-level stated validation-before-insertion closely overlaps the broad proposed mechanism. This unresolved source may materially weaken novelty; Gate A literature closure requires primary PDF access.

## MemoryRepository for AI NPC

**Source/status:** Zheng et al., “MemoryRepository for AI NPC,” IEEE Access 12 (2024), 62581–62596, DOI 10.1109/ACCESS.2024.3393485. [DOI record](https://doi.org/10.1109/ACCESS.2024.3393485). IEEE full page blocked by access check in this review; indexed metadata/abstract and source repository surfaced, but full primary verification incomplete.

**Verified at abstract/record level:** AI NPC use case; short-/long-term memory, forgetting/summarization and retrieval; game-oriented conversational evaluation is described.

**Not verified here:** precise update/renewal equations, all experimental setup details, baseline fairness, or limitations. Do not depend on details from secondary excerpts.

**Overlap / implication:** establishes the NPC long-term memory application as prior work, but available evidence does not show a controlled bounded-budget test of conditional causal social belief. Obtain full text before publication.

## Gap assessment

The very broad novelty formulations are already substantially covered: bounded decision-aware compression (DeMem), counterfactual context-conditioned memory influence (MemAdapter), verified counterfactual corrections with reuse scope (COUNTERMEM), and proactive self-probing memory repair (MemDream). A possible narrower empirical question remains: whether source-aware uncertainty about causal social histories requires more than an equally budgeted domain vector for held-out within-domain decisions. This has not been verified as novel, and could be subsumed by a decision partition or a carefully updated vector. Active Dreaming Memory full text and MemoryRepository methods remain access gaps. Recommend presenting this as a comparative diagnostic question, not a method novelty claim, until a broader systematic search and full-source verification are complete.
