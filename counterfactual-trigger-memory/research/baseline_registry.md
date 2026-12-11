# Baseline registry (proposed; requires Gate A approval)

This registry fixes a finite primary family for comparison. All methods receive the same Design A evidence tuple and have the same per-run persistent cap, temporary-memory cap, and validation-call cap. Exact logical serialization is counted; resident allocations are measured separately. Fixed meanings are prohibited from being repurposed as numeric history codes.

## Common notation and update rules

Latent causes are D/C/A, in that order. The frozen candidate channel supplies root-level likelihood vector `l=(P(y|D),P(y|C),P(y|A))`. For independent provenance roots, updates multiply likelihoods (add log likelihoods). In this finite pilot, every root contributes one canonical evidence item: an exact repeated report under the same root is a duplicate and adds no update; nonidentical multiple reports sharing one root are not generated. This avoids an unspecified within-root correlation model; a future joint-report bundle requires a separate registered channel. A correction/retraction removes the complete contribution for its root and recomputes from remaining roots. Priors are shared across methods: per domain `(.25,.25,.50)`; scalar pooled prior uses the same prior once. Likelihood tables and priors are read-only shared model data, not hidden labels; the 80 B common package is reported once per run.

Ties resolve to withhold. At decisions, methods use the common frozen reward table and their own stored belief/state. Severity selects the registered consequence/reward stratum; it does not update intent. Conflicting evidence updates by Bayes and may reverse a previous decision. Duplicate root evidence is ignored until a joint-root correction arrives. No decay is applied: age is retained for deterministic eviction only. All scores use uint16 probabilities over 65535, round-half-up, then normalize on decode where needed. Log likelihoods use signed Q16.16 natural-log units.

## Deterministic lifecycle and resource limits

Update input is the current public tuple only. The method has at most **4 KiB temporary working memory** during update and **4 KiB** during decision; the harness measures peak allocation, clears the tuple and scratch at update return, and exposes only `(persistent state, query)` later. Primary persistent caps are **40, 60, 96, 192, and 512 bytes per owner–actor relationship**. Validation-call caps are separately **0, 4, and 16 probe evaluations per update**, with 4 as the primary validation-on setting. A probe evaluation is one proposed merge × one prespecified public counterfactual continuation, evaluated across all registered queries/actions; count each query/action evaluation separately. Probe costs, likelihood-table evaluations, and temporary bytes are reported separately. No implicit over-cap state is permitted.

All caps are identical across methods in each frontier cell. Methods may use less than the cap. If a state would exceed it, the deterministic eviction rules below apply. Report logical serialized bytes, resident bytes, temporary peaks, update operations, decision operations, and validation counts separately.

## Registered methods

### 1. No persistent memory

- **State/semantics/precision/init:** empty; zero bytes, initialized empty.
- **Update:** discard every observation. No provenance or retraction state.
- **Contradictions/correlation:** cannot use earlier evidence; only the current query is available. No retraction operation.
- **Decision:** compute the query-only prior action from the shared reward row; prior expected utilities are 0 (secret), −1.5 (combat), and +2 (facts); use the query row and choose cautious on ties. No last report or reference posterior is available.
- **Capacity/compute:** no eviction. 4 KiB temporary cap still applies; update O(1), decision enumerates current actions. Primary role is a floor.
- **Size:** 0 logical bytes; fixed harness metadata excluded equally for all arms.

### 2. Scalar trust

- **State:** one `P(D)` score pooled across domains, plus optional root ledger. Initialization `.25`.
- **Update:** project each per-item likelihood to D/not-D using the shared fixed C:A mixture 1:2, combine independent-root logLRs, and Bayes-update scalar odds. The pooled scope is explicit. Root sidecar supports de-duplication and exact root retraction.
- **Contradiction/correlation/retraction:** contradictory roots add negative logLR; same-root reports use one joint likelihood; retraction removes that root and recomputes. If eviction is required, remove oldest complete root and recompute.
- **Decision:** apply the fixed C:A mixture and domain query reward row: `EU_focal=pD*uD+(1-pD)*(uC+2uA)/3`; choose focal iff EU>0. It cannot represent domain-specific base rates.
- **Capacity/compute:** O(number of roots) for recomputation; O(1) score decision plus query actions. No decay.
- **Size:** 20 B base; 20 B per retained projected root; one-root total 40 B. Header/padding in common wire format.

### 3. One-score-per-domain evidence-aware vector

