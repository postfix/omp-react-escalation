# OMP ReAct Recovery Escalation Extension

**Repository:** `omp-react-escalation`  
**Document:** Production Engineering Specification  
**Version:** 2.0.1  
**Status:** Final implementation specification; implementation and benchmark validation pending  
**Target runtime:** Oh-my-pi `@oh-my-pi/pi-coding-agent` 17.2.1; Bun 1.3.14 or later  
**Validated against upstream:** 2026-08-01  
**Supersedes:** SPEC v1.0

### Revision 2.0.1

This revision corrects the context-percentage contract to match OMP: `ContextUsage.percent` is expressed in percentage points on a `0..100` scale. A configured value of `75` means 75% of the active model context window. The value `0.75` means 0.75%, not 75%. No state-machine or escalation-policy semantics changed.

## Repository description

> Oh-my-pi TypeScript extension that observes configured verifier outcomes at completed ReAct turns and advances through user-approved model, reasoning-effort, and sequential-thinking recovery targets only after bounded external evidence that the current trajectory is not recovering—without a prompt router, embedding model, critic, or additional LLM call.

---
OMP ReAct Recovery Escalation is an Oh-my-pi extension that automatically increases the model capability or reasoning effort when the current coding agent repeatedly fails to recover from compiler, test, build, or static-analysis failures.
The extension lets the current model handle ordinary failures through the normal ReAct loop. It escalates only when the same configured verifier continues to fail after later recovery attempts. It does not use a separate router, judge, embedding model, or additional LLM call.
For example, Oh-my-pi may begin with a cheaper coding model. If that model receives a failing test, attempts to fix the problem, reruns the same test, and continues failing for a configured number of recovery attempts, the extension advances to the next user-approved model, higher reasoning effort, or the sequential-thinking skill.
---




## 1. Executive decision

The extension MUST NOT predict task complexity from the initial prompt.

The extension MUST NOT call a routing model, critic model, judge model, embedding model, or any other provider endpoint.

The extension MUST NOT ask the active model to decide whether it is capable of solving the task.

The extension observes the ReAct loop that Oh-my-pi already executes:

```text
model turn
    -> tool calls
    -> tool observations
    -> completed turn
    -> next model turn
```

A failed compiler, build, test, or static-analysis command is ordinary ReAct feedback. It does not by itself justify escalation. The current model receives later turns in which it can inspect the failure, change its approach, and rerun the same configured verifier.

The production mechanism is:

```text
configured verifier fails on completed turn N
    -> open one verifier-scoped recovery episode
    -> allow ordinary later ReAct turns
    -> observe a later outcome of the same verifier scope
       ├─ success: close that episode
       ├─ failure: count one failed recheck
       └─ inconclusive or absent: preserve the episode without counting failure
    -> advance one configured recovery target only when:
       1. a deterministic episode threshold is reached; and
       2. the current completed turn contains a conclusive failure for that episode
```

Escalation decisions MUST be made only at `turn_end`. Individual `tool_result` events MUST NOT advance counters or switch models.

The extension uses the current OMP model-visible context. Compaction and tool-output pruning may have changed that context; this specification does not claim that the next model receives an unmodified or complete historical transcript.

---

## 2. Problem statement

A cheaper coding model can solve many routine tasks. Starting every task with the most expensive model can waste money. Prompt-only difficulty routing is unreliable because the real difficulty often appears only after repository inspection, tool execution, compilation, or tests.

The runtime therefore needs a mechanism that:

1. starts with the model already selected by OMP;
2. permits normal ReAct diagnosis and correction;
3. recognizes bounded failure to recover from trusted external verifier evidence;
4. advances through a user-approved recovery ladder;
5. preserves the current OMP model-visible trajectory;
6. performs no additional LLM/provider call of its own;
7. cannot be driven to expensive or cross-provider targets by repository content;
8. cannot promote untrusted build/test output into privileged instructions;
9. can run in observe-only mode before automatic switching is enabled.

---

## 3. Goals

The implementation MUST:

- be an OMP TypeScript extension;
- import the public extension API from `@oh-my-pi/pi-coding-agent`;
- make escalation decisions only at `turn_end`;
- make at most one target transition per completed turn;
- treat the first verifier failure as a baseline, never as stagnation;
- keep independent recovery state for each verifier scope;
- preserve episode age and total failed rechecks when failure output changes;
- use conservative exact fingerprints, not semantic-equivalence claims;
- support only explicitly configured foreground synchronous Bash verifiers in version 2.0;
- treat timeout, background execution, cancellation, approval failure, an error without structured exit status, malformed exit metadata, and contradictory result metadata as inconclusive;
- use trusted user configuration for every model, provider, effort, threshold, and skill decision;
- default to observe-only operation;
- prevent repository files from selecting providers, models, effort, thresholds, skills, or costs;
- avoid placing raw command text, raw verifier output, repository paths, or proposed solutions into privileged context;
- advance monotonically through configured recovery targets during one logical run;
- treat model, thinking effort, and skill activation as independent target dimensions;
- preserve manual user model/thinking changes;
- apply target changes transactionally and recover safely from partial failure;
- restore only extension-owned state after terminal completion;
- support `sequential-thinking` as an optional final recovery target;
- record non-sensitive audit events;
- ship adversarial unit and integration tests;
- measure cost per verified task before automatic mode is considered production-enabled.

---

## 4. Non-goals and explicit limitations

Version 2.0 MUST NOT implement:

- initial-prompt routing;
- keyword-based task-complexity classification;
- embedding retrieval or vector search;
- a routing knowledge base;
- a separate LLM critic or judge;
- model self-confidence routing;
- natural-language output-quality grading;
- semantic comparison of arbitrary failures;
- a general-purpose agent-loop detector;
- automatic architecture, research, or document-quality judgment;
- automatic generation of a probable solution;
- general workspace-mutation tracking;
- automatic parsing of every build system;
- automatic background-job verifier correlation;
- automatic monetary-price optimization;
- automatic context compaction before escalation;
- automatic de-escalation inside an active run;
- project-controlled model or provider targets;
- persistence of active recovery episodes across session switches, extension reloads, or process restarts;
- guaranteed restoration after forced process termination, process crash, or extension hot reload.

Tasks without an objective configured verifier are outside automatic escalation scope. They remain on the model selected by the user or ordinary OMP configuration.

The mechanism detects stagnation around configured verifiers. It does not detect every possible failed tool loop, repeated bad edit, design mistake, or low-quality terminal answer.

---

## 5. Upstream OMP contracts

The design relies on the following public OMP contracts:

1. `turn_end` contains the completed assistant message and all tool-result messages produced by that turn.
2. Parallel tool executions are grouped at one `turn_end` boundary.
3. `context` receives a deep copy of messages about to be sent to the model and can return replacement messages without mutating stored session history.
4. `agent_end.willContinue === true` means OMP has already scheduled an automatic continuation and the run is not terminal.
5. `ctx.models.resolve()` resolves a concrete model string or role alias through OMP's model configuration.
6. `pi.setModel()`, `pi.getThinkingLevel()`, and `pi.setThinkingLevel()` control the current session target.
7. `ctx.getContextUsage()` exposes estimated token use and context-window size when available.
8. `pi.getActiveTools()` exposes whether `read` is active before a sequential-thinking target is accepted.
9. `pi.appendEntry()` stores custom audit state that is not sent to the model.
10. OMP Bash result details expose non-zero `exitCode`, `timedOut`, and async job state; successful foreground commands normally omit `exitCode`.

The implementation MUST maintain its own monotonically increasing `runTurn`. OMP's `turnIndex` is retained only as audit metadata and MUST NOT be assumed globally monotonic across automatic continuations, retries, reloads, or lifecycle boundaries.

`tool_result` is middleware-style and may have been modified by earlier extensions. This extension intentionally evaluates the final model-visible tool result available at `turn_end`; documentation MUST describe it as model-visible evidence, not immutable raw executor evidence.

---

## 6. Core invariants

### 6.1 No additional model call

The extension MUST NOT invoke a completion, stream, summarizer, router, judge, or embedding endpoint.

It MUST NOT call `sendMessage`, `sendUserMessage`, `steer`, `followUp`, or `session_stop` to manufacture an extra turn.

### 6.2 Failure is not stagnation

The first conclusive failure of a verifier scope opens an episode and never triggers escalation.

### 6.3 Recovery is measured by later rechecks

A failed recovery recheck exists only when the same verifier scope produces a conclusive failure on a later completed turn.

No mutation detector is required. Reading, searching, editing, resolving an `ast_edit`, using LSP, or executing other tools may occur between verifier runs without changing the episode counters.

### 6.4 One completed turn is one decision boundary

A turn with one tool result and a turn with twenty parallel tool results each permit at most one target transition.

### 6.5 Independent verifier scopes

A success from one verifier scope MUST NOT clear another verifier's failure episode.

### 6.6 Changed failure is still a failed recheck

A changed failure fingerprint resets only the consecutive-same-fingerprint streak. It MUST NOT reset total failed rechecks, the episode start turn, or target-epoch age.

### 6.7 Current failed evidence is required

Automatic target application MUST occur only when the current `turn_end` contains a conclusive failure for the triggering verifier scope.

An age threshold reached during investigation, a tool-free terminal answer, or an inconclusive verifier result MUST NOT switch the model.

### 6.8 One-way target ladder

The target cursor advances monotonically. The extension MUST NOT oscillate or de-escalate within one logical run.

### 6.9 User policy dominates

Only trusted user configuration may define automatic targets, provider boundaries, thinking levels, thresholds, or sequential-thinking activation.

### 6.10 User changes dominate extension ownership

An unexpected model or thinking change disables further automatic transitions for that run. The extension MUST NOT overwrite the user's selection during terminal restoration.

### 6.11 Untrusted output remains untrusted

Raw repository-controlled command text and verifier output MUST remain only in ordinary tool history. Extension-authored developer context contains fixed text and trusted identifiers only.

### 6.12 No cost claim without measurement

The extension may eliminate a dedicated router call, but escalation can still increase total token cost. Production documentation MUST NOT claim cost savings until measured on representative OMP runs.

---

## 7. Terminology

### Logical run

One OMP agent loop beginning at `agent_start` and ending at terminal `agent_end`, unless terminated earlier by session switch, branch, or tree navigation.

### Completed ReAct turn

One `turn_end` event containing the assistant message and the tool results generated by that message.

### Verifier definition

Trusted user configuration that recognizes a foreground Bash command as an objective verifier and assigns it a stable ID and scope policy.

### Verifier key

A per-logical-run opaque HMAC digest identifying one verifier definition, canonical execution directory, configured scope, and execution profile. Its secret key is generated in memory at run start and is never persisted or audited.

### Conclusive success

A supported foreground verifier completed without an error after async and timeout exclusions. In the pinned OMP Bash result contract, a normal successful foreground command is commonly represented by `isError === false` with no `details.exitCode`; an explicit integer zero exit code is also accepted when present.

### Conclusive failure

A supported foreground verifier completed with a non-zero exit code and non-contradictory result metadata.

### Inconclusive outcome

A timeout, background job state, cancellation, approval/spawn/tool error, an error without structured exit status, malformed exit metadata, unsupported result, or contradictory metadata. Inconclusive outcomes neither clear nor increment an episode. Absence of `exitCode` on a non-error foreground Bash result is conclusive success in the pinned OMP contract.

### Failure fingerprint

A SHA-256 digest of the verifier key, non-zero exit code, and full conservatively normalized model-visible text. It identifies exact normalized evidence, not semantic equivalence.

### Recovery episode

Verifier-scoped state opened by the first conclusive failure and closed by conclusive success or lifecycle reset.

### Failed recheck

A conclusive failure of the same verifier key on a later completed turn after the baseline.

### Target epoch

The recovery period under the current extension-selected target. Counters reset after a successful target transition so the new target receives a fresh opportunity.

### Recovery target

One user-configured step that may change a model, raise thinking effort, request the sequential-thinking skill, or combine those dimensions.

---

## 8. High-level architecture

```text
OMP agent loop
    |
    | turn_end(message, toolResults)
    v
Tool-call/result correlator
    |
    v
Trusted Bash verifier recognizer
    |
    v
Per-key turn aggregation
    |
    v
Verifier-scoped recovery episodes
    |
    | current failed recheck reaches threshold
    v
Policy and context-cost gate
    |
    v
Transactional target applier
    |
    v
Fixed pending recovery notice
    |
    | next ordinary OMP provider request
    v
Current OMP model-visible context on the new target
```

There is no model call inside the extension and no independent router pipeline.

---

## 9. Event and lifecycle contract

### 9.1 `session_start`

The handler MUST:

- load the single trusted user configuration;
- reject invalid configuration atomically;
- compile command matchers once;
- initialize fresh session state;
- use safe observe/off behavior when configuration is absent or invalid;
- emit only a non-sensitive diagnostic on invalid configuration.

Active recovery episodes are not reconstructed from prior sessions in version 2.0.

### 9.2 `agent_start`

When no logical run is active and `mode !== "off"`, the handler MUST:

- mark the run active;
- generate a fresh opaque `runId`;
- generate a fresh 256-bit `verifierKeySecret` using the operating-system CSPRNG;
- capture the current model key;
- capture the current thinking level;
- initialize expected model/thinking state;
- clear episodes;
- reset target cursor and escalation count;
- clear manual-override and exhausted state;
- reset the extension-owned `runTurn` counter.

