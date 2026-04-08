# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

NVIDIA Dynamo is a datacenter-scale LLM inference orchestration framework. It is the layer above inference engines (vLLM, SGLang, TensorRT-LLM), coordinating multi-node inference with disaggregated serving, KV-aware routing, and autoscaling. Core is Rust; components are Python; K8s operator is Go.

### Environment layout

- **Rust workspace**: root `Cargo.toml` — `cargo build`, `cargo test`, `cargo clippy`, `cargo fmt`
- **Python bindings**: `lib/bindings/python/` — built with `maturin develop --uv` into the venv
- **Python package**: root `pyproject.toml` (`ai-dynamo`) — installed editable with `uv pip install --no-deps -e .`
- **Virtual env**: `.venv/` at workspace root — activate with `source .venv/bin/activate`
- **Infrastructure**: `deploy/docker-compose.yml` starts NATS + etcd (needed for distributed mode)

### Running services

- **Frontend**: `python3 -m dynamo.frontend --http-port 8000 --discovery-backend file`
- **Mocker backend** (no GPU needed): `python3 -m dynamo.mocker --model-path Qwen/Qwen3-0.6B --discovery-backend file --request-plane tcp --event-plane zmq`
- Pass `--discovery-backend file` to avoid requiring etcd. Pass `--request-plane tcp --event-plane zmq` to avoid requiring NATS.
- For full distributed mode with KV-aware routing, start infrastructure first: `cd deploy && docker compose up -d`

### Gotchas

- The `c++` compiler on this VM is clang 18 via alternatives. It picks GCC 14 headers, so `libstdc++-14-dev` must be installed (the update script handles this). Without it, ZeroMQ (zeromq-src) fails to compile with `<new>` not found.
- `protoc` from apt is too old (v3.x). The update script installs protoc v30.2 from GitHub releases to match CI.
- After changing Rust code in `lib/bindings/python/`, you must rebuild bindings: `cd lib/bindings/python && maturin develop --uv`
- `uv` is installed via pip and lives at `~/.local/bin/uv` — PATH must include `$HOME/.local/bin`.
- Pre-commit hooks require `git config --unset-all core.hooksPath` if it was previously set.

### Lint/test commands

- **Rust format**: `cargo fmt -- --check`
- **Rust lint**: `cargo clippy --no-deps --all-targets -- -D warnings`
- **Rust tests**: `cargo test --locked --all-targets` (root workspace)
- **Python pre-commit**: `pre-commit run --all-files` (runs isort, black, flake8, ruff, codespell, etc.)
- **Sanity check**: `python3 deploy/sanity_check.py`
- CI also runs tests in subdirectories: `lib/bindings/python`, `lib/runtime/examples`, `lib/bindings/kvbm`
