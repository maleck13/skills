---
name: kubernetes-controller-craft
description: >-
  Control-plane correctness discipline for Kubernetes controllers and operators
  (controller-runtime, Kubebuilder, client-go, CRDs). Layer on top of generic
  engineering and review skills when writing or modifying controller, API,
  manifest, or test code; reviewing PRs or diffs; creating or triaging issues;
  investigating reconciler behaviour; or designing CRD APIs. Covers eight
  correctness axes: cache footprint and resource access, reconciliation and
  convergence, watches and dependency changes, scale and resource size, status
  correctness, ownership and deletion, API and security boundaries, and
  verification suite selection.
---

# Kubernetes Controller Craft

A domain correctness discipline for Kubernetes controllers and operators. Generic engineering skills cover process (review before merge, tests as proof, spec before code); this skill encodes the failure modes Kubernetes control planes actually hit in production.

**Stance: be adversarial where failure has consequences.** Do not treat the eight axes as a rubber-stamp checklist. Walk each relevant axis trying to *break* the change: construct the missed watch window, the concurrent status write, the dependency deleted and recreated at generation 1, the cache blind spot that loops on `AlreadyExists`, the list that scales with cluster size, or the Secret that leaks into memory or logs. Apply this rigour to reconciliation, status truth, ownership, scale, and security boundaries — including your own work before proposing it. Skip it for trivial or stylistic edits where manufacturing objections is noise.

## Layering on Generic Skills

| Active skill | This skill adds |
| --- | --- |
| `code-review-and-quality` / `trust-but-verify` | The eight axes below become domain review axes alongside generic correctness, security, and performance checks |
| `doubt-driven-development` | Adversarial cross-examination applied concretely to each controller axis |
| `test-driven-development` / `go-test-audit` | Axis 8 selects which suite (unit, envtest, E2E) can actually prove the invariant before writing tests |
| `spec-driven-development` / `api-and-interface-design` | Axes 5 and 7 govern CRD boundaries, admission vs. controller validation, and status semantics |
| `debugging-and-error-recovery` | The trigger questions serve as a fault-isolation inventory across cache, watch, reconcile, and status layers |
| `security-and-hardening` | Axis 7's Secret access, informer memory, RBAC least-privilege, and untrusted-status rules |
| `performance-optimization` | Axis 4's control-plane costs: informer memory, apiserver QPS, polling amplification, and lock contention |
| `observability-and-instrumentation` | User-facing conditions (type + reason + `observedGeneration`) paired with operator metrics and safe logs |

## Applying by Activity

| Activity | How to apply |
| --- | --- |
| Writing controller, API, or test code | Apply Axes 1–3 and 5–7 while designing and coding; use Axis 8 to pick the right test layer |
| Reviewing a PR or diff | Assess all eight axes; cite exact files/symbols for every finding |
| Creating or triaging an issue | Name the axes touched, the expected invariant, and which suite + scenario will prove it |
| Investigating behaviour | Walk the trigger questions; every answer must cite a mechanism in code, not an intention |

---

## Axis 1 — Cache Footprint and Resource Access

**Trigger question:** *What does this change read or watch, through which client, and what does that cost?*

- **Inventory every `Get`, `List`, and `Watch`:** For each call, verify whether it uses the cached `Client` or direct uncached `APIReader` and why. Count live uncached `Get` calls per reconcile across stages and repeated references: reuse objects already fetched or written (e.g., via `CreateOrUpdate`), deduplicate per-reconcile reads without retaining data across reconciles, and read unmanaged cluster objects via `APIReader` when caches may be scoped.
- **Account for new informers:** Every GVK touched through the cached client starts an informer — cluster-wide unless scoped. State what memory and watch traffic each new cached type adds.
- **Event filtering is not cache filtering:** Predicates and watch map functions decide which events enqueue reconciles; `cache.ByObject` (namespace/label/field selectors) and `Transform` functions decide what stays in memory. A watch with tight predicates still pays full memory cost for its informer; a scoped cache hides objects the event or read path might expect to see.
- **Scoped cache blind spots:** Label- or field-scoped caches (e.g., `managed-by`) hide unlabelled and pre-existing foreign objects, causing `NotFound` → `Create` → `AlreadyExists` hot loops. Disable cache-backed reads (`ClientOptions.DisableFor`) or read via `APIReader` for those types, and test both a foreign object occupying the target name and a managed child missing the selector label. Cache scoping never replaces ownership checks.
- **Secrets and ConfigMaps hygiene:** Prefer metadata-only informers (`OnlyMetadata` / `PartialObjectMetadata`) with cache transforms that strip annotations (especially `kubectl.kubernetes.io/last-applied-configuration`, which can hold full Secret payloads) and `managedFields`. Read actual data via uncached `APIReader` (including inside `CreateOrUpdate` reads). Beware accidental typed cached `Get`/`List` calls that silently spin up a second full-object informer — verify absence in tests too. If reusable controller packages are imported by downstream managers, note that `Transform` and `ByObject` must be configured when constructing the cache, not after.
- **Retained payloads:** Never retain Secret or credential data across reconciles, and never let Secret values reach status, conditions, Kubernetes Events, logs, or rendered artifacts.
- **RBAC matches actual access:** Metadata-only watches reduce memory, *not* API authority — cluster-wide `get`/`list`/`watch` on `Secrets` remains highly privileged. Keep RBAC minimal (no unused mutation verbs) and verify generated RBAC manifests against actual client calls.

