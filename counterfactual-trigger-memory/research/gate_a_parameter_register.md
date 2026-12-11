# Gate A parameter register (proposed; no items approved)

This register is a concrete preregistration proposal, not a claim of stakeholder approval. “Approval required” names who must decide; every row remains **Proposed** until explicitly accepted. Synthetic assumptions can be approved by the researcher. Deployment constraints require deployment-owner information that is not available here.

| Decision | Recommended value | Rationale | Sensitivity | Approval required | Status |
|---|---|---|---|---|---|
| Latent causes and priors | D/C/A; per-domain (.25,.25,.50) | Preserves the audit witness and sums to one | Sensitivity priors (.20,.30,.50), (.30,.20,.50) | Researcher: synthetic assumption | Proposed |
| Report likelihood channel | Across all five families/domains: report_accident (.32,.08,.60), report_coercion (.16,.60,.02), other (.52,.32,.38), ordered D/C/A; one public class r1 | Reuses one valid finite CPT; allows paired composition tests | Separate off-equal-LR k-grid; no ecological claim | Researcher: synthetic assumption | Proposed |
| Reward table | Secrets focal `(-8,-4,+6)`; combat `(-10,-4,+4)`; facts `(-6,-2,+8)`; each cautious action `(0,0,0)` | Each row has 14-unit cause-outcome range but different domain stakes; all are synthetic | ±20% independent reward magnitudes per row | Researcher: synthetic assumption; external stakeholder only if interpreted as human harm scale | Proposed |
| Reliability/source model | One public class r1; channel table already conditions on it | Avoids double reliability weighting and duplicate evidence | No second class in this pilot | Researcher: channel assumption | Proposed |
| Same-root correlation | One evidence item per root; exact duplicates are idempotent; nonidentical same-root bundles are excluded; explicit retraction removes the root | Finite, auditable dependence rule without inventing a joint CPT | Broader correlated bundles are a later study, not a pilot sensitivity | Researcher | Proposed |
| Common evidence design | Design A, shared tuple with per-item three-cause likelihood and public metadata | Isolates storage/consolidation while matching evidence | Design B secondary whole-method comparison | Researcher | Proposed |
| Memory lifecycle | Update on O; clear O/scratch; decision sees M and q only | Prevents silent raw-history access | Current-observation arm deferred | Researcher | Proposed |
| Temporary memory caps | 4 KiB update, 4 KiB decision for all methods | Small, measurable engineering bound; not deployment-derived | 1 KiB and 16 KiB sensitivity if 4 KiB blocks a method | Deployment owner if operationally binding; otherwise researcher | Proposed |
| Per-method scratch targets | No memory 64 B; scalar 128 B; one-score 160 B; nine-score 192 B; event log 256 B; DeMem 1 KiB update/256 B decision; conditional 512 B update/1 KiB validation/256 B decision; fixed-Q 128 B | Streaming algorithms under the common 4 KiB hard cap; exact figures are instrument-check targets | Record actual peaks; reject the target before outcomes if it is not implementable | Researcher | Proposed |
| Persistent memory caps | 40, 60, 96, 192, 512 B per relationship | Covers simple-only point, conditional fit, 9-score vector fit, higher-cap convergence | Report full frontier; shared tables amortized equally | Deployment owner must confirm relevance; researcher may use as synthetic frontier | Proposed |
| Validation caps | V=0,4,16 complete merge-continuation probes/update; V=4 primary on | Separates validation benefit from storage and exposes dose/cost | Compare 4 vs 16; no post-outcome cap changes | Researcher; deployment owner if cost interpreted operationally | Proposed |
| Validation probe set | Four public continuations: report_accident, report_coercion, other/ambiguous, retract oldest root; a complete probe scores one continuation on both merged/unmerged states over all registered queries/actions | Deterministic bounded cost; no hidden/evaluator feedback | Probe-order fixed; V=4 allows four probes for one merge; V=16 permits four merge proposals at four probes each; query/action/primitive operations counted separately | Researcher | Proposed |
| Methods | No memory, scalar, one-score/domain, nine-score D/C/A-per-domain, event log, DeMem-style adaptation if common reward feedback is approved, conditional candidate; fixed Q vector secondary | Strongest fair comparator family without arbitrary vectors | DeMem unavailable if common feedback cannot be defined; its 3-record minimum is 228 B before edges | Researcher; DeMem feedback schema requires explicit choice | Proposed |
| Main scenario families | Five: secret disclosure, coercion/malicious, retreat/abandonment, false attribution/betrayal, negative then independently sourced positive evidence | Existing frozen ontology and diagnostic coverage | Report every family separately | Researcher | Proposed |
| Primary queries/severity | Secrets: entrust vs withhold; combat: cooperate vs disengage; facts: rely vs verify. Primary severity=1; report fixed-Q robustness at independent D-loss, C-loss, A-benefit multipliers {.8,1,1.2}³ | Finite canonical action catalog and shared 14-unit reward range | Fixed-Q cannot adapt stored values to changed stakes; report that limitation | Researcher | Proposed |
| Actor manifest | 100 symbolic actor IDs: 60 development/training, 20 validation, 20 held-out test; no actor random effect in primary generator | Direct actor-identity holdout without identity priors | If adding random effects, specify new CPT before freeze | Researcher | Proposed |
| Off-equal-LR channel grid | k∈{.5,.75,1,1.25,1.5,2,4}; set P(coercion|D)=.16k and reallocate the D residual as P(other|D)=.52−.16(k−1) | Preserves normalized rows and exact primary CPT at k=1 | Synthetic assumptions only; action/posterior table below | Researcher | Proposed |
| Split | Hold out actor IDs and combinations of event, cause, source evidence; train and test share component levels but not combinations | Tests compositional generalization | Publish split IDs/hash before run | Researcher | Proposed |
| Scenario sample | Start with 500 held-out test templates/family × 5 = 2,500 confirmatory pairs; blinded variance-only reassessment may increase to at most 650/family (3,250 total); plus 100 development and 100 validation templates/family; four independent generator seeds/template | Effective paired unit is template-average; maximum covers conservative SD=.30 case | Reassessment sees pooled outcomes with method labels masked and no arm means or contrasts | Researcher | Proposed |
| Template/analysis unit | Each template is an 8-interaction stream with one registered decision after each update; average eight regrets within each seed, then average four paired seeds to one template outcome | Prevents long streams dominating and gives one independent paired unit | Report checkpoint- and family-specific outcomes secondarily | Researcher | Proposed |
| Seed handling | Fixed public seed manifest, four seeds per template; pair all methods on identical streams | Paired contrast reduces variance and ensures identical opportunity | No seed replacement after outcomes; invalid runs rerun all arms | Researcher | Proposed |
| Primary outcome | Mean normalized decision regret; raw regret divided by the maximum per-query action regret of 10 utility units for this reward table | Scale comparable across families and retains asymmetric cost | Also report unnormalized family-specific regret | Researcher | Proposed |
| Primary contrasts | C1: one-score vs 9-score vector; C2: conditional vs 9-score vector and event log; C3: conditional V=4 vs V=0 | Keeps representation, efficiency, and validation claims separate | Primary B=192, where all core three-domain/root states fit; other caps are frontier/sensitivity points, not extra primary tests | Researcher | Proposed |
| Practical effect threshold | Δ=0.02 normalized regret (0.20 raw units); equivalence margin ±0.02 | Concrete synthetic threshold, not human-harm threshold | Show ±.01 and ±.03 sensitivity without changing pass/fail primary | Researcher; stakeholder if mapped to harm | Proposed |
| Harm guardrail | No more than +0.01 normalized harmful-decision rate versus strongest comparator | Prevents mean regret masking harm asymmetry | Report all harm categories and interval | Researcher; external stakeholder if real-world meaning asserted | Proposed |
| Efficiency threshold | At least 10% reduction in one registered resource dimension, with no more than 5% worsening in any other; regret must separately pass noninferiority | Prevents bytes and compute from masking a material tradeoff | Simultaneous intervals across six dimensions (including resident bytes) and both C2 comparators; zero-baseline totals must remain zero | Researcher | Proposed |
| CI and test | family-stratified paired cluster bootstrap over test templates (10,000 resamples); report 95% descriptive intervals and Bonferroni simultaneous 98.75% intervals for four primary contrasts; paired sign-flip/permutation p-values with Holm adjustment | Preserves pairing and scenario clustering | Bootstrap 10,000 resamples; test exchangeability checked on design, not result-selected | Researcher | Proposed |
| Multiplicity | Holm across four pairwise primary contrasts (C1; C2 vs nine-score and vs event log; C3), familywise α=.05, two-sided tests | Controls confirmatory family | Secondary outcomes exploratory or Holm within declared families | Researcher | Proposed |
| Power target and variance | 90% power; paired SD scenarios .10/.20/.30 normalized regret; initial N=2,500, blinded variance-only adjustment up to N=3,250 | Covers the .30 planning case under normal approximation at alpha=.0125 | Adjustment uses pooled outcomes with arms masked; no treatment means, contrasts, or effect estimates inspected | Researcher | Proposed |
| DeMem feedback | Public scalar reward after every action, identically exposed to all methods, or omit DeMem arm | DeMem-style learning requires observable reward feedback | Feedback could reveal consequential information; compare with and without only if formally part of task | Researcher; deployment owner if realistic | Proposed |
| Shared tables/accounting | One 80 B read-only interpreter/model package per run, reported once and identically for every arm; relationship-local mutable state follows B caps | Methods receive identical per-item likelihood/query rewards; shared table is environment state | Also report resident allocator overhead and total run footprint | Researcher | Proposed |

