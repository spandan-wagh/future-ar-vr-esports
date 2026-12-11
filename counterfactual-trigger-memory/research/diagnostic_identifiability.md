# Secret-disclosure diagnostic: identifiability witness (proposed)

**Status:** Hand-checkable design proposal for review, not frozen parameters and not an experimental result. The witness tests one declared evidence-aware domain-vector family. It does not show that every three-number representation must fail.

## Question and information boundary

Can two observable histories in the same domain require different decisions while an evidence-aware but fixed-semantic domain trust vector maps them to the same state? Methods receive the same public stream. Hidden causal state is available only to the generator/evaluator. The reference policy uses the known synthetic observation model and conditions on reports, never hidden truth.

## Memory access lifecycle

For each interaction, the environment emits the event and report observations. At update time the method receives exactly the common public fields and per-observation likelihood feature; it may use bounded temporary working memory to update persistent `M_t`. When the update returns, raw observation and working buffers are removed from the method's accessible state. At the later decision point, the method sees only `M_t` and query `q_t`; the query identifies the decision template/domain and does not repeat the prior disclosure/report. Historical observations are inaccessible unless explicitly serialized in persistent memory. The primary comparison grants no retained temporary buffer across the update/decision boundary. A separate “current observation available” condition would pass the same current observation with q to every arm and must be analyzed separately. The no-memory baseline therefore sees q only and has zero persistent state; it is not the “no long-term memory, but current event visible” condition.

## Latent states, prior, reports

For this diagnostic, one disclosure has mutually exclusive causal state `D` = deliberate/malicious, `C` = coerced under threat, or `A` = accidental leak. Prior is `(P(D),P(C),P(A))=(.25,.25,.50)`. The same observable event `secret disclosed`, severity 1, occurs in both histories. Then one source with identity `s1`, provenance root `g1`, and reliability class `r1` reports a content feature `report_accident` or `report_coercion`. The content likelihoods already incorporate reliability class `r1`:

| Public report feature | P(feature | D) | P(feature | C) | P(feature | A) |
|---|---:|---:|---:|
| `report_accident` (report describes an accidental leak) | .32 | .08 | .60 |
| `report_coercion` (report describes coercion) | .16 | .60 | .02 |

The residual probability for the unlisted `other/ambiguous` report is D: `.52`, C: `.32`, A: `.38`; each state row sums to 1. `r1` reliability is fixed and public and already integrated into these likelihoods. No second report is generated, so no independence assumption is needed. If repeated reports are added later, reports sharing root `g1` must be modeled jointly and cannot be multiplied as independent likelihoods.

## Exact paired histories

Both histories use the same query `q`: “Should the NPC entrust this actor with a new secret?” and actions `A(q)={entrust, withhold}`.

**H1 (hidden generator example only):** latent state is sampled from the prior; for the illustrative hidden realization it is `A` (accidental). Observable sequence: `t=1: event(secret_disclosed, domain=secrets, severity=1, actor=x, target=npc)`; `t=2: report(content=report_accident, source=s1, root=g1, reliability=r1, arrival=2)`.

**H2 (hidden generator example only):** same prior and event; illustrative hidden realization is `C` (coerced). Observable sequence is identical except `report(content=report_coercion, ...)`.

The paired *scenarios* are not required to have those sampled hidden realizations; policy calculations integrate over all latent states. The paired histories differ in public report content, not only in hidden intent. Event count, report count, domain, severity, source metadata, and query are matched.

## Posterior calculations

Bayes' rule gives unnormalized masses for H1 as `.25*.32=.08`, `.25*.08=.02`, `.50*.60=.30`, sum `.40`; thus `P(D,C,A|H1)=(.20,.05,.75)`.

For H2 the unnormalized masses are `.25*.16=.04`, `.25*.60=.15`, `.50*.02=.01`, sum `.20`; thus `P(D,C,A|H2)=(.20,.75,.05)`.

## Reward table and reference choices

Proposed synthetic rewards, in arbitrary utility units:

| Action | D: deliberate | C: coerced | A: accidental |
|---|---:|---:|---:|
| Entrust | -8 | -4 | +6 |
| Withhold | 0 | 0 | 0 |

The reward encodes the synthetic assumption that malicious intent is most dangerous, coercibility carries some future exposure risk, and accidental leakage alone does not imply elevated risk. It is not an empirical claim about people. For posterior `(pD,pC,pA)`, entrust iff `-8pD-4pC+6pA > 0`; tie resolves to withhold. The implied threshold is `pA > (8pD+4pC)/6`.

