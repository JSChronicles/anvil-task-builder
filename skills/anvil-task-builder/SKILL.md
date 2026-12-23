---
name: anvil-task-builder
description: Builds and maintains Anvil tasks, providers, report processors, workflows, schemas, provider plugins and templates, and SARIF-compatible detect_ tasks across the Python and Rust engines. Use for creating and optimizing Anvil HTML, JSON, CSV and SARIF reports, reducing report memory and CPU use, external Rust providers, stock and extension tasks, task scope, provider discovery or sessions, dry-run and results, native dispatch, executable task plugins, engine parity, and Anvil CLI, YAML, folder component or runner changes.
metadata:
  author: JSChronicles
  version: "0.3.1"
---

# Anvil Task Builder

## Choose a component

Start with the requested outcome. Collect data or change resources in a task,
resolve targets and authentication in a provider, and transform saved results
in a processor. For a YAML-only request, check the catalog before adding code.

Honor an explicit language or deployment requirement. Otherwise inspect the
existing component, nearby files, build setup and available runtime. Keep edits
in the existing implementation. For a new component, follow the project's
pattern. Ask one focused question only if the choice changes what can ship,
such as whether the destination can run Python. Avoid asking users to pick a
scheduler just to add a component.

| Request | Implementation and guide |
| --- | --- |
| Add a custom regional Rust task to an existing provider | Use a [discovered Rust file](references/cli-architecture.md#independently-compiled-rust-components) with `run(&Invocation)`. |
| Add a Python task or use a Python SDK session | Use a [Python module](references/runtime-contract.md) with keyword-only `run`. Package external tasks through the provider's entry-point group. |
| Ship a built-in Rust handler or port a stock task | Follow [native dispatch](references/rust-runtime.md#native-tasks) for scope, registration, rebuild and parity checks. Preserve Python counterparts. |
| Supply a separately registered task executable | Follow the [engine plugin protocol](references/rust-runtime.md). |
| Add a provider | Start with [modes and ownership](references/provider-runtime-lifecycle.md). Use the [external Rust walkthrough](references/external-rust-providers.md), [built-in Rust guide](references/rust-runtime.md) or [Python package contract](references/runtime-contract.md) as applicable. |
| Generate a report after a run or from saved results | Follow [processors](references/processors.md) for Python and Rust contexts, output ownership and testing. Read [efficient reports](references/efficient-reports.md) for rendering, [streaming CSV to disk](references/efficient-reports.md#stream-csv-to-disk), sidecars and benchmarks. |
| Configure an existing workflow or change the CLI | Use [YAML and validation](references/yaml-and-validation.md) or [CLI architecture](references/cli-architecture.md). |

## Choose execution and verify

1. Treat `--engine` as a scheduler choice. Rust scheduling can use Python
   workers, and the Python runner can invoke Rust folder components through
   the bridge. Keep the requested engine. For a Python-free deployment verify
   the provider, authentication mode, tasks and reports without Python.
2. For tasks choose [scope](references/task-scopes.md) by resource ownership
   before coding. For providers define at least one mode and the behavior of
   `include` and `exclude`. Preserve names, metadata, dependencies, actions,
   dry-run behavior and result shapes across equivalent implementations.
3. Validate the selected component through the intended CLI. Test offline with
   fixtures first. For parity, compare both engines on the same inputs and
   inspect task and provider provenance. A successful listing alone proves
   discovery. Never replay a failed mutation on another engine automatically.
4. Report the component path, how it is discovered, any build or deployment
   step, a minimal invocation and what was actually tested.

## Shared Rules

- Name list and mutation tasks with a singular resource noun, such as
  `list_user`, `remove_user`, `list_dns_record`, or `remove_team_member`.
- Let one singularly named task operate on one or more selected resources. Use a
  plural metadata key containing an array, such as `users: [USER_ID]`; require
  the array shape even when it contains one item. Do not add separate plural
  task variants such as `remove_users`.
- Qualify the task name when a provider has multiple resource or identity
  boundaries, such as `remove_iam_user`, `remove_idc_user`, or
  `remove_account_member`.
- Require a non-empty selector array for destructive tasks. A list task may
  treat an omitted selector array as “list all” only when that behavior is safe
  and documented.
- Treat renaming a discovered task or changing its metadata contract as a
  breaking change. Update YAML examples, documentation, and tests, and use a
  breaking Conventional Commit marker plus a `BREAKING CHANGE:` footer.
- Use the registered task name in YAML. Apply scope at the provider resource
  ownership boundary.
- Use `target` for resources independently owned by each resolved execution
  target and `configured_target` only when work belongs to the original
  configured target or its shared control plane. Split a module that combines
  resources requiring different scopes.
- Treat scope as a safety decision for destructive tasks. An account-wide or
  provider-global mutation left at default region scope can execute repeatedly
  for the same target.
- Check `dry_run` before every mutating API call.
- Prefix dry-run log and action messages with `(dry-run)` for planned work.
- Use logs for task-specific troubleshooting and recorded actions for concise
  audit-level planned or completed operations.
- Return task-specific JSON-serializable data only.
- Do not duplicate execution context already included by the engine unless the task needs a transformed value.
- Validate required `metadata` values before provider operations and report
  errors with enough context to identify the task and invalid field.
- Prefer provider SDK pagination helpers for list and describe APIs that can paginate.
- Give provider sessions and clients a clear owner and bounded lifetime. Make
  explicit cleanup idempotent when the runtime owns resources that require it.

## Python Task Rules

- Universal stock tasks live under `src/anvil/providers/tasks/<task_name>.py`.
  Provider-specific stock tasks live under
  `src/anvil/providers/<provider>/tasks/<task_name>.py`. Match the YAML task
  name to the module filename without the `.py` extension.
- Define a callable keyword-only `run()`. Put operator-facing details and
  required metadata in its Google-style docstring for `anvil list --tasks
  <task_name> --detail`. Include `Args:`, `Returns:`, and `Raises:` when
  applicable. Use the supplied target- and region-scoped session.
- Omit `TASK_SCOPE` only when one invocation per resolved target and location
  is correct. Otherwise declare a provider-supported scope.
- Use `actions.record(...)` for audit actions. Raise a clear `RuntimeError`
  for invalid task metadata.
- Keep task modules import-safe. Make provider SDK calls during execution.
  Import optional SDK objects inside the function that uses them. Put type-only
  SDK imports behind `TYPE_CHECKING` when postponed annotations are enabled.
- Use the package entry-point groups in
  [the Python contract](references/runtime-contract.md) for task extensions,
  provider collections, and processors. Derive the provider-specific task
  group from the provider's `ProviderMetadata.name`.
- Keep one owner for each session. Follow
  [the provider lifecycle](references/provider-runtime-lifecycle.md) for
  coordinate caches and cleanup.

## Reference Loading

Load only the reference files needed for the current task:

- For Python stock and extension tasks, package entry points, and `run()`
  signature rules, read `references/runtime-contract.md`.
- For native Rust tasks, Rust provider paths, executable task plugins, engine
  routing, and parity checks, read `references/rust-runtime.md`.
- For provider modes, target filters, and Python runtime and session ownership,
  read `references/provider-runtime-lifecycle.md`.
- For choosing, changing, documenting, or reviewing task scope, read `references/task-scopes.md`.
- For dry-run behavior, action recording, logging, and result shape, read `references/dry-run-and-actions.md`.
- For task granularity, inventory task boundaries, performance, and region concurrency, read `references/task-granularity.md`.
- For concurrency guidance specific to workflows that target only the payer/management account, read `references/payer-management-account-tasks.md`.
- For AWS read-only and mutating task implementation patterns, read `references/aws-task-patterns.md`.
- For GitHub REST task helpers, repository target rules, and metadata helpers, read `references/github-task-patterns.md`.
- For SARIF-compatible `detect_` tasks and `sarif_findings` output, read `references/sarif-detection-tasks.md`.
- For YAML examples, invocation IDs, dependencies, dependency data, and validation commands, read `references/yaml-and-validation.md`.

## Review Behavior

When reviewing Anvil tasks or providers, prioritize runtime contract violations,
incorrect scope or repeated global work, missing dry-run guards, invalid metadata,
session ownership and cleanup, and drift in results or actions. Check task
discovery or registration and coverage for the affected behavior. Check Python
`--detail` documentation where applicable. For Rust changes, verify the selected
backend and which tasks execute natively. Verify scope against the provider API's
ownership boundary even when the declared scope passes validation.

If no issues are found, say so directly and mention any commands that were not run.
