# Efficient Anvil reports

Use this guide to create or tune reports from saved results. Start with the
[processor contract](processors.md) for discovery, context and output ownership.
Check the target checkout and installed CLI before using internal helpers.

## Decide what must stay in memory

Identify the producing task, its actual saved schema and the fields the viewer
or downstream tool consumes. Inspect a sanitized success, an empty result and a
failure. Use the selected target results already supplied by Anvil. Avoid reading
the same data again from target files or JSONL. Keep report generation offline.

| Output | Keep in memory | Emit as you go |
| --- | --- | --- |
| Counts by account and region | Counts keyed by stable IDs and region | Sorted group summaries |
| Flat JSON or CSV | One projected row and any required accumulators | Rows through a serializer or CSV writer |
| Sortable offline HTML | The smallest row model needed by the viewer | Template prefix, safely encoded data, suffix |
| SARIF | Rule index, stable identifiers and required result fields | Findings in schema order where the writer permits |

For example, a count of IAM roles by account needs one counter per account.
For a searchable role inventory, project the role identifier, display fields
and account key once. If the viewer also needs totals, update them during
projection. Avoid sorting full task payloads or cloning them into every row.
Preserve documented ordering and distinguish an empty successful inventory
from unavailable data. Keep task errors visible without exposing raw responses.

## Choose the output path

- **Rust folder processor**. Return JSON or text through the processor contract.
  Keep the reply compact. Anvil materializes the request and reply, even when
  its final file write is buffered. Writing to the same path yourself can cause
  a collision. For very large artifacts consider a built-in writer if changing
  Anvil is in scope.
- **Built-in Rust**. Trace registration in `rust/crates/cli/src/extensions.rs`
  and dispatch in `extensions/runtime.rs` relative to that file. Follow
  `extensions/audit/mod.rs` for inventory reports and `extensions/sarif.rs`
  for SARIF. Reuse the supplied writer. For files you open, buffer reads and
  writes, use `serde_json::from_reader` and `to_writer` or `to_writer_pretty`,
  and propagate flush errors. Borrow fields when possible. Move owned values
  once their previous owner is finished. Use `SerializeSeq` for generated
  rows with unknown length. See `extensions/audit/waf.rs` for sharing a row
  projection with CSV. Its CSV bytes still occupy memory.
- **Python**. Follow `src/anvil/processors/_report_common.py` for the inventory
  schema, viewer and output conventions. Its existing renderer builds a full
  page. For large new outputs, use buffered UTF-8 file handles and `json.dump`
  for an existing model. For generated rows, write array delimiters once and
  separate serialized rows with commas. Use `csv.writer` with `newline=""`
  for CSV. Return a small artifact summary. Preserve existing public helpers
  when adding a writer path.

Buffering reduces I/O calls. Deserializing into a complete object still retains
that object. Account for the engine's input model, group indexes, sorted rows,
sidecars and output buffers before claiming bounded memory. Preserve the
report's naming and collision rules. On write failure, report the error and
clean up only incomplete files created by this invocation.

## Keep the viewer safe and portable

Reuse the existing viewer across engines where their schemas match. For native
HTML use `extensions/html.rs` and its `document` helper with a single
`__DATA__` marker and `__TITLE__` for HTML text. For Python follow
`json_for_script` in `_report_common.py`. A streaming encoder must apply
equivalent escaping to every fragment. Escape titles separately. Plain JSON
encoding alone allows an embedded closing script tag to terminate the block.
Use text nodes for untrusted values in the browser. Keep ordinary JSON and
CSV sidecars in their own formats. Verify templates ship in the package and
rebuild binaries that embed them.

## Prove correctness and measure cost

1. Follow [both invocation modes](processors.md#verify-both-invocation-modes).
   Check multiple targets, repeated resource names across regions, empty data,
   partial failures, malformed input and an existing destination. Include quotes,
   commas, newlines, Unicode, `</script>`, U+2028 and U+2029 in fixture values.
   Parse embedded JSON and sidecars, verify values round-trip and check that the
   offline viewer opens without executing injected markup.
2. Compare the same fixture across engines when both implementations exist.
   Check counts, identifiers, ordering, errors, metadata and output paths.
   Normalize only known volatile fields such as generation time. Confirm native
   dispatch when testing Rust. In a source checkout start with
   `tests/processors/` and `rust/tests/test_native_audit_reports.py` where present.
3. Benchmark the saved-run command from the processor guide with a fresh output
   path per trial. Use identical inputs, machine, build profile and progress
   settings. Include a small fixture and a large multi-account, multi-region
   fixture. Record target count, rows and input bytes. Build Rust in release
   mode before timing. Keep compilation and cold setup separate.
4. Alternate baseline and candidate for at least five measured runs each when
   practical. Report median wall time, process-tree CPU time, peak resident
   memory and artifact size. For sampled memory sum simultaneous worker and
   parent readings before taking the peak. State the sampling interval. Check
   artifact equivalence before attributing gains to the change. Label estimates,
   unmeasured costs and any regressions. Avoid extrapolating to live AWS runs.
