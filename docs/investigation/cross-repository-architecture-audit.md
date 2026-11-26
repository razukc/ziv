# Cross-repository architecture and contract convergence audit

**Inspection date:** 2026-11-26. **Audit branch snapshots:** Writmint `main` at `202ded22c01d510a9d1c760dd711f3db7e43d6d2`; Capgate `main` at `8728e28a9020646dbc2fa3f770b71143c15bdbdb`; extn `main` at `801c3f0389a0d685457576460859ec65ed8bfef2`; Skeleton Crew `main` at `30534e70da429f1673b31b91fa8b1d4f69003679`; Ziv `product` at `31f4bf39536f6b1a3bb6891e56f7981229ce86c4`. The four adjacent repositories' source and commit metadata were readable, but their Git worktree status command returned “must be run in a work tree”; do not infer those working trees are clean. The Ziv worktree was clean before this report.

## 1. Executive summary

The projects address different layers and should connect through narrow, versioned adapters. They do not currently form one interoperable architecture.

- **Writmint** provides a rich capability manifest, manifest hardening, an approval lifecycle bound to a SHA-256 version hash, permission brokers, audit wrappers, and deterministic replay of broker interactions. Its default stores and audit sink are in-memory (`src/approval.ts`, `src/replay.ts`); it is not a durable workflow engine.
- **Capgate** compiles its own string capability vocabulary into normalized sandbox artifacts for bubblewrap, Docker, or egress policies. It explicitly does not run MCP tools or enforce the generated policy itself (`README.md`, `src/policy/adapters/`). Host and OS setup determine whether declared rules actually hold.
- **Skeleton Crew** is an in-process plugin/action runtime with input validation, timeout/retry behavior, lifecycle and an in-memory bounded execution trace. It does not implement BTWS workflows, durable execution/checkpoints, or Writmint authorization. Its `ActionDefinition` is not the frozen Action Contract v1.
- **extn** scaffolds and validates Chrome Manifest V3 extension projects. Chrome permissions/host permissions are extension-host authority, not Writmint/Capgate capability contracts, and extn has no observed BTWS integration.
- **Ziv** contributes useful specialized patterns: a durable SQLite outbox/scheduler, leases, explicit state transitions and conformance tests. Its service is a haptic-device application, not the Browser Tools kernel.
- The accessible Browser Tools `btools` folder is **architecture documentation only**. It labels BTWS v1 and Action Contract v1 frozen boundaries, but also says the original normative schema/field details need recovery. BTAP's exact schema is absent. The validator and standalone deterministic engine are proposals; no implementation or conformance suite was found in that folder. No separate “Deterministic Execution Kernel investigation” document was found in the inspected accessible project set.

**Recommendation:** keep one canonical Action Contract protocol; keep capability/permission declarations, normalized policy, sandbox policy, workflow protocol, and execution histories as separate artifacts. Bind them using explicit stable references and fingerprints. Treat action capability requirements as requested needs, permission grants as host decisions, and sandbox rules as lower-level enforcement configuration; they are not interchangeable. The minimum viable convergence should be a reviewed adapter that resolves an Action Contract to a Writmint capability/action/permission set and compiles an independently authorized Capgate sandbox policy, with the host validating the links at launch. Do not build a new durable engine until requirements are compared against established durable-execution platforms.

This audit makes no claim of BTWS, Action Contract, BTAP, or cross-project conformance. The exact original frozen schemas and some kernel investigation materials were not available, so normative field-level conclusions remain open.

## 2. Repository-by-repository findings

### Writmint

**Responsibility and API.** `src/capability-manifest.ts` exports `CapabilityManifest`, `ActionManifest`, permission types (`network`, `network-dynamic`, `storage`, `ui`, `clock`, `audit`), schema verification/hardening (`verifyManifest`, `hardenManifest`, `validateCapabilityManifest`). Each action references permission IDs, declares input/output JSON schemas, handler, optional destructive flag and redaction paths. Manifest identity includes schemaVersion, id, semantic version, actions, permissions, implementation module entry and optional screens/events. This is capability package metadata, not the frozen Action Contract v1 declaration.

`src/approval.ts:ApprovalLifecycle` implements submit, approve, activate, revoke and `assertRunnable`; `hashManifest()` hashes the Writmint manifest. Approval records bind `approvedAtHash` to `versionHash`, and approval can require two distinct people for destructive actions. Storage is abstracted by `CapabilityStore`, but the included `MemoryCapabilityStore` is process-local. `buildAuditingTransports()` wraps host transports and stamps capability identity/version and approver context into audit events. Included `MemoryAuditSink` is also process-local.

