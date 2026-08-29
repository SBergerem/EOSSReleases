# EOSS testing distribution notice

The rolling `testing` release is a free-of-charge, prerelease build for invited
testers of Echoes of the Shattered Sky.

The Prism import package contains EOSS-owned configuration, scripts and assets,
official CurseForge project/file references, and only the small set of bundled
components enumerated in its internal `EOSS-LICENSES/PACKAGE_CONTENTS.json`.
Every bundled component is accompanied by its applicable licence or testing
permission, source identifier, exact size, and SHA-256.

The package deliberately excludes development workspaces, worlds, historical
ATM/FTB migration content, private signing material, and assets whose public
publication rights have not been confirmed. In particular, the unconfirmed
Highwind Harbor generated music track and the private development build's menu
track are not part of the public tester package. Their runtime registrations are
removed from the public copy as well.

Anonymous availability is a technical requirement of the EOSS installer. It
does not waive copyright, trademark, licence, or redistribution conditions.
Users and mirrors must comply with every component-specific notice included in
the package. No private EOSS signing seed is ever published here.

Canonical testing metadata is signed by `eoss-testing-v1`; stable metadata uses
the separate `eoss-release-v1` trust anchor. A signature from one channel is not
valid for the other.
