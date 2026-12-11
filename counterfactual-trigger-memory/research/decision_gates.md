# Decision gates

## Gate A — experimental feasibility

**Question:** Can the research question be investigated with interpretable, reproducible comparisons? Passing authorizes only the minimal simulator and diagnostic baselines, not CTM.

### Required checks

1. Hidden state W and observation history O are distinct; tested methods receive only observable records.
2. A declared generative model maps latent intent/mechanism to events, reports, reliability, and delays.
3. Reference policy uses posterior beliefs conditioned only on observations and the declared model, with deterministic tie breaks; hand calculations agree.
4. Scenario generator, matched pairs, train/validation/test factors, seeds, and split IDs are frozen before outcomes.
5. Scalar, domain-vector, event-log, and partition baselines have deterministic update/decision implementations; the candidate is specified sufficiently to compare but not implemented as full CTM.
6. Persistent bytes, temporary memory, update/validation/decision compute are logged separately; budget levels and proxy are frozen.
7. At least one within-domain matched contrast gives the methods a chance to disagree while exposing no latent truth.
8. Prospective power/scenario-count plan and all numerical thresholds have been approved before pilot outcome inspection.
9. The baseline family is operationally registered, including the mandatory nine-score causal vector, event log and candidate, with a declared policy for DeMem feedback availability.
10. All resource caps, wire-format sizes, 4 KiB temporary-memory caps, validation budgets, and exact counters are frozen and pass the hand-checkable instrumentation fixtures in resource_accounting.md.
11. The four confirmatory contrasts are mapped and preregistered: nine-score vs one-score, conditional vs nine-score, conditional vs event log, and validation-on vs validation-off.

### Outcomes

- **Pass:** all checks documented, hand calculations independently verified, and pilot parameters/budgets frozen. Implement the minimal simulator and diagnostic baselines only.
- **Fail:** leakage, invalid reference policy, non-reproducible splits, impossible accounting, or no observable diagnostic distinction remains after one protocol repair cycle. Stop and redesign; do not interpret model scores.
- **Inconclusive:** any required check lacks evidence (current status), or hand examples / operation proxy / power plan remain unresolved. No experiment using confirmatory language; resolve missing items first.

**Current status: INCONCLUSIVE / NOT READY TO PASS.** Concrete proposed values and operational baselines now exist in the [baseline registry](baseline_registry.md), [resource accounting](resource_accounting.md), and [Gate A parameter register](gate_a_parameter_register.md), but no values are approved. Wire formats and counters have not been instrument-checked; the scenario manifest/hash and reward-feedback choice remain to be frozen; and the revised blinded sample-size rule and decision thresholds remain proposed.

## Gate B — empirical justification

**Question:** Do data justify additional conditional causal memory machinery?

### Required evidence

1. Multi-domain vector (mandatory strong baseline) has a pre-specified failure on within-domain causal distinction, not attributable to budget, defect, inaccessible evidence, or reference-policy error.
2. Conditional candidate meets the registered noninferiority/superiority rule against each comparator using the corrected interval, with the resource rule passed for any efficiency claim.
3. Harmful-decision increase and calibration degradation remain within pre-registered limits.
4. Result meets the dimension-by-dimension resource rule at equal caps; otherwise report a trade-off, not efficiency. Validation calls remain a separate cost axis.
5. Direction and practical size reproduce across paired scenarios/seeds and held-out causal/event/evidence combinations.
6. Ablations identify whether benefit comes from conditional representation, provenance, or counterfactual validation.

### Outcomes

- **Pass:** every required condition is met; a full architecture proposal may be submitted for separate authorization/review.
- **Fail / no justification:** vector is practically equivalent within its pre-registered margin, conditional candidate fails to improve, harms exceed limits, or gain is only in-distribution / over budget. Stop CTM-specific development or reformulate the scientific question.
- **Inconclusive:** uncertainty spans both meaningful benefit and equivalence/harm boundaries, low power, seed instability, or unresolved implementation/reference validity. Increase evidence only under a revised, pre-registered plan.

**Current status: PENDING; no experiments have been run.**

## Three distinct claims and their evidence

1. **Representation limitation:** a specified fixed-semantic one-score-per-domain vector maps two observable histories to one state although reference actions differ. A valid paired witness supports this narrowly; it does not establish that every three-number encoding/update family is inadequate. Cause-probability and fixed-action-value vectors are explicit stronger alternatives.
2. **Conditional preservation:** a conditional or three-cause-per-domain representation preserves the distinction within a specified serialized byte budget. A witness and byte audit establish feasibility only, not empirical advantage.
3. **Candidate-method advantage:** the candidate improves held-out decisions over strong alternatives, including three-cause-per-domain probability and fixed-action-value vectors, at matched bytes and validation compute. Requires paired experiments and practical-effect threshold.
4. **Counterfactual-validation advantage:** validation-on improves over the *same conditional representation* with validation-off under matched total compute, without harmful-decision/calibration regression. Requires a factorial ablation and held-out consolidation cases. Candidate-vs-vector performance does not establish this claim.

Design A (common non-posterior evidence-feature layer) is primary for Claims 1 and 2 because it controls evidence interpretation while preserving storage differences. Design B (method-specific interpretation of the same raw observations) is secondary and estimates whole-method performance, not an isolated representation effect.

