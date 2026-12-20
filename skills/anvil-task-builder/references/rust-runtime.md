# Anvil Rust runtime

Paths are relative to the Anvil checkout. Read the [CLI guide](cli-architecture.md)
for engine selection, Python bridging and folder components.

## Native tasks

1. Start in `rust/crates/engine/src/providers/<provider>/mod.rs`. Keep clients,
   authentication, target discovery and task implementations in that provider's
   directory. Split related handlers into sibling modules as needed. For example,
   AWS routes `list_iam_user` through `run_native_task` to `aws/iam_inventory.rs`.
2. For AWS, register the name once in `rust/crates/task-contract/src/lib.rs`
   under `AWS_REGIONAL_TASKS`, `AWS_ACCOUNT_TASKS` or `AWS_CONFIGURED_TASKS`.
   Check scope and dispatch in `workflow.rs`. For other native providers, update
   `CLOUD` in `rust/crates/cli/src/extensions.rs`, check provider mode validation,
   and follow the provider's task dispatch. Verify supported auth paths.
3. Use the shared `Invocation` and `TaskResult` types. Preserve task identity,
   dependencies, pagination, partial results, skips, failures and audit actions.
   Check `dry_run` before each mutation. Keep secrets out of logs and artifacts.
4. When porting a Python task, preserve its discovery, operator-facing details,
   YAML contract and Python execution. Test same-named extension handling and
   compare both engines using the same offline fixture.

## Providers and scheduling

Under `rust/crates/engine/src/`, `providers/mod.rs` defines `ScopedTarget` and
coordinates cloud validation, resolution and runtime dispatch. Shared region
selectors live in `providers/regions.rs`. Datadog and GCP share settings and
transport in `providers/native_cloud.rs`. Check the
[provider lifecycle](provider-runtime-lifecycle.md) before changing modes or filters.

Use `workflow.rs` and `workflow/` for orchestration. Inspect `scoped.rs` for
execution boundaries, `prepared.rs` for prepared and extension workflows,
`dependencies.rs` for task ordering and `workers.rs` for worker management.
Trace Python-assisted execution through `src/anvil/_rust_engine.py`,
`_rust_provider.py` and `_rust_cloud.py` where applicable.

## Executable Task Plugins

- Use `rust/examples/noop-plugin/` and `rust/examples/mixed-plugin-workflow.yaml`
  as the executable and configuration examples. AWS plugin registration uses
  `anvil-rust-engine register-task-plugin <task-name> <executable>`. Python
  packages use the entry points in the [Python runtime contract](runtime-contract.md).
- Follow the versioned newline-delimited JSON protocol in
  `rust/crates/task-contract/src/lib.rs`. Advertise the protocol version and
  supported names. Return one matching result per invocation in request order,
  then handle the stop request. Reserve stdout for messages and send logs to
  stderr. Use the invocation's context to open any required client in the worker.

## Verification

Build the release workspace first because the CLI integration tests launch
the engine and plugin from its release output:

```text
cargo fmt --all --check --manifest-path rust/Cargo.toml
cargo build --release --locked --manifest-path rust/Cargo.toml --workspace
cargo test --release --locked --manifest-path rust/Cargo.toml --workspace
uv run pytest -o addopts="" rust/tests -q
```

Use the provider fixtures in `rust/tests/`, including `test_github_native.py`,
`test_gitlab_native.py`, `test_cloudflare_native.py`, `test_remaining_aws_tasks.py`
and `test_standalone_cloud.py`. Use `test_native_cloud.py` for native
Datadog/GCP dispatch, `test_aws_workflow.py` for AWS and executable plugins,
`test_prepared_providers.py` for prepared scheduling, and
`test_artifact_parity.py` for CLI output comparison.

For a port, compare Python and Rust using the same config and fixture. Verify
the intended backend and provider calls, scope and task counts, dry-run and
actions, errors and skips, and the artifact fields affected by the change.
Account for volatile run IDs, timestamps, durations, and engine provenance
when comparing artifacts. Use `uv run anvil validate --tasks` when Python
discovery or the Python counterpart changes.