## Prospective power calculation

The unit is a distinct 8-interaction scenario template; average the eight decisions within each seed, then the four paired seeds. Methods share every realization. Use the normal approximation for a paired mean contrast across these template-level outcomes with two-sided familywise-conservative α=.05/4=.0125 and 90% power. Required independent template pairs are

`N ≈ ((z_(1−α/2)+z_.90) × σ_d / Δ)^2`,

where `z_(1−α/2)≈2.4977`, `z_.90≈1.2816`, and proposed minimum effect `Δ=.02` normalized regret. This is a planning calculation, not measured variance or a guarantee under clustering/model misspecification.

| Assumed paired SD σ_d | Required template pairs | Interpretation |
|---:|---:|---|
| .10 | 358 | optimistic pairing |
| .20 | 1,429 | planning value |
| .30 | 3,214 | conservative; proposed 2,500 is below 90% target |

At N=2,500, approximate power is >99% for σ=.10, about 99.4% for σ=.20, and about 80% for σ=.30. Thus the initial sample reaches 90% only when paired SD is no greater than roughly .264. Proposed adjustment: after the initial 2,500 templates, a statistician receives outcomes with method identities replaced by randomized labels and computes only the maximum sample variance over the five families and four registered contrasts, using pairwise template differences with arm names hidden; it reports no signed means, contrast estimates, ranks, or directions. The contrast pairings are known only through anonymous labels. This is a conservative nuisance-variance bound. Calculate N using the displayed formula with that maximum SD, round up to a multiple of five, and cap at 3,250 (650/family). Add templates in balanced family blocks before unmasking. If calculated N exceeds 3,250, stop expansion and mark the affected comparison underpowered/inconclusive; do not lower Δ or inspect treatment effects. Log masked variance, calculation, and added N before labels are revealed. This blinded nuisance-variance procedure depends on preserving the mask.

