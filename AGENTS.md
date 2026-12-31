# Agent guide

The Lucide icon set for GPUI, published as the `gpui-icons` crate. gpuicn,
Matty and Bonsai use it. `README.md` has the API.

## Commands

The toolchain is pinned in `rust-toolchain.toml`.

| To | Run |
| --- | --- |
| format check | `cargo fmt --all -- --check` |
| lint | `cargo clippy --all-targets --locked -- -D warnings` |
| test (every icon against the pinned upstream) | `cargo test --locked` |
| regenerate from the pinned Lucide commit (needs network) | `python3 scripts/generate.py` |

## Rules

- `src/generated.rs`, `assets/lucide/`, `LICENSE` and
  `RELEASE-MANIFEST.json` are written by `scripts/generate.py`. Change the
  script, not its output.
- A version bump on `main` is a release. Bump `version` in `Cargo.toml`,
  then rerun the script, which copies it into the manifest (or change only
  the manifest's `crate.version`). CI fails when the two differ.
- A pull request runs format and lint only. Add the `tests` label, then
  push, to run the tests and the MSRV check there too.