**Diagnostic status:** proposed channel gives an exact state collision for the registered P(D)-per-domain vector; corrected H1/H2 reference actions are entrust/withhold. Off-equal-LR robustness is a separate stratum where the vector score separates; its H2 action matches the reference at k=1.5, 2, and 4, while the reference action split persists across the grid. The nine-score vector preserves the distinction at 64 B with one evidence root and is a required primary comparator. The conditional one-key candidate is 60 B; it has no assumed efficiency advantage. Do not count Gate A passed until researcher approvals, wire-format/counter validation, split manifest and reward-feedback choice are complete.

## Preregistered comparisons and stop conditions

1. **Representation sufficiency:** compare one-score/domain to nine-score D/C/A-per-domain at equal B, V=0, on held-out combinations. The .02 margin defines practical superiority and equivalence. If the simultaneous CI for nine-score minus one-score lies entirely within [−.02,+.02], the simpler projection is sufficient for this design and conditional architecture work stops; otherwise use the registered superiority and inconclusive rules.
2. **Conditional efficiency:** compare candidate separately with nine-score vector and event log at matched B and V=0. At B=192, candidate must be noninferior within .02 versus both comparators and meet the resource rule: at least one 95% simultaneous lower bound on saving across six dimensions (including resident peak bytes) and two comparators is ≥10%, and every lower bound on saving is >−5%. If not, it has not earned an efficiency claim.
3. **Validation value:** compare the same candidate V=4 to V=0 at matched B. Practical superiority requires the simultaneous CI upper bound for V4−V0 regret to be below −.02 and the +.01 harm guardrail to pass; report validation cost separately. A CI entirely inside [−.02,+.02] supports equivalence; otherwise, if neither superiority nor equivalence is established, classify as inconclusive.

Statistical assumptions, sample count, confidence interval/test, multiplicity and thresholds remain **proposed** in the parameter register and require explicit approval. Gate A passing authorizes only the minimal simulator/diagnostic baseline work; it does not pass Gate B or authorize full CTM.

## Explicit continuation rules

- Scalar fails, vector succeeds: characterize residual causal distinctions; if none, stop the causal-memory claim.
- Vector fails a verified within-domain diagnostic: test conditional representation on that diagnostic and held-out combinations.
- Candidate wins in decisions but exceeds storage/validation caps: report the performance-cost frontier; Gate B does not pass.
- In-distribution gains disappear on held-out combinations: classify as poor generalization/overfit; Gate B fails or remains inconclusive according to intervals.
- Reference policy/world model is unreliable: stop, repair foundation, regenerate preregistration before comparisons.
- Candidate and vector fall within the pre-registered equivalence margin: reject added complexity as unjustified.


## Final Gate A thresholds and audit status (proposed)

The confirmatory family contains four regret contrasts: C1 nine-score minus one-score; C2a conditional minus nine-score; C2b conditional minus event log; C3 validation-on V4 minus validation-off V0, with V counting complete merge-continuation probes. Use Holm-adjusted two-sided tests at familywise α=.05 and Bonferroni simultaneous 98.75% CIs. Simultaneous confidence-interval decision rules determine whether preregistered claims pass. Holm-adjusted p-values are supplementary inferential results and cannot independently convert an inconclusive confidence-interval result into a passing claim. With d=candidate regret−comparator regret, upper CI <0 is statistical superiority, upper CI <−.02 is practically meaningful superiority, upper CI <+.02 is noninferiority, and both bounds strictly within [−.02,+.02] establish equivalence. A non-significant result is not equivalence. The +.01 harm guardrail requires one-sided 98.75% upper bound for the harmful-decision-rate difference <+.01; a lower bound >+.01 fails, otherwise a crossing interval is inconclusive.

Conditional efficiency additionally requires one 95% simultaneous lower bound for percent saving ≥10% across six dimensions and two comparators, including resident peak bytes, and all lower bounds on saving >−5%; zero baseline means no increase. Use family-stratified paired-template bootstrap and report each counter separately. Temporary-memory caps are hard feasibility checks. This rule implies the proposed 148 B conditional state is not efficient against the proposed 120 B nine-score state on storage alone (23.3% larger); no compute reduction can conceal that regression. The estimates remain unchanged pending actual serialization verification.

Power arithmetic: at two-sided α=.0125, 90% power and Δ=.02, paired SD=.10/.20/.30 require approximately 358/1,429/3,214 independent template pairs. N=2,500 gives about 80% power at SD=.30. The proposed blinded adjustment begins after 2,500 units, computes only the maximum sample variance over five families and four registered paired contrasts while arm names remain hidden; no signed means, contrast estimates, ranks, or directions are released. It increases N in balanced family blocks to at most 3,250. If calculated N exceeds the cap, mark that contrast underpowered/inconclusive. Equivalence requires the interval rule above; low power or interval overlap is inconclusive.

Instrument readiness is **not verified**. The serialization lengths, resident and temporary high-water marks, update idempotence/retraction, retrieval visitation, and validation probe/query-state/action/primitive counters in resource_accounting.md must be run against actual instrumentation before Gate A can pass. No such tests or experiments were run for this audit.
