# Reference policy specification (proposed, requires freeze)

## Variables and information boundary

At discrete interaction t, W_t is hidden simulator state; it includes actor's latent actual intent I_t, causal mechanism C_t, event outcome E_t, true relationship proposition Z_t, and pending evidence-generation state. O_t is the public observation emitted at t, including the event/report, source identity, reliability class, and arrival time. O_{1:t} is the complete public observation history available to the reference evaluator. q_t is the current query/decision context, including domain, stakes, and action template; A(q_t) is the finite action set. M_t is the method's persistent memory. Tested methods see each O_t only in its update call, then clear it; later they see M_t and q_t. They never access I_t, C_t, Z_t, W_t, the full reference posterior, or evaluator labels. The evaluator/reference policy may use the simulator's generative model to compute probabilities but conditions on O, never the realized hidden values.

**Operational lifecycle:** environment emits O_t; method receives the common public tuple only during its update call and may use a declared bounded temporary buffer. It writes M_t; the harness then clears O_t and temporary input buffers. At the subsequent query, method input is `(M_t,q_t)` only. q_t does not repeat the report or event. Prior observations are inaccessible unless explicitly stored in M. The no-persistent-memory arm receives q_t only. If a target application exposes a current observation alongside q, that is a separately named condition supplied identically to all methods; do not mix it into the primary persistent-memory test.

The reference action is

`pi_ref(O_1:t,q_t) = argmax_{a in A(q_t)} E[R(W_t,a,q_t) | O_1:t,q_t]`.

Equivalently, sum over posterior states induced by the *common known generative model* and observations. This Bayes oracle is not a claim of realistic human reasoning. It is a normative upper bound under model correctness; report that limitation. If the deployment question requires bounded rationality or model misspecification, that is a separate reference-policy study.

## Proposed latent and observation model

The structure is fixed as follows, while numeric CPTs remain unresolved and block Gate A:

1. A scenario generator draws domain d ∈ {secrets, combat, factual claims}, actor/target IDs, severity S, actual intent I, and causal mechanism C from a published finite table conditional on scenario family.
2. C and I jointly produce actual event E using a published conditional table. The event does not identify intent deterministically.
3. A report item j is generated with source ID G_j, source reliability class rho_j, report content Y_j, and delay D_j. Source identity encodes a shared provenance root; reports from the same root are one evidence cluster, not independent trials.
4. Observation O_j contains Y_j, source/root ID, reliability class, arrival time, and ambiguity marker. It excludes I,C,Z and true reliability outcome. Reliability class is known metadata; its accuracy parameter is common knowledge to reference policy and methods only if exposed in the observation spec.
5. Contradiction is represented as likelihood under Y conditional on latent event/state, not as overwrite or majority vote. Discredited source evidence is retracted by an explicit observed correction event and its descendants are discounted/retracted by provenance root.
6. Delayed evidence enters only when observed. Posterior belief is recomputed from all non-retracted evidence clusters; no retroactive access is allowed. Earlier actions remain scored; later decisions can change.

Severity does not change whether an actor was intentional: it does not multiply evidence likelihood or update the vector's P(D) semantics. If severity is publicly observed, it changes the consequence/reward lookup for the decision (or selects a separately frozen severity-specific reward row). Event frequency is represented by distinct episodes, not substituted for severity.

Reference posterior: `P(W_t | O_1:t,q_t) ∝ P(O_1:t | W_t,q_t)P(W_t|q_t)`, with joint likelihood over evidence roots so correlated reports are not multiplied as independent. The generator must publish its exact factorization and tables before simulation. Confidence is not a free field in the truth: reference confidence is posterior probability, while an observation's reliability metadata is a likelihood parameter. Tested methods may store an evidence confidence estimate and provenance but are not given posterior truth.

## Reward design

Reward is an explicit lookup table by decision, latent relationship condition, and severity. Encode asymmetric social harms by separately specifying false trust (harm from relying on a dangerous actor) and false distrust (harm from unjust exclusion), plus action opportunity costs. Numerical ratios are not established here: obtain stakeholder judgment and freeze before data. Do not call any decision “harmful” until this table defines it. Report regret and both harm directions separately. Frequency and event severity are separate dimensions in W; recency affects no reward by itself.

Tie-breaking: maximize expected reward; exact ties resolve by fixed action order declared in the action-set table. The order must not encode method identity.

## Hand-check examples (unit tests for the policy math, not experimental results)

Use a binary latent proposition B = “actor is dangerous in this domain.” These illustrative numbers must be replaced or explicitly adopted in the frozen CPT table. Let prior P(B)=0.2. A direct-looking accusation has sensitivity .8 and false-positive rate .2, so likelihood ratio LR=4. Posterior odds start .2/.8=.25; after one report odds=1 and posterior=.5. If trust/share has reward +2 when safe and -6 when dangerous, while withhold has reward 0, then EU(share)=.5(2)+.5(-6)=-2; reference withholds. This checks posterior and asymmetric-loss use.

