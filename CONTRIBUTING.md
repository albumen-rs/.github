# Contributing to Albumen

Thank you for helping. Albumen is pre-alpha and experimental, so things change
often. This document covers the rules that apply to every repository in the
`albumen-rs` organization. Repository-specific details live in each repository's
own `CONTRIBUTING.md`.

## Before you start

- **Never commit photos that contain personal data.** This includes GPS
  coordinates, faces, addresses, or anything identifying a person. Test images
  must be permissively licensed or your own, with location metadata stripped.
  See [`albumen-corpus`](https://github.com/albumen-rs/albumen-corpus) for the
  rules.
- **Never commit secrets.** Tokens, passwords, and API keys do not belong in
  any repository, in history, or in an issue.
- Open an issue first for anything larger than a small fix, so we can agree on
  the approach before you invest time in it.

## Developer Certificate of Origin and sign-off

Every commit must carry a sign-off line:

```
Signed-off-by: Your Name <you@example.com>
```

Create it automatically with:

```sh
git commit -s
```

Signing off certifies that you have the right to submit the work under the
project's license (`MIT OR Apache-2.0` for code, `CC-BY-4.0` for documentation
and the specification). This is the Developer Certificate of Origin, version
1.1, available at <https://developercertificate.org/>. Read it before signing
for the first time.

Pull requests must contain only signed-off commits. If you forget, fix it with
`git commit --amend -s` or `git rebase --signoff` and force-push your branch.

Commit messages follow the [Conventional Commits](https://www.conventionalcommits.org/)
format: `type(scope): summary`, for example `feat(format): add footer index`
or `fix(codecs): reject empty zstd frames`.

## Running tests locally

You need a stable Rust toolchain (<https://rustup.rs>).

```sh
cargo build
cargo test --workspace
cargo fmt --check
cargo clippy --workspace --all-targets -- -D warnings
```

Continuous integration runs exactly these commands on Linux, Windows, and
macOS, plus `cargo deny check` and `cargo audit`. All of them must pass.

Optional tooling, used by CI and by format work:

```sh
cargo install cargo-deny cargo-audit
cargo deny check
cargo audit
```

## Dependencies

- Verify that a crate exists, check its version, and read its license before
  adding it.
- Core crates (`albumen-format`, `albumen-codecs`, `albumen-core`,
  `albumen-cli`) must contain no GPL, AGPL, or LGPL code, directly or
  transitively. The allow-list in `deny.toml` is authoritative.
- Prefer permissively licensed, well-maintained crates, and keep the
  dependency count small. Every dependency is also a parsing attack surface.

## Proposing a change to the `.mva` format

The format is specified in `spec/SPEC.md` in the `albumen` repository, with a
skeleton for each section. Format changes follow a stricter process than code
changes, because a format mistake can lose photographs.

1. **Open a discussion issue** describing the problem, the proposed change,
   and the alternatives you considered. Do not start with a pull request.
2. **Write an ADR.** If the maintainers agree that the change is worth
   pursuing, add a record under `docs/adr/` in the `albumen` repository
   covering the context, the decision, the alternatives, and the consequences.
3. **Update the specification** in `spec/SPEC.md`, including the versioning and
   compatibility section: say which versions can read the new files and which
   cannot.
4. **Add test vectors.** Every change to the on-disk layout needs a vector
   under `spec/test-vectors/` and an entry in the conformance suite, so that
   every future implementation can be checked against it.
5. **Update the implementation and tests** in the same pull request, with
   round-trip tests proving that original bytes are reproduced exactly.
6. **Mark the status.** Until the format reaches 1.0, changes may break older
   0.x files. The pull request must say so plainly, and the compatibility
   policy in the spec must be updated to match.

A format change is accepted only when the specification, the test vectors, the
implementation, and the compatibility policy all agree.

## Reporting bugs

Use the issue templates. For anything that could lose data or crash on a
crafted file, read [SECURITY.md](SECURITY.md) first and report it privately.

## Code of conduct

Participation in this project is governed by the
[Contributor Covenant](CODE_OF_CONDUCT.md), version 2.1.
