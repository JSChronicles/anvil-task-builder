# Anvil report processors

Use a processor to transform completed results without running provider tasks
again. Match the installed Anvil version and existing report format. Choose a
unique processor name and use it in YAML and CLI calls.

For new reports and performance work, follow [efficient reports](efficient-reports.md)
to choose a data model, writer and verification strategy.

## Rust folder processor

Check that the CLI's embedded `anvil_task_contract` exports
`ProcessorRunContext`. In a checkout inspect `rust/crates/task-contract/src/lib.rs`
and validate with the intended binary. After a contract upgrade rebuild the CLI
once. Older processors accepting `&serde_json::Value` still work. Preserve that
signature when targeting a CLI that only supports the JSON request.

Save as `processors/target_count.rs` under the [component root](cli-architecture.md#independently-compiled-rust-components).

```rust
use anvil_task_contract::{ProcessorRunContext, ProtocolResult};
use serde_json::{Value, json};

pub fn run(context: &ProcessorRunContext) -> ProtocolResult<Value> {
    Ok(json!({
        "state": context.summary.get("state"),
        "selected_target": context.target_name,
        "target_file": context.target_result_path(),
        "targets_in_report": context.target_results.len(),
    }))
}
```

Read processor settings from `context.metadata` and the optional destination
from `context.output`. Return text or JSON. Anvil writes the returned report
when output is configured and prints it otherwise. Reserve stdout for the
protocol. Keep diagnostics free of credentials and raw result payloads.

## Python processor

Use `src/anvil/processors/<name>.py` or expose an external package through
[`anvil.processors`](runtime-contract.md). Follow the existing Python
`run(*, context, output, metadata)` contract. The context type comes from
`anvil.processor_loader`. Output and processor metadata are separate keyword
arguments. For a file report follow `src/anvil/processors/html_report.py`,
write to the supplied destination or documented default and return a JSON
summary of the artifact. Keep the module import-safe.

## Verify both invocation modes

Use a trusted fixture with two targets. Validate the selected processor first.

```console
anvil list --processors
anvil validate --processors target_count
anvil results --results-dir RUN_DIR --processor target_count --output counts.json
```

Replace `RUN_DIR` with a saved run directory. Check `reports/counts.json` for
two targets and no selected target. Even a one-target saved run has no selection.
Do not add `--rerun` when generating a report.

For target-level processing add this under one target in an offline fixture.

```yaml
post_run:
  - processor: target_count
    output: counts.json
```

Verify the target-specific report contains one result, the original target name
and its actual file. Use `target_result()` and `target_result_path()` in Rust
or the same names as properties in Python. Use `target_metadata` for target
settings. The `target_result_paths` map covers the run, so count the selected
`target_results` instead. Use `summary_path` and `run_dir` for file locations.
Let Anvil maintain processor status. Test failed targets with and without
`run_on_failure: true` when relevant.
