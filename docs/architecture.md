# Architecture

The tool reads clang time-trace JSON and produces a `perf.data` file that works
with normal perf commands.

## Pipeline

1. rewrite the incoming clang command to add `-ftime-trace`
2. run the compile
3. load the emitted JSON trace
4. reconstruct a compiler call tree with synthetic phase roots
5. choose chronological sample timestamps across the trace and resolve the active compiler stack at each point
6. build a synthetic symbol image for those frames
7. write `perf.data`

## Trace reconstruction

Clang time-trace events are loaded as intervals with start and duration
information. Reconstruction builds a nested tree from those intervals and keeps
synthetic phase roots such as frontend, template, or codegen when
that makes the result easier to navigate.

Sampling is timeline-aware. The tool chooses sample timestamps across the full
trace duration and resolves the active stack at each timestamp. Each sampled
stack is written in leaf-owned order.

Before reconstruction, the tool can filter raw clang events by glob pattern.
Filtering uses raw event fields (`name`, `label`, `cat`) plus a small set of
derived tags such as `template`, `parse`, `semantic`, and `codegen`.

The reconstructed tree is kept in full unless `--max-nodes` is provided. When a
maximum is configured, reconstruction prunes lower-priority subtrees while
keeping the main hot paths visible.

## Synthetic symbols

The generated `perf.data` points at a synthetic shared object with one symbol per
sampled frame name. Symbol names come from the reconstructed compiler frames,
for example `clang frontend`, `template`, or a concrete template such as `ValueAt<100, ValueList<...>>`.

The synthetic image gives perf normal symbol lookup inputs, so `perf report` and
`perf script` can show names without any custom viewer.

## Interpretation and limits

The output is a compile-time visualization in perf's data format. It is not a
profile captured from a running compiler with `perf record`.

The sampler chooses timestamps across the Clang trace duration and records the
active reconstructed stack at each timestamp. Perf percentages therefore
estimate relative trace duration:

- inclusive percentages include time represented by descendant frames
- self percentages represent samples attributed directly to a frame
- changing filters or `--sample-frequency` can change the reconstructed profile

Use the results to find expensive compile-time paths and compare equivalent
builds. Do not interpret them as CPU cycles, hardware counter values, or runtime
performance measurements.

## Perf data layout

The emitted file uses a narrow subset of perf records:

- one event attribute
- one event id
- one `COMM` record
- one `MMAP2` record
- sample records with:
  - IP
  - TID
  - TIME
  - ID
  - CPU
  - PERIOD
  - CALLCHAIN

That is enough for:

- `perf report --stdio`
- caller-oriented call graphs
- callee-oriented call graphs
- `perf script`

## Platform support

The writer currently supports:

- Linux on `x86_64` or ARM64 (`aarch64`/`arm64`)
- little-endian `perf.data` encoding; big-endian hosts are rejected
- clang / clang++ input
- `nm`, the generated synthetic image, and `perf` for downstream inspection