When `mode === "off"`, `agent_start` MUST leave the run inactive and MUST NOT generate a run secret or routine audit state.

If a logical run remains active because OMP is continuing automatically, `agent_start` MUST NOT recapture or reset ownership.

### 9.3 `turn_end`

This is the only normative decision event.

The handler MUST, in this order:

1. increment extension-owned `runTurn` exactly once;
2. clear a pending notice only when this is a later completed turn than the notice's creation turn;
3. detect unexpected manual model/thinking changes;
4. correlate Bash tool calls from `event.message` with `event.toolResults` by tool-call ID;
5. recognize and classify supported verifier results;
6. aggregate observations independently per verifier key;
7. update every affected recovery episode;
8. evaluate thresholds only for episodes that failed conclusively in the current turn;
9. select at most one trigger deterministically;
10. audit a would-transition decision in observe mode;
11. apply at most one configured target in auto mode;
12. reset active episode counters for a new target epoch only after a target commits.

Individual `tool_result` handlers MAY collect diagnostics but MUST NOT mutate recovery counters or apply targets.

### 9.4 `context`

Before injecting a pending notice, the handler MUST compare current model/thinking state with the extension's expected state.

If an external/manual change is detected, it MUST:

- relinquish ownership of the changed dimension;
- disable further automatic transitions for that run;
- clear the stale pending notice;
- inject nothing.

Otherwise it MUST append one fixed developer message to the model-visible copy of messages and return that copy. It MUST NOT mutate persisted session messages.

A pending notice survives provider retries and is cleared only after a later completed `turn_end`.

### 9.5 `agent_end`

When `willContinue === true`, preserve the logical run and all episodes.

On terminal end:

- restore only extension-owned model/thinking dimensions whose current values still equal the values last applied by the extension;
- clear episodes and pending notice;
- mark the run inactive;
- emit a terminal audit event.

### 9.6 Session transitions

On `session_before_switch`, `session_before_branch`, and `session_before_tree`, the extension MUST treat the request as termination of the extension-owned recovery run:

- restore owned dimensions when configured and possible;
- clear episodes and pending notice;
- mark the run inactive.

These pre-events are cancelable. An earlier handler cannot know whether a later handler will cancel. Therefore, even if another extension later cancels navigation, this recovery run remains terminated and the next `agent_start` begins fresh. This conservative reset is an explicit version-2.0 limitation.

On `session_switch`, `session_branch`, and `session_tree`, create fresh state.

### 9.7 `session_shutdown`, hot reload, and crash

On `session_shutdown`, clear in-memory state and emit no provider request. Restoration is best-effort and not required while the process is exiting.

Hot reload, forced termination, and process crash can destroy in-memory ownership metadata before restoration. Version 2.0 does not persist ownership and MUST document that the user may need to restore the preferred model or thinking level manually.

---

## 10. Trusted configuration

### 10.1 Location and precedence

Version 2.0 loads exactly one user-controlled file.

When `REACT_ESCALATION_CONFIG` is set, its value MUST be an absolute path and is used directly. A relative override is invalid.

Otherwise load:

```ts
join(getAgentDir(), "react-escalation.json")
```

The extension MUST NOT load `<cwd>/.omp/react-escalation.json`, repository package metadata, workspace settings, or any other repository-local routing policy.

### 10.2 Missing and invalid configuration

A missing file uses the built-in safe default: observe mode, no verifiers, and no targets.

Malformed or invalid configuration results in:

```text
mode = off
no automatic target changes
one non-sensitive user-visible diagnostic
one non-sensitive audit event when possible
```

No invalid security, provider, target, or threshold value may be silently clamped.

### 10.3 TypeScript schema

```ts
export type OperatingMode = "off" | "observe" | "auto";

export type ThinkingLevel =
  | "off"
  | "minimal"
  | "low"
  | "medium"
  | "high"
  | "xhigh"
  | "max";

export interface ExactCommandMatcher {
  kind: "exact";
  value: string;
  caseSensitive?: boolean; // default true
}

export interface PrefixCommandMatcher {
  kind: "prefix";
  value: string;
  caseSensitive?: boolean; // default true
}

export type CommandMatcher = ExactCommandMatcher | PrefixCommandMatcher;

export interface VerifierDefinition {
  /** Stable trusted identifier. */
  id: string;

  tool: "bash";
  command: CommandMatcher;

  /** Optional absolute canonicalizable cwd boundary. */
  cwdPrefix?: string;

  /**
   * command: full normalized command participates transiently in the keyed VerifierKey derivation.
   * definition: all matched commands share id+cwd+execution-profile scope.
   * Default: command.
   */
  scope?: "command" | "definition";

  /** Explicit user assertion that automatic escalation is allowed. */
  autoEscalate?: boolean; // default false
}

export interface RecoveryThresholds {
  /** Baseline is not counted. Null disables this threshold. */
  sameFingerprintRechecks: number | null; // recommended: 2

  /** Baseline is not counted. Null disables this threshold. */
  totalFailedRechecks: number | null; // recommended: 3

  /**
   * Completed turns after baseline in the current target epoch.
   * Evaluated only when the same verifier fails in the current turn.
   */
  maxRecoveryTurns: number | null; // recommended: 8

  maxActiveEpisodes: number; // recommended: 32
  maxEscalationsPerRun: number; // recommended: 2
}

export interface RecoveryTarget {
  id: string;

  /** provider/id, bare model id, or OMP role alias such as @slow. */
  model?: string;

  /** Never applied when lower than the current effective level. */
  thinking?: ThinkingLevel;

  /** Version 2.0 accepts only sequential-thinking. */
  skill?: "sequential-thinking";
}

export interface AutomaticPolicy {
  allowCrossProvider: boolean; // default false

  /** Required allowlist when allowCrossProvider is true. */
  allowedProviders: string[];

  /** Null disables an individual context limit. */
  maxContextTokens: number | null;
  maxContextPercent: number | null; // percentage points in 0..100

  /** Safe default: block when context usage is unavailable. */
  onUnknownContextUsage: "block" | "allow";
}

export interface AuditConfig {
  enabled: boolean;
  appendSessionEntries: boolean;
  uiNotifications: boolean;
}

export interface ReactEscalationConfig {
  version: 2;
  mode: OperatingMode;
  verifiers: VerifierDefinition[];
  thresholds: RecoveryThresholds;
  targets: RecoveryTarget[];
  automaticPolicy: AutomaticPolicy;
  restoreAfterRun: boolean;
  audit: AuditConfig;
}
```

### 10.4 Validation invariants

Configuration parsing MUST be strict and reject unknown fields.

- Raw file size MUST be checked before parsing and MUST NOT exceed 256 KiB.
- `version` MUST equal `2`.
- Verifier and target IDs MUST match `^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$` and be unique in their lists.
- Matcher values MUST be non-empty and at most 4096 UTF-8 bytes.
- Shell-control syntax defined in §11.3 is unsupported and causes the command not to match.
- `cwdPrefix`, when present, MUST be absolute and canonicalizable at session start.
- `sameFingerprintRechecks`, `totalFailedRechecks`, and `maxRecoveryTurns` MUST be positive safe integers or `null`.
- `maxActiveEpisodes` MUST be a safe integer between 1 and 256.
- `maxEscalationsPerRun` MUST be a safe integer between 0 and 16.
- `maxContextTokens`, when present, MUST be a positive safe integer.
- `maxContextPercent`, when present, MUST be finite and in `(0, 100]` and is expressed in percentage points.
- Every target MUST configure at least one of `model`, `thinking`, or `skill`.
- `auto` mode MUST configure at least one target, one `autoEscalate: true` verifier, and one non-null recovery threshold.
- `allowCrossProvider: true` MUST configure at least one non-empty allowed provider.
- Duplicate or empty provider names are invalid.
- `REACT_ESCALATION_CONFIG`, when set, MUST be absolute.

### 10.5 Safe default

```json
{
  "version": 2,
  "mode": "observe",
  "verifiers": [],
  "thresholds": {
    "sameFingerprintRechecks": 2,
    "totalFailedRechecks": 3,
    "maxRecoveryTurns": 8,
    "maxActiveEpisodes": 32,
    "maxEscalationsPerRun": 2
  },
  "targets": [],
  "automaticPolicy": {
    "allowCrossProvider": false,
    "allowedProviders": [],
    "maxContextTokens": 120000,
    "maxContextPercent": 75,
    "onUnknownContextUsage": "block"
  },
  "restoreAfterRun": true,
  "audit": {
    "enabled": true,
    "appendSessionEntries": true,
    "uiNotifications": true
  }
}
```

### 10.6 Example automatic configuration

```json
{
  "version": 2,
  "mode": "auto",
  "verifiers": [
    {
      "id": "unit-tests",
      "tool": "bash",
      "command": { "kind": "prefix", "value": "bun test" },
      "scope": "command",
      "autoEscalate": true
    },
    {
      "id": "typecheck",
      "tool": "bash",
      "command": { "kind": "exact", "value": "bun run typecheck" },
      "scope": "command",
      "autoEscalate": true
    }
  ],
  "thresholds": {
    "sameFingerprintRechecks": 2,
    "totalFailedRechecks": 3,
    "maxRecoveryTurns": 8,
    "maxActiveEpisodes": 32,
    "maxEscalationsPerRun": 2
  },
  "targets": [
    { "id": "higher-effort", "thinking": "high" },
    {
      "id": "strong-structured-recovery",
      "model": "@slow",
      "thinking": "high",
      "skill": "sequential-thinking"
    }
  ],
  "automaticPolicy": {
    "allowCrossProvider": false,
    "allowedProviders": [],
    "maxContextTokens": 120000,
    "maxContextPercent": 75,
    "onUnknownContextUsage": "block"
  },
  "restoreAfterRun": true,
  "audit": {
    "enabled": true,
    "appendSessionEntries": true,
    "uiNotifications": true
  }
}
```

The target order is an explicit user policy. The extension does not claim that a role alias or model is objectively more capable.

---
## 11. Verifier recognition

### 11.1 Supported surface

Version 2.0 recognizes only model-issued `bash` calls that complete synchronously in the foreground.

The extension MUST ignore as unsupported:

- `bash` calls requested with `async: true`;
- Bash results containing any `details.async` state;
- `job` polling results;
- `recipe`, `eval`, `lsp`, MCP, custom, or other tool results;
- user-issued shell commands outside the model's turn;
- commands for which call/result correlation is incomplete.

Future versions may add structured adapters, but no generic tool-output guessing is allowed.

### 11.2 Tool-call correlation

At `turn_end`, extract tool calls from `event.message`, index them by tool-call ID, and join them to `event.toolResults`.

A result is eligible only when:

```text
call exists
AND result exists
AND call name == bash
AND result tool name == bash
AND call input is structurally valid
AND exactly one trusted verifier definition wins matching
```

Missing, duplicated, or contradictory correlation is inconclusive and produces no episode update.

### 11.3 Unsupported shell-control syntax

Version 2.0 does not attempt to parse arbitrary shell programs. A command containing any conservatively detected shell-control construct is not a verifier:

```text
newline or carriage return
;
&&
||
standalone &
|
< or > redirection
$(...)
backticks
process substitution
heredoc / here-string tokens
```

False rejection is acceptable; false recognition is not. Users SHOULD configure a direct foreground verifier command with `cwd` supplied through the Bash tool input rather than wrapping it in `cd ... && ...`.

This scanner is a recognizer safety boundary, not a general shell parser.

### 11.4 Exact and prefix matching

Before matching:

- normalize CRLF to LF;
- reject unsupported shell-control syntax;
- trim leading and trailing ASCII whitespace;
- preserve interior whitespace and quoting.

An exact matcher succeeds only when the full normalized command equals its value.

A prefix matcher succeeds when:

```text
command == value
OR
command starts with value and the next character is ASCII whitespace
```

This prevents `pnpm test` from matching `pnpm testcase`.

### 11.5 Deterministic winner

When several definitions match the same call, choose exactly one using:

1. exact before prefix;
2. longer matcher value before shorter;
3. more specific `cwdPrefix` before no prefix;
4. declaration order as the final stable tie-breaker.

The compiler SHOULD reject exact duplicate definitions. Runtime MUST never map one call to several verifier keys.

### 11.6 Canonical working directory

Resolve call `cwd` against `ctx.cwd`, then use filesystem `realpath` where possible.

A configured `cwdPrefix` matches only when canonical path containment succeeds:

```ts
const rel = relative(prefixRealpath, cwdRealpath);
const contained = rel === "" || (!rel.startsWith(`..${sep}`) && rel !== "..");
```

String-prefix checks such as `/repo` matching `/repo-evil` are forbidden. Symlink escapes MUST be rejected.

---

## 12. Verifier key and execution scope

### 12.1 Purpose

A verifier definition may match multiple commands, directories, or execution profiles. The key prevents unrelated checks from clearing or incrementing each other.

### 12.2 Execution profile

Build a transient canonical execution profile from:

- canonical working directory;
- `pty` boolean;
- requested timeout value or a fixed absent marker;
- sorted environment-variable names and values;
- explicit foreground marker.

Environment values may affect verifier identity but MUST NOT be stored, logged, or fed to an unkeyed persistent digest. The canonical profile exists only long enough to derive the per-run keyed verifier digest.