`src/permissions.ts:createPermissionRegistry` provides action-scoped brokers for network/storage/clock/audit/UI. Network permissions check host, method and dynamic host policy; dynamic network path resolves and checks addresses and passes a vetted IP to a transport. The source explicitly states the broker cannot mechanically guarantee that the host transport disables redirects or connects to the pinned IP; those remain host adapter obligations. Broker coverage only exists when capability code uses the supplied brokers; it is not an OS sandbox around arbitrary module code.

`src/replay.ts:record/replay` records broker interaction inputs/outputs/errors and checks kind/order divergence. It is deterministic replay of intercepted broker calls, not replay of arbitrary process state or external world effects. The record schema is versioned but no tamper-evident chain or durable store is implied by `record()` itself. Writmint tests include `tests/unit/replay-json-stability.test.ts`, `tests/unit/manifest-verify.test.ts`, `tests/unit/approval.test.ts`, `tests/unit/permissions.network-dynamic.test.ts`, and `tests/integration/network-dynamic-replay.test.ts` (including dynamic DNS resolution and divergence). These test the library boundary and scripted transports; they do not prove production host transport compliance.

**Limits.** The README calls v0.5.x early and says API is demo-stable, not dependency-stable. Audit and record storage defaults are memory implementations. `handler` is a manifest string, not by itself a cryptographic implementation artifact identity; module bytes/package digest are not shown as approval inputs. `hashManifest` should not be assumed equivalent to Action Contract or Capgate hashes.

### Capgate

**Responsibility/API.** `src/index.ts` exports parsing/compilation/lowering; `src/policy/grammar.ts` defines capability-string grammar and `src/policy/ir.ts` typed capability and `NormalizedPolicy` IR. Kinds include fs, net, exec, env, ipc, clock and assert. `compile()` accepts a server manifest with tools and per-tool capability strings, then unions them into a server-level policy. Adapters emit `argv`, egress rules, environment injection names, assertions, provenance and notes (`src/policy/adapters/{bwrap,docker,egress}.ts`).

Capgate uses capability **requirements as its own vocabulary**, not Writmint's permission object schema. `src/policy/provenance.ts` states canonicalization is RFC 8785 and stamps manifestHash, grammarVersion and canonicalization; README says its hash projection includes server identity and capability strings, not descriptions. This differs from Writmint's manifest hash input and coverage. Neither hash can be substituted for another.

**Enforcement and gaps.** Capgate compiles; README explicitly says host enforcement is the host's job. Docker/bwrap flags can constrain process/filesystem/network according to platform semantics; egress artifacts require a host-attached network/proxy that actually honors them. `assert` declarations become assertions, not enforcement. Docker adapter notes filesystem globs are lowered to mounts and fine-grained glob enforcement belongs to the server; nested sandbox requirements require host decisions. Egress adapter can report unsupported/unenforceable policy; strict-by-default `ADAPTER_UNSUPPORTED` is tested (`tests/unit/policy/adapter.unsupported.test.ts`). Tests also cover compiler/grammar/golden artifacts and provenance. Golden compilation does not launch hostile workloads in every target OS/runtime.

### Skeleton Crew

**Responsibility/API.** `src/types.ts` exports `ActionDefinition`, `RuntimeContext`, plugin/screen/runtime types and trace types. `src/action-engine.ts:ActionEngine` registers/replaces and runs named action handlers, validates declared input (output schema is explicitly not hot-path validated in v1), applies timeout/retries and records outcomes. `src/runtime.ts` wires runtime, plugins, action engine and lifecycle; `src/plugin-registry.ts` validates plugin config and coordinates setup/disposal/swap. `src/execution-recorder.ts:ExecutionRecorderImpl` holds bounded in-memory traces and drops oldest entries when full.

`ActionDefinition` has id, handler, optional timeout, retry, memoryLimitMb, description, input/output schemas. It lacks the frozen protocol's full effect/idempotency/cancellation/artifact/capability/error declarations and canonical fingerprint model. Timeout is a `Promise.race`; this does not prove a timed-out handler stops or rolls back its side effects. Retries are process-local, use exponential delay and exclude timeout/memory errors; they can repeat non-idempotent effects unless caller design prevents it. Memory limit is approximate heap delta and no-op in browsers (`src/types.ts`, `src/action-engine.ts`).

