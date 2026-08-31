# Echoes of the Shattered Sky releases

This repository is the public, artifact-only distribution point for signed
**Echoes of the Shattered Sky (EOSS)** installer metadata and tester packages.
It intentionally contains no installer source code, mod source code, private
signing material, development worlds, or build workspace.

## Testing channel

The prerelease named `testing` is the current rolling tester channel. Its four
canonical modpack assets are published together:

- `EOSS-Platform-Reference-<version>.zip`
- the adjacent `.sha256` file
- `eoss-release-lock.json`
- `eoss-release-manifest.json`

The platform-reference package is launcher-neutral: the EOSS installer can
materialize it into a standalone game directory, an existing Prism profile or
an optional managed Prism instance. Prism is supported, but is not required.

The manifest and lock are authenticated with the independent
`eoss-testing-v2` Ed25519 key in [`keys/`](keys/). Official EOSS installers
verify that signature and then verify the exact size and SHA-256 of every
download before using it. The manifest is uploaded last so a tester never sees
metadata that points at an incomplete asset set.

`eoss-testing-v1` is retained only as public rotation history and is no longer
accepted by current testing installers. The stable `eoss-release-v1` key was
not changed by this testing-only rotation.

The testing channel is deliberately mutable. Versioned package files are kept
for traceability; stable releases will use separate versioned, immutable tags.

## Important testing notice

Testing packages are experimental and intended for invited EOSS testers. Public
downloadability is required so a clean installer can work without storing a
GitHub credential, but it does **not** grant additional rights to redistribute
EOSS or any bundled third-party component. The notices and licences inside each
package remain authoritative. See
[`TESTING-DISTRIBUTION-NOTICE.md`](TESTING-DISTRIBUTION-NOTICE.md).

Windows archives whose names contain `UNSIGNED` are internal test builds. They
may trigger Microsoft Defender SmartScreen or be blocked by organisational
application-control policy. They are never represented as signed production
releases.

## Source and security

This repository is not a source mirror. Release construction, licence review,
and private signing keys are maintained separately. Do not open a public report
containing a vulnerability or secret; follow [`SECURITY.md`](SECURITY.md).
