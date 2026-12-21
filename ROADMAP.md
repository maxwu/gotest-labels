# Six-month roadmap

**How can a reviewer tell which Go tests a label expression selected and which ones actually ran?**

Consider the [quick start](README.md#quick-start). A developer asks for demo tests outside production.

```sh
TEST_LABELS='group=demo&&!(env=prod)' go test -v -count=1 ./examples/simple/...
```

If a label changes and the expression matches nothing, the current filter deliberately runs zero test functions.
A successful exit alone tells the reviewer very little. The goal is to make that outcome visible to developers,
CI jobs, and coding agents while keeping the existing `go test` workflow intact.

This is a proposed sequence of experiments. The interfaces and timing may change as we learn from each stage.

## Months 1–2 · Establish expected behaviour

Build a small set of Go packages with known labels and expected test names. Cover nested expressions, missing
labels, an empty selection, and duplicate test names across packages. Include an unfiltered run as a baseline.

For each case, compare the expected tests with the top-level tests observed in `go test -count=1 -json` output.
Record both package path and test name. Where duplicate names trigger the [current limitation](README.md#limitations),
show the difference between running packages together and running them separately.

**Deliverable** — A reproducible regression suite that documents current behaviour and flags unexpected changes
across supported Go versions.

## Months 3–4 · Preview a selection before running tests

Prototype an opt-in JSON report with the expression, package paths, selected test names, and any warnings.
Distinguish an empty selection from a discovery error. Flag ambiguous names so callers know when to run packages
separately. Keep the existing API and default output unchanged.

**Deliverable** — A runnable example that compares the preview with Go's test events and lists missing, unexpected,
and skipped tests. A reviewer should be able to explain a zero-test run from the report alone.

## Months 5–6 · Evaluate selective runs in code review

Try the example in Pragma, an experimental workflow for coordinating coding agents. Use Codex to draft regression
cases and propose label expressions for sample changes. Have a separate check compare the proposed selection with
actual test events. Keep the example runnable without either tool.

Run the same changes against the full suite, including changes with deliberately introduced failures. Report elapsed
time over repeated runs, selection mismatches, and failures caught only by the full suite. Include discovery time
and publish the Go version, commands, and fixtures so others can repeat the comparison.

**Deliverable** — A public benchmark and a short guide to when selective runs are useful. Keep the full suite as
the release check, even if the selective runs are faster.

## Contribute a case

Open an issue with a minimal public example, the label expression, the tests you expected, and the tests that ran.
Cases where a green CI job hid a missed test are especially useful.
