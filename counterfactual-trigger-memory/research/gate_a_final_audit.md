# Gate A final decision audit (proposed; not approved)

## Findings

1. The prior rule—regret noninferiority plus 10% savings in bytes **or** operations—allows a large regression in one dimension to be hidden by improvement in another.
2. The power arithmetic is correct under its normal approximation and four-comparison Bonferroni planning alpha: at Δ=.02, 90% power requires about 358, 1,429, and 3,214 independent template units for paired SD .10, .20, and .30. N=2,500 is about 80% powered for SD=.30.
3. The former prose mixed minimum practical improvement, noninferiority, and equivalence; it could label a nonsignificant result as support for sufficiency. The four Holm comparisons need explicit contrast mapping and interval criteria.
4. Wire formats and counters are design estimates only. No instrumentation tests were run, so readiness cannot be claimed. The proposed 120 B nine-score and 148 B conditional estimates are arithmetically consistent with the existing layouts; no accounting error was found, so both are preserved.

## Exact proposed corrections

- **Resource rule:** require regret noninferiority first. Against each C2 comparator define saving as 1−candidate/comparator for persistent serialized peak bytes, update primitive operations, retrieval records visited, decision primitive operations, and serialized bytes copied. Use family-stratified paired-template bootstrap with 95% max-stat simultaneous intervals across the five dimensions and two comparators. At least one lower bound must be ≥10% saving, and every lower bound on saving must be >−5%; zero comparator counts permit no increase. Compare at equal B and V; report counters separately, with no scalar byte/compute composite. Temporary-memory limits are hard feasibility constraints. The current 148 B conditional estimate is 23.3% above 120 B for the nine-score state, so it cannot pass this rule against that comparator on the current full-state estimate.
- **Power:** retain initial N=2,500 and use a blinded variance-only reassessment up to N=3,250 (650/family). A masked analyst may calculate only the maximum sample variance over five families and four registered paired contrasts while arm names remain hidden; no signed means, contrast estimates, ranks, or directions may be released or inspected. Calculate N with the registered formula, round to a multiple of five, and add in balanced family blocks. If required N exceeds 3,250, mark the affected comparison underpowered/inconclusive; do not change Δ. Maximum planned total is 17,000 streams including development and validation.
- **Thresholds:** Δ=.02 is both minimum practically relevant regret difference and equivalence margin; it is not a point-estimate rule. For d=candidate−comparator, CI upper <0 means statistical superiority, upper <−.02 means practical superiority, upper <+.02 means noninferiority, and both bounds strictly within [−.02,+.02] means equivalence. Failure to reject is not equivalence. Otherwise crossing a decision boundary is inconclusive. Harm guardrail: paired harmful-decision-rate difference must have one-sided 98.75% upper bound <+.01; lower bound >+.01 fails, crossing +.01 is inconclusive.
- **Multiplicity map:** Holm familywise α=.05 across C1 nine-score−one-score; C2a conditional−nine-score; C2b conditional−event-log; C3 V4−V0. Use two-sided 98.75% Bonferroni simultaneous intervals for the four regret contrasts; apply the harm bound across the same four comparisons. C2a and C2b require both regret noninferiority and the resource rule for an efficiency claim. C3 reports validation cost separately.
- **Instrument readiness:** test exact serializer lengths/round trips and padding; update/decision temporary high-water at 4,096 and 4,097 B; one evidence update, duplicate-root idempotence and retraction with primitive subcounter traces; three-record retrieval visitation and match counts; V=0 and V=4 validation call/query/action counts and temporary peaks. The complete fixtures and counter definitions are in `resource_accounting.md`. These tests have not been run and instrumentation is not verified.

## Remaining blockers

- Researcher approval is still required for all proposed thresholds, resource margins, sample-size adjustment, and synthetic design assumptions.
- Actual serializer, allocator hooks, and counter instrumentation must be implemented and pass the listed fixtures.
- Freeze the scenario manifest/split hash and resolve the public reward-feedback choice for the conditional DeMem comparator.
- The blinded reassessment protocol needs a named analyst and a preserved arm-label mask before confirmatory outcome generation.

## Gate A recommendation

**Not ready.** The protocol now has an auditable proposed rule set, but required approvals, instrument checks, split freeze, and masked-reassessment operations remain incomplete. This is not a Gate A pass and does not authorize simulator or CTM implementation. All proposed decisions remain subject to explicit researcher approval.