The design starts with 500 held-out test templates in each of five families, plus 100 development and 100 validation templates/family; four seeds each (14,000 streams initially). Blinded adjustment can add up to 750 test templates, for at most 3,250 test templates and 17,000 total streams. Freeze split IDs and seeds before outcomes. Use family-stratified paired cluster bootstrap over templates (10,000 resamples), 95% descriptive and Bonferroni 98.75% simultaneous intervals, plus paired sign-flip/permutation tests with Holm correction across the four primary contrasts at familywise .05. Δ=.02 normalized regret (0.20 raw units) is both the minimum practically relevant difference and equivalence margin; +.01 is the harmful-decision-rate noninferiority margin. No variance or threshold may be tuned from unblinded effects.


## Off-equal-LR robustness channel (proposed; synthetic)

The unmodified primary CPT at `k=1` remains `report_accident=(.32,.08,.60)`, `report_coercion=(.16,.60,.02)`, and `other=(.52,.32,.38)` in D/C/A order. Multiplying only `.16` by k while leaving the D residual `.52` unchanged is not normalized: the D row sum becomes `1+.16(k−1)`, which equals one only at k=1. The registered normalized transformation is `P_k(report_coercion|D)=.16k` and `P_k(other|D)=.52−.16(k−1)=.68−.16k`; the D accident probability remains .32, and all C/A entries stay fixed. This preserves the exact primary CPT at k=1.

