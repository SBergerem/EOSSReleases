# EOSS testing distribution notice

The rolling `testing` release is a free-of-charge, prerelease build for invited
testers of Echoes of the Shattered Sky.

The launcher-neutral platform-reference package contains EOSS-owned
configuration, scripts and assets, official CurseForge project/file references,
and only the small set of bundled components enumerated in its internal
`EOSS-LICENSES/PACKAGE_CONTENTS.json`.
Every bundled component is accompanied by its applicable licence or testing
permission, source identifier, exact size, and SHA-256.

The package deliberately excludes development workspaces, worlds, historical
ATM/FTB migration content, private signing material, and assets whose public
publication rights have not been confirmed. The current testing package includes
the EOSS music track exported by the project owner through Suno during a paid
Premium subscription and the seven effects the owner supplied as CC0. Their
exact provenance and hashes are recorded in the package's internal
`EOSS-LICENSES/ASSET_PROVENANCE.md` and `PACKAGE_CONTENTS.json`; those records
remain authoritative.

Anonymous availability is a technical requirement of the EOSS installer. It
does not waive copyright, trademark, licence, or redistribution conditions.
Users and mirrors must comply with every component-specific notice included in
the package. No private EOSS signing seed is ever published here.

Canonical testing metadata is signed by `eoss-testing-v2`; stable metadata uses
the separate `eoss-release-v1` trust anchor. A signature from one channel is not
valid for the other.