Unit/property tests cover action contracts/engine, runtime, rollback/swap, validation-before-mutation, timeout, etc. (`tests/unit/action-engine.test.ts`, `tests/unit/action-contracts.test.ts`, `tests/property/timeout-enforcement.property.test.ts`, `tests/property/rollback-completeness.property.test.ts`). They do not establish durable workflow history, checkpointing, distributed leases, or OS-level capability isolation. `docs/use-cases/WORKFLOW_ENGINE.md` is a use-case proposal; not an engine implementation.

### extn

`src/commands/create.ts` uses `ManifestValidator` to validate generated extension manifest and referenced files. `src/core/manifest/schema.ts` defines Chrome Manifest V3 shape with Zod, including permission and host-permission structures; templates provide browser service worker/popup/content scripts. CLI is a project generator and build aid (`package.json`, `README.md`), not an execution workflow engine. Chrome extension permission grants are browser-mediated host permissions and should be modeled as host-specific authorization input; they are neither Writmint action needs nor Capgate sandbox policy. Tests cover schema, generation, templates and integration CLI flows; no cross-repository adapter/conformance suite was found. Package is `extn` 0.4.1 in package metadata.

### Ziv

`ziv/core/outbox.py` provides explicit `pending → sent → playing → played` transitions plus failed/expired/cancelled, nack, device-gone, expiry, failover and effects. `ziv/store/db.py` and `ziv/store/repos.py` provide SQLite WAL, migrations, transactions, outbox persistence, `ScheduleRepo.claim_due()` leasing and atomic `fire()`. `ziv/relay/scheduler.py:tick()` claims/fires schedule rows, expires, fails over, times out pending bodies, assigns and prunes. Tests include Hypothesis-style state machine and two-connection lease cases. These are valuable lifecycle patterns, but they are tailored to one haptic utterance/outbox and local SQLite service. Compose operations are in-memory tasks; scheduler loops and device connections are process local. README and firmware docs distinguish headless/emulator/QEMU from wearer/phone/board evidence. See the companion [Ziv capability report](capability-extraction.md).

### Browser Tools architecture and specifications

The inspected `C:\code\playground\btools` folder contains `00-Platform-Architecture.md` through `05-Implementation-Roadmap.md`, and no source packages. `01-BTWS-v1.md` says frozen architecture, but explicitly says the complete original schema and field-level rules are unavailable in this material and no parser/validator/engine/conformance suite is evidenced. `02-Action-Contract-v1.md` says frozen requirements include strict schema/profile, semantic and implementation conformance, declared inputs/outputs/effects/idempotency/cancellation/errors, and domain-separated SHA-256 fingerprinting; it cautions not to treat document validation as implementation conformance and asks to recover the original approved schema. `03-Shared-Workspace-BTAP.md` says exact acronym expansion, wire format, operations and schema are absent; it is an architecture boundary/work specification, not an implemented protocol. `04-Workflow-Validator.md` is a proposed standalone validator design with illustrative API, not implementation. `05-Implementation-Roadmap.md` is plans/acceptance gates. The platform document positions a standalone deterministic engine but is not executable code. No separate deterministic execution kernel investigation file was found in the accessible project folders; kernel responsibilities can only be discussed from those architecture notes and this audit's scope.

## 3. Responsibility and dependency map

| Component | Implemented responsibility | State / enforcement boundary | Not its responsibility |
|---|---|---|---|
| Action Contract v1 (spec baseline) | Frozen protocol requirements and compatibility target | No implementation found in accessible `btools` docs folder | Not Writmint's manifest or Skeleton Crew's local `ActionDefinition` by assumption |
| Writmint | Capability manifest validation/hardening, review/approval state, broker authorization, audit wrapper, broker replay | Memory store/sink by default; enforcement through provided brokers and host transports | Durable workflow scheduling; OS process sandbox; standardized Action Contract v1 implementation |
| Capgate | Compile MCP/server capability strings to normalized and target-specific policy | Compiler output only; OS/container/proxy/host must enforce; some rules become assertions | Tool execution, permission approval lifecycle, workflow orchestration |
| Workflow Validator (proposal) | Validate BTWS, action references, bindings, graph and policy context before execution | No implementation found; must inject registry/policy/BTAP context | Executing side effects or model planning |
| Deterministic workflow engine/kernel (proposal) | Execute only immutable validated plan; deterministic readiness/binding, outcome/cancel semantics | No executable implementation found in inspected BTWS docs; no durable kernel claimed by other repos | Defining authorization grants or sandbox policy |
| Skeleton Crew | In-process plugin/action lifecycle and local dispatch | RuntimeContext services supplied by host; no isolation boundary inherent in JS module/plugin execution | Durable workflow engine, canonical action protocol, OS sandbox |
| BTAP (proposal) | Artifact/workspace identity and access boundary | Exact schema and adapter absent | Storage product or action contract |
| extn | Generate/validate browser extension and Chrome permissions | Browser platform mediates extension host permissions | Portable workflow validation, Writmint grants, Capgate runtime sandbox |
| Ziv | Haptic messaging outbox/scheduler/device transport | Local SQLite + process-local sessions/tasks; device-side acknowledgement | Generic workflow kernel or shared artifact protocol |
| Future AI Agent (explicitly separate) | May author candidate actions/workflows | Candidate must pass validation, approval and host policy | Trusted validator, authority source, deterministic executor |

