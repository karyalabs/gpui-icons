# gpui-icons

The complete Lucide icon set for GPUI: **2,228 canonical icons and 325 aliases**
from Lucide 1.98.0. Every icon uses the original upstream SVG, embedded in your
application. Native and WASM use the same assets without fetching anything at runtime.

This is a standalone icon library. You can use it with any GPUI application;
[gpuicn](https://github.com/karyalabs/gpuicn) is one consumer. It is not affiliated with Lucide.

[Browse the Lucide catalog](https://karyalabs.dev/gpuicn/icons/) to find an
icon and copy its Rust name.

<a href="https://karyalabs.dev/gpuicn/icons/">
  <img src="https://raw.githubusercontent.com/karyalabs/gpui-icons/main/assets/lucide/house.svg" width="32" height="32" alt="house">
  <img src="https://raw.githubusercontent.com/karyalabs/gpui-icons/main/assets/lucide/search.svg" width="32" height="32" alt="search">
  <img src="https://raw.githubusercontent.com/karyalabs/gpui-icons/main/assets/lucide/star.svg" width="32" height="32" alt="star">
  <img src="https://raw.githubusercontent.com/karyalabs/gpui-icons/main/assets/lucide/user.svg" width="32" height="32" alt="user">
  <img src="https://raw.githubusercontent.com/karyalabs/gpui-icons/main/assets/lucide/heart.svg" width="32" height="32" alt="heart">
  <img src="https://raw.githubusercontent.com/karyalabs/gpui-icons/main/assets/lucide/camera.svg" width="32" height="32" alt="camera">
  <br>
  <img src="https://raw.githubusercontent.com/karyalabs/gpui-icons/main/assets/lucide/package.svg" width="32" height="32" alt="package">
  <img src="https://raw.githubusercontent.com/karyalabs/gpui-icons/main/assets/lucide/git-branch.svg" width="32" height="32" alt="git-branch">
  <img src="https://raw.githubusercontent.com/karyalabs/gpui-icons/main/assets/lucide/settings.svg" width="32" height="32" alt="settings">
  <img src="https://raw.githubusercontent.com/karyalabs/gpui-icons/main/assets/lucide/terminal.svg" width="32" height="32" alt="terminal">
  <img src="https://raw.githubusercontent.com/karyalabs/gpui-icons/main/assets/lucide/bell.svg" width="32" height="32" alt="bell">
  <img src="https://raw.githubusercontent.com/karyalabs/gpui-icons/main/assets/lucide/layers.svg" width="32" height="32" alt="layers">
</a>

## Install

```sh
cargo add gpui-icons
```

Or add it to `Cargo.toml` yourself:

```toml
[dependencies]
gpui-icons = "0.11.0"
# The GPUI runtime gpui-icons is built against; GPUI Kit 1.0.0 to 1.2.0 use the same one.
gpui = "=0.3.0"
```

It needs Rust 1.100 or newer and the GPUI runtime described in
[Reproducible source](#reproducible-source).

## Use

Register the asset source before rendering icons:

```rust
use gpui::{Styled, px, rgb};
use gpui_icons::{LucideAssetSource, LucideIcon, lucide};

// On your Application builder:
// application.with_assets(LucideAssetSource).run(...);

let search = lucide(LucideIcon::Search).size(px(16.)).text_color(rgb(0x171717));
let folder = LucideIcon::Folder.element().size(px(24.)).text_color(rgb(0x171717));
let icon = LucideIcon::from_name("alarm-clock").unwrap();
let parsed: LucideIcon = "trash-2".parse()?; // aliases work too
assert_eq!(LucideIcon::AlarmClock.to_string(), "alarm-clock");
```

Set `.text_color(...)` explicitly from your theme: GPUI does not paint an
SVG without it. Size icons at 16, 20, 24, or 32 pixels as appropriate. Give icon-only
buttons an accessible label on the button; a decorative SVG is not a control.

`LucideIcon::ALL` contains the full canonical set in name order. `from_name`
accepts canonical kebab-case names and upstream aliases, including deprecated
names such as `align-center`. Unknown names return `None`; `FromStr` and
`TryFrom<&str>` return an `UnknownIcon` error instead, and `Display` writes the
canonical name, so icon names round-trip through config files and settings.

## Combine with your app's assets

`LucideAssetSource` owns `icons/lucide/`. It returns `Ok(None)` for unrelated
paths and an explicit error for an unknown Lucide icon. Delegate only when it
returns `None`:

```rust
use std::borrow::Cow;
use gpui::{AssetSource, Result, SharedString};
use gpui_icons::LucideAssetSource;

struct AppAssets<S> {
    application: S,
}

impl<S: AssetSource> AssetSource for AppAssets<S> {
    fn load(&self, path: &str) -> Result<Option<Cow<'static, [u8]>>> {
        match LucideAssetSource.load(path)? {
            Some(asset) => Ok(Some(asset)),
            None => self.application.load(path),
        }
    }

    fn list(&self, path: &str) -> Result<Vec<SharedString>> {
        match path {
            "icons/lucide" | "icons/lucide/" => LucideAssetSource.list(path),
            _ => self.application.list(path),
        }
    }
}
```

## Reproducible source

GPUI is pinned to the official `gpui = 0.3.0` from
[zed-industries/gpui](https://github.com/zed-industries/gpui), matching GPUI Kit
1.0.0 to 1.2.0. Applications can use any of those `gpui-kit` releases or
`gpui = "=0.3.0"`. Do not mix
these types with `gpui-pre` or a separate Zed Git dependency.

GPUI Kit has its own Lucide catalog, which is enough for named icons. This crate
adds alias lookup, search metadata, upstream hashes and an embedded asset source
for native and WASM. Names that Lucide renamed keep working as constants for the
new icon: `LucideIcon::Trash2` is `Trash`, and `LucideIcon::TriangleAlert` is
`TriangleExclamationPoint`.

The [release manifest](RELEASE-MANIFEST.json) records canonical names, aliases,
tags, categories, contributors, and hashes for every upstream SVG and metadata
file. Assets come from [Lucide 1.98.0](https://github.com/lucide-icons/lucide/tree/6f86565e1bb5cd31eac606e87aa40369bf71b652).

To regenerate, run `python3 scripts/generate.py`. The script fetches the
pinned upstream commit with git, checks its hash, and reads it with
`git archive`. You can also pass a local tar archive of that commit as its
first argument. Python, git and rustfmt are the only generation tools; consumers do not run a build script.

Run `cargo test --lib` to check every icon's lookup, asset path, bytes, metadata
hash, aliases, and license against the pinned release. Run `cargo fmt --check`
and `cargo clippy --lib --tests -- -D warnings` before a release.

## Releases

Merging a version bump to `main` is the release. Bump `version` in
`Cargo.toml` and `RELEASE-MANIFEST.json` together. When CI passes on `main`,
the **Release** workflow tags the commit `v<version>`, publishes the crate to
crates.io with Trusted Publishing (environment `release`) and publishes the
GitHub release. A merge that doesn't change the version releases nothing.
Release gpui-icons before a gpuicn release that needs the new version.

## License

The Rust code is MIT-licensed in [LICENSES/gpui-icons-MIT](LICENSES/gpui-icons-MIT).
The exact upstream [LICENSE](LICENSE) covers Lucide's ISC and Feather-derived
MIT terms. Package metadata declares `MIT AND ISC`.
