<h1 align="center"><img src="docs/title.png" alt="wt-formats" width="419"></h1>

wt-formats is a Rust library for game-asset tool developers that reads the Dagor Engine resource formats of [War Thunder](https://warthunder.com).

- **GRP packs** (`*.grp`): the game's resources, found by name and class.
- **DynModels and skeletons** inside them: the models of vehicles (LODs, rigid parts, skinned tracks, vertex
  buffers with their packed index buffers) and the node trees that place their parts.
- **DXP packs** (`*.dxp.bin`) and **DDSx textures** inside them: stored, zstd or Oodle packed, in DDS mip order;
  with the `png` feature also the top mip as 8-bit RGBA or PNG.

It reads bytes you give it. It does not touch the game, ship any game data, or write anything. It does not panic
on malformed input, and what it allocates is bounded as described under [Limits](#limits).

A model and its skeleton:

```rust,no_run
use wt_formats::{dynmodel::DynModel, geom_node_tree::GeomNodeTree, grp::{class_id, GrpPack}};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let file = std::fs::read("usa_m4a1_76w_sherman.grp")?;
    let pack = GrpPack::parse(&file)?;
    let model = pack.find("m4a1_76w_sherman", class_id::DYN_MODEL).expect("a model");
    let model = DynModel::parse(pack.data(model))?;
    let skeleton = pack.find("m4a1_76w_sherman_skeleton", class_id::GEOM_NODE_TREE).expect("a skeleton");
    let skeleton = GeomNodeTree::parse(pack.data(skeleton))?;
    println!("{} LODs, {} nodes", model.lods.len(), skeleton.nodes.len());
    Ok(())
}
```

A texture, unpacked and as a PNG (the `png` feature):

```rust,no_run
use wt_formats::dxp::DxpPack;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let file = std::fs::read("abandoned.dxp.bin")?;
    let pack = DxpPack::parse(&file)?;
    let index = pack.entries.iter().position(|e| e.name == "af_cc_departments_low_tex_d*").expect("a texture");
    let texture = pack.texture(index)?; // the surfaces, largest mip first as in a DDS file
    println!("{} {}x{}, {} bytes", texture.header.format_name(), texture.width(), texture.height(), texture.data.len());
    std::fs::write("af_cc_departments_low_tex_d.png", texture.to_png()?)?; // the top mip
    Ok(())
}
```

Both examples are compiled by `cargo test --features png`.

The layouts are in [docs/FORMATS.md](docs/FORMATS.md), as facts (offsets, types, constants) with the bytes of the
game files that show each.

This is the reader that [wt-unpack](https://github.com/patodois/wt-unpack) uses. It is not a reader of vromfs
archives or BLK files; wt-unpack has its own.

## What it refuses

The crate reads what the game's files hold and refuses the rest with an error instead of guessing. The counts are
those of War Thunder 2.59.0.80; [docs/FORMATS.md](docs/FORMATS.md#not-seen-in-the-data) has the details.

- **GRP packs**: every resource is found and handed out as bytes, but only two of the 17 classes are parsed, DynModel
  and GeomNodeTree. Collision, placed objects, land classes and the rest are for the caller.
- **DynModels**: a model that carries its own materials (7); a resource of the class whose lods dump is too short for
  a position scale, which is not a vehicle model (157); vertex data packed with zlib or LZMA, and a vertex channel
  type that is not one of the eleven in FORMATS.md (none); skinned meshes with more than one variant, with a gap
  after the variant, or in the old skin format (none).
- **Materials** are not in a model. Elements name them by number, and the numbers refer to the vehicle's
  `dynModelDesc.bin`, which this crate does not read. Of a skinned vertex, the first four bone influences are decoded.
- **DXP packs and DDSx textures**: an entry that is only a label, a name without a texture
  (28,595; `DdsxHeader::is_empty` tells); a texture stored as the difference to a paired base texture (375); array
  textures, textures packed with zlib or 7-zip, compression values 5 to 7, and a texture that is both a cubemap
  and a volume (none).
- **RGBA and PNG**: only the top mip (the first face or slice) is converted, from DXT1, DXT3, DXT5, ATI1, ATI2, BC7
  and the uncompressed formats A8R8G8B8, A8B8G8R8, L8, A8, R16F and A16B16G16R16F, up to 8192 by 8192 pixels.
- **Packed data**: a block that unpacks to more than 256 MiB, and a zstd frame whose window is larger than twice the
  data it may hold, or 8 MiB (see [Limits](#limits)).

What is refused comes back as `Error::Unsupported` (packed data as `Error::Decompress`). A file that is cut or
inconsistent is `Error::OutOfBounds` or `Error::Invalid`.

## Credit and provenance

The formats are Dagor Engine's, and the layouts come from its sources (BSD-3-Clause,
[GaijinEntertainment/DagorEngine](https://github.com/GaijinEntertainment/DagorEngine)): `grpData.h`, `texPackMgr2.cpp`,
`ddsxTex.h`, `ddsxTexMipOrder.h`, `dynSceneRes.cpp`, `shSkinnedMesh.cpp`, `geomTree.cpp` and `matVdataLoad.cpp`.

The lineage of this code is: those sources, then this project's own readers in its pull requests #28 and #29 to
[wt_blk](https://github.com/Warthunder-Open-Source-Foundation/wt_blk) (not merged there; the fork is
`patodois/wt_blk`), then this crate, which was written after them and checked against the game's files. No line of
wt_blk's upstream author is used: upstream's `dxp_and_grp` holds 204 lines (a reader of the names in a DXP or GRP
file, an error type and a dispatcher), and the readers of this crate share at most 1.3% of their 8-token sequences
with them (3.0% of 6-token ones), which is imports and `Ok(...)`. The vromfs and BLK readers of wt_blk are not used.

**It is not a clean-room rewrite.** The author of this code had read the readers of the pull requests, and the result
is similar to them. Measured on the code without comments or tests, as the share of 12-token sequences of each file
that also occur in the pull requests' `src/dxp_and_grp/`: `ddsx.rs` 35%, `dynmodel.rs` 33%, `geom_node_tree.rs` 31%,
`unpack.rs` 24%, `grp.rs` 22%, `dxp.rs` 22%, `reader.rs` 21%, `block.rs` 13%, `meshopt.rs` 10%, `error.rs` 1%
(counting 8-token sequences, 20% to 47%). That is this project's own code, so nothing third-party is in those files; they
say so in a header comment. Test scenarios for hostile counts (a count that would size an allocation, a name copied many
times) follow the ones in those pull requests.

wt_blk states its license twice and the two differ: its `Cargo.toml` says MIT, its `LICENSE` file and README say
Apache-2.0 (copyright FlareFlo). Neither applies to code its author wrote, and both can be combined with this crate's
MIT OR Apache-2.0.

If you need a rewrite with no derivation at all, give `docs/FORMATS.md` and no other source to someone who has not
read those readers: the oracle will say whether the result agrees.

meshoptimizer's index codec (MIT, Arseny Kapoulkine) is the format of `src/meshopt.rs`.

## How it was checked

- **Unit tests** on synthetic inputs (`cargo test --features png`): every layout is built by hand, including the
  failure cases (75 tests with the `png` feature, 69 without, and the examples of this page and of the crate
  documentation as doc tests).
- **Hostile input tests** (`src/hostile.rs`): well-formed files with bytes changed, cut and replaced by extreme
  values, 20,000 per format by default (`WT_FORMATS_FUZZ_ITERATIONS` for more; 1,000,000 each were run, and with
  `WT_GAME_DIR` set also mutations of real tank models and skeletons). Parsing must not panic, and no single
  allocation may exceed `16 * input + 4 MiB` for the synthetic files (`64 * input + 64 MiB` for the mutations of real
  resources). Packed data that unpacks to far more than its file can use has tests of its own, with a bound for each
  case (8 MiB for a 256-byte skeleton whose block holds 64 MiB, the window a zstd frame is always allowed).
- **The oracle** (`oracle/`, not part of the crate): parses every `.grp` and `.dxp.bin` of an install with this
  crate and with the pull requests' readers in the `patodois/wt_blk` fork, and compares everything, down to the bits of
  every float. This is a regression check against the project's own earlier code (the same decoder crates are
  used underneath), not an independent validation. On War Thunder 2.59.0.80: 3,263 GRP
  files, 107,056 resources, 16,934 models, 18,770 skeletons and 1.87 billion vertices; 4,318 DXP packs and 147,960
  textures with their RGBA, 109 GB unpacked; **no difference**. Plus fuzzing against wt_blk and a check of wt-unpack's
  own vromfs and BLK readers. Details, and the few differences the fuzzing found with their causes, in
  [docs/ORACLE.md](docs/ORACLE.md).

```sh
cd oracle
cargo run --release --bin wt-formats-oracle -- grp "$GAME"        # packs, models, skeletons
cargo run --release --bin wt-formats-oracle -- dxp "$GAME"        # texture packs, textures, RGBA
cargo run --release --bin wt-formats-oracle -- fuzz "$GAME"       # mutated inputs: same verdict as wt_blk
```

## Limits

- A count or size read from a file is checked against the bytes behind it before it sizes anything.
- Packed data is unpacked as it comes. An Oodle stream is decoded once into a buffer of its claimed size when that is
  at most eight times its packed size (or 4 MiB); one that claims more starts there and gets a larger buffer only
  while it keeps producing output. zstd and zlib are read as they come, and a block never unpacks to more than
  `MAX_UNPACKED` (256 MiB; the largest texture in the game is 85 MiB, the largest model's vertex data 31 MiB) whatever
  its header claims. A skeleton's dump is bounded by its own size field (at most 1 MiB), so a packed skeleton can never
  unpack to more.
- A small zstd or Oodle stream can still describe a large, repetitive texture or vertex buffer: for those the bound is
  the cap, and buffers may reach twice it while they grow.
- A zstd frame may declare a window of up to `max(8 MiB, twice the data it may hold)`. The decoder allocates nothing
  for the header, but it keeps a whole window of real output, in a buffer of the next power of two, before the limit on
  the data is seen. With the largest window accepted that buffer is four times the limit plus one byte: 1 GiB from a
  frame of 16.8 KB when the limit is the cap (`src/hostile.rs` holds the same case at 16 MiB). No file of the game
  uses zstd.
- What is read from a model's vertex data is larger than the data, and nothing limits it but the data: every index
  becomes a `u32` (a packed one is a single byte in the file, so four times), a buffer record of 32 bytes becomes 80,
  and any number of buffers may use one declaration, each with its own copy (up to 1,512 bytes for a record, 48 times
  on a 64-bit target). A vertex block at the cap can therefore take 1 GiB of indices, or more in declarations. The
  largest packed vertex block of the game unpacks to 31 MiB.
- These are bounds on single blocks and buffers, not on the memory of a process.
- A skinned mesh's palettes are copied per material, and the copies together may not take more bytes than the dump they
  come from. No model of War Thunder 2.59.0.80 has a palette slot at all (30,690 skinned materials, 0 slots).
- `Texture::to_rgba` and `to_png` refuse more than `MAX_RGBA_PIXELS` (8192 by 8192, the largest texture of the game) and
  take 4 bytes a pixel.

Dependencies are pure Rust: the Oodle-family decoder is
[`lztans`](https://github.com/patodois/lztans) (clean-room, MIT OR Apache-2.0), the block decoders [`bcn-decode`](https://github.com/patodois/bcn-decode) (written from the public specifications)
and zstd is [`ruzstd`](https://crates.io/crates/ruzstd) (only the first frame is read, and a frame whose window is larger
than `max(8 MiB, twice the data it may hold)` is refused before it is decoded). Both say they do not panic on
malformed input (and the tests here check it), so nothing depends on `panic = "unwind"`.

## Features

- `png` (off by default): `Texture::to_rgba` and `Texture::to_png`, with BC1 to BC5 and BC7 block decoders from
  `bcn-decode` and the `png` encoder.

## License

MIT OR Apache-2.0, at your option; see `LICENSE-MIT` and `LICENSE-APACHE`.