```mermaid
flowchart LR
  Author[Capability/workflow author or future AI] -->|candidate Action Contract + BTWS refs| Validator[Workflow Validator<br/>proposed]
  Contract[Canonical Action Contract v1<br/>spec frozen, package absent] --> Validator
  Workflow[BTWS v1<br/>schema recovery needed] --> Validator
  BTAP[BTAP refs and workspace scope<br/>spec incomplete here] --> Validator
  Validator -->|validated immutable plan + fingerprints| Kernel[Deterministic execution kernel<br/>proposed; no implementation found]
  Writmint[Writmint manifest / approval / brokers] -->|approval + permission grants| Host[Host authorization adapter]
  Capgate[Capgate capabilities] -->|compiled sandbox artifacts| Host
  Kernel --> Host
  Host -->|per-action dispatch| SC[Skeleton Crew adapter]
  Host -->|browser APIs / browser permissions| Extn[extn host adapter]
  Host -->|artifact reads/writes| Workspace[BTAP adapter]
  Host -->|OS-enforced process policy| Sandbox[OS / container / proxy]
  Kernel --> ExecHistory[Workflow execution history]
  Writmint --> SecHistory[Security / approval audit]
  Writmint -. broker call tapes .-> Replay[Deterministic broker replay]
```

The diagram is a proposal: arrows show candidate boundaries, not current integrations.

## 4. Contract-overlap analysis

### Action Contract versus Writmint

Writmint has substantial overlapping concepts—identity/version (`id`, `version`), action IDs, JSON input/output schemas, capability references (`ActionManifest.permissions`), destructive classification, implementation entry string, errors and approval fingerprints. The overlap is not enough to establish conformance.

| Concern | Writmint evidence | Action Contract v1 baseline in accessible docs | Convergence decision |
|---|---|---|---|
| Identity/version | `CapabilityManifest.schemaVersion`, `id`, semver `version`; separate action id | Stable action identity and contract version required | Action Contract owns canonical action identity/version. Writmint capability package may reference `(action_contract_id, contract_version, contract_fingerprint)`; do not duplicate a competing authority. |
| Input/output | Writmint restricted `JSONSchema` plus validator/hardening | Contract declares schemas and semantic conformance | Reuse schemas only through an explicitly agreed profile/version. Writmint's current type and semantics are not proof of frozen schema conformance. |
| Capability requirement | Writmint permission objects; action references permission IDs | Contract declares requirements (requirements are not grants per platform principles) | Contract holds declarative needs. Writmint/host policy separately grants/denies. Map through a loss-aware adapter. |
| Permission grants | Writmint broker registry checks manifest permissions at runtime | Host authorization remains distinct from action declaration | Keep as deployment/approval policy decision with subject, scope, context, expiry and provenance, not part of the action contract. |
| Runtime enforcement | Brokers mediate API calls when used; host transport assumptions remain | Implementation conformance and host enforcement required | Broker mediation plus OS sandbox must be treated as layered controls. Writmint cannot constrain raw syscalls/network from hostile JS by itself. |
| Approval/version fingerprints | `ApprovalLifecycle` stores `versionHash`/`approvedAtHash`; two-person approval optional | Domain-separated contract fingerprint; frozen projection to be recovered | Maintain separate fingerprints: action contract, capability package, implementation artifact, grant/policy, sandbox artifact, workflow. Link them in an approval record. Never equate a Writmint manifest hash with action hash. |
| Implementation identity | `implementation.entry` and action `handler` strings | Implementation/artifact identity required by broader audit question | Add/resolve a host-owned immutable package/artifact digest and runtime identity; a path string alone is not sufficient binding evidence. |
| Errors/idempotency/effects | Writmint structured diagnostics and broker errors; action manifest has no full effect/idempotency model in inspected type | Action Contract baseline requires declared effects, idempotency, cancellation/error semantics | Action Contract remains authoritative. Writmint runtime adapter maps declared outcomes to its broker/audit model, with unsupported semantics rejected. |
| Replay/audit | Broker call tape checks sequence; audit event wrapper is separate | Contract fingerprint and effect semantics feed workflow execution evidence | Keep replay tapes separate from workflow execution history and security audit; cross-link via invocation/run IDs and fingerprints. |