- **State:** `(P(D_secrets),P(D_combat),P(D_facts))`, each uint16, each initialized `.25`; root ledger retains projected logLR and domain.
- **Update/contradiction/correlation/retraction:** same projection and root handling as scalar, applied only to the matching domain. Exact duplicates under one root are idempotent; the pilot does not generate a nonidentical multi-domain root bundle. Explicit retraction removes the root contribution.
- **Decision:** use fixed C:A=1:2 conditional utility within queried domain and frozen domain reward row. This is the registered vector that collides on the equal-LR witness.
- **Capacity/compute:** base 24 B and 20 B/root (44 B for one root); evict oldest complete root, recomputing affected score. Update O(roots), decision O(actions).

### 4. Three-cause-per-domain probability vector (mandatory strong comparator)

- **State:** nine uint16 values `(P(D_d),P(C_d),P(A_d))` for each of three domains. Each domain has an independent posterior; all use the same published domain prior and common likelihood parameters, but posterior updates and evidence ledgers are domain-specific. Initialization repeats `(.25,.25,.50)` for each domain.
- **Update:** multiply the matching domain's cause masses by the public likelihood vector and normalize. Independent roots combine by multiplication. Contradictions can shift mass in either direction. Same-root exact duplicates are idempotent; nonidentical correlated bundles are outside this pilot. Root ledger stores the three log likelihood contributions, root/domain/time/status. Explicit retraction removes that contribution and recomputes. This preserves C/A composition and can represent held-out combinations of known causes and events; it cannot represent a new latent cause absent from the ontology.
- **Decision:** compute expected utility from the stored cause posterior for any registered action/reward vector; unseen combinations generalize if their utility is expressible over D/C/A and registered domains.
- **Capacity/compute:** no decay; evict oldest complete root per domain, recomputing that domain posterior. Nine-value state is 36 B including header/alignment; each provenance root is 28 B; one root total 64 B. Update O(roots + 3 causes), decision O(actions × causes).

### 5. Event log with provenance and evidence retention

- **State:** ordered records `(time,source_id,root_id,domain,event_class,severity,report_feature,reliability,status,likelihood[D,C,A])`; all fields are public. Likelihoods are recorded as three uint16 values. Shared root-joint interpretation metadata is retained once per root; repeated same-root reports replace the root's joint record rather than being multiplied independently.
- **Update:** append/replace a record using the public feature. Contradictory evidence remains as separate roots. Exact same-root duplicates are idempotent. A retraction marks the root inactive; inactive roots remain until evicted so the correction is auditable.
- **Decision:** scan active records, group by root, apply declared joint-root likelihoods to the shared prior and then the frozen reward table. This is a deterministic Bayes aggregation over retained evidence, not access to evaluator posterior.
- **Capacity/compute:** oldest complete root first; if a root spans records, evict the entire root. No semantic compression or decay. Header 16 B; each packed record 28 B (including aligned metadata and likelihoods); one root record totals 44 B. A 40 B cap cannot retain one record; at 60 B it retains one; at 96 B it retains two (72 B); at 192 B six (184 B); at 512 B seventeen (492 B). Update O(1) append or O(n) eviction; decision O(n + roots×causes×actions). Temporary aggregation capped at 4 KiB.

### 6. DeMem-style decision-conflict partition adaptation

- **Scope:** explicitly an adaptation, not a reproduction or guarantee of DeMem. It is included only if the environment exposes the same public post-decision reward signal to every method; otherwise mark this arm unavailable rather than substituting reference labels.
- **State:** up to K=4 partition prototypes, each fixed context key, action counts, observed reward sums and squared sums, plus cannot-link edges and epoch. The context key is the public `(domain,event_class,severity_bucket)` tuple. Rewards use signed Q16.16. No hidden intent or reference action enters.
- **Update:** in the separate reward-feedback stratum, all methods receive the same public scalar reward after every action as part of the next update tuple. Update the routed prototype. Rebuild at global interaction counts 1,2,4,8,… For each context/action, use a Hoeffding interval on reward scaled to [0,1]: mean ± `sqrt(ln(2/δ)/(2n))`, clipped to [0,1], with `δ=.05/(3×|A|)`. A context has certified best action a iff its lower bound exceeds every other action's upper bound. Add a cannot-link edge when two contexts have different certified best actions; deterministically greedy-color sorted keys into at most K=4 groups. If more than K colors are needed, merge the pair with smallest interval distance, tie by key. Epoch/rebuild operations are charged.
- **Contradictions/retraction:** evidence reports do not update this arm; it learns from public reward feedback. A source correction without a reward correction is ignored by this reward-partition state. A reward correction linked to a decision record subtracts/replaces that sample. Correlated report duplicates are not reward samples; one decision outcome is one reward sample.
- **Decision:** route by frozen prototype assignment; choose action with highest empirical mean, ties by action order; unvisited actions use the common prior action value 0 under the registered prior/reward table. No time decay; epoch statistics retain all data or evict oldest complete decision record under cap and recompute.
- **Size/compute:** header 16 B; prototype 32 B each (context key, epoch/counts, action sums/squared sums); 8 B per cannot-link edge; 8 B per context route. At K=4 and 3 contexts, prototypes/routes plus header, no edges: 168 B; add 20 B per retained reward observation (188 B minimum with one; 228 B with three). At most six edges adds 48 B; with three retained reward records, the all-edge state is 276 B. Cap eviction drops oldest decision records then rebuilds at next epoch; if sufficient state cannot fit, report the arm as cap-infeasible. Computation O(contexts²) at rebuild and O(K) route/decision. This arm needs the reward-feedback design explicitly approved.