## Axis 2 — Reconciliation and Convergence

**Trigger question:** *If this reconcile ran twice, a thousand times, or crashed halfway through, what would the cluster look like — and what guarantees the next reconcile?*

- **Idempotency and no-op stability:** Compute desired state purely from inputs and apply via `CreateOrUpdate` or Server-Side Apply (SSA); an unchanged reconcile must issue zero writes. Render API-server-defaulted fields explicitly (e.g., volume `defaultMode`, container/probe defaults) and canonicalize slice/map ordering so re-renders match stored objects and declaration reorderings do not churn updates or roll workloads.
- **Ordering under partial failure:** Status may claim only completed work. Record intent before writes and record completion only after all writes succeed. Publish dependencies (e.g., ConfigMaps) before workloads that mount them; prune superseded revisions only after the new rollout converges; resolve and validate references before publishing workloads that cannot start.
- **Stale reads — generation vs. UID:** Cached reads lag the apiserver. Distinguish `metadata.generation` (an in-place spec edit) from `metadata.uid` (a delete + recreate, which resets generation to 1). Guard cross-resource tracking and references against UID mismatch so a recreated object is never silently confused with the deleted one.
- **Error handling and requeueing:** Return errors so the workqueue retries with exponential backoff; combine independent failures (`errors.Join`) so one bad reference does not mask others. Use explicit `RequeueAfter` polling only for dependencies whose creation or change cannot trigger a watch event.
- **Restart recovery:** No reconcile may depend on in-memory state from prior runs; everything must be re-derived from cluster state.
- **Multi-writer status coordination:** A merge patch replaces list fields (including `conditions`) wholesale. When multiple controllers write status on the same object, use optimistic locking (`MergeFromWithOptimisticLock` / `resourceVersion`) with workqueue retry on conflict, or SSA with strictly disjoint field managers.
- **Name the convergence guarantee:** For every window where a missed update could leave stale state, name the concrete mechanism that guarantees another reconcile — a watch mapping, an `Owns` trigger, a `RequeueAfter` poll, or the informer resync period as a last resort (stated aloud if so).

## Axis 3 — Watches and Dependency Changes

**Trigger question:** *Which events reach the queue, what does each enqueue, and what happens on create, update, delete, and recreate?*

- **Inventory watch wiring:** List `For`, `Owns`, `Watches`, and `WatchesMetadata` per controller. Ensure status-only writes on the primary resource do not cause self-trigger loops (`GenerationChangedPredicate` or an explicit predicate).
- **Create, update, delete, and recreate:**
  - Deleting a referenced dependency does not automatically notify consumers unless mapped. Map deletes so consumers re-reconcile, surface broken references in status, and enforce the intended behaviour (e.g., retain last-known-good published state vs. tear down).
  - Delete + recreate is a *replacement*, not an update. Map creates so waiting or affected consumers re-reconcile and record the new UID; rapid delete + recreate collapses in the workqueue into one reconcile observing only the replacement.
  - Deleting an owned child triggers its parent's `Owns` watch to recreate it.
- **Combined informer updates:** A single update event can carry both a spec edit (generation bump) and a status/membership change. Evaluate independent mapping branches separately and rely on the workqueue to deduplicate identical enqueue keys.
- **Reference removal and vanished consumers:** Removing a reference from spec must eventually clean up reverse-tracking entries on the old target — locate old targets via a field index, not by walking only the current spec. For deleted consumers, remember the shared informer evicts the object before dispatching the delete event; design cleanup on the target controller to handle absent consumers cleanly.
- **Fan-out and noise suppression:** Quantify how many reconciles one event enqueues and what bounds that fan-out. For every `Watches` or `WatchesMetadata`, name its predicate explicitly and verify it drops events that cannot change what the reconciler consumes (unrelated status writes, updates on existence-only dependencies, resyncs with unchanged `resourceVersion`) while letting data-only changes on Secrets/ConfigMaps through via `resourceVersion`.