| k | P(accident|D) | P(coercion|D) | P(other|D) | D-row sum |
|---:|---:|---:|---:|---:|
| .50 | .32 | .08 | .60 | 1.00 |
| .75 | .32 | .12 | .56 | 1.00 |
| 1.00 | .32 | .16 | .52 | 1.00 |
| 1.25 | .32 | .20 | .48 | 1.00 |
| 1.50 | .32 | .24 | .44 | 1.00 |
| 2.00 | .32 | .32 | .36 | 1.00 |
| 4.00 | .32 | .64 | .04 | 1.00 |

For every row, the C outcome probabilities remain `(.08,.60,.32)` and the A outcome probabilities remain `(.60,.02,.38)`, each summing to 1. Across listed k, all D probabilities lie in `[.04,.64]`; all other CPT entries are in `[.02,.60]`. Thus every conditional probability is in `[0,1]` and each cause's row sums to one. These are synthetic channel choices, not empirically calibrated probabilities.

H1 continues to observe `report_accident`, so its posterior is always `(.20,.05,.75)` and its reference action is Entrust (EU=+2.70). H2 observes `report_coercion`. Its unnormalized masses are `(.04k,.15,.01)`, giving posterior `(k/(k+4), 3.75/(k+4), .25/(k+4))` and entrust utility `(-8k−13.5)/(k+4)`, which is negative for every registered k. The reference therefore withholds for every H2 row:

| k | H2 posterior (D,C,A) | EU(entrust) | Reference action |
|---:|---|---:|---|
| .50 | (.1111,.8333,.0556) | −3.8889 | Withhold |
| .75 | (.1579,.7895,.0526) | −4.1053 | Withhold |
| 1.00 | (.2000,.7500,.0500) | −4.3000 | Withhold |
| 1.25 | (.2381,.7143,.0476) | −4.4762 | Withhold |
| 1.50 | (.2727,.6818,.0455) | −4.6364 | Withhold |
| 2.00 | (.3333,.6250,.0417) | −4.9167 | Withhold |
| 4.00 | (.5000,.4688,.0313) | −5.6875 | Withhold |

The reference split—H1 Entrust, H2 Withhold—survives the entire registered grid. The binary P(D) vector states no longer collide for any k≠1. Its fixed threshold is `pD<1/4`, so H2 entrusts for `k<4/3` and withholds at/above `4/3`; in the registered grid, its action agrees with the reference H2 action at k=1.5, 2, and 4. The reference split persists for every valid k in `[0,4.25]`; the primary k=1 witness remains unchanged and this stratum is sensitivity only.

## Four Holm-corrected primary comparisons and decision rules