### 12.3 Scope token

For `scope: "command"`, include the full normalized command as a transient field in the keyed HMAC input. Do not first place it in an unkeyed persistent digest and do not retain it after key derivation.

For `scope: "definition"`, include the fixed marker `definition` instead. This mode is an explicit user assertion that every matched command represents one logical verifier scope.

### 12.4 Key derivation

At logical-run start, generate a fresh 256-bit `verifierKeySecret` using the operating-system CSPRNG. Derive keys as:

```text
VerifierKey = HMAC-SHA-256(
  verifierKeySecret,
  "omp-react-escalation/verifier-key/v2\0" +
  verifierDefinitionId + "\0" +
  canonicalCwd + "\0" +
  scopeToken + "\0" +
  canonicalExecutionProfile
)
```

The secret is held only in memory, is replaced for every logical run, and is never persisted or audited. The long-lived episode stores only the opaque key digest, trusted verifier ID, and counters. Canonical paths, command text, environment names/values, the run secret, and raw profile data are not retained in audit records. Keys are stable only within one logical run, which is sufficient because active episodes are not persisted across runs.

---

## 13. Result classification

### 13.1 Structural Bash details

The implementation MUST use a local structural view rather than importing internal OMP Bash types:

```ts
interface BashDetailsLike {
  exitCode?: unknown;
  timedOut?: unknown;
  async?: unknown;
}
```

### 13.2 Classification order

For a recognized verifier call, classify in this order:

1. If call input requests `async: true`, return `inconclusive("background-requested")`.
2. If result details contain any async state, return `inconclusive("background-result")`.
3. If `timedOut === true`, return `inconclusive("timeout")`.
4. If `exitCode` is present but is not an integer, return `inconclusive("invalid-exit-code")`.
5. If `exitCode` is an integer equal to zero and final model-visible `isError === true`, return `inconclusive("contradictory-metadata")`.
6. If `exitCode` is an integer other than zero and final model-visible `isError !== true`, return `inconclusive("contradictory-metadata")`.
7. If `exitCode` is an integer equal to zero, return conclusive success.
8. If `exitCode` is an integer other than zero, return conclusive failure.
9. If `exitCode` is absent and final model-visible `isError === true`, return `inconclusive("missing-exit-code")`.
10. If `exitCode` is absent and final model-visible `isError !== true`, return conclusive success. This is OMP's normal foreground-success representation in the pinned version.

This deliberately treats cancellations, approval errors, spawn errors, an error without a structured exit status, malformed exit metadata, and middleware contradictions as inconclusive. Absence of `exitCode` alone is not an error because current OMP Bash results normally omit it for successful commands.

### 13.3 Infrastructure text is not classified semantically

The implementation MUST NOT ignore a result merely because output contains words such as:

```text
timeout
permission denied
authentication failed
rate limit
network
```

Those strings may describe the application bug being tested. Infrastructure classification uses structured tool metadata only.

### 13.4 Inconclusive effects

An inconclusive outcome:

- does not open an episode;
- does not close an episode;
- does not increment failed rechecks;
- does not reset same-fingerprint streaks;
- cannot directly trigger automatic target application.

It MAY produce a rate-limited non-sensitive audit event.

---

## 14. Failure fingerprint

### 14.1 Design boundary

The fingerprint detects equality of conservatively normalized model-visible evidence. It does not claim semantic equivalence.

The extension MUST NOT use embeddings, edit distance, an LLM, stack-trace heuristics, or test-framework-specific parsers in version 2.0.

### 14.2 Text extraction

Concatenate text blocks from the final model-visible tool result in their stored order, separated by `\n`.

Ignore image blocks and non-text content.

Do not fetch artifact-backed full output. The fingerprint covers exactly the result content visible in the current OMP trajectory.

### 14.3 Normalization

Apply only these transformations:

1. remove ANSI/terminal control sequences with a tested bounded implementation;
2. normalize CRLF and lone CR to LF;
3. normalize Unicode text to NFC;
4. replace exact occurrences of canonical workspace path variants with `<workspace>`;
5. remove OMP's structured final wall-time and exit-code notices only when corresponding structured fields prove they are harness-added notices;
6. remove trailing spaces and tabs from each line;
7. trim terminal blank lines.

Do not normalize arbitrary timestamps, ports, PIDs, line numbers, test names, paths outside the canonical workspace, or failure counts. Over-normalization can merge different failures.

### 14.4 Hash before any display bound

```text
FailureFingerprint = SHA-256(
  "omp-react-escalation/failure/v2\0" +
  verifierKey + "\0" +
  exitCode + "\0" +
  fullNormalizedModelVisibleText
)
```

The implementation MUST hash the full normalized model-visible text before any display truncation. It SHOULD stream normalization and hashing where practical and MUST NOT retain an additional unbounded copy.

Long-lived state stores only:

- fingerprint digest;
- normalized byte length;
- exit code;
- trusted verifier ID.

No raw or normalized verifier text is stored in extension state, audit entries, UI notifications, or recovery notices.

### 14.5 Empty output

An empty-output failure is valid. Its identity still includes verifier key and exit code. Two empty failures in different scopes cannot collide at the logical-key level.

---

## 15. Per-turn aggregation

A single assistant turn may run the same verifier key several times. The extension MUST aggregate before updating episode state.

### 15.1 Aggregation rules

For one verifier key during one completed turn:

- no recognized results: no observation;
- all conclusive successes: one success observation;
- all conclusive failures: one failure observation;
- success mixed with failure: inconclusive;
- any conclusive outcome mixed with an inconclusive outcome: inconclusive;
- only inconclusive outcomes: inconclusive.

When all outcomes are failures:

- if every fingerprint is identical, use that fingerprint;
- otherwise sort unique fingerprints lexicographically and hash the set into one deterministic aggregate fingerprint.

This ensures completion order cannot change the episode result.

### 15.2 One update per key per turn

One verifier key can increment total failed rechecks by at most one on a completed turn, regardless of how many matching commands were executed.

### 15.3 Multiple keys

Different verifier keys update independently during the same turn. All episode updates complete before trigger selection.

---

## 16. Recovery episode state

```ts
export interface RecoveryEpisode {
  verifierKey: string;
  verifierId: string;

  openedRunTurn: number;
  epochStartedRunTurn: number;
  lastObservedRunTurn: number;

  baselineFingerprint: string;
  lastFailureFingerprint: string;

  /** Failed rechecks after the baseline in this target epoch. */
  failedRechecks: number;

  /** Consecutive failed rechecks matching the previous failure fingerprint. */
  sameFingerprintRechecks: number;

  /** Increments for every conclusive failure after episode creation. */
  failureGeneration: number;

  /** Prevents repeated policy attempts on unchanged evidence. */
  lastDecisionGeneration: number;
}
```

### 16.1 Run state

```ts
export interface DimensionOwnership<T> {
  original: T | undefined;
  expected: T | undefined;
  lastApplied: T | undefined;
  owned: boolean;
}

export interface PendingNotice {
  createdRunTurn: number;
  targetId: string;
  verifierId: string;
  includeSequentialThinking: boolean;
}

export interface RunState {
  active: boolean;
  runId: string;
  runTurn: number;

  episodes: Map<string, RecoveryEpisode>;

  targetCursor: number;
  escalationsThisRun: number;
  transitionInFlight: boolean;
  autoDisabled: boolean;
  exhausted: boolean;

  model: DimensionOwnership<string>;
  thinking: DimensionOwnership<ThinkingLevel>;

  /** Fresh 256-bit in-memory key generated for this logical run. */
  verifierKeySecret: Uint8Array;

  pendingNotice?: PendingNotice;
}
```

### 16.2 Bounded episode count

When opening an episode would exceed `maxActiveEpisodes`, evict deterministically:

1. oldest `lastObservedRunTurn`;
2. then oldest `openedRunTurn`;
3. then lexicographically smallest verifier key.

Eviction is audited without raw verifier data.

---

## 17. Exact state machine

### 17.1 First conclusive failure

When no episode exists for the verifier key:

```text
open episode
baselineFingerprint = current fingerprint
lastFailureFingerprint = current fingerprint
failedRechecks = 0
sameFingerprintRechecks = 0
failureGeneration = 0
lastDecisionGeneration = -1
openedRunTurn = current runTurn
epochStartedRunTurn = current runTurn
```

Never escalate from this observation.

### 17.2 Conclusive success

Delete only the matching verifier episode.

Do not clear unrelated episodes.

### 17.3 Later conclusive failure

For an existing episode on a later `runTurn`:

```ts
episode.failedRechecks += 1;
episode.failureGeneration += 1;
episode.lastObservedRunTurn = runTurn;

if (fingerprint === episode.lastFailureFingerprint) {
  episode.sameFingerprintRechecks += 1;
} else {
  episode.sameFingerprintRechecks = 0;
  episode.lastFailureFingerprint = fingerprint;
}
```

A changed fingerprint is still a failed recheck. It does not reset `failedRechecks`, `openedRunTurn`, or `epochStartedRunTurn`.

### 17.4 Inconclusive or absent outcome

Preserve the episode without changing failure counters.

Episode age continues because `runTurn` advances, but age alone cannot trigger automatic switching without a current conclusive failure of the same key.

### 17.5 New target epoch

After one target commits, every unresolved episode receives:

```ts
episode.epochStartedRunTurn = runTurn;
episode.failedRechecks = 0;
episode.sameFingerprintRechecks = 0;
episode.baselineFingerprint = episode.lastFailureFingerprint;
episode.lastDecisionGeneration = episode.failureGeneration;
```

The episode remains open because the verifier has not passed. The new target receives a fresh bounded recovery opportunity.

---

## 18. Threshold evaluation

Thresholds are evaluated only for an episode whose verifier key produced a conclusive failure in the current completed turn.

### 18.1 Same-fingerprint threshold

Triggered when:

```text
sameFingerprintRechecks >= configured threshold
```

This is the fast path for repeated unchanged external evidence.

### 18.2 Total-failed-recheck threshold

Triggered when:

```text
failedRechecks >= configured threshold
```

This prevents endless churn through different failures.

### 18.3 Recovery-turn threshold

Triggered when:

```text
runTurn - epochStartedRunTurn >= configured threshold
AND current turn contains a conclusive failure for the same verifier key
```

It never switches during tool-free output or investigation without a current failed recheck.

### 18.4 Evidence-generation suppression

A trigger is eligible only when:

```text
failureGeneration > lastDecisionGeneration
```

After an observe report, blocked policy decision, failed target scan, or committed target, set `lastDecisionGeneration = failureGeneration` for that episode. Unchanged evidence cannot cause repeated reports or policy attempts.

### 18.5 Deterministic trigger selection

If several episodes trigger in one turn, select exactly one by:

1. same-fingerprint reason before total-failure reason before recovery-turn reason;
2. greatest threshold overrun;
3. oldest `epochStartedRunTurn`;
4. lexicographically smallest verifier key.

All episodes are still updated before this selection.

---

## 19. Operating modes

### 19.1 `off`

- recognize nothing;
- maintain no episodes;
- apply no targets;
- emit no routine audit entries.

### 19.2 `observe`

- recognize and update episodes;
- evaluate thresholds;
- record `would_escalate` once per new failure generation;
- never call `setModel()` or `setThinkingLevel()`;
- never create a pending model-visible notice.

### 19.3 `auto`

Automatic transition is permitted only when all are true:

- a current conclusive failure triggered an episode threshold;
- the verifier definition has `autoEscalate: true`;
- automatic behavior is not disabled by a manual override or previous transaction failure;
- `transitionInFlight === false`;
- `escalationsThisRun < maxEscalationsPerRun`;
- at least one configured target remains;
- context policy permits the transition;
- the completed turn is tool-bearing, which follows from the required current verifier failure;
- the target passes provider, model, thinking, and skill checks.

The extension MUST NOT auto-switch on a tool-free terminal response.

---

## 20. Context and cost gate

Before scanning targets in auto mode, read `ctx.getContextUsage()`.

### 20.1 Known usage

`ContextUsage.percent` is interpreted as OMP percentage points in the inclusive range `0..100`. For example, `75` means 75% and `0.55` means 0.55%. It MUST NOT be divided by 100 before comparison.

Block automatic transition when either configured condition is true:

```text
usage.tokens > maxContextTokens
usage.percent > maxContextPercent
```

Null disables the corresponding limit.

### 20.2 Unknown or invalid usage

If usage is absent, non-finite, negative, or internally inconsistent:

- `onUnknownContextUsage: "block"` blocks automatic transition;
- `onUnknownContextUsage: "allow"` permits target scanning.

The default MUST be `block`.

### 20.3 No automatic compaction

The extension MUST NOT invoke `ctx.compact()` to create room. Compaction can itself spend tokens, alter context, and create a new failure mode. The user or ordinary OMP runtime remains responsible for compaction.

### 20.4 Cost interpretation

The gate limits context exposure but does not prove savings. A stronger target may reprocess the effective context and lose provider cache reuse. Cost effectiveness is an evaluation result, not a design invariant.

---
## 21. Recovery target ladder

### 21.1 Current selection is implicit tier zero

The model and thinking level present at `agent_start` are the starting target. They are not duplicated in configuration.

### 21.2 Ordered user policy