## Axis 4 — Scale and Resource Size

**Trigger question:** *What does this cost at the expected scale — and is that scale stated, measured, or guessed?*

- **State the scale and evidence:** Name expected cardinality (CRs per cluster, references per CR, tenants/namespaces). Explicitly distinguish **measured limits** (cite the test or benchmark) from **inferred risks** (label them inferred).
- **No unbounded lists:** Every `List` inside a reconcile loop or watch mapper must use a field index, tight label selector, or bounded scope. Full-namespace or cluster-wide scans per reconcile are defects at scale even when N=3 tests pass.
- **Object size limits and fan-out duplication:** Account for etcd and ConfigMap/Secret size limits (~1 MiB). When N consumers duplicate shared content into generated ConfigMaps or append entries to shared status lists (`UsedBy`, `Consumers`), quantify growth at scale, validate generated payload sizes before writing, and bound all user-influenced text written to status/conditions (e.g., UTF-8/rune-safe truncation).
- **Patch shape:** Prefer targeted single-object patches over rewriting collections or full objects.
- **API volume and polling amplification:** Count `Get` and `Patch` calls per reconcile. Quantify periodic `RequeueAfter` load across many broken or unresolved resources (e.g., hundreds of broken CRs polling every 30 s produces sustained apiserver QPS).
- **Hot-object contention:** When N consumers patch one popular shared resource's status, optimistic-lock conflicts convert into retry storms. Quantify the conflict rate at expected scale or redesign ownership to avoid N-way writes.

## Axis 5 — Status Correctness

**Trigger question:** *What does each status field claim, who writes it, and could it be lying?*

- **Named field ownership:** Every status field needs an explicit writer (or a documented multi-writer contract). Update status with `Patch` (`client.MergeFrom`) rather than `Update` so concurrent writers on disjoint fields do not collide needlessly.
- **Publication is not runtime readiness:** Keep distinct stages honest: intent (`desired`), control-plane publication (`Programmed` / `Synced` — child manifests written), and runtime health (`Ready` — workload rollout observed via replicas, observedGeneration, and revision match). Never report runtime readiness the controller has not observed.
- **`observedGeneration` accuracy:** Set `observedGeneration` on every condition to the generation actually processed. On cross-resource conditions, report the generation the consumer *actually rendered*, never blindly the target's latest cache generation. On shared resources written by multiple consumers, ensure a lagging consumer cannot regress `observedGeneration` backwards.
- **Cross-controller validation parity:** When multiple controllers inspect the same spec field, share one validator so one resource never reports `Accepted=True` for input another rejects. Keep condition reason vocabularies stable and documented, and length-bound all error-derived condition messages.
- **Stale success vs. stage-scoped retention:** Define clearly which conditions reset on early validation errors versus which retain last-published state on later failures (for example, an invalid edit failing render while the previously published workload stays `Ready=True`). Recompute every condition belonging to every stage a reconcile path executes.
- **Concurrent patches:** Prove that concurrent status writers cannot clobber each other's conditions (optimistic lock + retry, or SSA with disjoint field managers), and test that contention path.

## Axis 6 — Ownership, Adoption, and Deletion

**Trigger question:** *What happens to each object when its parent is deleted, replaced, or goes missing — and what refuses to be adopted?*

- **Adoption safeguards:** Check `metav1.IsControlledBy` inside every `CreateOrUpdate` mutate function — and *before* any pre-flight checks on an existing child-named object — so the controller refuses to adopt or overwrite a foreign object occupying the target name, failing as an ownership conflict rather than mutating it or emitting a misleading spec-conflict error.
- **UID identity:** Owner references bind to UIDs (`SetControllerReference`), and cross-resource bookkeeping must also compare UIDs to detect delete + recreate at the same generation.
- **Garbage collection and revision pruning:** Owned children are collected by Kubernetes GC when the parent is deleted (only verifiable in E2E, not `envtest`). When a controller prunes superseded child revisions (e.g., old ConfigMaps), wait until the replacement rollout converges and restrict deletion strictly to managed/owned objects so like-named user objects are never deleted.
- **Finalizers:** Add a finalizer only when needed (cross-namespace cleanup, external resources). Cleanup and finalizer removal must be idempotent, survive crashes/retries mid-cleanup, and not deadlock deletion when external targets are already gone. Cover delete-with-finalizer in E2E.
- **Cross-namespace references:** `ownerReferences` cannot cross namespaces. Clean up cross-namespace references via field indexes, watches, or finalizers. Treat user-writable status entries as untrusted input — parse defensively and skip malformed keys.
- **Unowned referenced dependencies:** Name the exact watch or polling path for every referenced-but-unowned resource (Secrets, ConfigMaps, Services, peer CRDs), including any stale state that persists after a successful reconcile stops polling.

