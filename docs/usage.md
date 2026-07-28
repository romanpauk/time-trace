# Usage

## Install

`time-trace` requires Linux on `x86_64` or ARM64 (`aarch64`/`arm64`), Python
3.12 or newer, `clang` or `clang++`, and `nm`. Install `perf` as well to inspect
the generated profile.

Until the first PyPI release, install the command directly from GitHub:

```bash
uv tool install git+https://github.com/romanpauk/time-trace.git
```

## Profile a compile

Pass a normal Clang compile after `--`:

```bash
time-trace -- clang++ -std=c++20 -c sample.cpp -o sample.o
```

The command:

1. adds `-ftime-trace`
2. runs Clang
3. reconstructs a compiler call tree
4. writes a synthetic `perf.data` profile and symbol image

By default, artifacts are written below `time-trace-out/` and the command prints
the generated `perf.data` path. Use `--verbose` to print every artifact path.

## Convert an existing trace

Use `--trace-file` to skip compilation and convert an existing Clang
time-trace JSON file:

```bash
time-trace --trace-file sample.json
```

The synthetic symbol image is compiled with `clang` by default. Select a
different compiler when needed:

```bash
time-trace --trace-file sample.json --compiler clang++
```

Do not pass a compiler command after `--` when using `--trace-file`.

## Filter trace events

Large traces are easier to navigate when the profile contains only the events
you need:

```bash
time-trace --include "tag:template" -- clang++ -c sample.cpp -o sample.o
time-trace --include "name:Instantiate*" --include "label:*register_type*" -- \
  clang++ -c sample.cpp -o sample.o
time-trace --trace-file sample.json --exclude "tag:codegen"
```

`--include` and `--exclude` are repeatable. Patterns use glob syntax and can
target:

- `name:` for raw Clang event names
- `label:` for event labels
- `tag:` for derived groups
- `cat:` for event categories

Useful derived tags include `template`, `parse`, `semantic`, `overload`,
`resolution`, `frontend`, `codegen`, and `backend`. In typical Clang traces,
`name:` and `tag:` are more useful than `cat:`.

Inspect the available values before choosing a filter:

```bash
time-trace --trace-file sample.json --list-event-names
time-trace --trace-file sample.json --list-tags
```

## Options

- `--output <dir>` chooses the artifact directory.
- `--keep-trace` copies the raw Clang JSON into the artifact directory.
- `--emit-intermediate` keeps the LLVM IR used for the synthetic symbol image.
- `--max-nodes <n>` limits the reconstructed call-tree size.
- `--sample-frequency <hz>` sets the synthetic timeline sampling frequency.
- `--include <pattern>` keeps matching raw events.
- `--exclude <pattern>` removes matching raw events after includes are applied.
- `--verbose` prints all generated artifact paths.

Run `time-trace --help` for the complete command reference.

## Generated artifacts

A normal run writes:

- `perf.data`, the reconstructed profile
- `synthetic-image.so`, the symbols referenced by that profile

`--keep-trace` also retains the raw trace JSON. `--emit-intermediate` also
retains `synthetic-image.ll`.

Keep `synthetic-image.so` beside `perf.data` so perf can resolve symbol names.

## Interpret the profile

`time-trace` does not invoke `perf record`. It samples the timeline represented
by Clang trace intervals and writes those reconstructed stacks in perf's data
format.

As a result:

- percentages estimate relative Clang trace duration
- inclusive percentages include nested compiler and template work
- self percentages estimate time attributed directly to a frame
- results are best compared between similar compiles with the same filters and
  sample frequency

These values are compile-time diagnostics, not runtime CPU-cycle measurements.

## Perf recipes

The examples below assume a profile at `time-trace-out/example/perf.data`.

### Find the most expensive templates

Show inclusive and self percentages for each symbol:

```bash
perf report --stdio -i time-trace-out/example/perf.data --sort symbol \
  --fields overhead_children,overhead,symbol
```

This answers which templates or compiler phases account for the most total
compile time.

### Follow a hot template back to its callers

Use caller view to find the path that led to a hot template:

```bash
perf report --stdio --percent-limit 0 --call-graph caller \
  -i time-trace-out/example/perf.data --sort symbol
```

`--percent-limit 0` keeps small descendants visible while browsing the tree.

### See what a wrapper expands into

Use callee view to walk from a wrapper into nested templates:

```bash
perf report --stdio --percent-limit 0 --call-graph callee \
  -i time-trace-out/example/perf.data --sort symbol
```

This is useful for visitors, constrained helpers, and type-list utilities.

### Focus on self time

Put self percentage first to find frames that are expensive on their own:

```bash
perf report --stdio -i time-trace-out/example/perf.data --sort symbol \
  --fields overhead,overhead_children,symbol
```

### Inspect or process the sample stream

Dump reconstructed stacks in timestamp order:

```bash
perf script -i time-trace-out/example/perf.data
```

The text output is convenient for searching symbols, diffing runs, or feeding a
custom analysis script.

### Compare two implementations

Write profiles to separate directories, then inspect the same report for each:

```bash
time-trace --output time-trace-out/before -- clang++ -c before.cpp -o before.o
time-trace --output time-trace-out/after -- clang++ -c after.cpp -o after.o

perf report --stdio -i time-trace-out/before/perf.data --sort symbol \
  --fields overhead_children,overhead,symbol
perf report --stdio -i time-trace-out/after/perf.data --sort symbol \
  --fields overhead_children,overhead,symbol
```

Use the same compiler flags, event filters, and sample frequency for a meaningful
comparison.

## Troubleshooting

- Confirm `clang` or `clang++`, `nm`, and `perf` are available on `PATH`.
- Keep `synthetic-image.so` beside the generated `perf.data`.
- Re-run with `--verbose` to see the resolved trace and artifact paths.
- Re-run with `--emit-intermediate` if synthetic symbol generation needs
  inspection.
- The tool supports 64-bit x86 and ARM hosts. It fails fast on unsupported
  operating systems and 32-bit architectures.