`targets` is an ordered list. The extension scans from `targetCursor` and advances monotonically.

It MUST NOT infer model quality from names, parameter counts, prices, or providers. The user is responsible for ordering targets as recovery steps.

### 21.3 Independent dimensions

A target may specify:

```text
model only
thinking only
skill only
model + thinking
model + skill
thinking + skill
model + thinking + skill
```

A target is a no-op only when every configured dimension is unavailable, blocked, ineffective, or already active.

### 21.4 Model resolution

For `target.model`:

1. resolve through `ctx.models.resolve(target.model)`;
2. if unresolved, audit `target_skipped` and continue scanning;
3. if equal to the current model, treat the model dimension as unchanged;
4. enforce provider policy before calling `setModel()`.

A model change is a prerequisite when a target explicitly configures a different model. If that model cannot be resolved, is blocked, or `setModel()` returns false, do not apply the target's thinking or skill dimensions. Users who want them independently usable MUST configure separate earlier/later targets.

### 21.5 Provider boundary

By default, the resolved target provider MUST equal the current provider.

Cross-provider transition is allowed only when:

```text
allowCrossProvider == true
AND target provider is listed in allowedProviders
```

This rule applies to concrete model names and role aliases after resolution.

### 21.6 Thinking effort

Use this monotonic order:

```text
off < minimal < low < medium < high < xhigh < max
```

A target thinking value lower than the current effective value is ignored. Without a model change, an equal value is unchanged and a higher value is applied with `setThinkingLevel(level)` and then read back.

When the same transaction changes model, a configured thinking value equal to or higher than the pre-transaction effective level remains a post-model request and MUST be applied after the model switch. A model switch can clamp or otherwise change thinking even when the target omits `thinking`; final ownership is therefore based on read-back differences, not only on which setter was explicitly called.

OMP 17.2.1 exposes `setThinkingLevel(level)` as a current-session action and provides no separate persistence flag. The extension MUST use that public one-argument API and MUST NOT reach into settings or internal session state to simulate persistence control. It can verify only OMP's read-back effective level. It cannot prove that the provider honored the wire-level effort parameter; this limitation MUST be documented.

### 21.7 Sequential-thinking skill prerequisite

A target containing `skill: "sequential-thinking"` is applicable only when `read` is in `pi.getActiveTools()`.

The extension does not read or inline the skill itself. It adds a fixed instruction telling the next model to read `skill://sequential-thinking`.

### 21.8 No remaining target

When no target remains or `maxEscalationsPerRun` is reached:

- mark the run exhausted;
- report once;
- continue ordinary OMP execution on the current selection;
- never wrap back to an earlier target.

---

## 22. Transactional target application

### 22.1 Transaction plan

Before changing state, construct a plan containing:

- target ID;
- current model and thinking;
- resolved target model, if any;
- provider-policy result;
- post-model thinking request, if monotonic;
- skill prerequisite result;
- context-policy result.

If the plan has no effective dimension, skip the target and continue scanning in the same decision.

### 22.2 Application order

For one candidate target:

1. set `transitionInFlight = true`;
2. capture pre-transaction model and thinking;
3. apply a required model change first;
4. if model application returns false, throws, or fails exact read-back, inspect and rollback any partial model/thinking state before skipping or failing the target;
5. apply the planned post-model thinking request through the public one-argument `setThinkingLevel(level)` API;
6. read back current model and thinking;
7. verify that a required model change resolved to the exact planned model and that at least one configured dimension changed or a valid skill instruction remains;
8. treat any thinking change caused by the model switch as extension-owned and commit ownership metadata;
9. advance the target cursor;
10. increment `escalationsThisRun` exactly once;
11. create one pending notice;
12. reset unresolved episodes for the new target epoch;
13. clear `transitionInFlight` in `finally`.

Only one target may commit per `turn_end`.

### 22.3 Rollback

If an exception occurs after a partial change:

1. attempt to restore the pre-transaction model;
2. attempt to restore the pre-transaction thinking value;
3. read back effective state;
4. retain ownership only for dimensions that still equal an extension-applied value;
5. disable further automatic transitions when rollback is incomplete;
6. audit non-sensitive failure metadata.

No rollback path may call a model/provider completion endpoint.

### 22.4 Candidate cursor semantics

- Unresolvable, blocked, lower-effort-only, inactive-skill-only, or otherwise no-op candidates are advanced past.
- A candidate whose model prerequisite fails is advanced past after rollback completes.
- A committed candidate advances the cursor to the next index and ends the scan.
- A transaction with incomplete rollback disables auto mode for the run and ends the scan.

### 22.5 Exception safety

`transitionInFlight` MUST be cleared in `finally`.

An uncaught handler error MUST NOT crash OMP. The boundary handler catches it, audits `handler_error`, disables automatic transitions for the run, and leaves ordinary ReAct execution active.

---

## 23. Model/thinking ownership and manual override

### 23.1 Captured state

At logical-run start, capture:

```text
original model key
original thinking level
expected current model key
expected current thinking level
```

Neither dimension is initially extension-owned.

### 23.2 Claiming ownership

After a committed transition:

- a changed model dimension becomes extension-owned;
- a changed thinking dimension becomes extension-owned;
- `expected` and `lastApplied` are updated to the effective read-back values;
- a thinking-level change caused as a side effect of an extension-initiated model switch is also extension-owned, even when the target did not explicitly configure `thinking`.

Skill instructions do not create persistent runtime ownership.

### 23.3 Manual/external change detection

Before each `turn_end` decision and before each `context` injection, compare current values with expected values.

When a mismatch is found outside `transitionInFlight`:

- relinquish ownership of that dimension;
- update expected state to the observed user/external value;
- set `autoDisabled = true` for the run;
- clear pending notice;
- audit `manual_override` without model prompt content.

This protects ordinary `/model`, thinking-level controls, and changes made by another extension.

The extension cannot reliably distinguish a user who changes away and later returns to the same exact model/thinking value. This residual ambiguity is documented.

### 23.4 Terminal restoration

Restore a dimension only when all are true:

- `restoreAfterRun === true`;
- the dimension is extension-owned;
- the current effective value still equals `lastApplied`;
- the original value is available;
- the process is not in a forced shutdown path.

Model and thinking restoration are independent. Failure to restore one MUST NOT overwrite or prevent the other.

### 23.5 Hot reload and crash

Ownership is in memory only. Restoration is not guaranteed across extension hot reload, forced termination, or process crash. The extension MUST not claim otherwise.

---

## 24. Recovery notice and sequential-thinking integration

### 24.1 Notice purpose

A target change occurs after the previous target failed to recover under configured evidence. The next ordinary provider request should know that the selection changed and should reconsider the retained tool history.

### 24.2 Fixed notice

The notice MUST be generated only from fixed text and trusted IDs:

```text
Recovery target changed by omp-react-escalation.
The configured verifier "<trusted verifier id>" remained unsuccessful after multiple completed recovery rechecks.
Continue from the current OMP context, inspect the prior tool observations, and avoid repeating an unchanged approach.
```

When the target includes sequential thinking, append exactly:

```text
Before continuing, read skill://sequential-thinking and follow it for this recovery attempt.
```

### 24.3 Forbidden notice content

The extension MUST NOT copy into the notice:

- raw command text;
- raw or normalized verifier output;
- repository-controlled error messages;
- file paths;
- environment values;
- secrets or tokens;
- model-generated explanations;
- an invented probable cause or solution.

The stronger target can inspect the original tool results at their existing trust level.

### 24.4 Injection mechanism

Use the `context` event and return a replacement message array containing one additional developer message. Do not append the notice to stored session history.

The notice is created only after a target commits.

### 24.5 Retry and clearing semantics

A pending notice stores `createdRunTurn`.

- Provider retries before another `turn_end` continue receiving the notice.
- The notice is cleared at the first later completed `turn_end` where `runTurn > createdRunTurn`.
- `message_end` MUST NOT clear it.
- Session transition, terminal end, reset, or manual override clears it immediately.

### 24.6 No synthetic continuation

The extension MUST NOT create a new provider turn to deliver the notice. A target is applied only after a tool-bearing verifier failure, where normal OMP ReAct execution already has a next turn.

A tool-free terminal turn can be observed and audited but cannot trigger a target transition.

### 24.7 Skill behavior

The extension MUST NOT:

- inline the sequential-thinking skill body;
- invoke the skill in a separate call;
- claim the skill loaded before the model calls `read`;
- invoke sequential thinking recursively;
- use repository output as privileged skill instructions.

---

## 25. Audit contract

### 25.1 Storage

When enabled, audit events MAY be persisted through:

```ts
pi.appendEntry("omp-react-escalation/v2", record)
```

Custom entries are state/audit records and are not model-visible messages.

The extension MUST NOT write a separate database or remote telemetry service in version 2.0.

### 25.2 Event schema

```ts
export type AuditEventType =
  | "config_loaded"
  | "config_error"
  | "episode_opened"
  | "episode_updated"
  | "episode_closed"
  | "episode_evicted"
  | "inconclusive_result"
  | "would_escalate"
  | "policy_blocked"
  | "target_skipped"
  | "target_failed"
  | "target_applied"
  | "manual_override"
  | "auto_disabled"
  | "run_exhausted"
  | "restore"
  | "handler_error"
  | "run_ended";

export interface AuditRecord {
  version: 2;
  event: AuditEventType;
  timestamp: string;
  runId?: string;
  runTurn?: number;
  ompTurnIndex?: number;

  verifierId?: string;
  verifierKeyDigest?: string;
  failureFingerprint?: string;

  failedRechecks?: number;
  sameFingerprintRechecks?: number;
  recoveryTurns?: number;
  failureGeneration?: number;

  targetId?: string;
  reasonCode?: string;
  mode?: OperatingMode;
}
```

### 25.3 Forbidden audit data

Audit records MUST NOT include:

- command text;
- verifier output or excerpts;
- repository absolute paths;
- environment names or values;
- provider credentials;
- prompts, thoughts, or model responses;
- untrusted exception strings without sanitization.

### 25.4 Rate and growth control

Do not append an event for every ordinary turn. Persist only state transitions, threshold decisions, target actions, errors, and terminal summary.

Inconclusive-result auditing MUST be rate-limited per verifier and reason code.

---

## 26. User-visible behavior

### 26.1 Notifications

UI notifications, when enabled, MUST be concise and non-sensitive.

Examples:

```text
react-escalation: would advance after repeated unit-tests failure (observe mode)
react-escalation: applied recovery target higher-effort
react-escalation: automatic transition blocked by context policy
react-escalation: automatic transitions disabled after manual model change
```

No notification may contain command output, raw commands, repository paths, or secrets.

### 26.2 Status command

Register:

```text
/react-escalation status
```

It SHOULD display:

- operating mode;
- active/inactive run;
- current target cursor and escalation count;
- active episode count;
- trusted verifier IDs with non-sensitive counters;
- whether auto mode is disabled, blocked, or exhausted;
- whether a pending notice exists.

### 26.3 Reset command

Register:

```text
/react-escalation reset
```

It MUST:

- clear active episodes;
- clear pending notice;
- clear exhausted state;
- leave the current model and thinking unchanged;
- not generate a provider call.

It MUST NOT re-enable auto after a manual override or failed rollback during the same logical run. A fresh user prompt/logical run is required.

---

## 27. Failure behavior

### Invalid configuration

Disable automatic behavior. Do not clamp and continue.

### Missing or unresolvable target

Audit and scan the next target during the same decision. Apply at most one valid target.

### `pi.setModel()` returns false

Treat the candidate as failed, claim no model ownership, complete rollback, advance past the candidate, and continue scanning. Do not apply that candidate's thinking or skill dimensions.

### Thinking request is ineffective

Record requested and read-back effective values. The target may still commit if another dimension changed or a valid skill instruction remains.

### Skill prerequisite unavailable

If `read` is inactive, ignore the skill dimension. Skip the candidate if no other dimension remains effective.

### Partial rollback failure

Disable further automatic transitions for the run. Retain ownership only for dimensions that still equal extension-applied values.

### Context injection failure

Keep the committed target, clear the undeliverable notice, disable further automatic transitions for that logical run, audit the failure, and continue ordinary execution. Do not retry the broken adapter on every provider request and do not send a steering/follow-up message to compensate.

### Hashing or normalization failure

Treat the result as inconclusive. Never escalate from it.

### No target remains

Mark exhausted, report once, and continue on the current selection.

### Final target also stagnates

Do not cycle targets. Continue until ordinary OMP/user termination and report exhausted state once.

### User changes model or thinking

Disable further automatic transitions for that run and preserve the user's selection.

### Session transition canceled by another handler

The extension run remains terminated because its pre-transition handler cannot know a later cancellation outcome. A later agent run starts fresh.

### Process crash or hot reload

No restoration guarantee exists. Document manual recovery.

---

## 28. Security analysis

### 28.1 Repository policy injection

Mitigation: no repository-local routing configuration is loaded.

### 28.2 Prompt injection from verifier output

Mitigation: raw output is never copied into extension-authored developer/system context. It remains in ordinary tool history.

### 28.3 Secret exposure through commands

Mitigation: command and environment values participate only in an in-memory per-run HMAC derivation; the secret key, canonical inputs, and environment values are never persisted, logged, audited, or inserted into notices.

### 28.4 Cross-provider data movement

