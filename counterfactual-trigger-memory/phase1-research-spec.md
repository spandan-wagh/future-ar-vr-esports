# Phase 1: Experimental Protocol for Counterfactual Trigger Memory

**Working title:** Counterfactual Validation of Conditional Social Memory Under Bounded Memory Constraints  
**Research question:** Can bounded memory preserve context-dependent social behaviour and support appropriate belief revision under sparse, ambiguous, and contradictory interaction evidence, particularly when different causal histories should produce different future decisions?  
**Status:** Research hypothesis. No novelty or efficacy claim has been established.  
**Scope:** Research protocol only. No CTM implementation, full simulator, optimization, or experiment is authorized by this document.

## Purpose and falsifiability

The candidate claim is that an explicit conditional representation of social causal histories might improve held-out decisions over simple memory at equal resource budgets. The experiment must also permit the conclusion that scalar trust, a multi-domain trust vector, an event log, or decision-conflict partitioning is sufficient. Counterfactual validation and causal representation are separate interventions and must be ablated separately.

The literature already contains close mechanisms: decision-preserving compression (DeMem), counterfactual context-dependent post-retrieval memory use (MemAdapter), verified counterfactual corrections with applicability conditions (COUNTERMEM), and proactive self-probing and repair (MemDream). The potential distinction—social causal attribution and belief revision under finite resources—remains unverified and may not constitute a contribution. See [related-work verification](research/related_work_verification.md).

## Two decision gates

- **Gate A, feasibility:** determines whether a rigorous question can be run. It authorizes only a minimal deterministic simulator and diagnostic baselines. It does not authorize CTM.
- **Gate B, empirical justification:** determines whether more expressive conditional causal memory is warranted. It requires practical, reproducible held-out gains over the multi-domain vector and faithful resource comparison. It is pending until experiments have been run and reviewed.

Full criteria and pass/fail/inconclusive outcomes are in [decision gates](research/decision_gates.md).

## Protocol components

- Mathematical environment, observable-evidence reference policy, assumptions, and hand-checkable examples: [reference policy specification](research/reference_policy_spec.md).
- Serialized memory, temporary memory, operation proxies, and budget matching: [resource accounting](research/resource_accounting.md).
- Frozen ontology, matched diagnostic families, and held-out split design: [scenario matrix](research/scenario_matrix.md).
- Primary-source versions, reported methods/results, limits, and overlap: [related-work verification](research/related_work_verification.md).
- Evidence interpretation versus representation and the proposed secret-disclosure collision: [diagnostic identifiability](research/diagnostic_identifiability.md).
- Independent posterior, utility, sensitivity, lifecycle, and byte audit: [diagnostic audit](research/diagnostic_audit.md).

## Pre-registration and unresolved choices

Do not select a practically meaningful effect, harm tolerance, calibration tolerance, validation-cost cap, or vector-equivalence margin after observing results. These thresholds remain **unresolved** pending (a) stakeholder-approved social-loss scales, (b) a prospective power analysis, and (c) target resource limits. The corrected witness still collides for the registered P(D)-per-domain state, but the vector's correct action is entrust for both histories. The primary reference actions remain H1 entrust / H2 withhold. A stronger three-cause vector also preserves the distinction. Gate A is **not ready to pass** until the synthetic channel/rewards, lifecycle, vector family, byte cap and power plan are reviewed and frozen. Gate B is **pending**.

## Stop / continue summary

If scalar trust fails but the vector succeeds, test whether any residual within-domain distinction remains; absent one, stop the architecture claim. If the vector fails on a confirmed diagnostic and a conditional method improves held-out regret under both budgets, proceed to a separately reviewed CTM design. If candidate gains disappear on held-out combinations, treat them as generalization failure. If costs exceed caps, report the frontier and do not claim equal-budget superiority. If the simulator or reference policy fails checks, repair the foundation before interpreting memory comparisons. Equivalence within a pre-registered margin is a stop condition for added complexity; intervals crossing both benefit and equivalence regions are inconclusive.

## Primary-source status

The papers were checked at the versions and sections listed in the source ledger. DeMem v1 and MemDream v1 explicitly study decision-aware bounded state compression and proactive repair respectively; COUNTERMEM is marked published at ICLR 2027 on its arXiv PDF; MemAdapter v2 remains labelled a preprint. Active Dreaming Memory could not be verified from the publisher-hosted full text through available access, so no detailed mechanism/effect claim should be used until that is resolved. MemoryRepository's IEEE page was inaccessible beyond metadata; verify its full method and evaluation before relying on implementation details. These access limits materially constrain any novelty assessment.
