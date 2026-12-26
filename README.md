# skia-binaries

Prebuilt Skia files with the `pdf` feature, for apps that use `freya-skia-safe`.

The author of Freya publishes prebuilt Skia files in
[marc2332/rust-skia](https://github.com/marc2332/rust-skia). None of them has the `pdf`
feature. This repository builds the same Skia with `pdf` and keeps the files in its Releases.

## What is in a Release

The tag of a Release is a version of `freya-skia-safe`, for example `0.104.0`.

Each Release has six files, two for each target.

| Target | Features |
|---|---|
| `x86_64-pc-windows-msvc` | `ganesh,gl,pdf,svg,textlayout,vulkan,webp` |
| `x86_64-pc-windows-msvc` | `pdf,svg,textlayout,webp` |
| `aarch64-apple-darwin` | `ganesh,metal,pdf,svg,textlayout,webp` |
| `aarch64-apple-darwin` | `pdf,svg,textlayout,webp` |
| `x86_64-unknown-linux-gnu` | `ganesh,gl,pdf,svg,textlayout,vulkan,wayland,webp,x11` |
| `x86_64-unknown-linux-gnu` | `pdf,svg,textlayout,webp` |

The first set of each target is what a Freya app turns on, and `pdf`. The second set is for
a crate that draws without a window.

## How to use the files

Set `SKIA_BINARIES_URL` for the build. The build script of `freya-skia-bindings` replaces
`{key}` with the Skia version, the target and the features.

In `.cargo/config.toml` of your workspace:

```toml
[env]
SKIA_BINARIES_URL = "https://github.com/sosuisen/skia-binaries/releases/download/0.104.0/skia-binaries-{key}.tar.gz"
```

The version in the address must be the version of `freya-skia-safe` that you build.

When no file fits your target and features, the build script builds Skia from source. That
needs LLVM, Ninja and Python.

## How to build a new version

1. Open the Actions tab and choose the `build` workflow.
2. Run it with the version of `freya-skia-safe`. The version must be a tag of
   marc2332/rust-skia.

The workflow builds the six files and puts them in the Release of that version. It makes the
Release when there is none. It replaces files of the same name.

## Licenses

The files hold Skia, which has a BSD 3-Clause license. Each file has the license text in
`LICENSE_SKIA`. The bindings come from rust-skia, which has an MIT license.