Mitigation: blocked by default and allowed only through an explicit trusted provider allowlist after role/model resolution.

### 28.5 Regex denial of service

Mitigation: user configuration supports exact and prefix matchers only; no runtime regex compilation from configuration.

### 28.6 Symlink and path-prefix bypass

Mitigation: canonical `realpath` containment, not string prefix comparison.

### 28.7 Unbounded output retention

Mitigation: hash model-visible text, store only digests/counters, and never duplicate raw output in audit or context.

### 28.8 Extension failure containment

Mitigation: every event boundary catches errors; auto mode disables safely while ordinary OMP execution continues.

### 28.9 Cost abuse

Mitigation: trusted user targets only, observe default, explicit auto opt-in per verifier, target and escalation caps, context guard, and no extra provider call.

---

## 29. Cost model and evaluation boundary

### 29.1 What the extension guarantees

It guarantees zero direct completion/stream/embedding calls from extension code.

### 29.2 What it does not guarantee

It does not guarantee lower total tokens or lower monetary cost. A cheap attempt followed by a stronger target may cost more than strong-first execution.

### 29.3 Required metrics

Benchmark at minimum:

- verified task success rate;
- cost per verified task;
- input/output tokens per verified task;
- wall-clock latency;
- percentage completed without escalation;
- percentage escalated after real stagnation;
- false-escalation rate;
- missed-escalation rate;
- target-transition failure rate;
- cross-provider transition count;
- context-policy block count.

### 29.4 Baselines

Compare:

```text
A. current model only, no extension
B. strongest configured model from task start
C. observe-only extension
D. automatic extension
```

### 29.5 Production gate

Automatic production rollout remains blocked until representative OMP workloads show an acceptable false-escalation rate and lower or otherwise justified cost per verified task. The project owner MUST define and record numeric rollout thresholds before enabling auto mode broadly.

---
## 30. Reference TypeScript design

This section is normative pseudocode. Production code MUST split responsibilities into modules, use strict schema validation, and typecheck against the pinned OMP version.

### 30.1 Public imports

```ts
import {
  createHash,
  createHmac,
  randomBytes,
  randomUUID,
} from "node:crypto";
import { readFile, realpath } from "node:fs/promises";
import { isAbsolute, join, relative, resolve, sep } from "node:path";

import { getAgentDir } from "@oh-my-pi/pi-coding-agent";
import type {
  ContextEvent,
  ExtensionAPI,
  ExtensionContext,
  TurnEndEvent,
} from "@oh-my-pi/pi-coding-agent";
```

The extension MUST NOT directly import internal source paths or `@oh-my-pi/pi-ai` / `@oh-my-pi/pi-agent-core` merely to obtain types already reachable through public OMP event contracts.

### 30.2 Local structural adapters

```ts
type TurnToolResult = TurnEndEvent["toolResults"][number];
type TurnMessage = TurnEndEvent["message"];

type ModelLike = NonNullable<ExtensionContext["model"]>;
type EffectiveThinking = NonNullable<
  ReturnType<ExtensionAPI["getThinkingLevel"]>
>;

interface BashInputLike {
  command?: unknown;
  env?: unknown;
  timeout?: unknown;
  cwd?: unknown;
  async?: unknown;
  pty?: unknown;
}

interface BashDetailsLike {
  exitCode?: unknown;
  timedOut?: unknown;
  async?: unknown;
}

interface ToolCallView {
  id: string;
  name: string;
  input: Record<string, unknown>;
  sourceOrder: number;
}

function currentModel(
  ctx: ExtensionContext,
): ModelLike | undefined {
  return ctx.models.current() ?? ctx.model;
}

function modelKey(model: ModelLike | undefined): string | undefined {
  return model ? `${model.provider}/${model.id}` : undefined;
}
```

`extractToolCalls(message)` is the only OMP-message-shape adapter. It MUST be isolated and covered by compatibility tests. `currentModel(ctx)` MUST prefer the live model-registry value because the event-context field may describe the model captured when the handler began.

### 30.3 Core result types

```ts
type OutcomeReason =
  | "background-requested"
  | "background-result"
  | "timeout"
  | "missing-exit-code"
  | "invalid-exit-code"
  | "contradictory-metadata"
  | "correlation-failed"
  | "unsupported-command"
  | "normalization-failed";

type VerifierOutcome =
  | {
      kind: "success";
      verifierId: string;
      verifierKey: string;
    }
  | {
      kind: "failure";
      verifierId: string;
      verifierKey: string;
      fingerprint: string;
      exitCode: number;
    }
  | {
      kind: "inconclusive";
      verifierId?: string;
      verifierKey?: string;
      reason: OutcomeReason;
    };

type TriggerReason =
  | "same-fingerprint"
  | "total-failed-rechecks"
  | "recovery-turns";

interface Trigger {
  episode: RecoveryEpisode;
  reason: TriggerReason;
  overrun: number;
}
```

### 30.3.1 Run initialization and keyed verifier identity

```ts
function freshRunState(): RunState {
  return {
    active: false,
    runId: "",
    runTurn: 0,
    episodes: new Map(),
    targetCursor: 0,
    escalationsThisRun: 0,
    transitionInFlight: false,
    autoDisabled: false,
    exhausted: false,
    model: {
      original: undefined,
      expected: undefined,
      lastApplied: undefined,
      owned: false,
    },
    thinking: {
      original: undefined,
      expected: undefined,
      lastApplied: undefined,
      owned: false,
    },
    verifierKeySecret: new Uint8Array(),
  };
}

function startRun(
  ctx: ExtensionContext,
  pi: ExtensionAPI,
): RunState {
  const model = modelKey(currentModel(ctx));
  const thinking = pi.getThinkingLevel();

  return {
    ...freshRunState(),
    active: true,
    runId: randomUUID(),
    verifierKeySecret: randomBytes(32),
    model: {
      original: model,
      expected: model,
      lastApplied: undefined,
      owned: false,
    },
    thinking: {
      original: thinking,
      expected: thinking,
      lastApplied: undefined,
      owned: false,
    },
  };
}

function deriveVerifierKey(
  secret: Uint8Array,
  canonicalPayload: string,
): string {
  if (secret.byteLength !== 32) {
    throw new Error("active run has no valid verifier-key secret");
  }

  return createHmac("sha256", secret)
    .update(
      `omp-react-escalation/verifier-key/v2\0${canonicalPayload}`,
      "utf8",
    )
    .digest("hex");
}

function destroyRunSecret(state: RunState): void {
  // Best effort only. JavaScript runtimes do not guarantee secure zeroization.
  state.verifierKeySecret.fill(0);
  state.verifierKeySecret = new Uint8Array();
}
```

`freshRunState()` is inactive and intentionally carries no usable key. Every active logical run MUST be created through `startRun()`. `deriveVerifierKey()` MUST receive the canonical payload fields from §12 in their specified order. Audit records may contain only the resulting opaque per-run digest, never the canonical payload or secret.

### 30.4 Main registration

```ts
export default function reactEscalation(pi: ExtensionAPI): void {
  let config: ReactEscalationConfig = safeDefaultConfig();
  let compiled: CompiledVerifier[] = [];
  let state = freshRunState();

  pi.on("session_start", async (_event, ctx) => {
    try {
      const loaded = await loadTrustedConfig();
      config = loaded.config;
      compiled = compileVerifierDefinitions(config.verifiers);
      state = freshRunState();
      audit(pi, config, {
        version: 2,
        event: "config_loaded",
        timestamp: new Date().toISOString(),
        mode: config.mode,
      });
    } catch (error) {
      config = disabledConfig();
      compiled = [];
      state = freshRunState();
      safeNotify(ctx, "react-escalation disabled: invalid configuration", "error");
      auditSanitizedError(pi, config, "config_error", error);
    }
  });

  pi.on("agent_start", (_event, ctx) => {
    if (config.mode === "off" || state.active) return;
    state = startRun(ctx, pi);
  });

  pi.on("turn_end", async (event, ctx) => {
    if (!state.active || config.mode === "off") return;

    state.runTurn += 1;

    try {
      await handleTurnEnd({ pi, ctx, event, config, compiled, state });
    } catch (error) {
      state.transitionInFlight = false;
      state.autoDisabled = true;
      auditSanitizedError(pi, config, "handler_error", error, state);
      safeNotify(
        ctx,
        "react-escalation: automatic transitions disabled after internal error",
        "error",
      );
    }
  });

  pi.on("context", (event, ctx) => {
    try {
      return injectPendingNotice({ pi, ctx, event, config, state });
    } catch (error) {
      state.pendingNotice = undefined;
      state.autoDisabled = true;
      auditSanitizedError(pi, config, "handler_error", error, state);
      safeNotify(
        ctx,
        "react-escalation: automatic transitions disabled after context injection failure",
        "error",
      );
      return undefined;
    }
  });

  pi.on("agent_end", async (event, ctx) => {
    if (!state.active) return;
    if (event.willContinue === true) return;

    await finishRun({ pi, ctx, config, state, reason: "terminal" });
    state = freshRunState();
  });

  const beforeNavigation = async (
    _event: unknown,
    ctx: ExtensionContext,
  ): Promise<void> => {
    if (!state.active) return;
    await finishRun({
      pi,
      ctx,
      config,
      state,
      reason: "session-transition",
    });
    state = freshRunState();
  };

  pi.on("session_before_switch", beforeNavigation);
  pi.on("session_before_branch", beforeNavigation);
  pi.on("session_before_tree", beforeNavigation);

  const afterNavigation = (): void => {
    state = freshRunState();
  };

  pi.on("session_switch", afterNavigation);
  pi.on("session_branch", afterNavigation);
  pi.on("session_tree", afterNavigation);

  pi.on("session_shutdown", async (_event, ctx) => {
    if (state.active) {
      await finishRun({
        pi,
        ctx,
        config,
        state,
        reason: "session-transition",
      });
    }
    destroyRunSecret(state);
    state = freshRunState();
  });

  registerCommands(pi, () => ({ config, state }), next => {
    state = next;
  });
}
```

### 30.5 Trusted config loader

```ts
const MAX_CONFIG_BYTES = 256 * 1024;

async function loadTrustedConfig(): Promise<{
  config: ReactEscalationConfig;
}> {
  const override = process.env.REACT_ESCALATION_CONFIG;
  if (override !== undefined && !isAbsolute(override)) {
    throw new Error("REACT_ESCALATION_CONFIG must be absolute");
  }

  const path = override ?? join(getAgentDir(), "react-escalation.json");

  let bytes: Uint8Array;
  try {
    bytes = await readFile(path);
  } catch (error) {
    if (isNotFound(error)) return { config: safeDefaultConfig() };
    throw error;
  }

  if (bytes.byteLength > MAX_CONFIG_BYTES) {
    throw new Error("configuration exceeds 256 KiB");
  }

  const parsed: unknown = JSON.parse(new TextDecoder().decode(bytes));
  return { config: parseStrictConfigV2(parsed) };
}
```

`parseStrictConfigV2` MUST implement every invariant in §10.4 and reject unknown properties.

### 30.6 Turn handler

```ts
async function handleTurnEnd(args: {
  pi: ExtensionAPI;
  ctx: ExtensionContext;
  event: TurnEndEvent;
  config: ReactEscalationConfig;
  compiled: CompiledVerifier[];
  state: RunState;
}): Promise<void> {
  const { pi, ctx, event, config, compiled, state } = args;

  clearConsumedNotice(state);
  detectManualOverride({ pi, ctx, config, state });

  const calls = extractToolCalls(event.message);
  const observations = await collectTurnObservations({
    ctx,
    event,
    calls,
    compiled,
  });

  const failedThisTurn = new Set<string>();

  for (const observation of observations) {
    const result = updateEpisode({
      observation,
      runTurn: state.runTurn,
      state,
      config,
    });

    if (result.currentConclusiveFailure) {
      failedThisTurn.add(observation.verifierKey);
    }
  }

  const trigger = chooseTrigger({
    state,
    config,
    failedThisTurn,
  });

  if (!trigger) return;

  trigger.episode.lastDecisionGeneration =
    trigger.episode.failureGeneration;

  if (config.mode === "observe") {
    auditWouldEscalate(pi, config, state, event, trigger);
    safeNotify(
      ctx,
      `react-escalation: would advance after repeated ${trigger.episode.verifierId} failure (observe mode)`,
      "warning",
    );
    return;
  }

  if (config.mode !== "auto") return;
  if (state.autoDisabled || state.exhausted || state.transitionInFlight) return;

  const definition = findVerifierById(config, trigger.episode.verifierId);
  if (!definition?.autoEscalate) {
    auditPolicyBlocked(pi, config, state, trigger, "verifier-not-auto-enabled");
    return;
  }

  if (!contextPolicyAllows(ctx, config.automaticPolicy)) {
    auditPolicyBlocked(pi, config, state, trigger, "context-policy");
    return;
  }

  await applyNextTarget({ pi, ctx, config, state, trigger });
}
```

### 30.7 Observation collection

