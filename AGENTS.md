# Agent guide

wt-formats reads War Thunder's Dagor Engine resource formats for Rust game-asset tool developers.
It supplies GRP, DXP, DDSx, DynModel and skeleton readers used by wt-unpack.

## Toolchain and CI

- Rust 1.90 minimum (`Cargo.toml` and CI's MSRV job).
- Stable CI covers Linux, macOS and Windows with rustfmt and Clippy.
- There are no default features; `png` enables RGBA/PNG texture conversion.
- Exact normal CI commands:

```sh
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --release --all-features
cargo test --release --no-default-features
```

The MSRV job also runs `cargo test --release --all-features` with Rust 1.90.
Tests compile the library and use synthetic inputs; optional real-install checks use `WT_GAME_DIR`.
The README's Rust examples are doc tests when the `png` feature is on (`src/lib.rs` includes the file).
The README quotes the number of tests under "How it was checked": update it when tests are added or removed.

## Code map

- `src/grp.rs`, `dxp.rs`, `ddsx.rs`: pack indexes and texture decoding.
- `src/dynmodel.rs`, `geom_node_tree.rs`, `meshopt.rs`: models, skeletons and index codec.
- `src/reader.rs`, `block.rs`, `unpack.rs`, `error.rs`: checked I/O and decompression.
- `src/hostile.rs`: malformed counts and mutation tests.
- `docs/FORMATS.md`, `ORACLE.md`, `oracle/`, `oracle-vromfs/`: evidence and optional comparisons.

## Oracle programs

- `oracle/` and `oracle-vromfs/` are Cargo workspaces of their own. None of the CI commands above builds or tests
  them, so a change to the crate's public API can break them unseen: build `oracle/` by hand after such a change
  (`cd oracle && cargo build --release -j 4`). Both download the `patodois/wt_blk` fork and run on a War Thunder
  install.
- `oracle/` compares this crate with the project's earlier readers and builds from a clone of this repository.
- `oracle-vromfs/` does **not** build from a clone alone. It compares wt-unpack's own vromfs and BLK readers, which
  are not in this crate, with wt_blk, and its `Cargo.toml` depends on a checkout of
  [wt-unpack](https://github.com/patodois/wt-unpack) at `../wt-unpack-publish`, a directory of that name next to this
  repository. Leave it alone unless that checkout is there; do not delete it or point it at another path.
- `oracle/survey/*.py` are the scripts behind the counts in `docs/FORMATS.md`; they read a game install directly.

## Project rules

- Preserve the documented provenance: this is not a clean-room rewrite of the earlier project readers.
- Keep the Dagor Engine layout citations and meshoptimizer codec credit.
- Check sizes/counts against input before allocations; malformed data must not panic.
- `MAX_UNPACKED` caps one decoded block at 256 MiB; skeleton dumps are limited to 1 MiB.
- Growing decoded buffers may reach twice the block cap, and the zstd decoder's window buffer four times; do not
  describe that cap as a process-memory bound.
- What is read from a model's vertex data can be many times the data (README, "Limits"). Do not add a limit that could
  refuse a file read today without a survey of a game install that shows it is never reached.
- RGBA/PNG conversion refuses more than 8192 x 8192 pixels and needs four bytes per pixel.
- The external oracle is a regression comparison against earlier project code, not independent format validation.
- The library reads caller-supplied bytes; it ships no game data and writes no files.

## Public files

- Never commit game files, extracted assets, renders, decompiled code or secrets.
- The public-tree gate needs Python 3.9+ and Git; run it from the repository root:
  `python3 tools/check_public_tree.py` (checks Git's index, including staged new files).
- CI checks committed changes with `python3 tools/check_public_tree.py --range BASE..HEAD`.

## Contributing, license and AI

- Open an issue to discuss a problem or send a pull request with the change.
- Before a pull request, run the applicable CI commands above and the public-tree gate.
- License: MIT OR Apache-2.0, at your option; see `LICENSE-MIT` and `LICENSE-APACHE`.

The code was written with AI coding agents (Anthropic's Claude and OpenAI's GPT models) under the maintainer's direction.
AI-assisted contributions are welcome when their use is disclosed and the changes are reviewed.
