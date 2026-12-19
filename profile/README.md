# Albumen

> **Pre-alpha. Experimental format. Always keep your original files.**

Albumen is an open-source, cross-platform desktop photo gallery built on a
lossless photo archive format, `.mva`. Originals are stored in `.mva` packs
using format-aware lossless codecs, and decoding reconstructs the original file
bit-for-bit. Thumbnails are derived data (WebP, 256 px long edge) and can always
be rebuilt from the originals. The index is a rebuildable cache, never the
source of truth: your originals are.

## Status

Pre-alpha and experimental. The `.mva` format is **0.x with no stability
guarantee**. It may change in incompatible ways at any time without notice.
Do not use it as the only copy of anything you care about.

## Repositories

| Repository | Purpose |
| --- | --- |
| [`albumen`](https://github.com/albumen-rs/albumen) | Monorepo: format library, codecs, core, CLI, spec, and (later) the desktop app |
| [`albumen-corpus`](https://github.com/albumen-rs/albumen-corpus) | Permissively licensed test photo corpus used for benchmarks and round-trip tests |
| [`.github`](https://github.com/albumen-rs/.github) | Organization-wide health files: contributing guide, security policy, code of conduct, issue templates |

## License

Code is licensed under either `MIT OR Apache-2.0`, at your option.
Documentation and the format specification are licensed `CC-BY-4.0`.

## Contributing

Read [CONTRIBUTING.md](https://github.com/albumen-rs/.github/blob/main/CONTRIBUTING.md)
before opening a pull request. Found a bug or a file that does not survive a
round trip? See the issue templates on the relevant repository.