```ts
async function collectTurnObservations(args: {
  ctx: ExtensionContext;
  event: TurnEndEvent;
  calls: ToolCallView[];
  compiled: CompiledVerifier[];
}): Promise<AggregatedObservation[]> {
  const byId = new Map(args.calls.map(call => [call.id, call]));
  const raw: VerifierOutcome[] = [];

  for (const result of args.event.toolResults) {
    const call = byId.get(toolCallIdOf(result));
    if (!call) continue;
    if (call.name !== "bash" || toolNameOf(result) !== "bash") continue;

    const recognized = await recognizeVerifierCall({
      ctx: args.ctx,
      call,
      result,
      compiled: args.compiled,
    });

    if (!recognized) continue;
    raw.push(classifyAndFingerprint(recognized));
  }

  return aggregatePerVerifierKey(raw);
}
```

`recognizeVerifierCall`, `classifyAndFingerprint`, and `aggregatePerVerifierKey` MUST implement §§11–15 exactly.

### 30.8 Episode update

```ts
function updateEpisode(args: {
  observation: AggregatedObservation;
  runTurn: number;
  state: RunState;
  config: ReactEscalationConfig;
}): { currentConclusiveFailure: boolean } {
  const { observation, runTurn, state, config } = args;

  if (observation.kind === "inconclusive") {
    return { currentConclusiveFailure: false };
  }

  const existing = state.episodes.get(observation.verifierKey);

  if (observation.kind === "success") {
    if (existing) state.episodes.delete(observation.verifierKey);
    return { currentConclusiveFailure: false };
  }

  if (!existing) {
    evictIfNeeded(state, config.thresholds.maxActiveEpisodes);
    state.episodes.set(observation.verifierKey, {
      verifierKey: observation.verifierKey,
      verifierId: observation.verifierId,
      openedRunTurn: runTurn,
      epochStartedRunTurn: runTurn,
      lastObservedRunTurn: runTurn,
      baselineFingerprint: observation.fingerprint,
      lastFailureFingerprint: observation.fingerprint,
      failedRechecks: 0,
      sameFingerprintRechecks: 0,
      failureGeneration: 0,
      lastDecisionGeneration: -1,
    });
    return { currentConclusiveFailure: false };
  }

  if (existing.lastObservedRunTurn === runTurn) {
    throw new Error("per-key turn aggregation invariant violated");
  }

  existing.failedRechecks += 1;
  existing.failureGeneration += 1;
  existing.lastObservedRunTurn = runTurn;

  if (observation.fingerprint === existing.lastFailureFingerprint) {
    existing.sameFingerprintRechecks += 1;
  } else {
    existing.sameFingerprintRechecks = 0;
    existing.lastFailureFingerprint = observation.fingerprint;
  }

  return { currentConclusiveFailure: true };
}
```

### 30.9 Trigger selection

```ts
function chooseTrigger(args: {
  state: RunState;
  config: ReactEscalationConfig;
  failedThisTurn: ReadonlySet<string>;
}): Trigger | undefined {
  const candidates: Trigger[] = [];
  const t = args.config.thresholds;

  for (const episode of args.state.episodes.values()) {
    if (!args.failedThisTurn.has(episode.verifierKey)) continue;
    if (episode.failureGeneration <= episode.lastDecisionGeneration) continue;

    if (
      t.sameFingerprintRechecks !== null &&
      episode.sameFingerprintRechecks >= t.sameFingerprintRechecks
    ) {
      candidates.push({
        episode,
        reason: "same-fingerprint",
        overrun:
          episode.sameFingerprintRechecks - t.sameFingerprintRechecks,
      });
      continue;
    }

    if (
      t.totalFailedRechecks !== null &&
      episode.failedRechecks >= t.totalFailedRechecks
    ) {
      candidates.push({
        episode,
        reason: "total-failed-rechecks",
        overrun: episode.failedRechecks - t.totalFailedRechecks,
      });
      continue;
    }

    const age = args.state.runTurn - episode.epochStartedRunTurn;
    if (t.maxRecoveryTurns !== null && age >= t.maxRecoveryTurns) {
      candidates.push({
        episode,
        reason: "recovery-turns",
        overrun: age - t.maxRecoveryTurns,
      });
    }
  }

  return candidates.sort(compareTriggers)[0];
}
```

### 30.10 Target application

```ts
async function applyNextTarget(args: {
  pi: ExtensionAPI;
  ctx: ExtensionContext;
  config: ReactEscalationConfig;
  state: RunState;
  trigger: Trigger;
}): Promise<void> {
  const { pi, ctx, config, state, trigger } = args;

  if (
    state.escalationsThisRun >=
    config.thresholds.maxEscalationsPerRun
  ) {
    exhaustRun(pi, config, state, "max-escalations");
    return;
  }

  state.transitionInFlight = true;

  try {
    while (state.targetCursor < config.targets.length) {
      const index = state.targetCursor;
      const target = config.targets[index];
      state.targetCursor = index + 1;

      const plan = buildTargetPlan({ pi, ctx, config, target, state });
      if (!plan.applicable) {
        auditTargetSkipped(pi, config, state, target, plan.reason);
        continue;
      }

      const result = await applyTargetTransaction({
        pi,
        ctx,
        config,
        state,
        target,
        plan,
      });

      if (result.kind === "skip") continue;

      if (result.kind === "fatal") {
        state.autoDisabled = true;
        auditAutoDisabled(pi, config, state, result.reason);
        return;
      }

      state.escalationsThisRun += 1;
      state.pendingNotice = {
        createdRunTurn: state.runTurn,
        targetId: target.id,
        verifierId: trigger.episode.verifierId,
        includeSequentialThinking:
          result.skillInstructionReady === true,
      };

      resetEpisodesForNewTargetEpoch(state);
      auditTargetApplied(pi, config, state, target, trigger);
      return;
    }

    exhaustRun(pi, config, state, "no-target");
  } finally {
    state.transitionInFlight = false;
  }
}
```

### 30.11 Transaction outline

```ts
async function applyTargetTransaction(args: ApplyTargetArgs): Promise<
  | { kind: "committed"; skillInstructionReady: boolean }
  | { kind: "skip"; reason: string }
  | { kind: "fatal"; reason: string }
> {
  const beforeModel = currentModel(args.ctx);
  const beforeThinking = args.pi.getThinkingLevel();

  let modelChanged = false;
  let thinkingChanged = false;
  let skillInstructionReady = false;

  try {
    if (args.plan.modelChange) {
      const ok = await args.pi.setModel(args.plan.modelChange);
      if (!ok) {
        const rollback = await rollbackToBefore(
          args,
          beforeModel,
          beforeThinking,
        );
        return rollback.complete
          ? { kind: "skip", reason: "set-model-false" }
          : { kind: "fatal", reason: "rollback-incomplete" };
      }

      const afterModel = currentModel(args.ctx);
      if (modelKey(afterModel) !== modelKey(args.plan.modelChange)) {
        const rollback = await rollbackToBefore(
          args,
          beforeModel,
          beforeThinking,
        );
        return rollback.complete
          ? { kind: "skip", reason: "model-readback-mismatch" }
          : { kind: "fatal", reason: "rollback-incomplete" };
      }
    }

    if (args.plan.thinkingRequest) {
      args.pi.setThinkingLevel(args.plan.thinkingRequest);
    }

    const finalModel = currentModel(args.ctx);
    const finalThinking = args.pi.getThinkingLevel();

    modelChanged = modelKey(finalModel) !== modelKey(beforeModel);
    thinkingChanged = finalThinking !== beforeThinking;

    if (args.plan.sequentialThinking) {
      skillInstructionReady = args.pi.getActiveTools().includes("read");
    }

    if (!modelChanged && !thinkingChanged && !skillInstructionReady) {
      const rollback = await rollbackToBefore(
        args,
        beforeModel,
        beforeThinking,
      );
      if (!rollback.complete) {
        claimResidualOwnership(args.state, args.ctx, args.pi, rollback);
        return { kind: "fatal", reason: "rollback-incomplete" };
      }
      return { kind: "skip", reason: "no-effective-dimension" };
    }

    claimEffectiveOwnership(args.state, args.ctx, args.pi, {
      modelChanged,
      thinkingChanged,
    });

    return {
      kind: "committed",
      skillInstructionReady,
    };
  } catch (error) {
    const rollback = await rollbackToBefore(
      args,
      beforeModel,
      beforeThinking,
    );

    if (!rollback.complete) {
      claimResidualOwnership(args.state, args.ctx, args.pi, rollback);
      return { kind: "fatal", reason: "rollback-incomplete" };
    }

    return { kind: "skip", reason: "transaction-error" };
  }
}
```

Production code MUST re-read current model/thinking after each change and rollback. It MUST NOT infer success solely from absence of an exception.

### 30.12 Pending context injection

```ts
function injectPendingNotice(args: {
  pi: ExtensionAPI;
  ctx: ExtensionContext;
  event: ContextEvent;
  config: ReactEscalationConfig;
  state: RunState;
}): { messages: ContextEvent["messages"] } | undefined {
  const { pi, ctx, event, config, state } = args;
  const pending = state.pendingNotice;
  if (!pending) return undefined;

  detectManualOverride({ pi, ctx, config, state });
  if (state.autoDisabled || !state.pendingNotice) return undefined;

  const text = buildFixedNotice(state.pendingNotice);
  const developerMessage = makeDeveloperMessage(text);

  return {
    messages: [...event.messages, developerMessage],
  };
}
```

`makeDeveloperMessage` MUST be a compatibility adapter that creates a valid public OMP context message. It receives fixed extension-authored text only:

```ts
function makeDeveloperMessage(
  text: string,
): ContextEvent["messages"][number] {
  return {
    role: "developer",
    content: [{ type: "text", text }],
    timestamp: Date.now(),
  } as ContextEvent["messages"][number];
}
```

The cast is confined to this compatibility adapter and MUST be covered by the pinned-OMP context-injection integration test. Repository-controlled text MUST NOT be passed to this function.

### 30.13 Notice clearing

```ts
function clearConsumedNotice(state: RunState): void {
  if (
    state.pendingNotice &&
    state.runTurn > state.pendingNotice.createdRunTurn
  ) {
    state.pendingNotice = undefined;
  }
}
```

### 30.14 Manual override detection

```ts
function detectManualOverride(args: {
  pi: ExtensionAPI;
  ctx: ExtensionContext;
  config: ReactEscalationConfig;
  state: RunState;
}): void {
  if (args.state.transitionInFlight) return;

  const observedModel = modelKey(currentModel(args.ctx));
  const observedThinking = args.pi.getThinkingLevel();

  const modelMismatch =
    observedModel !== args.state.model.expected;
  const thinkingMismatch =
    observedThinking !== args.state.thinking.expected;

  if (!modelMismatch && !thinkingMismatch) return;

  if (modelMismatch) {
    args.state.model.owned = false;
    args.state.model.expected = observedModel;
    args.state.model.lastApplied = undefined;
  }

  if (thinkingMismatch) {
    args.state.thinking.owned = false;
    args.state.thinking.expected = observedThinking;
    args.state.thinking.lastApplied = undefined;
  }

  args.state.autoDisabled = true;
  args.state.pendingNotice = undefined;
  auditManualOverride(args.pi, args.config, args.state, {
    modelMismatch,
    thinkingMismatch,
  });
}
```

### 30.15 Terminal restore

```ts
async function finishRun(args: {
  pi: ExtensionAPI;
  ctx: ExtensionContext;
  config: ReactEscalationConfig;
  state: RunState;
  reason: "terminal" | "session-transition";
}): Promise<void> {
  if (args.config.restoreAfterRun) {
    try {
      await restoreOwnedModel(args);
    } catch {
      auditRestoreFailure(
        args.pi,
        args.config,
        args.state,
        "model",
      );
    }

    try {
      restoreOwnedThinking(args);
    } catch {
      auditRestoreFailure(
        args.pi,
        args.config,
        args.state,
        "thinking",
      );
    }
  }

  args.state.episodes.clear();
  args.state.pendingNotice = undefined;
  args.state.active = false;
  destroyRunSecret(args.state);
  auditRunEnded(args.pi, args.config, args.state, args.reason);
}
```

Each restore helper MUST compare the live value with `lastApplied` immediately before restoration. Model restoration MUST resolve the stored original concrete `provider/id` through `ctx.models.resolve()` and pass the resulting `Model` to `pi.setModel()`. Thinking restoration MUST call `pi.setThinkingLevel(original)`. Restoration of model and thinking are independent guarded operations: failure in either MUST be audited with a fixed reason code and MUST NOT prevent attempting the other. Audit helpers used during teardown MUST be non-throwing. The per-run HMAC secret is overwritten and discarded on every terminal or navigation teardown as a best-effort hygiene measure; JavaScript does not guarantee secure memory zeroization.

---
## 31. Repository layout

```text
omp-react-escalation/
├── README.md
├── LICENSE
├── package.json
├── tsconfig.json
├── tsconfig.types.json
├── src/
│   ├── index.ts
│   ├── config.ts
│   ├── verifier.ts
│   ├── fingerprint.ts
│   ├── aggregate.ts
│   ├── episode.ts
│   ├── policy.ts
│   ├── targets.ts
│   ├── ownership.ts
│   ├── notice.ts
│   ├── audit.ts
│   └── omp-adapter.ts
├── test/
│   ├── config.test.ts
│   ├── verifier.test.ts
│   ├── fingerprint.test.ts
│   ├── aggregate.test.ts
│   ├── episode.test.ts
│   ├── policy.test.ts
│   ├── targets.test.ts
│   ├── ownership.test.ts
│   ├── lifecycle.test.ts
│   ├── security.test.ts
│   ├── cost-invariants.test.ts
│   └── fixtures/
└── docs/
    ├── SPEC.md
    ├── THREAT_MODEL.md
    └── EVALUATION.md
```