| Comparison | Contrast and role | Required decision |
|---|---|---|
| C1 | Nine-score minus one-score regret, Δ=R9−R1; projection sufficiency | Practical superiority if simultaneous CI upper bound <−.02; statistical superiority if <0. Equivalence only if the entire CI lies strictly within [−.02,+.02]. One-score noninferiority if the lower bound for R9−R1 is >−.02 (equivalently, the upper bound for R1−R9 is <+.02). |
| C2a | Conditional minus nine-score regret; conditional candidate noninferiority/efficiency | Noninferiority if simultaneous upper bound <+.02, harm guardrail passes, and resource rule below passes. |
| C2b | Conditional minus event-log regret; separate comparator test | Same rule as C2a. |
| C3 | V4 minus V0 regret; value of validation | Practical superiority if simultaneous CI upper bound <−.02 and harm guardrail passes; report added validation cost. |

For all contrasts, negative d favors the first-named candidate. The Δ=.02 margin is not a point-estimate threshold. A CI upper bound below zero supports statistical superiority; below −.02 supports practically meaningful superiority. Noninferiority requires the upper bound <+.02. Equivalence requires both bounds strictly inside [−.02,+.02]. A nonsignificant result or failure to reject superiority is not evidence of equivalence. If the interval crosses a decision boundary, classify that claim as inconclusive. Lower bound >+.02 establishes meaningful inferiority; for C3, lower bound >−.02 rules out a practical gain of at least .02.

Use two-sided 98.75% simultaneous CIs (Bonferroni alpha=.0125 per contrast) and Holm-adjusted two-sided p-values across these four regret tests at familywise alpha=.05. Simultaneous confidence-interval decision rules determine whether preregistered claims pass. Holm-adjusted p-values are supplementary inferential results and cannot independently convert an inconclusive confidence-interval result into a passing claim. The +.01 harm guardrail is the paired difference in harmful-decision rate, candidate minus comparator: require a one-sided 98.75% upper bound <+.01, applying Bonferroni alpha=.0125 across the four contrasts. A lower bound >+.01 fails the guardrail; a bound crossing +.01 is inconclusive.

Resource-efficiency rule (C2a/C2b): after regret noninferiority, compare at the same B and V=0. For each of six dimensions against each of two C2 comparators define saving `s=1−Σ(candidate counter)/Σ(comparator counter)` over paired test templates (positive favors candidate). Resample templates within each family 10,000 times, recompute all twelve savings, and use the 95th percentile of the maximum absolute studentized deviation for simultaneous 95% intervals. Require at least one lower bound ≥+.10 and every dimension's lower bound on saving >−.05; if a comparator total is zero, the candidate total must also be zero and that dimension cannot count as a saving. Dimensions are persistent serialized peak bytes, resident peak bytes, update primitive operations, retrieval records visited, decision primitive operations, and serialized bytes copied. Do not combine bytes and compute into a scalar. Temporary memory is a hard cap. Validation cost cannot count as a saving when both arms use V=0. Both methods must fit B=192 and the same 4 KiB temporary cap.

The fixed action-value vector remains secondary and query-catalog limited. DeMem is included only if reward feedback is approved and supplied equally. A candidate that misses the resource rule has not demonstrated efficiency even if it is regret-noninferior; report its regret/resource tradeoff without an efficiency claim.
## Consolidated explicit approvals needed

1. Approve or replace the synthetic prior, likelihood table/equal-LR and off-LR grid, and reward table; approve the ±20% sensitivity family.
2. Approve the 40/60/96/192/512 B memory caps (B=192 primary), per-method scratch targets and common temporary caps, V=0/4/16 complete merge-continuation probe caps and four-probe definition as a proposed finite frontier, or provide deployment constraints that replace them.
3. Approve the five-family split, initial 2,500 and blinded maximum 3,250 template plan (four seeds), normalized regret scale, .02 effect/equivalence margin, +.01 harm guardrail, CI/test and multiplicity plan.
4. Decide whether an identical public post-action reward signal belongs in the task; include the DeMem adaptation only if yes.
5. Approve the exact conditional candidate/merge-validation rule, the 10%/5% guarded resource-efficiency rule, and fixed action-value memory as a secondary comparator.

Until those choices are explicitly accepted and the baseline wire formats/counters are implemented and checked, Gate A remains **inconclusive**.
