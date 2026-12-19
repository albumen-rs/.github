<!-- Title: use a Conventional Commit, for example "feat(format): add footer index". -->

## Summary

<!-- What does this pull request change, and why? Link the issue or discussion it addresses. -->

## Change type

- [ ] Bug fix
- [ ] New feature
- [ ] Documentation or specification only
- [ ] Build, CI, or tooling
- [ ] Format change (see the checklist below)

## Checklist

- [ ] Every commit is signed off (`git commit -s`).
- [ ] Commit messages follow Conventional Commits.
- [ ] I ran `cargo test --workspace`, `cargo fmt --check`, and `cargo clippy --workspace --all-targets -- -D warnings` locally, and they pass.
- [ ] New or changed code is covered by tests.
- [ ] No secrets, tokens, or personal data are included.
- [ ] No photos are attached or committed. Any test image is permissively licensed or my own, with GPS and personal metadata stripped.
- [ ] Any new dependency exists on crates.io, has a permissive license, and is accepted by `deny.toml`. Its version and license are listed below.

## Dependencies added or changed

<!-- Crate, exact version, license. Write "none" if there are none. -->

none

## Format changes only

Leave this section untouched if the pull request does not change the `.mva` format.

- [ ] An ADR exists under `docs/adr/` and is linked below.
- [ ] `spec/SPEC.md` is updated, including the versioning and compatibility policy.
- [ ] Test vectors under `spec/test-vectors/` are added or updated.
- [ ] The pull request states plainly which existing 0.x files can and cannot be read after this change.
- [ ] Round-trip tests prove that original bytes are reproduced exactly.

ADR link:

## Notes for reviewers

<!-- Anything you want a second opinion on, and anything you are unsure about. -->