### 7. Conditional causal-memory candidate

- **State:** sparse table keyed by `(domain,event_class)`; each record stores the D/C/A posterior for that key, latest update time and confidence as posterior entropy bucket. Per-root ledger stores root/time/domain/event-class/status and three Q16.16 joint log likelihoods. A rule applies only to an exact registered key; no fuzzy or learned key expansion. This is a conditional cause representation, not a claim that the full CTM architecture is implemented.
- **Update:** Bayes-update the matching record from common likelihoods; create a record from the shared prior when key is new. Independent roots add; correlated evidence is jointly scored per root; retraction removes root and recomputes affected key. Contradictory evidence revises posterior. No decay.
- **Decision:** select the exact matching key; if unseen, fall back to shared prior. Compute registered action utilities from posterior and query. The representation can generalize across unseen evidence sequences for a seen key, but not to unseen keys absent a registered ontology rule.
- **Validation on/off:** normal updates keep exact `(domain,event_class)` records. When the byte cap would be exceeded, propose merging the oldest two event-class records within a domain into that domain's wildcard event-class record (`event_class=255`). The merged posterior is recomputed from the shared prior and the product of all retained independent-root likelihoods from both child keys; root records retain original event-class IDs for replay/retraction. V=0 accepts that merge; if there is no same-domain pair, evict the oldest complete key. V=4 compares current actions and four frozen continuations (report_accident, report_coercion, other/ambiguous, retract oldest root) on merged and separate states for all registered queries. Accept only if every action agrees; otherwise evict the oldest complete key to satisfy the cap. If the cap is still exceeded, repeat deterministic eviction until it fits. No reference posterior/action is supplied. Four continuation evaluations are charged; each query/action evaluation is additionally counted. This tests decision preservation, not causal truth.
- **Capacity/compute:** record header 16 B; context record 16 B; each root 28 B. One key plus one root is 60 B; two keys/one root each are 104 B. Evict oldest complete key and its roots by last-update time, ties by key; record loss explicitly. Update O(roots+causes); validation O(V×actions×causes); decision O(actions×causes).

### 8. Fixed action-value vector (secondary diagnostic)

- **State:** three signed Q8.8 expected values for the fixed registered actions `entrust-secret`, `cooperate-combat`, `rely-facts`; they initialize to prior expected utilities `(0,−1.5,+2)` for secrets/combat/facts under the registered rows. A per-root delta ledger permits correction; no causal posterior is retained.
- **Update:** update the canonical action value associated with the observed domain using common per-item likelihood and fixed reward table; query need not be present during update. Contradictory roots revise by recomputing from retained root deltas; same-root reports use joint likelihood; retraction removes root delta.
- **Decision:** choose the focal action iff its stored value exceeds the cautious action value 0; ties choose cautious. It can distinguish H1/H2 for this query, but is a query-catalog shortcut, not general-purpose memory; it cannot recompute values for new actions/stakes without raw belief state.
- **Capacity/compute:** 24 B base plus 24 B/root; 48 B one-root. Evict oldest complete root and recompute. It is a secondary diagnostic only and must also be tested on held-out stakes/actions to demonstrate its expected scope limitation.

## Temporary working-memory bounds

All methods use the same 4 KiB peak cap at update and decision. Implementations must stream over persistent records rather than copy full histories. Proposed scratch upper bounds below exclude the common input tuple, which is identically supplied and separately measured:

| Method | Update scratch bound | Decision scratch bound |
|---|---:|---:|
| No memory | 64 B | 64 B |
| Scalar | 128 B (three cause accumulators, one projected score, loop state) | 128 B |
| One-score/domain | 160 B (three scores and root accumulator) | 160 B |
| Nine-score vector | 192 B (three cause accumulators, normalize buffer) | 192 B |
| Event log | 256 B streaming one record/root at a time | 256 B streaming accumulator |
| DeMem adaptation | 1,024 B rebuild scratch for 3 contexts/K=4/6 edges | 256 B route and action scan |
| Conditional | 512 B update/recompute; 1,024 B during four-probe comparison | 256 B query/action calculation |
| Fixed Q vector | 128 B root recompute | 128 B |