The Writmint permission model cannot be normalized losslessly into Capgate without an explicit semantic mapping: Writmint has network hosts + methods, dynamic registrable-domain policy, storage logical scopes, UI, clock, audit; Capgate has fs paths, net host/port/private-IP controls, exec binary, env injection/read, IPC endpoints, clock source, declared assertions. Some concepts have no counterpart (Writmint UI/storage logical scope versus OS filesystem and extension APIs; Capgate exec/env/ipc versus Writmint); some differ in granularity and resource model. A normalization layer must preserve source type, source ID, action scope, rationale, constraints, enforcement target, and unsupported/unmapped semantics. Unknown or lossy mappings should fail closed or be visibly marked unenforceable.

### Capgate versus Writmint

Writmint operates per capability/action and checks app-level broker calls. Capgate unions MCP tool capabilities into a server-level OS policy. Writmint `network` permission hosts/methods do not directly represent Capgate net host/port/private-IP controls; Writmint dynamic host allowlist may be more expressive on registrable domain/scheme/path but depends on a correct resolver/transport. Writmint storage permission is a logical named scope; Capgate fs is host path access. Conversely Capgate can describe process execution, environment, IPC and filesystem boundaries that Writmint has no matching permission type for. Therefore capability vocabularies overlap only partially and cannot simply be renamed.

**Enforcement layers:** Writmint broker checks are enforceable only for calls routed through its APIs and correctly constructed host transports. OS network/filesystem/process confinement is outside that library. Capgate lowers controls but Docker, bubblewrap, proxy and host plumbing enforce them; `assertions` are not enforced by the compiler. Browser extension permissions are enforced by the browser platform and should be another host-specific adapter. A permission approval must not be mistaken for sandbox confinement, and a sandbox allowlist must not be mistaken for user approval.

**Provenance:** Writmint `hashManifest()` binds its normalized capability package; Capgate's RFC8785 provenance binds its own projection of identity + capability strings plus grammar/canonicalization markers. They are different inputs/versions. Link them in a launch/approval envelope, retaining each hash and the adapter/compiler version, rather than inventing a universal hash that erases their provenance.

### Writmint versus execution kernel

Writmint already provides per-invocation broker mediation, approval gates, structured errors, an in-memory capability record, audit wrappers and deterministic replay of intercepted broker operations. It does **not** provide a workflow graph/spec, deterministic ready-action scheduling, durable workflow execution rows, checkpoints, crash recovery, durable delayed scheduling, cross-process leases/fencing, cancellation recovery, or reconciliation of external effects. `record/replay` reproduces interaction outputs for a rerun; it does not resume a crashed workflow or undo/reconcile a side effect that happened before a crash. Skeleton Crew's local timeout/retry and recorder do not fill these durable gaps.

### Ziv versus execution kernel

Ziv offers patterns to study: pure transition functions with effects (`ziv/core/outbox.py`), SQLite transactions and leased claims (`ziv/store/repos.py:ScheduleRepo`), injected clock, idempotent row deletion/insert transaction and tests for crash lease recovery. Those patterns are tailored to reminders/utterances and a local SQLite relay. Ziv has no generic workflow plan/interpreter, step checkpoint or generic external-effect journal; compose tasks are process-local and socket sends are performed after database transitions. Ziv should not be declared the kernel or used as one without a separate architecture decision.

## 5. Proposed protocol convergence and minimum references

