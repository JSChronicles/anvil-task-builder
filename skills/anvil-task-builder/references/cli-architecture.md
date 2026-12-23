# Anvil CLI and component layout

Resolve paths against the Anvil checkout. Read the current `rust/README.md`
and inspect the relevant command before changing the CLI or choosing a backend.

## Entry points and execution

- Native distributions ship `anvil` and `anvil-rust-engine` together. The CLI
  plans workflows and the engine schedules tasks. The standalone default is Rust.
- The Python console entry point in `src/anvil/_cli_launcher.py` uses the Rust
  front end when available and otherwise calls `src/anvil/cli.py`. The Rust
  front end can plan automatically with a Python bridge available.
- `--engine python` selects Python execution. `--engine rust` selects the Rust
  scheduler, which can still use Python workers and provider adapters. Inspect
  `task_engine` and provider provenance in results. For example, GitHub token
  auth supports native execution while GitHub App credentials use Python.
  Preserve the original failure after execution begins to avoid replaying mutations.

## Where to edit

Paths in this table are under `rust/crates/cli/src/`.

| Change | Start here |
| --- | --- |
| Entry point, flags and help | `main.rs`, `arguments.rs`, `help/` and Python CLI parity |
| Planning, schema, provider profiles | `standalone.rs`, `schema.rs`, `profiles.rs` |
| Catalog, discovery and execution | `extensions.rs`, `extensions/inventory.rs`, `extensions/runtime.rs` |
| Compiling folder components | `extensions/build.rs` |
| Python handoff and catalog queries | `python.rs`, `catalog.rs` |
| Artifacts, reports, queries and retries | `artifacts.rs`, `extensions/`, `results.rs`, `render.rs`, `rerun.rs` |

Check help, exit codes, schema behavior and output through the user-facing CLI.
Use the corresponding tests under `rust/tests/`, especially `test_argument_parity.py`,
`test_schema_parity.py`, `test_cli_native_queries.py` and `test_runtime_startup.py`.

## Independently compiled Rust components

Use these paths under the checkout's `src/anvil/` or a trusted source root
selected with `ANVIL_DEV_ROOT`.

| Component | Path |
| --- | --- |
| Provider-specific regional task | `providers/<provider>/tasks/<name>.rs` |
| Universal regional task | `providers/tasks/<name>.rs` |
| Stateless provider adapter | `providers/<provider>/provider.rs` |
| Processor | `processors/<name>.rs` |

For a regional task such as `providers/aws/tasks/show_region.rs`, use the
contract supplied by the CLI.

```rust
use anvil_task_contract::{Invocation, TaskResult};
use serde_json::json;

pub fn run(call: &Invocation) -> TaskResult {
    TaskResult::success(call, json!({"region": call.region}))
}
```

Use `- name: show_region` in the target's task list. No per-task registry edit
or CLI rebuild is needed for a new source file on a compatible CLI. For work
owned by an account or configured target, choose an implementation supporting
that scope before writing code. A regional mutation could repeat per region.

Match the filename to the YAML name, avoid collisions
and prefix private helpers with an underscore. The CLI lists filenames and
compiles selected sources during validation or execution. Use `anvil_task_contract::log` for diagnostics. Keep stdout for
protocol messages. Python SDK sessions stay in Python.

Exercise `anvil list --tasks` and `anvil validate --tasks <name>` with the built
CLI. For deployment, run `anvil build-components --output dist/components` and
point `ANVIL_COMPONENT_ROOT` to the exported binaries on the destination, with
`ANVIL_DEV_ROOT` unset. See `rust/tests/test_folder_components.py` for offline
examples. For built-ins and registered executable plugins, see the
[Rust runtime guide](rust-runtime.md).