For a second independent source root with the same LR=4, posterior odds become 4 and P(B)=.8. EU(share)=.2(2)+.8(-6)=-4.4; withhold remains 0. If instead an independently sourced exonerating report has LR=.1, posterior odds return to .4 and P(B)=.285714. EU(share)=.714286(2)+.285714(-6)=-.2857; withhold remains optimal. Under a less asymmetric reward table, this delayed evidence could change the decision; the actual table must be frozen. If the two reports share one source root, they do not produce LR^2; duplicate report adds no independent likelihood. These examples verify arithmetic conventions, not the unresolved simulator probabilities.

## Validation checklist and limitation

Independent implementers calculate posterior and expected utilities for every table row by enumeration. Include tests for missing evidence (posterior=prior), ambiguous evidence (likelihood ratio near 1), contradictory evidence (joint update), source discredit (retraction), delayed evidence (only post-arrival decisions update), and correlated duplicate (no double count). Hidden-state access is mechanically denied to method API. The simulator is artificial and its “optimal” policy is only optimal under its declared model; external validity to human social judgments is not established.

**Unresolved before Gate A:** numerical priors/CPTs, source reliability and correlation model, reward values and harm ratios, action sets per domain, and whether source reliability metadata is observed or latent. These require a documented elicitation/rationale process, then a frozen table.

## Identifiability witness parameter proposal

The secret-disclosure point witness, full observable sequences, and utility calculations are in [diagnostic_identifiability.md](diagnostic_identifiability.md). Its proposal uses latent states D/C/A with prior (.25,.25,.50), a common disclosure event, and one public report feature. Likelihoods report_accident=(.32,.08,.60) and report_coercion=(.16,.60,.02), ordered by D/C/A, leave nonnegative residual probability for other reports. They yield posteriors (.20,.05,.75) and (.20,.75,.05). With rewards entrust=(-8,-4,+6), withhold=(0,0,0), the reference chooses entrust for H1 and withhold for H2. This is synthetic design material for review only, not a frozen human-behavior model.

The proposed witness has equal D/not-D likelihood ratios (.75) for the two report features, so the vector collision is structural within this diagnostic channel. Under a C/A-composition range and ±20% reward variation, the reference actions remain separated. Off the equal-LR constraint, vector scores can differ. The channel and ranges are synthetic and require independent review; do not freeze them based on candidate performance.

## Evidence interpretation and representation are separate factors

The common public observation interface is event/report content, domain, observable severity, actor/source identity and provenance root, reliability class if selected public, arrival time, and explicit correction/retraction events. Hidden intent, actual causal mechanism, true relationship state, reference posterior, and evaluator labels are prohibited inputs.

**Design A (recommended primary):** a deterministic public-evidence feature layer maps each raw observation to canonical event/report symbols and per-item likelihood vectors under a published synthetic channel. It may validate schema, identify shared provenance roots, and expose source reliability metadata. It must not aggregate the complete history into a posterior, expected utility, action label, or “correct” causal label. Memory methods consume identical feature items and differ in what they retain, consolidate, and retrieve. This isolates representation/consolidation more cleanly. A likelihood vector is still informative and may make Bayes updates easier; that is intentional equality of evidence, not a free posterior summary. Do not supply an already-computed posterior, because it would erase the proposed representation difference.

**Design B (secondary factorial):** each method receives identical raw observations but applies its own frozen interpretation/update procedure. This estimates end-to-end method package performance, but representation effects are confounded with evidence parsing, calibration, correlation handling, and update quality. Use it only after Design A, and report the interpretation procedure as part of each method. A crossed experiment can compare Design A versus B as a factor; never attribute a B-only gain to memory representation alone.

The preferred public feature is per-item likelihood evidence by latent cause, not a posterior. A three-score vector can consume it and update its declared scalar semantics; an event log can retain it; a conditional representation can preserve the cause distribution. These distinctions and the vector collision are proposal-specific and subject to resource matching.

For the registered evidence-aware vector family, each per-item three-cause likelihood feature is projected to a D-versus-not-D likelihood ratio using the fixed prior C:A mixture 1:2. The vector adds log-likelihood ratios by independent provenance root and stores one posterior P(D) score per domain. This is an explicit binary evidence model; for multiple reports that shift the C:A mixture, it need not equal the full three-state posterior. A retraction sidecar stores only root ID and projected log-likelihood ratio, not report category or the full likelihood triple, so it cannot restore the discarded C/A split. This operational restriction makes the proposed collision testable and narrows Claim 1.