1. **One canonical Action Contract definition.** It owns action identity/version, IO, effect and idempotency/cancellation/error declarations, artifact declarations and contract fingerprint. Writmint and Skeleton Crew should reference it via adapters, not copy an authoritative definition. Recover original v1 schema and fixtures first; no edits to frozen baseline.
2. **Separate capability/permission manifest.** A package may state required capabilities by action. Requirements are requests; grants are a separate host/organization decision. Writmint can supply validation/approval/broker patterns but should version and expose its package separately until a reviewed adapter exists.
3. **Normalized permission policy representation.** Define an intermediate, typed, provenance-preserving policy IR with explicit subjects/actions/resources/constraints and an enforcement class. Define loss-aware adapters from Writmint requirements/grants, Capgate manifest strings, and browser permissions. Do not claim semantic equality where translation is partial.
4. **Separate sandbox policy.** Capgate's lower-level process/network/filesystem artifact stays separate from application authorization. Host records which controls are kernel-enforced, proxy-enforced, browser-enforced, declarative-only or unmet, and rejects deployment when required controls cannot be enforced.
5. **Distinct workflow protocol and deterministic engine.** BTWS describes graph/bindings/order and delegates action semantics to Action Contract and artifacts to BTAP. Validator emits immutable plan; kernel accepts only that plan and uses injected ports. Preserve independence from AI/host UI. Reconstruct and pin original BTWS v1 exact schema and deterministic tie-break semantics before implementation claims.
6. **Separate histories.** Maintain workflow execution history (state/checkpoints/outcomes), security/approval audit (who approved/granted/used what), and broker replay tape (recorded deterministic I/O). Link records with immutable IDs and fingerprints; apply separate retention/privacy controls.

**Minimum stable references on a validated plan/launch record:** BTWS schema/version and workflow content fingerprint; Action Contract identity/version/fingerprint per step; immutable implementation artifact digest and loader/runtime version; capability manifest fingerprint; normalized grant/policy decision ID/version/subject/context; sandbox policy artifact fingerprint and Capgate grammar/compiler/adapter version; BTAP workspace/artifact reference IDs with access context version; validator version and plan fingerprint; execution engine version. Values and exact hash serialization must be specified per artifact, not guessed from current repositories.

## 6. Integration and dependency map

| Integration boundary | Candidate integration | Recommendation / coupling to avoid |
|---|---|---|
| Action Contract package → Writmint | Adapter resolves canonical contract, maps required capability declarations to Writmint permission records and checks implementation conformance | Writmint must not become a second contract authority; pin/reject unsupported contract semantics. |
| Action Contract → Skeleton Crew | Adapter converts a validated contract and implementation binding to registered handler metadata | Keep local `ActionDefinition` as runtime adapter only; do not claim the TS interface itself is protocol v1. |
| BTWS + Action Contract → Workflow Validator → kernel | Validator resolves contracts and compiles a frozen, immutable execution plan | Kernel must reject raw workflow JSON; no UI/AI/provider/database dependency in protocol packages. |
| Writmint grants + Capgate requirements → normalized permission policy | Loss-aware adapter maps capabilities to app broker policy and OS policy | Avoid a giant manifest merging app-level grants, system sandbox, workflow graph and artifact metadata. |
| Capgate → desktop/browser host | Host provisions container/proxy or reports unsupported limits; extn adapter maps browser-specific permissions/operations | Capgate output is not self-enforcing. Do not treat Chrome Manifest V3 host permissions as portable OS sandbox policy. |
| BTAP → extn/Skeleton Crew/kernel | Host adapter resolves artifact references and checks access at use time | BTAP schema/storage details unavailable; avoid path-only identity and importing storage SDKs into protocol. |
| Ziv patterns → future kernel | Learn from explicit transition/effect separation and leased SQLite scheduler | Do not couple kernel semantics to Ziv `Utterance`, haptic phase, wearer policy, or SQLite repository. |

### Duplicate or competing concepts

- Action identity/version/schema: Action Contract v1, Writmint `ActionManifest`, Skeleton Crew `ActionDefinition`; only the first should become canonical protocol.
- Capability vocabulary: Writmint permission objects, Capgate colon-string capability grammar, Chrome extension permission strings. These express different scopes and enforcement levels.
- Execution histories: Writmint broker call tape/audit events, Skeleton Crew local traces, Ziv event log/outbox state, proposed workflow history. They have different purposes and durability.
- Validation: Writmint manifest hardening, Capgate grammar/compiler checks, Skeleton Crew input/config validation, extn Chrome manifest validation, proposed Workflow Validator. Avoid conflating package validity, workflow validity, approval, runtime authorization, and sandbox enforcement.
- Retry/cancel: Skeleton Crew in-process retry/timeout; Ziv outbox retry/failover; Action Contract semantics are proposed normative behavior. Must be reconciled per effect/idempotency guarantees.