## Axis 7 — API and Security Boundaries

**Trigger question:** *What does the apiserver enforce, what does the controller enforce, and what must never leak?*

- **Admission vs. controller validation split:** Enforce structural, range, enum, required, and static immutability constraints in CRD OpenAPI schemas and CEL (`x-kubernetes-validations`) at admission time. Keep controller validation focused on runtime dependencies and cross-object business logic. Do not duplicate apiserver validation inside `Reconcile`, and do not push cluster-state-dependent rules into CRD schemas where admission cannot evaluate them.
- **Defaulting and pruning:** Any field omitted from the CRD schema is silently pruned by the apiserver; only write + read-back against a real apiserver (`envtest`) proves persistence and defaulting. Exported API field comments become CRD descriptions (`kubectl explain`) — describe what the field is, not commit history.
- **Compatibility and immutability:** Keep additive fields optional or gated; treat renames or removals as versioned migrations, not in-place edits. Distinguish apiserver-enforced immutability (CEL `self == oldSelf`) from stricter controller-enforced runtime restrictions (reported in status with remediation guidance). If controller or API packages are imported as a Go library by downstream projects, treat exported symbols as a versioned public contract.
- **Least-privilege RBAC and pod hardening:** Audit generated RBAC manifests against real client calls and strip unused scaffold verbs (`create`/`update`/`delete`/`finalizers`). Keep the controller manager Deployment hardened (non-root, read-only root filesystem, all capabilities dropped) and flag any change that quietly requires more privilege.
- **Sensitive data:** Secret values must never appear in status, conditions, Kubernetes Events, logs, or rendered ConfigMaps/annotations (check key presence where possible). Bound any spec content echoed into condition messages.

## Axis 8 — Verification Suite Selection

**Trigger question:** *What proves this behaviour — and which test layer can actually prove it?*

Choose the layer that can genuinely falsify the invariant:

- **Unit tests (fake client / pure logic):** Renderers, status calculators, predicates, watch map functions, pure validation. *Cannot prove:* apiserver defaulting/pruning, CEL validation, optimistic-lock/patch-conflict semantics, real informer watch delivery, or GC.
- **Integration tests (`envtest` — real kube-apiserver + etcd, no kube-controller-manager):** CRD OpenAPI schema and CEL rules, defaulting and persistence read-back, field indexes, watch wiring, multi-controller reconciliation, optimistic-lock conflicts, and apiserver-side allocations (such as Service ClusterIP/NodePort). *Cannot prove:* garbage collection, Deployment/StatefulSet/Job status progression (must be simulated), RBAC enforcement (runs as cluster-admin), kubelet probes, or live traffic.
- **E2E tests (real cluster such as kind, running the manager as shipped):** RBAC enforcement, ownerReference GC, finalizer teardown, real workload rollouts, probes, hot-reload, and actual data-plane traffic.

Verification rules:
- Assert condition **reason** and `observedGeneration` alongside `status` — `False` for the wrong reason is a defect status alone misses.
- Test CRD-only fields unread by controllers in CRD/integration tests, not controller unit tests.
- When verifying metadata-only cache discipline, ensure the test harness itself does not silently start a full-object informer.
- Explicitly name what the chosen suite *cannot* prove; cover critical unprovable behaviour in E2E or record the gap in the PR/issue.

---

## Output Discipline

For every review, issue, design note, or investigation:

1. **Cite the code (`file:line` or symbol):** "The controller retries" is an intention; "`recordStatus` returns an error on UID mismatch so the workqueue retries" is a finding.
2. **State expected scale explicitly:** Label every scale limit as **measured** (citing the test or benchmark) or **inferred**.
3. **Name the runtime signal:** For every risk identified, name what catches it in production — a user-facing condition (type + reason), an operator metric (error rate, workqueue depth, requeue volume), or a structured log/event. A control-plane failure mode with no observable signal is a finding, not a footnote.
