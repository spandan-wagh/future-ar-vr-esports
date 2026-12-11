# Secret-disclosure diagnostic audit

**Status:** Independent hand audit of the proposed synthetic witness. It is internally valid after corrections below, but remains a proposed diagnostic—not evidence about human behavior, a passed Gate A, or a candidate-method result.

## 1. Calculation audit table

| Existing expression / claim | Correct expression | Conclusion change? | Document correction |
|---|---|---|---|
| H1 unnormalized masses `.25*.32,.25*.08,.50*.60` | `(.08,.02,.30)`, sum `.40`; posterior `(.20,.05,.75)` | No; H1 posterior was right | Retain values; clarify probabilities are conditional report likelihoods. |
| H2 unnormalized masses `.25*.16,.25*.60,.50*.02` | `(.04,.15,.01)`, sum `.20`; posterior `(.20,.75,.05)` | No; H2 posterior was right | Retain values. |
| “Other” residual is nonnegative | Per hidden state: D `1-.32-.16=.52`; C `1-.08-.60=.32`; A `1-.60-.02=.38` | No | State residuals explicitly; valid channel. |
| H1 `EU(entrust)=−.20*8−.05*4+.75*6=2.70` | `−1.60−.20+4.50=+2.70`; withhold `0` | No | Entrust. |
| H2 `EU(entrust)=−.20*8−.75*4+.05*6=−4.30` | `−1.60−3.00+.30=−4.30`; withhold `0` | No | Withhold. |
| Vector conditional non-D EU `(-4+2*6)/3` | `(-4+12)/3=+8/3`, **not** `+2/3` | **Yes, material** | Correct vector threshold/action below. |
| Vector threshold `pD<1/13` | With `EU(not-D)=8/3`, `EU(D)=-8`: `-8p+(1-p)8/3>0`, so `p<1/4` | **Yes** | At `pD=.20`, vector entrusts on both H1/H2. |
| Vector P(D) encoding `.20` | `.20*65535=13107`, exact; prior `.25*65535=16383.75`, rounds to `16384` | Yes for unused fields | Replace unused “neutral .5” with prior `.25`; vector state `(13107,16384,16384)` for both. |
| Conditional cause encodings | H1: `(13107,3277,49151)`; H2: `(13107,49151,3277)`; each sums 65535 | No action change | Specify 16-bit round-half-up; independently quantized and normalized on decode. |
| H1 sensitivity minimum labeled `+0.24` | `−.20*9.6−.15*4.8+.65*4.8 = −1.92−.72+3.12 = +.48` | No sign change, margin doubles | Correct to `+.48`. |
| H2 sensitivity maximum `−2.28` | `−.20*6.4−.65*3.2+.15*7.2=−1.28−2.08+1.08=−2.28` | No | Retain. |

The existing vector decision was previously stated incorrectly: the not-D conditional utility is `8/3`, not `2/3`. The corrected threshold is `pD<1/4`. The vector therefore chooses **entrust for both histories**. The state collision still holds, but the reference actions differ (H1 entrust, H2 withhold), so this registered vector cannot reproduce both decisions.

## 2. Correct posterior, residual, and utility calculations

Prior is `(D,C,A)=(.25,.25,.50)`. Report likelihood rows, in D/C/A order:

- `report_accident=(.32,.08,.60)`.
- `report_coercion=(.16,.60,.02)`.
- `other=(.52,.32,.38)` by subtraction; each hidden-state column sums to 1.

The prior-predictive probabilities of the two reports are `.40` and `.20`; `other` is `.40`. Bayes updates:

- H1: prior-weighted likelihood `(.08,.02,.30)`, total `.40`, posterior `(.20,.05,.75)`.
- H2: `(.04,.15,.01)`, total `.20`, posterior `(.20,.75,.05)`.

Reference rewards are entrust `(-8,-4,+6)` and withhold `(0,0,0)` for D/C/A. Thus EU vectors are H1 `(2.70,0)`, H2 `(-4.30,0)`; actions are entrust and withhold. All arithmetic conditions on observable report content and the public model; illustrative sampled hidden states do not enter the posterior.

For the one-score-per-domain vector, the fixed not-D mixture C:A is 1:2, so `EU(entrust|not-D)=(-4+2*6)/3=8/3`; `EU(entrust|D)=-8`. Threshold:

`-8pD +(1-pD)(8/3)>0  ⇔  pD<1/4`.