### Missing interfaces

- Canonical Action Contract parser/validator/fingerprint implementation plus fixtures.
- BTWS schema/parser and conformance suite; validator API and immutable plan schema.
- BTAP reference schema/resolver/access-check adapter.
- Stable implementation artifact identity and reproducible loader/runtime identity.
- Writmint ↔ canonical contract adapter; permission requirements vs grants model.
- Permission IR adapters for Writmint, Capgate and Chrome host permissions, including explicit unsupported mappings.
- Host launch API that binds approvals, grants, sandbox outputs, implementation digest and workflow plan.
- Durable execution/checkpoint/lease/effect-reconciliation interface, if requirements require restartability.
- Conformance suites across process/runtime boundaries; none found that exercise these projects together.

### Unwanted coupling risks

Do not make the protocol package depend on Skeleton Crew internals, extn CLI/Chrome types, Writmint store implementation, Capgate adapters, a model SDK, or Ziv's SQLite/haptic domain. Avoid a single fingerprint covering unrelated content, a universal permission enum that cannot preserve enforcement semantics, UI-owned validation, and treating compiler output as enforcement proof.

## 7. Critical gaps and risks (prioritized)

| Priority | Risk | Evidence / test boundary |
|---|---|---|
| **P0** | Approval-to-code binding incomplete | Writmint hashes manifest and approval hash (`src/approval.ts:submit/approve/assertRunnable`), but manifest `implementation.entry`/`handler` strings do not prove bytes executed match approval. Need immutable artifact digest and loader verification. |
| **P0** | Capability escalation via bypass/untrusted code | Writmint brokers enforce only calls through broker APIs; raw network/filesystem/process APIs remain available to in-process JS absent separate sandbox. `src/permissions.ts` explicitly calls out transport redirect/IP-pin obligations. No test proves hostile code cannot bypass brokers. |
| **P0** | Sandbox artifact mistaken for enforced policy | Capgate README says host must enforce; Docker adapter says host must attach network honoring egress and not use host network. `assertions` are emitted metadata; adapter tests check artifacts, not complete host runtime enforcement. |
| **P1** | Capability/permission vocabulary loses meaning if naively normalized | Writmint permission union and Capgate IR are materially different; no cross-project mapping or conformance tests. |
| **P1** | Replay is not durable execution | Writmint `src/replay.ts` tapes broker calls; memory stores/sinks. No workflow checkpoints, crash recovery or external side-effect reconciliation. |
| **P1** | Non-idempotent retry/timeout ambiguity | Skeleton Crew `src/action-engine.ts` retries handler failures but cannot undo already-applied side effects; timeout via race does not guarantee handler cancellation. `ActionDefinition` lacks idempotency declaration. Tests cover timeout/retry mechanics, not exactly-once external effects. |
| **P1** | Cross-process persistence/leases absent in candidate runtimes | Writmint stores and Skeleton Crew recorder are memory based; Ziv has local SQLite leases but not generic multi-worker fencing. No common durable store or execution history. |
| **P1** | Cross-platform browser/desktop guarantees differ | extn is Chrome MV3 scaffold; Capgate bwrap/Docker policies have target-specific unsupported rules; Writmint host transport requirements are normative obligations. No shared cross-platform conformance harness. |
| **P2** | Spec source incomplete | Accessible `btools` docs explicitly lack complete original BTWS/Action Contract/BTAP wire schemas. Implementations must not freeze inferred fields. |
| **P2** | Audit/history confusion | Writmint replay tape, Writmint audit events, Skeleton Crew bounded trace and Ziv content-free events are not interchangeable or necessarily durable/tamper-evident. |
| **P2** | Browser permissions interpreted as portable capabilities | extn's Chrome manifest schema validates Chrome-specific permissions. It does not determine server/network/OS process confinement or user approval semantics. |

## 8. Build-versus-adopt implications

**Build only the missing protocol glue:** recover frozen schemas, implement a standalone Action Contract package and BTWS validator/plan format only where no existing authoritative package exists, plus thin adapters and cross-project conformance tests. Reuse Writmint for approval/broker patterns, Capgate for sandbox policy compilation, Skeleton Crew where its in-process lifecycle fits, extn for extension scaffolding, and Ziv only as a lifecycle/scheduler case study.