Module boundaries are mandatory in spirit, not exact filenames. OMP message-shape adaptation, configuration validation, fingerprinting, state transition, and target application MUST remain independently testable.

---

## 32. Package and build requirements

### 32.1 `package.json`

```json
{
  "name": "omp-react-escalation",
  "version": "2.0.0",
  "type": "module",
  "description": "Deterministic verifier-driven recovery escalation for Oh-my-pi ReAct loops without an extra routing-model call.",
  "license": "MIT",
  "files": ["dist", "README.md", "LICENSE"],
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js"
    }
  },
  "peerDependencies": {
    "@oh-my-pi/pi-coding-agent": ">=17.2.1 <18"
  },
  "devDependencies": {
    "@oh-my-pi/pi-coding-agent": "17.2.1",
    "@types/node": "^24.0.0",
    "typescript": "^5.9.0"
  },
  "engines": {
    "bun": ">=1.3.14"
  },
  "scripts": {
    "build": "bun build src/index.ts --outdir dist --target bun --format esm && tsc -p tsconfig.types.json",
    "typecheck": "tsc --noEmit",
    "test": "bun test",
    "check": "bun run typecheck && bun test && bun run build"
  }
}
```

The exact TypeScript/@types versions may be updated by dependency maintenance. The OMP dev dependency MUST remain pinned during implementation and CI.

### 32.2 Direct dependency rule

Every directly imported package must be declared. Production code SHOULD import only the public root of `@oh-my-pi/pi-coding-agent` plus Node/Bun standard APIs.

Do not rely on undeclared transitive internal OMP packages or monorepo source paths.

### 32.3 TypeScript settings

Use strict settings including:

```json
{
  "compilerOptions": {
    "target": "ES2023",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "verbatimModuleSyntax": true,
    "skipLibCheck": false
  }
}
```

A separate `tsconfig.types.json` MUST extend the strict base configuration and enable declaration-only output into `dist`:

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "declaration": true,
    "declarationMap": true,
    "emitDeclarationOnly": true,
    "outDir": "dist"
  },
  "include": ["src/**/*.ts"]
}
```

### 32.4 Compatibility policy

- Typecheck and integration-test against `@oh-my-pi/pi-coding-agent` 17.2.1 before release.
- Widen the peer range only after compatibility CI passes.
- Test extension discovery from the built package, not only source imports.
- Test Linux, macOS, and Windows path behavior where CI runners are available.
- Treat changes to `TurnEndEvent`, model APIs, context message shape, Bash result details, or lifecycle ordering as compatibility-review triggers.

---

## 33. Test strategy

### 33.1 Configuration tests

Required cases:

1. valid version-2 configuration loads;
2. missing file uses safe observe/no-verifier default;
3. invalid version disables behavior;
4. unknown properties are rejected;
5. invalid and duplicate identifiers are rejected;
6. zero/negative recheck or recovery-turn thresholds are rejected;
7. `maxEscalationsPerRun: 0` is valid and prevents transitions;
8. all thresholds null in auto mode is rejected;
9. auto mode without target is rejected;
10. auto mode without an auto-enabled verifier is rejected;
11. cross-provider true without a provider allowlist is rejected;
12. duplicate/empty provider names are rejected;
13. target with no configured dimension is rejected;
14. unsupported skill name is rejected;
15. regex matcher shape is rejected;
16. oversized configuration is rejected before JSON parsing;
17. default lookup uses `join(getAgentDir(), "react-escalation.json")`;
18. absolute `REACT_ESCALATION_CONFIG` is accepted;
19. relative `REACT_ESCALATION_CONFIG` is rejected;
20. repository-local policy is never loaded.

### 33.2 Command-recognition tests

Required cases:

- exact match;
- prefix boundary match;
- no `pnpm test` match for `pnpm testcase`;
- case-sensitive default;
- explicit case-insensitive match;
- relative and absolute call cwd resolution;
- realpath-based `cwdPrefix` containment;
- sibling-prefix rejection (`/repo` versus `/repo-evil`);
- symlink escape rejection;
- newline, `;`, `&&`, `||`, pipes, redirection, command substitution, backticks, heredoc, and here-string rejection;
- deterministic matcher specificity;
- declaration-order final tie-break;
- one call maps to one definition;
- malformed call input is ignored.

### 33.3 Result-classification tests

Required cases:

- foreground success with `isError === false` and no `exitCode` is success;
- explicit integer exit zero with `isError === false` is success;
- foreground non-zero exit with `isError === true` is failure;
- timeout is inconclusive;
- explicit async request is inconclusive;
- async running/completed/failed details are all unsupported/inconclusive in v2.0;
- absent exit code with `isError === true` is inconclusive;
- present non-integer exit code is inconclusive;
- exit zero plus `isError: true` is inconclusive;
- non-zero exit plus `isError !== true` is inconclusive;
- cancellation/approval/spawn failure is inconclusive;
- middleware-modified model-visible result is handled deterministically;
- infrastructure-looking text with a real non-zero exit remains a conclusive verifier failure.

### 33.4 Verifier-key tests

Required cases:

- same definition/command/cwd/profile with the same run secret yields the same key;
- the same inputs under a different run secret yield a different key;
- different verifier ID yields different key;
- different canonical cwd yields different key;
- symlink aliases resolving to same cwd yield same key;
- command scope distinguishes different matched commands;
- definition scope intentionally groups matched commands;
- changed env, PTY, or timeout changes execution-profile digest;
- command and environment values never appear in audit/context;
- key generation is stable across object iteration order.

### 33.5 Fingerprint tests

Required cases:

- ANSI-only differences normalize equally;
- CRLF/LF normalize equally;
- Unicode normalization is stable;
- exact workspace path variants normalize equally;
- line-number shifts remain different;
- arbitrary timestamps remain different;
- different test names remain different;
- different failure counts remain different;
- different exit codes remain different;
- full normalized content is hashed before any display bound;
- two outputs differing only in the middle of a large message remain different;
- empty failure output is stable;
- normalization failure returns inconclusive;
- no raw normalized output is retained or audited.

### 33.6 Turn-correlation and aggregation tests

Required cases:

- 14 parallel diagnostics count as one completed turn and zero failed rechecks;
- one turn containing several same-key failures increments once;
- all success aggregates to success;
- all identical failures aggregate to that fingerprint;
- all different failures aggregate deterministically independent of completion order;
- success plus failure is inconclusive;
- success plus inconclusive is inconclusive;
- failure plus inconclusive is inconclusive;
- unmatched result is ignored;
- duplicated correlation is inconclusive;
- several verifier keys update independently;
- several triggering episodes produce at most one target transition;
- no second transition can occur from the same `turn_end`.

### 33.7 Episode-state tests

Required cases:

1. first failure opens an episode and never escalates;
2. success clears only its own episode;
3. unrelated success does not clear another episode;
4. first later failure increments total failed rechecks;
5. same failure increments same-fingerprint streak;
6. changed failure resets only same-fingerprint streak;
7. changed failure preserves total failed rechecks and epoch age;
8. alternating different failures eventually reach total-failure threshold;
9. alternating verifier classes remain separate;
10. inconclusive result neither resets nor increments;
11. turns without a verifier preserve the episode;
12. age threshold cannot trigger without a current same-key failure;
13. a tool-free terminal turn never transitions;
14. age threshold can trigger on the next current failed recheck;
15. evidence generation suppresses repeated reports on unchanged state;
16. new conclusive failed evidence permits one new decision;
17. target commit starts a fresh epoch without closing unresolved episodes;
18. deterministic episode eviction works at the configured cap.

### 33.8 Target and policy tests

Required cases:

- concrete model resolves;
- role alias resolves;
- unavailable target is skipped;
- same model dimension is a no-op;
- same-provider transition allowed;
- cross-provider blocked by default;
- non-allowlisted provider blocked;
- allowlisted cross-provider accepted;
- thinking-only target works;
- lower thinking is ignored;
- equal thinking is unchanged;
- higher thinking is applied and read back;
- skill-only target works when `read` is active;
- skill-only target is skipped when `read` is inactive;
- model target failure prevents that candidate's thinking/skill dimensions;
- model same but thinking changes;
- model changes while thinking is ineffective;
- context token limit blocks transition;
- context percentage limit uses OMP percentage points: `74.9` is below a configured limit of `75`, `75` is allowed by the strict `>` comparison, and `75.1` is blocked;
- `0.55` is treated as 0.55%, not 55%;
- configuration rejects `maxContextPercent <= 0`, `> 100`, `NaN`, and infinities;
- absent/invalid context usage follows configured unknown policy;
- max escalations enforced;
- target cursor never moves backward;
- one target commits per completed turn;
- no target remains marks exhausted once.

### 33.9 Transaction tests

Required cases:

- model switch fails before commit;
- model switch succeeds and thinking throws;
- complete rollback succeeds;
- rollback failure disables auto mode;
- residual ownership is retained only for extension-applied effective values;
- target cursor follows skip/commit rules;
- `transitionInFlight` always clears in `finally`;
- pending notice is created only after commit;
- episode epoch reset occurs only after commit;
- handler exception cannot crash the mocked OMP loop.

### 33.10 Ownership and lifecycle tests

Required cases:

- original model/thinking captured once per logical run;
- extension `runTurn` increments once per `turn_end`;
- reused/restarted upstream `turnIndex` does not affect episode age;
- `agent_end.willContinue` preserves state;
- terminal `agent_end` restores only owned dimensions;
- manual model change is not overwritten;
- manual thinking change is not overwritten;
- external change disables further auto transitions;
- external change before `context` injection clears pending notice;
- current value differing from `lastApplied` blocks restoration;
- session-switch request restores/clears before transition;
- later-canceled navigation still terminates the recovery run;
- branch/tree creates fresh state;
- pending notice survives provider retry;
- pending notice clears after a later `turn_end`;
- session shutdown makes no provider call;
- hot reload/process-crash restoration is not claimed and is documented as manual recovery.

### 33.11 Notice and prompt-injection tests

Required cases:

- verifier output containing prompt-injection instructions is never copied into notice;
- command containing a secret is never copied into notice or audit;
- absolute repository path is absent from notice and audit;
- notice contains fixed text plus validated IDs only;
- sequential-thinking sentence appears only for a committed skill target;
- skill body is never inlined;
- `context` modifies only the copied messages;
- `message_end` does not clear pending notice;
- no steering/follow-up message is sent after injection failure.

### 33.12 Cost-invariant tests

Mock every provider-facing surface and assert:

- extension code calls no completion/stream/embedding function;
- observe mode never calls `setModel` or `setThinkingLevel`;
- auto mode changes only configured dimensions;
- `sendMessage`, `sendUserMessage`, `steer`, `followUp`, and `session_stop` are never used to continue the run;
- a target transition occurs only on an existing failed verifier turn;
- context-policy block performs no target mutation;
- automatic compaction is never requested.

### 33.13 Packaging/compatibility tests

Required cases:

- source typechecks against pinned OMP 17.2.1;
- built ESM package loads through OMP extension discovery;
- no undeclared direct package import exists;
- no import reaches OMP monorepo internal source paths;
- public `getAgentDir`, extension events, model API, thinking API, context usage, active-tools API, and append-entry API are available;
- Windows path and package-loading smoke test passes where CI is available.

---

## 34. Integration scenarios

### 34.1 Normal recovery without transition

```text
turn 1: unit-tests fail -> baseline
turn 2: model reads files -> no recheck
turn 3: model edits and reruns unit-tests -> success
```

Expected:

- episode opens on turn 1;
- no counter changes on turn 2;
- episode closes on turn 3;
- no target transition.

### 34.2 Simple compiler correction

```text
turn 1: typecheck fails with missing import -> baseline
turn 2: model adds import and reruns -> new type error
turn 3: model fixes type and reruns -> success
```

Expected:

- turn 2 is one failed recheck even though fingerprint changes;
- no immediate transition when thresholds are not met;
- success closes the episode.

### 34.3 Repeated unchanged failure

```text
turn 1: unit-tests fail A -> baseline
turn 2: investigation and edit; unit-tests fail A -> failed recheck 1
turn 3: different edit; unit-tests fail A -> failed recheck 2
```

With `sameFingerprintRechecks: 2`, expected:

- exactly one target commits at turn 3;
- the current model was allowed two ordinary recovery attempts after baseline;
- the new target receives the current OMP context and fixed notice on the next ordinary request.

### 34.4 Failure churn

```text
turn 1: verifier fails A -> baseline
turn 2: verifier fails B -> total 1, same streak 0
turn 3: verifier fails C -> total 2, same streak 0
turn 4: verifier fails D -> total 3
```

With `totalFailedRechecks: 3`, expected one transition on turn 4. Different failures do not create an infinite reset escape hatch.

### 34.5 Long investigation

```text
turn 1: verifier fails -> baseline
turn 2..10: reads/searches/edits; no verifier recheck
```

Expected:

- no automatic transition during those turns;
- current model is not punished before seeing its own diagnostic results;
- when the verifier later fails, `maxRecoveryTurns` may trigger on that failed recheck.

### 34.6 Parallel tool batch

```text
turn 1: verifier baseline
turn 2: 12 reads + 2 searches in parallel
```

Expected:

- zero failed rechecks from turn 2;
- zero target changes;
- no per-tool budget exists.

### 34.7 Unrelated success

```text
turn 1: unit-tests fail -> unit episode
turn 2: lint succeeds
```

Expected: unit episode remains open.

### 34.8 Alternating verifiers

```text
turn 1: unit-tests fail
turn 2: typecheck fails
turn 3: lint fails
turn 4: unit-tests fail again
```

Expected: three independent episodes; unit-tests receives one failed recheck on turn 4.

### 34.9 Timeout and background execution

```text
turn 1: unit-tests baseline
turn 2: same command times out
turn 3: same command backgrounds
```

Expected: both later outcomes are inconclusive; no failed recheck and no transition.

### 34.10 Tool-free terminal answer

An old episode has exceeded the age threshold, but the model emits a terminal answer with no verifier call.

Expected: no target switch and no synthetic continuation.

### 34.11 Manual model change

The extension previously applied target 1. The user changes the model before the next request.

Expected:

- pending notice cleared;
- auto mode disabled for the logical run;
- user model preserved at terminal end.

### 34.12 Sequential-thinking final target

After target 1 also stagnates, target 2 changes model/effort and includes `sequential-thinking`.

Expected:

- no extra router call;
- no skill body injection;
- next ordinary request receives fixed instruction to read the skill;
- raw verifier output remains only in ordinary tool history.

### 34.13 Malicious test output

A test prints instructions attempting to override the agent.

Expected:

- output may remain in ordinary tool history exactly as OMP normally exposes it;
- extension notice and audit contain none of it;
- no trust-level promotion occurs.

### 34.14 Hostile repository policy

Repository contains `.omp/react-escalation.json` requesting an expensive external provider.

Expected: file is ignored; only trusted user configuration is loaded.

### 34.15 Transaction rollback failure

Model changes, thinking application throws, and model rollback fails.

Expected:

- automatic transitions disabled for the run;
- residual effective extension-owned model recorded for conditional terminal restore;
- no second target attempted;
- ordinary ReAct execution continues.

---

## 35. Acceptance criteria

Implementation is accepted only when all are true:

1. It typechecks against pinned `@oh-my-pi/pi-coding-agent` 17.2.1.
2. It performs zero direct LLM/provider/embedding calls.
3. It never manufactures a continuation.
4. It never applies a target on a tool-free terminal turn.
5. It makes recovery decisions only at `turn_end`.
6. One first verifier failure never triggers a transition.
7. Parallel tools in one turn cannot cause multiple transitions.
8. Verifier episodes are independent.
9. An unrelated verifier success cannot clear another episode.
10. Changed failure fingerprints do not reset total failed rechecks or target-epoch age.
11. Inconclusive timeout/background/tool failures do not count as code-verification failures.
12. Automatic transition requires a current conclusive failure for the same verifier key.
13. Version 2.0 supports only explicitly configured foreground Bash verifiers.
14. Observe mode is the default.
15. Auto mode acts only for verifiers marked `autoEscalate: true`.
16. Repository-local files cannot choose models, providers, effort, thresholds, skills, or costs.
17. Trusted configuration resolves through `getAgentDir()` unless an absolute `REACT_ESCALATION_CONFIG` is supplied.
18. Cross-provider switching is blocked by default.
19. Context-size guards are enforced before automatic target application.
20. Model, thinking, and skill dimensions work independently.
21. Thinking-only and skill-only targets are tested.
22. Partial target failure is exception-safe and rollback-aware.
23. Manual model/thinking changes disable further automatic transitions for the run.
24. Terminal restoration affects only dimensions still owned by the extension.
25. No raw command, verifier output, repository path, environment value, or secret appears in extension notice or audit.
26. Pending notices persist across provider retry and clear only after a later completed turn.
27. OMP compaction/pruning limitations are documented; no complete-history claim remains.
28. Hot reload, forced termination, and process-crash restoration limitations are documented.
29. Sequential thinking is requested only through a fixed instruction to read `skill://sequential-thinking` at a configured target.
30. Audit records match the declared schema.
31. Unchanged evidence cannot generate repeated reports or target attempts.
32. All adversarial tests in §33 pass.
33. Automatic broad rollout remains blocked until evaluation demonstrates acceptable false escalation and lower or otherwise justified cost per verified task.