Both reports have D/not-D likelihood ratio .75 under that fixed mixture. Prior odds are 1/3; posterior odds are .25; hence P(D)=.20. At .20 its expected utility is `-1.6+.8*(8/3)=+0.5333`, so it entrusts both times. The vector state collides, and its common action shows the consequence of the collision; its conclusion changes after correcting the arithmetic, but the representation limitation remains.

## 3. Memory access lifecycle

Primary persistent-memory comparison has strict two-stage access:

1. Environment emits observation O_t.
2. Method receives the shared public tuple only during the update call.
3. It updates persistent M_t using bounded temporary working memory.
4. Harness clears raw observation and temporary input buffers.
5. Later, query q_t arrives; it includes domain/action template/stakes but does **not** repeat the past report.
6. Method chooses using only `(M_t,q_t)`.

Historical observations are inaccessible unless the method serialized them in M. Temporary memory is measured at update/decision peak but cannot persist across the boundary. No-memory therefore sees q alone and is a zero-persistent-memory floor. If the application provides a current observation together with q, test that as a separately named condition, identically for all arms. The prior report must not silently reappear in the diagnostic query.

## 4. Representation claims and alternative vectors

Keep these claims separate:

- **A — specific representation limitation:** one fixed-semantic score per domain, updated by the registered binary projection, maps H1/H2 to the same state despite different reference actions. This witness supports only this statement.
- **B — conditional preservation:** a cause-conditional representation can store distinct states within a named byte budget. State encoding/byte counts establish feasibility, not performance.
- **C — candidate advantage:** the candidate beats strong alternatives on held-out decisions under equal serialized-byte and validation-compute constraints.
- **D — validation value:** validation-on beats the same representation with validation-off under matched compute and without safety/calibration regressions.

A legitimate fixed-semantic vector family assigns each coordinate a predeclared calibrated proposition probability or expected value for a fixed decision template. It fixes precision and update rules; coordinates cannot be repurposed as arbitrary real-number codes.

| Alternative vector | Distinguishes H1/H2? | Domains and generalization | Query dependence / legitimacy |
|---|---|---|---|
| `(P(D),P(C),P(A))` for secrets only | Yes | One domain; generalizes to queries with rewards over these causes, not other domains/causes | Legit focused robustness baseline. |
| Three cause probabilities per domain (9 scores) | Yes | All three domains; generalizes to unseen queries whose reward functions use the same cause ontology | Strongest probability-vector baseline; include in primary comparison. |
| Fixed action-value vector (entrust-secret, cooperate-combat, rely-fact) | Yes: H1/H2 secret value differs | All three registered templates; not new actions/stakes unless values are recomputed/stored for those contexts | Legit decision-memory baseline; include for registered templates and test unseen templates separately. |

The stronger alternatives show the witness does not establish a universal “three numbers cannot work” claim. They may eliminate the candidate advantage. Do not select only the P(D)-per-domain vector because it collides.

## 5. Common evidence interpreter audit

Design A's feature is a deterministic transform of public report content and declared channel/reliability metadata: `(P(y|D,r),P(y|C,r),P(y|A,r))`, together with domain, event class, severity, source/root, arrival, and correction events. All methods receive byte-for-byte identical per-observation features. This vector is a likelihood, not a posterior: it has no prior multiplication, normalization over the observed history, or action evaluation. It exposes no realized hidden state or evaluator output. The shared layer cannot calculate reference posterior/action.

Methods may retain/discard different components, with all persisted bytes and update operations charged. A richer representation does not receive richer *observations*: every method gets the same likelihood vector. It can retain C/A distinctions only if its declared state encodes them. The one-score vector projects likelihoods to D/not-D and loses their C/A composition; cause-vector and event log retain it. The common layer does make evidence interpretation easier and is therefore primary only for isolating retention/consolidation. Design B (same raw stream, method-specific interpreters) answers whole-system performance and confounds memory form with interpretation quality.

## 6. Synthetic-channel validity and scope

The channel is a valid distribution: each conditional report column including residual is nonnegative and sums to 1. It is internally consistent with the stated prior; the marginal report probabilities are `.40,.20,.40`. H1/H2 are matched on event, domain, severity, source/root, report count, and query; they differ in public report content. This is an informative diagnostic for the specified P(D) vector because the two report features have equal projected likelihood ratio `.75` but different C/A posterior composition.

