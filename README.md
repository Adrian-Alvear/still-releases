# Still releases

## Latest: Still 0.5.0 · 17 December 2026

First version with automatic updates.

**New**
- Still now keeps itself up to date: signed updates of Still's own files download in the background and are in place the next time you start it.
- A Windows installer with the Still logo, which can also make Still your default browser.
- Your data is backed up before Still is installed or updated by the installer.

**Improved**
- Firefox's own pages now say Still.

**Fixed**
- A pinned Still on the taskbar shows Still, not Firefox.

[All release notes](CHANGELOG.md#v0.5.0)

## What this is

Update files for **Still**, a calm, keyboard-first browser built as a customization layer on the official,
unmodified Mozilla Firefox. Still checks this repository by itself (`latest.json`) and installs signed updates
of its own files in the background; nothing here is meant to be downloaded by hand.

- `latest.json`: the newest version, its package, size and SHA-256.
- `latest.json.sig`: the Ed25519 signature of `latest.json`. Still only accepts updates signed with its release key.
- `packages/still-layer-<version>.zip`: Still's own files only (its interface layer, the `Still.exe` launcher, icons
  and branding). No Firefox files: Firefox updates itself through Mozilla.
- `CHANGELOG.md`: what changed in each version.

No installers are published here.

Still is not officially associated with Mozilla. Firefox is a trademark of the Mozilla Foundation.
