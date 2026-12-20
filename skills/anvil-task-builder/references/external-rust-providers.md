# External Rust providers

Use this guide to build a provider in a separate repository with the Anvil CLI.
For a provider shipped in the engine, follow [native tasks](rust-runtime.md#native-tasks).
For a task on an existing provider, use the [component layout](cli-architecture.md#independently-compiled-rust-components).

## Create a standalone example

Start with an empty directory, the native `anvil` and `anvil-rust-engine`
executables installed together, and a Rust toolchain with Cargo supporting
edition 2024. Run the commands from that directory. The example uses a local
inventory and requires no provider credentials.

```text
workflow.yaml
providers/
  localdemo/
    provider.rs
    tasks/
      inspect_device.rs
```

The directory name supplies the provider name. The task filename supplies the
YAML task name. Choose unique names and prefix private helpers with `_`.

### Provider

Create `providers/localdemo/provider.rs`. The `devices` mode resolves one
execution target per device. This fixture accepts authentication only for the
local inventory. Replace that branch with real credential checks before using
an external service.

```rust
use anvil_task_contract::ProtocolResult;
use serde_json::{Value, json};

pub fn run(request: &Value) -> ProtocolResult<Value> {
    if request["target"]["provider"]["mode"] != "devices" {
        return Err("localdemo requires devices mode".into());
    }

    match request["operation"].as_str() {
        Some("auth") => Ok(json!({"status": "success"})),
        Some("resolve") => Ok(json!({
            "targets": [
                {"id": "device-a", "name": "Lab A", "type": "device"},
                {"id": "device-b", "name": "Lab B", "type": "device"}
            ]
        })),
        _ => Err("unknown localdemo operation".into()),
    }
}
```

Anvil launches a separate process for each operation and supplies the configured
target under `request["target"]`. The generated wrapper reads and writes JSON.
Reserve stdout for that protocol and send diagnostics to stderr.

- **auth** checks the mode and credentials. Return `{"status":"success"}` on
  success. On failure return `{"status":"error","error":"missing token"}` or
  a sanitized error. A failed check stops resolution.
- **resolve** discovers the accessible entities. Return a `targets` array with
  unique nonblank string IDs. Anvil defaults `name` to the ID, `type` to the
  mode, `metadata` to an empty object and `regions` to the configured regions.
  Each entity needs at least one region with unique nonblank names.
- Anvil applies YAML and CLI filters to IDs after resolution. Use stable IDs
  and paginate discovery to completion. Report failed discovery as an error.
- For a real service, each process that calls the API must acquire its own
  credentials and client. Keep secrets in environment variables or a credential
  store. Never pass tokens through entity metadata, logs or task results.

### Task

Create `providers/localdemo/tasks/inspect_device.rs`. Folder tasks run once per
selected entity and region. Use the invocation's resolved ID for API calls.
For mutations, validate selectors, check `call.dry_run` before writing and
record planned or completed actions as described in [dry-run guidance](dry-run-and-actions.md).

```rust
use anvil_task_contract::{Invocation, TaskResult};
use serde_json::json;

pub fn run(call: &Invocation) -> TaskResult {
    TaskResult::success(call, json!({
        "device": call.execution_target_id,
        "region": call.region,
        "dry_run": call.dry_run
    }))
}
```

Anvil generates the Cargo project with `anvil_task_contract`, `serde` and
`serde_json`. This example needs no manifest. For extra registry crates, put
one shared `Cargo.toml` at the component root beside `workflow.yaml`. For example,
a provider that needs a URL parser can add the following dependency.

```toml
[dependencies]
url = "2"
```

The CLI appends these declarations to each generated manifest. Avoid duplicate
package, workspace or dependency definitions. Cargo may download dependencies
on the first build. Use only trusted component roots and dependencies.

### Workflow

Create `workflow.yaml` with one selected device and one region.

```yaml
schema_version: 2
targets:
  - name: lab
    provider:
      name: localdemo
      mode: devices
    regions: [east]
    include: [device-a]
    tasks:
      - name: inspect_device
```

## Verify with the native CLI

In PowerShell, select the directory containing `providers/`. Use a fresh
shell or clear any previous component root to avoid duplicate names.

```powershell
$env:ANVIL_COMPONENT_ROOT = $null
$env:ANVIL_DEV_ROOT = (Get-Location).Path
anvil list --providers
anvil list --tasks
anvil validate --providers localdemo --tasks inspect_device
anvil validate --config-file workflow.yaml --auth
anvil run --config-file workflow.yaml --dry-run
```

Listing discovers filenames. Validation compiles the selected sources and
`--auth` exercises authentication. Inspect the latest
`results/workflow/<run>/targets/lab.json`. Expect one entity, one task and
a result containing `{"device":"device-a","region":"east","dry_run":true}`.

Test these variations independently, restoring the original files afterward.

- Omit `include` and expect both devices. Add `exclude: [device-a]` to that
  unfiltered workflow and expect only device-b.
- Change the mode to `unknown`. Authentication must fail before tasks run.
- Return the same ID twice. The run must reject duplicates before filtering.
- For live integrations, test failed credentials, paginated discovery and
  dry-run write suppression with a local API fixture.

## Deploy compiled components

With the development root still set, export to a new directory.

```powershell
anvil build-components --output dist/components
$env:ANVIL_DEV_ROOT = $null
$env:ANVIL_COMPONENT_ROOT = (Resolve-Path dist/components).Path
anvil run --config-file workflow.yaml --dry-run
```

Build for the destination OS and architecture. Copy the exported tree intact,
preserving executable permissions, and set `ANVIL_COMPONENT_ROOT` to its
destination path. Deploy the workflow separately. The compiled example only
requires the native Anvil distribution and exported binaries. Verify the same
device and result fields. Expect the engine labels to change from `rust` for
compiled development sources to `external` for deployed executables.