The equal-ratio constraint is deliberately designed, not claimed to represent social interactions. **Primary diagnostic** asks whether a fixed D-only projection loses C/A distinctions when both are decision-relevant. **Robustness analysis** varies report likelihood ratios off equality and measures how quickly P(D) states separate and whether any candidate advantage remains. The primary demonstrates an information loss for this registered projection; it cannot establish prevalence, generalization, Candidate Claims C/D, or novelty. Off-manifold robustness can show sensitivity, but if the vector states separate it is no longer a collision witness.

## 7. Serialized byte estimates (updated to final proposed shared format)

Use the big-endian format in [resource accounting](resource_accounting.md). Header is 16 B and includes schema/version, representation, owner/actor IDs and record count. Projected D-only roots use 16 B metadata plus one Q16.16 logLR = 20 B; full-cause roots use 16 B metadata plus three Q16.16 log likelihoods = 28 B.

| Representation | Base | One secret-domain root | One root in each of 3 domains |
|---|---:|---:|---:|
| No persistent memory | 0 B | 0 B | 0 B |
| Scalar trust | 20 B | 40 B | 80 B |
| One-score/domain vector | 24 B | 44 B | 84 B |
| Three-cause/domain vector | 36 B | 64 B | 120 B |
| Event log | 16 B | 44 B | 100 B |
| Conditional candidate | 16 B empty; 32 B with one key | 60 B | 148 B |
| Fixed action-value vector | 24 B | 48 B | 96 B |

The common interpreter/model is 80 B once per run (36 B priors/channel, 44 B for the three domain reward rows; enum IDs fixed in code), reported outside mutable per-relationship caps and identically for every arm. Resident allocator/index overhead and temporary peaks are measured separately. Under caps 40/60/96/192/512 B, the nine-score vector with three-domain roots and the conditional candidate with three context roots both first fit at 192 B; the candidate is larger (148 vs 120 B). These revised figures supersede the earlier 40 B evidence-vector and 60 B all-domain estimates. No equal-budget advantage is presumed.

## 8. Sensitivity and fixed-point audit

The declared equal-LR family has pD=.20 throughout, H1 pC∈[.03,.15], pA=.80-pC; H2 pC∈[.65,.80], pA=.80-pC. Reward magnitudes vary D loss [6.4,9.6], C loss [3.2,4.8], A benefit [4.8,7.2]. Utilities are affine and monotone over this box, so extrema occur at corners:

- H1 minimum: pC=.15, pA=.65, D/C losses max, A benefit min: `−.20*9.6−.15*4.8+.65*4.8=+.48`; maximum: pC=.03, pA=.77, losses min, benefit max: `−.20*6.4−.03*3.2+.77*7.2=+4.168`.
- H2 maximum: pC=.65, pA=.15, losses min, benefit max: `−.20*6.4−.65*3.2+.15*7.2=−2.28`; minimum: pC=.80, pA=0, losses max: `−.20*9.6−.80*4.8=−5.76`.

Thus every permitted corner retains H1 entrust and H2 withhold, conditional on the equal-LR family. 16-bit probabilities have rounding error ≤0.5/65535 each before renormalization; conservatively, normalized three-state coordinate error is <3/65535. With maximum absolute reward sum 21.6, EU error is <`21.6*3/65535≈.00099`, far below the minimum .48 margin. Reference uses full posterior precision; this bound covers candidate state/action recovery. Vector P(D)=.20 encodes exactly as 13107; unused P(D)=.25 priors encode 16384. Q16.16 rounding of equal logLRs preserves exact H1/H2 vector-state equality. The previously reported H1 sensitivity expression evaluated to +.48, not +.24; the sign was not changed.

## 9. Remaining Gate A decisions

The finite recommendations are recorded in [gate_a_parameter_register.md](gate_a_parameter_register.md); every item is Proposed, not approved. Decisions requiring explicit researcher approval are the synthetic priors/likelihoods/rewards and robustness grid; the resource and validation caps; the fixed split/sample/power and practical-effect/harm thresholds; whether the separate shared-reward-feedback condition is in scope for DeMem; and the exact conditional merge-validation rule. Deployment-owner input is needed only if these synthetic caps or reward semantics are claimed to represent a real deployment. Baseline wire formats and operation/memory counters must still be instrument-checked before Gate A.

**Gate A remains inconclusive.** The corrected mathematical witness is valid for the registered one-score-per-domain update family. It does not show that a stronger fixed-semantic vector is inadequate or that conditional memory earns its additional bytes. No simulator or experiment was run.
