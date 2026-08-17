# Lineage and canonical workflow

> **Archived reference — absorbed lineage.** `github-issue-pr-agent` remains a
> public, historical repository so its safety-demo evidence and Git history can be
> inspected. It is not an active implementation target. Do not archive, delete, or
> otherwise change the remote as part of this status.

The canonical destination for active SDK work is
[FishRaposo/agenttrace](https://github.com/FishRaposo/agenttrace), specifically its
[standalone SDK](https://github.com/FishRaposo/agenttrace/tree/main/sdk). New issues,
branches, tests, pull requests, and review follow the
[AgentTrace SDK contribution and PR workflow](https://github.com/FishRaposo/agenttrace/blob/main/CONTRIBUTING.md#pr-process),
not this repository's preserved API or `Makefile` commands.

## Scope of the mapping

This is a provenance and operating-pattern mapping, **not** a file-for-file port
claim. The source modules below remain in this historical repository unchanged;
their original issue-edit-PR runtime is not part of the AgentTrace SDK. The mapped
AgentTrace surface is the active location for the corresponding observable workflow
or engineering responsibility. Where no direct SDK equivalent exists, the table says
so rather than implying an unverified transfer.

| Historical module | Historical responsibility | Canonical AgentTrace surface or process | Provenance note |
| --- | --- | --- | --- |
| `agent.py` | Orchestrates a bounded issue-to-PR run and approval state. | [`sdk/agenttrace/tracer.py`](https://github.com/FishRaposo/agenttrace/blob/main/sdk/agenttrace/tracer.py) | `Tracer` owns active workflow run/span lifecycle and correlation; it does not execute issues or open PRs. |
| `planner.py` | Turns untrusted issue text into a structured plan. | [`sdk/agenttrace/wrappers/decision_wrapper.py`](https://github.com/FishRaposo/agenttrace/blob/main/sdk/agenttrace/wrappers/decision_wrapper.py) | The active SDK records decision inputs and outcomes as spans; it is observability, not a replacement planner. |
| `editor.py` | Applies allowlisted, contained sandbox edits. | [`sdk/agenttrace/wrappers/tool_wrapper.py`](https://github.com/FishRaposo/agenttrace/blob/main/sdk/agenttrace/wrappers/tool_wrapper.py) | AgentTrace traces tool activity. It does not inherit this repository's editor, path allowlist, or sandbox policy. |
| `git_ops.py` | Creates feature branches and refuses protected-branch writes or merges. | [AgentTrace PR process](https://github.com/FishRaposo/agenttrace/blob/main/CONTRIBUTING.md#pr-process) | Git policy has no SDK runtime analogue; active branch and PR practice is the documented AgentTrace contribution process. |
| `test_runner.py` | Runs the preserved demo's `pytest` subprocess. | [AgentTrace testing workflow](https://github.com/FishRaposo/agenttrace/blob/main/CONTRIBUTING.md#testing) | Active SDK validation uses AgentTrace's declared SDK/server test gates, not this runner. |
| `audit.py` | Thin shim for the historical audit trail. | [`sdk/agenttrace/tracer.py`](https://github.com/FishRaposo/agenttrace/blob/main/sdk/agenttrace/tracer.py) and [`sdk/agenttrace/span.py`](https://github.com/FishRaposo/agenttrace/blob/main/sdk/agenttrace/span.py) | `Tracer.add_event` and spans record active workflow events and outcomes. |
| `store.py` | Stores historical runs and append-only audit entries. | [`sdk/agenttrace/exporters/`](https://github.com/FishRaposo/agenttrace/tree/main/sdk/agenttrace/exporters) | SDK exporters carry run/span records to JSONL or the collector; server persistence remains outside the standalone SDK boundary. |
| `github.py` | Reads issues and creates draft PRs through GitHub clients. | [AgentTrace PR process](https://github.com/FishRaposo/agenttrace/blob/main/CONTRIBUTING.md#pr-process) | There is deliberately no GitHub issue/PR client in the SDK. Active repository operations use the contribution process, while SDK transport is through exporters. |
| `config.py` | Configures legacy GitHub mode, sandbox paths, and approval behavior. | [`sdk/agenttrace/tracer.py`](https://github.com/FishRaposo/agenttrace/blob/main/sdk/agenttrace/tracer.py) and [SDK guide](https://github.com/FishRaposo/agenttrace/blob/main/docs/SDK.md) | No `AppConfig` port is claimed. Active SDK configuration is local tracer/exporter setup; server settings stay in AgentTrace's server layer. |
| `errors.py` | Re-exports the legacy shared-core application error handler. | [`sdk/agenttrace/span.py`](https://github.com/FishRaposo/agenttrace/blob/main/sdk/agenttrace/span.py) and [SDK guide](https://github.com/FishRaposo/agenttrace/blob/main/docs/SDK.md) | No shared error-handler transfer is claimed. Active SDK failures are recorded on spans and exporter errors are handled at the SDK boundary. |

## Installation and test boundary

The sibling `shared-core` commands in this repository are retained solely to
reproduce its original demonstration. They are not a supported standalone install
path and must not be used as the basis for new work. Install and verify AgentTrace
through its [canonical installation instructions](https://github.com/FishRaposo/agenttrace#installation-and-development)
and [test workflow](https://github.com/FishRaposo/agenttrace/blob/main/CONTRIBUTING.md#testing).
