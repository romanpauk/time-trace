# Development

## Setup

Runtime tools needed on `PATH`: `clang` or `clang++`, and `nm`. Install `perf`
for end-to-end tests and manual profile inspection.

```bash
git clone https://github.com/romanpauk/time-trace.git
cd time-trace
uv sync --all-groups
```

Run the command from the checkout with `uv run time-trace`.

## Checks

These commands match CI:

```bash
uv run ruff check .
uv run ruff format --check src tests
uv run mypy src tests
uv run pytest
uv build
```

For a faster local test cycle:

```bash
uv run pytest -m "not perf_samples"
```

Run the marked suites directly when changing the compiler or perf pipeline:

```bash
uv run pytest -m integration
uv run pytest -m perf_samples
```

To apply formatting rather than check it:

```bash
uv run ruff format src tests
```

## Project structure

- [`src/time_trace/command.py`](../src/time_trace/command.py) - Clang command rewriting and output-path detection
- [`src/time_trace/trace_loader.py`](../src/time_trace/trace_loader.py) - Clang JSON loading and event normalization
- [`src/time_trace/reconstruct.py`](../src/time_trace/reconstruct.py) - tree reconstruction and synthetic phase grouping
- [`src/time_trace/sampling.py`](../src/time_trace/sampling.py) - timeline-aware sample planning
- [`src/time_trace/elf_writer.py`](../src/time_trace/elf_writer.py) - synthetic shared object generation for perf symbolization
- [`src/time_trace/perf_data_model.py`](../src/time_trace/perf_data_model.py) - `perf.data` record packing
- [`src/time_trace/perf_writer.py`](../src/time_trace/perf_writer.py) - core artifact writing
- [`src/time_trace/pipeline.py`](../src/time_trace/pipeline.py) - end-to-end orchestration
- [`tests/`](../tests/) - CLI, reconstruction, sampling, perf output, and end-to-end coverage

See the [architecture guide](architecture.md) before changing reconstruction,
sampling, or the generated profile format.

## Testing notes

Integration tests require a working Clang toolchain. Perf sample tests also need
`perf` and use the C++ programs in `tests/cpp_samples/`.

`nm` is required because the tool maps symbol offsets in the generated synthetic
shared object before writing `perf.data`.