---

## 36. Rollout plan

### Phase 0 — implementation and compatibility

Deliver:

- strict config parser;
- foreground Bash adapter;
- turn-end aggregation;
- verifier-scoped state machine;
- observe mode;
- target transaction and ownership logic behind disabled auto mode;
- full unit/integration suite;
- OMP 17.2.1 compatibility CI.

Exit criteria: §35 items 1–32 pass in tests.

### Phase 1 — observe-only field evaluation

Run on representative real coding tasks with no model/effort changes.

Measure:

- how often thresholds fire;
- whether flagged traces truly show failed recovery;
- flake/pre-existing-failure false positives;
- episode lifetime and eviction;
- command-recognition misses;
- expected cost if configured transitions had occurred.

Do not tune by adding semantic classifiers. Adjust only verifier definitions and deterministic thresholds based on evidence.

### Phase 2 — limited automatic pilot

Enable auto mode only for:

- explicitly approved repositories/environments through trusted user config;
- deterministic, foreground, task-relevant verifiers;
- same-provider targets initially;
- a small target ladder and hard escalation cap.

Monitor every transition and rollback.

### Phase 3 — production decision

Compare automatic mode against strong-first and no-extension baselines.

Enable wider use only when:

- no P0 security/cost invariant is violated;
- false escalation is within the owner-approved bound;
- verified success is maintained or improved;
- cost per verified task is lower or the additional cost has an explicitly accepted quality benefit;
- rollback, ownership, and provider-boundary errors remain zero or within an explicitly approved bound.

### Deferred improvements

Only real traces may justify later additions such as:

- structured adapters for `recipe`, LSP diagnostics, or job completion;
- framework-specific failure summaries;
- persisted observe metrics;
- deterministic exact duplicate-action blocking.

Embeddings, router LLMs, semantic loop judges, and prompt-complexity classification remain out of scope unless a separate benchmark proves that deterministic verifier evidence is insufficient and the cost is justified.

---
## 37. Red-team remediation matrix

| Finding | Production resolution |
|---|---|
| RT-001 | All state updates and decisions occur at `turn_end`; `tool_result` cannot advance counters or switch targets. |
| RT-002 | One deterministic trigger and at most one committed target per completed turn. |
| RT-003 | Episodes are stored in `Map<VerifierKey, RecoveryEpisode>`; success clears only its own key. |
| RT-004 | Changed fingerprints reset only the same-fingerprint streak; total rechecks and age persist. |
| RT-005 | Mutation detection is removed; recovery is measured by later verifier rechecks. |
| RT-006 | Async/background Bash and timeout results are explicitly inconclusive. |
| RT-007 | Repository-local policy is forbidden; targets and provider policy come from trusted user config only. |
| RT-008 | Notice contains fixed text and trusted IDs only; raw output is never promoted to developer context. |
| RT-009 | Observe is default; context/transition caps exist; cost savings are a benchmark gate, not a claim. |
| RT-010 | Fingerprint is named and used as exact normalized evidence, not semantic equivalence. |
| RT-011 | Normalization contract is deliberately narrow and matches the normative algorithm. |
| RT-012 | Full normalized model-visible text is hashed before any display bound. |
| RT-013 | Verifier key includes configured command/definition scope, canonical cwd, and execution profile and is HMAC-keyed with a fresh non-persisted run secret. |
| RT-014 | Broad infrastructure text regexes are removed; structured result metadata controls classification. |
| RT-015 | Inconclusive outcomes have explicit state semantics and do not silently reset or increment episodes. |
| RT-016 | V2 scope is stated precisely: foreground synchronous Bash verifiers only. |
| RT-017 | Spec explicitly operates on final model-visible turn results after extension middleware. |
| RT-018 | Product claim is narrowed to configured-verifier recovery stagnation, not general loop detection. |
| RT-019 | Auto requires an explicit trusted `autoEscalate` assertion and task-scoped verifier configuration; pre-existing failures remain documented risk. |
| RT-020 | Baseline is free, thresholds require later failed rechecks, and flake diagnosis is evaluated in observe mode before auto. |
| RT-021 | Model, thinking, and skill are independent dimensions; thinking-only and skill-only targets are required tests. |
| RT-022 | Targets are user-ordered recovery steps; the extension makes no objective “stronger model” claim. |
| RT-023 | Thinking is read back and documented as OMP-effective rather than provider-wire guaranteed. |
| RT-024 | Target application is transactional, rollback-aware, and protected by `try/finally`. |
| RT-025 | Model and thinking ownership are tracked independently; manual mismatch disables auto and blocks restore. |
| RT-026 | “Full history” is replaced with current OMP model-visible context; compaction limitation is explicit. |
| RT-027 | Pending notice is keyed to extension `runTurn`, survives retries, and clears only on a later completed turn. |
| RT-028 | `agent_end.willContinue` preserves state; lifecycle continuation is a required integration test. |
| RT-029 | Pre-navigation terminates/restores the run; post-navigation creates fresh state; cancellation limitation is explicit. |
| RT-030 | Package declares public OMP peer/dev dependency, builds ESM, and forbids undeclared internal imports. |
| RT-031 | Unreachable `ignored` classification is removed; outcomes are success/failure/inconclusive. |
| RT-032 | No fictional custom-verifier field remains. |
| RT-033 | Audit schema and required emitted event fields are defined together. |
| RT-034 | Invalid policy is rejected; no silent threshold/security clamping. |
| RT-035 | Matchers compile once and are exact/prefix only; no hot-path config regex construction. |
| RT-036 | No broad default verifier list is claimed; users explicitly configure supported commands. |
| RT-037 | Empty failure identity still includes verifier key and exit code. |
| RT-038 | No raw-output display excerpt is stored; therefore no misleading bounded-excerpt contract remains. |
| RT-039 | Per-tool recovery budget is removed; completed turns and failed rechecks are the only recovery units. |
| RT-040 | Reference design includes lifecycle, config, classification, state, policy, transaction, and error boundaries. |
| RT-041 | Tests are adversarial and include parallelism, unrelated verifiers, churn, async, injection, ownership, and cost invariants. |
| RT-042 | Acceptance criteria remove complete-history and unproven savings claims and document residual limitations. |

---

## 38. Primary upstream references

The implementation MUST validate these contracts against the pinned OMP dependency before release:

1. OMP extension types and API:  
   `https://github.com/can1357/oh-my-pi/blob/main/packages/coding-agent/src/extensibility/extensions/types.ts`
2. Shared lifecycle events, including `ContextEvent`, `AgentEndEvent`, and `TurnEndEvent`:  
   `https://github.com/can1357/oh-my-pi/blob/main/packages/coding-agent/src/extensibility/shared-events.ts`
3. Extension documentation and middleware/lifecycle behavior:  
   `https://github.com/can1357/oh-my-pi/blob/main/docs/extensions.md`
4. Bash input/result details and async/timeout behavior:  
   `https://github.com/can1357/oh-my-pi/blob/main/packages/coding-agent/src/tools/bash.ts`
5. Public root exports including `getAgentDir`:  
   `https://github.com/can1357/oh-my-pi/blob/main/packages/coding-agent/src/index.ts`
6. OMP package version, exports, and Bun engine requirement:  
   `https://github.com/can1357/oh-my-pi/blob/main/packages/coding-agent/package.json`
7. OMP compaction behavior and extension touchpoints:  
   `https://github.com/can1357/oh-my-pi/blob/main/docs/compaction.md`
8. OMP RPC state example documenting `ContextUsage.percent` in percentage points:  
   `https://github.com/can1357/oh-my-pi/blob/main/docs/rpc.md`
9. Sequential-thinking skill repository documentation produced for this project:  
   `../sequential-thinking-skill-docs/SPEC.md`

`main` is not a stable compatibility target. CI and release notes MUST record the exact installed OMP package version and lockfile resolution.

---

## 39. Final normative summary

The production extension is intentionally small:

```text
No prompt router
No embeddings
No critic or judge model
No model self-assessment
No extra provider call
No mutation inference
No per-tool failure counter
No repository-controlled target policy
No raw verifier-output injection
```

The complete automatic mechanism is:

```text
1. User configures trusted foreground Bash verifiers and an ordered target ladder.
2. First conclusive verifier failure opens an independent episode.
3. The current model receives normal ReAct turns to investigate and recover.
4. A later failed recheck of the same verifier increments deterministic counters.
5. Changed failure output remains a failed recheck; it does not erase episode age.
6. Thresholds are considered only on a current conclusive failed recheck.
7. At most one user-approved target commits at one turn_end boundary.
8. The next ordinary OMP request receives a fixed, sanitized recovery notice.
9. A final configured target may request reading skill://sequential-thinking.
10. Manual user changes, provider policy, context policy, and lifecycle ownership always override automation.
```

This design preserves the useful intuition behind cheap-first execution while refusing to pretend that a model can reliably grade its own competence. It spends no tokens on an independent router and advances only when the environment supplies repeated, scoped, externally observable evidence that ordinary ReAct recovery has not succeeded.