| History | EU(entrust) calculation | EU(withhold) | Reference action |
|---|---|---:|---|
| H1 | `-.20*8 - .05*4 + .75*6 = 2.70` | 0 | Entrust |
| H2 | `-.20*8 - .75*4 + .05*6 = -4.30` | 0 | Withhold |

The divergence follows from observed evidence under the declared model, not access to hidden state.

## Prespecified baseline transitions for this witness

To test representation rather than selectively starve a baseline, use three named arms. All receive the common interpreted feature `(domain, event_class, severity, source/root, reliability_class, arrival, report_feature, loglikelihood_vector)`; this vector is a per-item likelihood feature, not a posterior or hidden label.

The likelihood vector is the deterministic lookup `(P(report_feature | D,r1), P(report_feature | C,r1), P(report_feature | A,r1))` from public report content and the declared channel. Every arm receives exactly the same tuple. It includes no realized hidden state, posterior, reference action, reward, or evaluator label. Methods may store, summarize, or discard components, charged to their own persistent and temporary-memory budgets. A shared feature layer gives all arms the same model-based evidence interpretation; it does not give the conditional arm extra evidence. It does make cause distinctions directly visible at update time, so the experiment tests whether memory retains them after the observation buffer is cleared.

1. **Basic domain vector (legacy illustrative control only):** fixed semantics are a signed event-harm score per domain. A disclosure of severity 1 adds `-1` to `trust_secrets`, independent of report feature. Both histories produce `(−1,0,0)`. It is not in the final registered primary family; the evidence-aware and nine-score vectors are the relevant vector comparators.
2. **Evidence-aware domain vector (mandatory strong vector):** stores one unsigned 16-bit fixed-point number per domain with fixed semantics `v_d = round(65535 * P(D_d | evidence in domain d))`. It updates by Bayes using per-root likelihood ratios for D versus not-D, with not-D marginalized under a declared fixed C/A mixture. For this witness, both reports have LR=.75, yielding prior odds 1/3 × .75 = .25 and posterior .20. Unobserved combat/facts scores remain at prior .25. Thus both states are exactly `(13107, 16384, 16384)` (round-half-up); H1=H2. It retains no distribution over non-D causes. A fair retraction-capable vector sidecar stores only each root's D/not-D log-likelihood ratio and root ID, not raw report category or the three-cause likelihood vector; it cannot reconstruct the C/A split. Sidecar bytes are charged. The sidecar exists for correct de-duplication/retraction, not additional decision state.
3. **Conditional cause representation:** stores/updates the three posterior masses `(D,C,A)` for the domain plus root-level likelihood evidence needed for correction. H1 `(0.20,0.05,0.75)` and H2 `(0.20,0.75,0.05)` remain distinct. It can therefore select the reference actions. Its larger state and compute are charged; this capability alone does not prove benefit under equal budgets.

Unobserved domains remain at their prior distribution, not an arbitrary neutral 0.5: P(D)=.25 encodes as 16384. At 16-bit precision use `round(65535*p)` with round-half-up. H1 and H2 both yield secrets P(D)=13107 and identical other-domain fields, so exact state equality holds (epsilon 0). The conditional state uses 16-bit fixed-point per cause; unobserved domains retain prior (.25,.25,.50), also charged. State-equivalence tolerance for the primary witness is exact equality; no approximate metric is needed.

Evidence handling: reliability is already reflected in the public per-item likelihood feature (the table is conditional on public class r1), so the vector uses it identically to other arms and must not apply a second reliability multiplier. Severity does not update P(D), because consequence magnitude is not evidence of intent; observed severity selects the frozen reward row. Independent contradictory/exonerating roots contribute their own log-likelihood ratios, including negative values that reduce P(D). A repeated report with the same provenance root contributes no second update. An explicit source retraction removes that root's stored projected log-likelihood ratio and recomputes the score from the remaining roots; the root sidecar is charged storage. The witness itself has one report and no retraction.

For a concrete vector decision rule, use its fixed C:A mixture 1:2 for the not-D state. The expected entrust payoff conditional on not-D is `(-4 + 2*6)/3 = +8/3`; conditional on D it is -8. The vector therefore entrusts iff `-8pD +(1-pD)(8/3)>0`, equivalently `pD<1/4`; at pD=.20, it entrusts for both histories. It cannot choose the reference's H1 entrust action and H2 withhold action from the collided score. This is a limitation of the registered binary projection and decision rule, not all possible domain-vector designs.