These are fixed allocations/caps to verify with the instrumented implementation. If an implementation exceeds its proposed bound but remains under 4 KiB, record the actual peak and treat the bound as rejected before examining comparative outcomes; if it exceeds 4 KiB, that arm is infeasible at the registered operating point.

## Fixed-semantic vector family and selection

Permitted vectors have preregistered coordinate meanings (calibrated probabilities or Q values), precision, priors, transition equations, and query role. No arbitrary coding or post-outcome semantic selection. The **primary representation comparison** includes one-score/domain and the nine-score D/C/A-per-domain vector. Conditional causal memory and event log are also primary. The fixed action-value vector is secondary because its semantics are tied to the registered query catalog. A three-cause vector is not weakened: it receives all three causes and all domains and is the principal falsifier of conditional memory.

## Byte format and common schema

All records are big-endian, no compression, 4-byte aligned. Shared 16-byte header: schema version u8, representation tag u8, domain count u8, flags u8, owner ID u32, target/actor ID u32, root/record count u16, reserved u16. Ontology IDs are uint8; source and root IDs are uint32. Score vector payloads are u16 per probability or signed Q8.8 per value. Full-cause per-root log likelihoods are 3×i32 Q16.16; metadata is root ID u32, source ID u32, time u32, domain u8, status u8, event-class u8, reserved u8 = 16 B, plus 12 B likelihoods = 28 B. The scalar and one-score vector store only a projected D/not-D logLR (one i32) after the common update; their root record is 20 B and cannot reconstruct the C/A split. The nine-score vector and conditional candidate use the full 28 B record. All size tables and caps below use this corrected common metadata. The public interpreter has one 80 B read-only model package per run: 36 B priors/channel likelihoods and 44 B reward table (three domains × two actions × three causes, Q8.8, plus 8 B header). It is common environment state, not mutable agent memory; report it once per run identically for all arms. Methods receive the current per-item likelihood and query reward row through the common interface. Fixed action-value root deltas use the same 16-byte metadata plus three Q8.8 deltas (6 B), padded to 24 B.

## Corrected logical size summary (one owner–actor)

| Representation | Empty/base | One secret-domain root | One root in each domain |
|---|---:|---:|---:|
| No memory | 0 B | 0 B | 0 B |
| Scalar trust | 20 B | 40 B | 80 B |
| One-score/domain evidence vector | 24 B | 44 B | 84 B |
| Three-cause/domain vector | 36 B | 64 B | 120 B |
| Event log | 16 B | 44 B | 100 B |
| Conditional candidate | 16 B empty; 32 B with one key | 60 B | 148 B |
| DeMem adaptation | 168 B partition base | 188 B with one reward observation | 228 B with three reward observations; no edges |
| Fixed action-value vector | 24 B | 48 B | 96 B |

The nine-score vector represents all three domains at 120 B with one root/domain; the conditional candidate costs 148 B for three keyed contexts and roots. Both fit the primary B=192 cap; no storage advantage for the conditional candidate is presumed. Allocator/resident overhead, shared tables and update scratch are not hidden in logical size: measure and report each separately. If schema implementation changes any field, recompute all caps before registration.

## Proposed memory and validation frontier

Use persistent caps **40, 60, 96, 192, 512 B** per relationship, identical across arms. At 40 B the scalar with one projected root (40 B), base vectors, and fixed values fit; the one-score vector with root is 44 B and event logs do not retain a complete record. At 60 B the one-score vector (44 B) and one-key conditional candidate (60 B) fit; nine-value vector with provenance does not (64 B). At 96 B scalar/one-score/fixed-Q fit with one root/domain, while nine-score, event log and conditional do not. B=192 is the primary full three-domain comparison; the nine-score, event-log and conditional states fit with one root/domain, while DeMem needs 228 B for three reward records before edges. B=512 is the higher-budget convergence point. Infeasibility is a result, not a reason to change cap.

Validation caps V are **0, 4, 16 probe evaluations/update**, crossed with memory caps only for conditional memory; primary validation comparison is V=0 vs V=4 at equal B. V=16 is a cost sensitivity point. Report the full regret–bytes–validation frontier, never a single “equal resources” result based on slots.

Temporary peak caps are **4 KiB update and 4 KiB decision** for every arm. Treat cap exceedance as infeasible and report it. Report all size estimates as logical serialized bytes and measure resident bytes and temporary peaks during later implementation.
