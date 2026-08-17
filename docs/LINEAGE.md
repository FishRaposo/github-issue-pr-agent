# Lineage and canonical workflow

> **Archived reference — absorbed lineage.** `github-issue-pr-agent` remains a
> public, historical repository so its safety-demo evidence and Git history can be
> inspected. It is not an active implementation target. Do not archive, delete, or
> otherwise change the remote as part of this status.

The canonical active surface is the
[AgentTrace SDK](https://github.com/FishRaposo/agenttrace/tree/main/sdk). Its
selected additive issue-to-draft-PR package is `sdk/agenttrace/issue_pr/`; package
documentation can be added at that target without changing this historical record.
New issue/PR work belongs there, not in this repository's preserved API or
`Makefile` commands.

## Source baseline and license provenance

- **Source baseline:** `01a2404` (`chore: showcase review — lint clean, 95 tests
  pass, docs verified`). The historical runtime described here is that baseline;
  this documentation-only lineage work does not alter it.
- **License:** the preserved source remains [MIT licensed](../LICENSE), with the
  notice `Copyright (c) 2026 Operator Systems`. The mapping records provenance and
  selected concepts; it does not transfer ownership or remove the notice.

## Scope of the mapping

This is a provenance and selected-additive-surface mapping, **not** a claim that the
entire historical service was copied wholesale. The target package retains the
bounded issue/PR contracts and safety workflow below. Its SDK boundary deliberately
does **not** port the legacy FastAPI API, Celery worker, PostgreSQL/Alembic store,
`shared_core` application configuration/error handler, or live GitHub and LLM
provider clients. Those are providers/server integrations, not SDK workflow
contracts.

| Historical module | Historical responsibility | Selected `agenttrace.issue_pr` surface | Provenance note |
| --- | --- | --- | --- |
| `agent.py` | Orchestrates a bounded issue-to-PR run and approval state. | `IssuePRWorkflow` | Retains the deterministic workflow and human-approval boundary; it does not expose the historical FastAPI/Celery API. |
| `planner.py` | Turns untrusted issue text into a structured plan. | `PlanProvider`, `DeterministicPlanProvider`, `FixPlan` | Planning is an injected protocol with a deterministic implementation; live LLM provider integration is not ported. |
| `editor.py` | Applies allowlisted, contained sandbox edits. | `SafeEditor`, `Edit` | Retains containment, blocked-path, and exact-edit checks without the old service layer. |
| `git_ops.py` | Creates feature branches and refuses protected-branch writes or merges. | `GuardedGit` | Retains protected-branch refusal and disabled merge behavior through a small git boundary. |
| `test_runner.py` | Runs the preserved demo's `pytest` subprocess. | `SubprocessExecutor`, `TestExecutor`, `TestResult` | Retains argv-only execution, `shell=False`, timeout, and typed result reporting. |
| `audit.py` | Thin shim for the historical audit trail. | `AuditTrail`, `AuditEvent`, `AgentTraceAuditSink` | Retains ordered, redacted events and makes them observable through AgentTrace tracing. |
| `store.py` | Stores historical runs and append-only audit entries. | `WorkflowRun`, `WorkflowStatus`, `AuditTrail` serialization | The SDK supplies serializable workflow/audit state; database persistence and the old store backends are deliberately not ported. |
| `github.py` | Reads issues and creates draft PRs through GitHub clients. | `IssueSource`, `DraftPullRequestSink`, `StaticIssueSource`, `RecordingDraftPullRequestSink`, `DraftPullRequest` | Retains provider-neutral contracts and deterministic fakes; a live GitHub client is deliberately not ported. |
| `config.py` | Configures legacy GitHub mode, sandbox paths, and approval behavior. | `IssuePRWorkflow` constructor plus protocol injection | The selected SDK composes explicit workspace and protocol dependencies; the global `AppConfig` and service environment policy are not ported. |
| `errors.py` | Re-exports the legacy shared-core application error handler. | `CommandResult`, `TestResult`, `WorkflowStatus` | The selected SDK reports bounded command/test/workflow outcomes through typed values; the shared application error handler is not ported. |

## Installation and test boundary

The sibling `shared-core` commands in this repository are retained solely to
reproduce its original demonstration. They are not a supported standalone install
path and must not be used as the basis for new work. Install and verify AgentTrace
through its [stable SDK entry point](https://github.com/FishRaposo/agenttrace/tree/main/sdk).
