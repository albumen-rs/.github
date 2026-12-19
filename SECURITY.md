# Security policy

## Supported versions

Albumen is pre-alpha. Only the tip of the `main` branch of each repository
receives security fixes. There are no supported releases, because the `.mva`
format is 0.x and carries no stability guarantee.

## Reporting a vulnerability

**Please do not open a public issue for a security problem.**

Report vulnerabilities privately using
[GitHub Security Advisories](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/reporting-a-vulnerability)
("Report a vulnerability" under the **Security** tab of the affected
repository). This keeps the details private until a fix is available.

Please include:

- the affected repository and commit (or release),
- the steps or input needed to reproduce the problem,
- the platform (operating system and architecture),
- the BLAKE3 hash of any `.mva` or photo file involved.

**Do not attach photos.** Photos can contain GPS coordinates, faces, and other
personal data. Provide the hash and the file's origin so maintainers can ask
for a safe substitute if one is needed.

## What counts as a security or data-loss issue

Albumen stores the only copy of some people's photographs, so correctness is a
security property. We treat all of the following as in scope:

- **Decoder crashes.** Any panic, abort, out-of-memory, hang, or undefined
  behavior reachable from decoding a `.mva` file or a malformed block,
  regardless of who produced the file. A pack that is truncated, bit-flipped,
  or crafted by an attacker must produce an error, never a crash.
- **Round-trip mismatches.** Any case where decoding does not reproduce the
  original file bit-for-bit. This is silent data loss and is treated as
  critical, even when no crash occurs.
- **Verification gaps.** Ways to make `verify` or `report` claim a pack is
  healthy when it is not, or to make a corrupted pack look intact.
- **Recovery failures.** Cases where the recovery procedure cannot salvage
  intact blocks from a damaged pack that still contains them.
- **Unsafe handling of untrusted input.** Path traversal during `unpack`,
  writing outside the destination directory, or resource exhaustion that is
  specific to a crafted input and not to legitimate use.
- **Secrets or personal data in the repositories.** If you find a photo,
  token, or personal record committed by mistake, report it privately so it
  can be removed rather than publicized.

General performance improvements, compression-ratio complaints, and requests
for new codecs are regular issues, not vulnerabilities.

## Scope

The policy covers all repositories in the `albumen-rs` organization. Third-party
codec dependencies should also be reported to their upstream maintainers.