**Do not assume the durable kernel should be new.** First write requirements for deterministic ordering, durable steps, state storage, timers, leases/fencing, retries, cancellation, idempotency, compensation, external-effect reconciliation, worker/process topology, portability and operational model. Then compare a custom small engine with established durable-execution/workflow platforms, including their replay model and licensing/hosting constraints. The inspected repositories do not select a platform and their local replay/scheduler mechanisms are not enough to justify either adoption or a new kernel. A focused follow-up should compare concrete candidates against those requirements before engine implementation.

## 9. Recommended next investigation

1. Recover the original approved BTWS v1 and Action Contract v1 schemas, fixtures, and decision record; verify hashes/field rules against these docs without changing the frozen baseline. Obtain the authoritative BTAP protocol. Identify the missing deterministic-kernel investigation or confirm it does not exist.
2. Produce a versioned semantic mapping table for every Writmint permission, Capgate capability, and Chrome extension permission; label unmappable/unenforceable cases and define fail-closed behavior.
3. Threat-model execution in each host: malicious action code, transport redirects/DNS rebinding, secret injection, extension host permissions, side-effect retry, sandbox escape and approval artifact substitution. Add integration tests at host boundaries, not just compiler/broker unit tests.
4. Prototype a non-production contract adapter with fixtures: Action Contract → Writmint validation/approval → permission IR → Capgate output → host launch record. Verify every fingerprint and artifact digest can be independently checked.
5. Compare existing durable-execution platforms against written requirements; do not equate broker replay or in-process retries with durability.
6. Define separate storage/retention/integrity requirements for workflow execution, security audit, and replay tapes, then test crash and tamper scenarios.

## 10. Questions not resolved by available code/material

- What are the exact original normative BTWS v1 and Action Contract v1 schemas, tie-break rules, canonicalization projection and accepted conformance fixtures?
- What is the approved BTAP acronym expansion, wire protocol, artifact identity model and workspace access semantics?
- Where is the referenced “Deterministic Execution Kernel investigation,” and does it select a build/adopt strategy or implementation?
- Should Writmint permissions describe capability requirements, grants, or both? How are grants scoped to action, user, tenant, workflow, host, time and environment?
- What package/module bytes are covered by Writmint approval, and how will launch-time verification prevent handler substitution?
- Which Capgate capability kinds can each target actually enforce on supported OS versions, and who verifies network/proxy topology and assertions?
- How should action-level requirements map into Capgate's server-level union without over-granting every tool in that server?
- Is Skeleton Crew expected to run trusted plugins only? If not, what process/realm boundary supplies isolation, and how are cancellation and timeout enforced?
- What external-effect guarantees are required: at-most-once, at-least-once, idempotency keys, compensation, or human reconciliation?
- Which durable execution product/platforms and deployment environments are allowed, and what portability/operational constraints decide build versus adopt?
- What is the intended browser role: extn as workflow host, UI only, or a packaging tool? Which browser permissions are granted by user versus organization policy?
- What common run ID, invocation ID, principal ID, policy decision ID and fingerprint references can be safely propagated without disclosing data?

## Evidence inspected

**Writmint:** `README.md`, `package.json`, `src/capability-manifest.ts`, `src/permissions.ts`, `src/host-policy.ts`, `src/approval.ts`, `src/replay.ts`, `src/errors.ts`, unit/integration replay, approval, hardening and dynamic-network tests.

**Capgate:** `README.md`, `package.json`, `src/index.ts`, `src/policy/{grammar,ir,compiler,provenance}.ts`, `src/policy/adapters/{support,bwrap,docker,egress}.ts`, policy compiler/provenance/adapter tests and golden fixtures.

**Skeleton Crew:** `README.md`, `package.json`, `src/{types,action-engine,contract-validator,execution-recorder,runtime,plugin-registry}.ts`, action/runtime/property tests, `docs/use-cases/WORKFLOW_ENGINE.md`.

**extn:** `README.md`, `package.json`, `src/core/manifest/{schema,validator,generator}.ts`, `src/commands/create.ts`, templates and manifest/integration tests.

**Ziv:** `README.md`, `docs/ARCHITECTURE.md`, `docs/ROADMAP.md`, `ziv/core/`, `ziv/relay/`, `ziv/store/`, `ziv/wire.py`, tests, firmware and CI; companion `docs/investigation/capability-extraction.md`.

**Browser Tools specs:** `C:\code\playground\btools\00-Platform-Architecture.md` through `05-Implementation-Roadmap.md`. A file search across `C:\code\playground` found no separately named kernel investigation document.

No tests were run for this audit. No source code or specification was modified.
