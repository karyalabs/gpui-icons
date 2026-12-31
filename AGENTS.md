# Agent guide

gpui-icons is every Lucide icon as a Rust crate for GPUI. Nearly all of it is
generated from one pinned Lucide commit. [gpuicn](https://github.com/karyalabs/gpuicn)
is its main user.

## Commands

```sh
cargo test --locked                                    # every icon against the manifest
cargo fmt --all -- --check
cargo clippy --all-targets --locked -- -D warnings
python3 scripts/generate.py                            # needs git, rustfmt and network
git diff --exit-code                                   # after it: nothing, unless a pin moved
```

Rust comes from `rust-toolchain.toml` through rustup. The minimum version is
`rust-version` in `Cargo.toml`.

## Map

| Path | What it is |
| --- | --- |
| `scripts/generate.py` | the pins (`RELEASE`, `COMMIT`, `ICON_COUNT`, `LEGACY`) and the generator |
| `src/generated.rs`, `assets/lucide/`, `RELEASE-MANIFEST.json`, `LICENSE` | its output. Never edit them |
| `src/lib.rs` | the API and the tests, by hand |

## Invariants

- **The SVG bytes are upstream's**, checked by hash. A wrong icon is fixed in
  Lucide, not here.
- **A name that worked keeps working.** Lucide renames icons; the old name
  becomes an alias, and a constant through `LEGACY`.
- **GPUI is pinned exactly**, to the version GPUI Kit uses. Two GPUIs in one
  build are different types.
- `Cargo.toml` and `RELEASE-MANIFEST.json` name the same version. CI checks it;
  the generator copies it from `Cargo.toml`.
- No build script, no network at run time, no dependency but `gpui`.

## Things that look wrong and are not

- **No icon has its `<svg …>` tag in `generated.rs`.** The tag is the same in
  all of them and was a quarter of the bytes, so it is embedded once and joined
  when an icon is first used. The generator stops if an icon has another tag.
- **`svg_bytes` leaks memory on purpose**: once per icon used, for a `'static`
  slice.
- **The tests repeat the icon count and the GPUI version.** That is so that a
  bump is noticed. Update them with it.
- **CI on a pull request runs no tests.** Add the `tests` label and push, or run
  them here. `main` always runs them before a release, and type-checks with the
  minimum Rust.

## Moving to a new Lucide

1. In `scripts/generate.py` set `RELEASE`, `COMMIT` (the release tag's commit) and
   `ICON_COUNT` (the number of `icons/*.svg` files at that commit). Run it.

   ```sh
   git clone --depth 1 -b 1.89.0 https://github.com/lucide-icons/lucide /tmp/lucide
   git -C /tmp/lucide rev-parse HEAD      # COMMIT
   ls /tmp/lucide/icons/*.svg | wc -l     # ICON_COUNT
   ```

2. It stops when
   - the count is wrong (`Incomplete pinned Lucide set`);
   - a `LEGACY` name is an icon again: take it off the list;
   - a `LEGACY` name is no longer an alias, with a bare `KeyError`: that name is
     gone, see step 3;
   - names collide, or an icon has another `<svg>` tag: read the message.

   `assets/` may be half written then. Fix the cause and run it again.
3. **It does not stop when an icon was renamed or removed.** The variant just
   leaves `LucideIcon`, which breaks users. List them:

   ```sh
   git diff --name-status -- assets/lucide | grep '^D.*svg$'
   ```

   Look each one up in `ALIASES` in `src/generated.rs`. With an alias, it was
   renamed: add it to `LEGACY` and generate again. Without one it is gone: that
   needs a new minor version and a line in the release notes.
4. Update the Lucide version, the counts and the commit link in `README.md`, the heading
   of `src/lib.rs` and the counts in its tests (they also hold the hash of
   `LICENSE`), then run all the commands above.

## Releasing

**Merging a version bump to `main` publishes to crates.io**, for good, so merging
one needs the maintainer's yes. Set `version` in `Cargo.toml`, run the generator
(it writes the manifest) and `cargo check` (it writes the lock file), and update
the install lines in `README.md`. A change of
GPUI version is a new minor version. The workflow then opens gpuicn's pull
request. Release this crate before the gpuicn that needs it. If a job fails,
re-run it: each step skips what is done.
