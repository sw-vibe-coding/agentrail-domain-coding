# agentrail-domain-coding

Reusable coding domain for [AgentRail](https://github.com/sw-vibe-coding/agentrail-rs): skills, executors, and validators for C, Rust, Lisp, and web development projects.

## Usage

Register this domain in your project's `.agentrail/domains.toml`:

```toml
[[domain]]
name = "coding"
path = "/path/to/agentrail-domain-coding"
```

Then when creating steps with matching task types, agents will see the relevant skill docs and past trajectories injected into `agentrail next`.

## Skills

| Task Type | Language | Description |
|-----------|----------|-------------|
| `rust-project-init` | Rust | Create project with edition 2024, quality gates |
| `rust-clippy-fix` | Rust | Fix clippy warnings without bypassing |
| `rust-test-write` | Rust | TDD workflow (red/green/refactor) |
| `c-project-init` | C | Create project with Makefile, -Wall -Werror |
| `c-compile-fix` | C | Fix compiler warnings without suppressing |
| `lisp-define-form` | Lisp | Define special forms and macros |
| `yew-component` | Rust/WASM | Create Yew browser components |
| `wasm-build` | Rust/WASM | Build to WASM for browser deployment |
| `pre-commit` | Any | Run quality gates before committing |

## License

MIT