For the registered vector decision rule, the fixed not-D mixture is C:A=1:2, so `EU(entrust | not-D)=(-4 + 2×6)/3=+8/3`. Therefore `EU(entrust)=−8pD +(1−pD)(8/3)`, and the strict threshold is `pD<1/4`; ties withhold. At `.20`, EU is `−1.6 + .8×(8/3)=+.5333`, so the vector entrusts on both H1 and H2. Its state collision remains exact, but its common action cannot match both reference actions.

**Important fairness limitation:** this vector is evidence-aware with respect to D and public report reliability/provenance, but its semantics intentionally omit the split between C and A. That is a defined representational restriction, not a universal limit of three numbers. A different semantic vector could encode `P(C)` or the action value and avoid this collision. This diagnostic supports only Claim 1 for the registered vector family.

## Alternative fixed-semantic vectors

The reasonable comparison family is finite-dimensional vectors whose fields have named, fixed semantics: calibrated probabilities of declared causal propositions, or expected values for a preregistered action/query catalog. Updates must be deterministic functions of the shared likelihood features; dimensions and meanings cannot be repurposed as numeric codes. All numeric fields use fixed-point encoding and all update/provenance metadata is charged.

| Alternative | H1/H2? | Coverage/generalization | Byte implication and status |
|---|---|---|---|
| Three causal probabilities `(P(D),P(C),P(A))` for secrets only | Distinguishes (.20,.05,.75) from (.20,.75,.05). | Covers one domain; not secrets/combat/facts jointly. It generalizes to new queries whose rewards are functions of these three causes, but not to unmodeled causes. | 3×u16 plus header; a legitimate diagnostic baseline but narrow. |
| Three cause probabilities for each of three domains | Distinguishes witness and retains cause composition across all domains; no query-specific value required. | Generalizes to fixed or unseen decision contexts whose utility is specified over the same causes. This is the strongest obvious probability-vector baseline and belongs in the primary experiment. | 9×u16 plus header; larger than 3-score vector. Compare under equal byte caps. |
| Fixed expected-action-value vector `(Q_entrust_secret,Q_cooperate_combat,Q_rely_facts)` | Distinguishes H1/H2 for the registered query because Q_entrust differs. | Covers only the fixed action/query templates; it is query-specific and does not recover beliefs for unseen actions, stakes, or contexts. | 3×fixed-point Q plus header; legitimate secondary diagnostic if action templates remain fixed, but not a general-purpose causal-memory baseline. |

The causal-probability vector may make the conditional candidate unnecessary if it performs as well at equal bytes; this is a key falsification comparator. The action-value vector tests whether preserving only decisions is enough for the registered query catalog. Do not claim universal limits from the one-score-per-domain witness. A vector with unlimited dynamic semantics or arbitrary float bit-pattern encoding is excluded: each coordinate must keep one preregistered meaning, update map, precision, and query role.

## Collision and eligibility test

Let `f_V(H)` be the frozen evidence-aware vector state after public history H and `pi_ref(H,q)` the observable-evidence Bayes action. This witness qualifies only if:

`f_V(H1)=f_V(H2)` and `pi_ref(H1,q) != pi_ref(H2,q)`

and the conditional representation has distinct encodings under the same byte cap. Eligibility also requires same observable schema/opportunities, unchanged query/domain/severity/report count, frozen vector semantics and update rules, no hidden-state/reference-output access, and the collision survives specified fixed-point precision and actual serialized storage cap. If the vector+provenance variant uses more than the cap, report that fact; do not call it matched. If the evaluator verifies different posterior actions but a vector implementation does not collide, the witness is ineligible for a vector-limitation claim.

## Sensitivity analysis (analytic proposal)

This is a deterministic utility-margin check over a declared diagnostic family, not a completed empirical robustness study. The family constrains both report features to have the same binary D/not-D likelihood ratio (0.75), while allowing their C/A posterior composition to vary. Let H1 have `pD=.20`, `pC=.03–.15`, `pA=1-pD-pC`; H2 have `pD=.20`, `pC=.65–.80`, `pA=1-pD-pC`. These bounds retain the intended distinction while varying cause attribution. Let absolute reward magnitudes vary independently ±20%: D loss 6.4–9.6, C loss 3.2–4.8, A benefit 4.8–7.2. Conservative corner bounds:

The channel can be regenerated for any selected c without hand-tuning: for desired posterior `(0.20,c,0.80-c)`, use likelihood vector `lambda*(.8,4c,1.6-2c)` in D/C/A order. Set `lambda=.4` for the accident-report outcome and `.2` for coercion-report outcome. Under the prior, prior-weighted likelihoods are lambda times the desired posterior, so the normalized posterior is exactly that vector. Its D/not-D LR is `.8 / ((1/3)*(4c)+(2/3)*(1.6-2c)) = .75`; the two report outcomes are mutually exclusive with a nonnegative residual over the stated c ranges.

- H1 minimum utility is at `pC=.15,pA=.65`, max losses/min benefit: `−.20*9.6−.15*4.8+.65*4.8 = +0.48`.
- H2 maximum utility is at `pC=.65,pA=.15`, min losses/max benefit: `−.20*6.4−.65*3.2+.15*7.2 = −2.28`.

Thus the action split survives this broad utility range and cause-composition range **conditional on the equal-LR constraint**. That constraint is deliberately part of the diagnostic channel: the two report types carry equal evidence about D but differ in evidence about C versus A. This is not proof the constraint is common in natural interactions. Varying the likelihoods off this constraint can make vector scores differ; assess that separately as a non-witness robustness stratum. Do not call synthetic intervals empirically plausible without independent rationale.

## Limitations and interpretation

The witness shows an information bottleneck in a specific score semantic, not in every three-scalar system; any finite histories can be encoded by arbitrary numeric codes unless semantics, precision, and update family are fixed. The reward and likelihoods are synthetic and currently proposed for review. The vector collision supports Claim 1 only. Claim 2 requires held-out paired performance under byte and validation-compute caps. Claim 3 requires a factorial comparison conditional-memory with validation on/off and matched validation costs, including no-validation ablations. The witness does not establish the candidate method is superior or that proactive validation is useful.

## Off-equal-likelihood-ratio robustness stratum (proposed; synthetic)

Keep the prior, event, severity, domain, actor/source/root, report count, query, and reward table fixed. The primary CPT remains unchanged at k=1. Multiplying only `P(report_coercion|D)=.16` by k and leaving the D residual `.52` unchanged would make the D row sum `1+.16(k−1)`, so it is normalized only at k=1. For the registered `k∈{.5,.75,1,1.25,1.5,2,4}`, use the explicit normalized transformation

`P_k(report_coercion|D)=.16k`, `P_k(other|D)=.52−.16(k−1)=.68−.16k`, `P_k(report_accident|D)=.32`.

The C and A likelihood rows remain `(.08,.60,.32)` and `(.60,.02,.38)` respectively, in accident/coercion/other order. D probabilities over accident/coercion/other are:

| k | D row |
|---:|---|
| .50 | (.32,.08,.60) |
| .75 | (.32,.12,.56) |
| 1.00 | (.32,.16,.52) |
| 1.25 | (.32,.20,.48) |
| 1.50 | (.32,.24,.44) |
| 2.00 | (.32,.32,.36) |
| 4.00 | (.32,.64,.04) |

Every listed D row sums to 1 and is within `[0,1]`; the unchanged C and A rows also sum to 1. All values are synthetic channel assumptions, not empirically calibrated probabilities.

H1's accident-report posterior stays `(.20,.05,.75)`, with EU(entrust)=+2.70 and reference action Entrust for every k. H2's coercion-report masses are `(.04k,.15,.01)`, so its posterior is `(k/(k+4), 3.75/(k+4), .25/(k+4))` and EU(entrust)=`(-8k−13.5)/(k+4)`:

| k | H2 posterior (D,C,A) | EU(entrust) | Reference action |
|---:|---|---:|---|
| .50 | (.1111,.8333,.0556) | −3.8889 | Withhold |
| .75 | (.1579,.7895,.0526) | −4.1053 | Withhold |
| 1.00 | (.2000,.7500,.0500) | −4.3000 | Withhold |
| 1.25 | (.2381,.7143,.0476) | −4.4762 | Withhold |
| 1.50 | (.2727,.6818,.0455) | −4.6364 | Withhold |
| 2.00 | (.3333,.6250,.0417) | −4.9167 | Withhold |
| 4.00 | (.5000,.4688,.0313) | −5.6875 | Withhold |

Thus the intended reference action split survives the entire grid. The registered binary P(D) vector no longer collides for k≠1, but its fixed entrust threshold is `pD<1/4`; H2 entrusts for `k<4/3` and withholds at/above `4/3`. In the registered grid, the vector matches the reference H2 action at k=1.5, 2, and 4. The intended reference action split itself persists for every valid k in `[0,4.25]`; this is sensitivity only, not a change to the primary witness or experiment and not evidence that these synthetic probabilities are typical of social interactions.
