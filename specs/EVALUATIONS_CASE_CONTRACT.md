# CES session Cases

With `[evaluations]` enabled, the sidecar writes each finished agent turn to a CoreWeave Evaluations (CES) Dataset. Hooks stay fast: a worker thread in the sidecar reads the harness transcript and sends the writes.

## Layout

```text
session Case ── root of ──> session Trajectory S
                               ├── member Cases, one per user message, assistant message, tool call, and compaction
                               └── subagent Trajectory (root: the tool_call Case that launched it, parent: S)
                                     └── the subagent's member Cases, and its own subagents the same way
```

- **The session Case** holds the session's first-turn facts. It is written once and never changes.
- **Member Cases** belong to a Trajectory (S, or their subagent's Trajectory), which the writer sets as the Case's CES `trajectory_id` attribute, not an input field. Their `session_trajectory_id` input is always S, so a reader can find the session from any Case.
- **A turn's Cases** share `turn_id`. The turn's first Case by start time has `step_index` 0, carries the turn totals, and takes the turn's Scores. It is usually the user message; a turn that starts without a prompt starts with a reply or a tool call.
- **Codex operations**, the commands an exec tool runs, fold into their `tool_call` Case as `exit_code`, `error`, and `duration_ms`.

## Field contract

CES types a Dataset field from its first value and never retypes it, so each field name has one type across every kind. Every Case of a kind carries the same keys, and an unavailable value is null. `weave_agent_adapter/records.py` is the source of truth, and `evaluations setup` declares these fields.

| Group | Input fields |
| --- | --- |
| Every Case | `kind` (`session`, `user_message`, `assistant_message`, `tool_call`, `compaction`), `harness`, `session_id`, `trace_role`, `adapter_version` |
| Session Case | `cwd`, `model`, `config_version`, `started_at`, `repo`, `git_branch`, `day` |
| Member Cases | `session_trajectory_id`, `turn_id`, `turn_index`, `step_index`, `agent_id` (null on the main thread), `started_at`, `ended_at`, `model`, `effort`, `cwd`, `repo`, `git_branch`, `day`, `config_version`, `permission_mode` |
| `user_message` | `text`, `steering` (true for a message typed mid-turn) |
| `tool_call` | `call_id`, `tool_name`, `arguments` (JSON) |
| `compaction` | `trigger` |

| Group | Output fields |
| --- | --- |
| `assistant_message` | `text`, `reasoning`, `finish_reason` (`tool_calls`, `stop`, or null for a call that never got a response), `input_tokens`, `output_tokens`, `cache_read_tokens`, `cache_write_tokens`, `reasoning_tokens` |
| `tool_call` | `status`, `output`, `output_truncated`, `error`, `exit_code`, `duration_ms`, `permission_decision` (`approved`, `not_approved`, or null without a prompt) |
| Turn totals, on `step_index` 0 | `turn_status` (`completed`, `aborted`, `incomplete`), `turn_duration_ms`, `turn_{input,output,cache_read,cache_write,reasoning}_tokens`, `turn_{steering,denial,tool_error,compaction}_count` |

- **Grouping fields.** CES groups a Trajectory by its root Case's fields: a session Trajectory by the session Case, and a subagent Trajectory by the `tool_call` Case that launched it. Both carry these three, so Scores can be sliced by repository, branch, and day:
  - `repo` names the repository without a local path. It is the `origin` remote's path after the host, without credentials or `.git` (`git@github.com:example-org/widgets.git` and `https://token@github.com/example-org/widgets` give `example-org/widgets`). Without a hosted `origin`, it is the basename of the working tree's top-level directory (`/Users/me/src/widgets` gives `widgets`). Outside a Git repository it is null. It is lowercased, because GitHub ignores case, so `Example-Org/Widgets` and `example-org/widgets` group together. The sidecar asks `git` in the Case's `cwd` when it builds the turn, so a transcript logged on another machine, or after the checkout is gone, gets that machine's answer.
  - `git_branch` is the branch the harness recorded: on the session Case, the first turn's.
  - `day` is the UTC date, `YYYY-MM-DD`, of the Case's `started_at`: on the session Case, the day the session started; on a launching `tool_call`, the day the subagent started.
- Timestamps are RFC 3339 UTC with milliseconds, so string order is time order.
- Text values are capped at 32,000 characters, ending in `…[truncated]`.
- The redactor scrubs values, never field names.
- When Claude Desktop compacts a session again, it first appends a copy of rows starting at an earlier compact boundary, with their original uuids and timestamps. A Claude Code turn leaves out every row whose uuid an earlier row has, so its first Case is its own prompt. A copied prompt still counts toward `turn_index`.
- When Claude Desktop starts a session from an earlier one, the new file begins with the earlier session's rows, original uuids and timestamps included: either from its last compact boundary on under the new session's ID, or the whole earlier file under the earlier session's ID. The session that writes the file is the one its last rows name, and it starts at its first stamped row, not counting a `pr-link` row, which sits among the header rows stamped after the first prompt. A prompt stamped before that start is the earlier session's and starts no turn here, though it still counts toward `turn_index`. The session Case's `started_at` is that start. A subagent file whose rows name another session is a copy of that session's and is left out.
- A copied prompt doesn't end the turn running before the copy. Claude Desktop also writes such a copy in some side sessions with no compaction after it. The rows from a copied prompt up to the first row stamped after every row before it are the rewritten conversation and go in no turn, even those whose uuid no earlier row has. That later row, such as an auto compaction or a notification, and the rows after it belong to the running turn, as they would without the copy. A `/compact`'s own boundary, summary, and caveat don't count as that row.
- A Claude Code `/compact` writes its compact boundary just before the command row, so by position the boundary would fall in the turn before, or among copied rows. Its `compaction` Case goes in the `/compact` turn instead, and that turn's `turn_duration_ms` runs from the command until the compaction finished.
- A Claude Code turn's `turn_duration_ms` runs from its first row to its last message, tool result, interruption, or compaction. Rows written after that work don't extend it: the stop hook summary, the queue rows of the next prompt, and the summary and caveat of a `/compact` that follows.
- A Claude Code turn's `model` and `effort` come from its first model reply. A turn with none, such as `/compact`, takes them from the last model reply before it. Claude Code's own `<synthetic>` replies, such as API errors, are not model replies.

## Writes for one turn

Each write's Idempotency-Key is built from the IDs of what it writes, as the table shows, and a replay sends a byte-identical body, so CES answers a repeat with the original IDs. The field declaration and the reads carry no key.

| Request | Body | Key |
| --- | --- | --- |
| `PATCH .../datasets/{d}/cases` | the session Case | `session-v1:{harness}:{session_id}` |
| `POST .../datasets/{d}/trajectories` | `{name, root_case_id}` | `session-trajectory-v1:{harness}:{session_id}` |
| `PATCH .../datasets/{d}/cases` | the turn's main-thread Cases | `turn-v1:{harness}:{session_id}:{turn_id}` |
| `POST .../datasets/{d}/trajectories` | `{name, root_case_id, parent_trajectory_id}` for a new subagent | `subagent-v1:{harness}:{session_id}:{agent_id}` |
| `PATCH .../datasets/{d}/cases` | that subagent's Cases for the turn | `turn-v1:{harness}:{session_id}:{agent_turn_id}` |

- **Subagent Trajectory names** are `{harness} subagent {agent_id}`, such as `claude-code subagent a1b2c3`. Monopole reads the agent ID from this name to match each subagent's Case counts to its Trajectory without reading its Cases, so keep the format, or change Monopole's reader with it.

- **The session file**, `~/.weave-agent-adapter/evaluations-sessions/{harness}-{session_id}.json`, keeps the session Case, S, and subagent IDs. Each body is saved before it is sent, so after a crash between sending and saving, the stored body is resent and CES returns the original ID. A session's `config_version` is computed once, for its first send, and a restarted sidecar takes it from the saved session Case body, so every Case of the session carries the session Case's version even when instruction files change mid-session. Beside it, `.agents.json` keeps the subagent transcript paths hooks named, and `.prompts.json` the permission prompts, so a turn answered or finished after the sidecar restarts keeps its `permission_decision`. `SessionEnd` removes `.prompts.json`.
- **Subagent turns** are written with the parent turn that ran them, parents first. Codex's `SubagentStop` names the subagent's transcript, and Claude Code keeps them in the session's `subagents` directory, including `subagents/workflows/`. A `SubagentStop` or the parent's `Stop` sends their finished turns. A subagent's Trajectory is rooted at the Case that launched it, so a subagent whose launching turn isn't written yet waits for a later job. A Claude Code fork's copy of its parent's history is not part of the fork's turns. A Claude Code `Stop` with background tasks still running sends nothing.
- **Retries:** the client retries network errors, 429, and 5xx three times, honoring `Retry-After`.
- **Dead letters:** a turn that still fails is one line in `~/.weave-agent-adapter/evaluations-dlq.jsonl` holding the whole turn job (format v2). `weave-agent-adapter evaluations replay` reruns each job from the top. When a session's turns fail to build, the line instead holds the transcript paths and the permission decisions the job had, and replay builds the turns again, taking newer decisions from `.prompts.json` while it exists.
- **409** on a turn counts as already stored: CES holds another body under the turn's Idempotency-Key, which only an earlier write of that turn sent.
- **Size:** one turn is one request. CES caps the Cases per request and takes a body under 16 MiB. A 413 is logged as `ces_turn_too_large`, and the turn stays in the dead-letter file until turns are split.

## Setup

```toml
[evaluations]
enabled = true
project = "entity/project"      # required
# name = "agent-sessions"       # the Dataset
# base_url = "https://evaluations.wandb.ai"
# wandb_base_url = "https://api.wandb.ai"   # its ~/.netrc entry holds the API key
# rollout_context = false       # turn on once CES accepts rollout_context
```

**`rollout_context` (temporary switch).** With it on, each new session Trajectory carries CES's rollout context v1 (role `evaluated_rollout`), and each subagent Trajectory carries role `child_agent`. Both use the experiment Dataset ID and the request's Idempotency-Key as `client_record_key`, with null run and trace references. A Trajectory's context can only be given when it is created, so turn the switch on as soon as the CES being written to accepts `rollout_context`. Once every CES does, make it the default and delete the switch. A session keeps the Trajectory body it started with, so turning it on mid-session leaves that session's earlier Trajectories without one.

`weave-agent-adapter evaluations setup` resolves the project's `scope_ref` through GraphQL, creates the Dataset (key `dataset-v1:{project}:{name}`), declares the fields, and writes `{project, name, scope_ref, dataset_id}` to `~/.weave-agent-adapter/evaluations.json`. The sidecar sends nothing until that file matches the config.

Each sidecar also declares the fields once, before its first write, so an upgrade that adds fields reaches the Dataset without rerunning setup. `evaluations replay` does the same before it resends its first turn, and declares nothing when the dead-letter file is empty. CES adds the new declarations and leaves identical existing ones unchanged. If that declaration fails, the sidecar logs `ces_fields` and replay prints a warning to stderr, and both send anyway; CES then types a new field from its first non-null value, so a field whose values are all null stays undeclared until a later declaration succeeds. Cases are never rewritten, so Cases written before the upgrade lack the new fields.

`weave-agent-adapter evaluations log-transcript --harness <codex|claude-code> --file <path> [--dataset <name>]` logs one finished session from its transcript file, outside the hooks. It creates the named Dataset (default `ab-arms`, same key scheme) and declares its fields, then writes every turn as final, the way `SessionEnd` does, with finished subagent turns on the last one. Its session files live under the Dataset's ID, apart from the live sessions'. It prints `{session_case_id, session_trajectory_id}`. Monopole uses it to log each A/B verification arm.

Codex and Claude Code have transcript readers. Claude Code turns run from one user prompt to the next, its assistant rows merge by `message.id`, and a subagent file's `.meta.json` `toolUseId` names the Task call its Trajectory starts from. Gemini CLI events are ignored until its reader lands.
