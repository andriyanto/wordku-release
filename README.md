# WordKu releases

Installers for [WordKu](https://github.com/andriyanto/wordku), a word processor. Download them
from **[Releases](https://github.com/andriyanto/wordku-release/releases)**.

| System | File |
|---|---|
| Windows (x64, ARM64) | `wordku-<version>-windows-<arch>.msi` (installs for the current user, no admin rights), or the `-portable.zip` |
| macOS (Apple silicon and Intel) | `wordku-<version>-macos-universal.dmg` |
| Linux (x86_64, aarch64) | `.AppImage`, `.deb`, `.rpm` or `.tar.gz` |

`SHA256SUMS.txt` lists every file's SHA-256. The builds are not signed: Windows SmartScreen and
macOS Gatekeeper may warn the first time they are opened.

The "Source code" archives GitHub adds to every release are this repository's, not WordKu's:
WordKu's source is at [andriyanto/wordku](https://github.com/andriyanto/wordku).

## How a release is made

`.github/workflows/release.yml` builds a chosen commit of andriyanto/wordku with the fonts,
proofing data and translations it pins (andriyanto/wordku-support) and leaves a **draft**
release here. The owner reviews it, writes the notes and publishes it. Nothing is published
automatically.

## Releases from before this repository

WordKu's releases up to v1.4.0 were published in andriyanto/wordku. The workflow
`.github/workflows/import-releases.yml` ("Import releases from wordku" in the Actions tab)
copies them here with their files, titles and notes, checking every file against its size and
`SHA256SUMS.txt` before it publishes a release. Each imported release says in its notes where it
came from and when it was first published.
