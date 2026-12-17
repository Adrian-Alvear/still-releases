# Still releases

Update files for **Still**, a calm, keyboard-first browser built as a customization layer on the official,
unmodified Mozilla Firefox. Still checks this repository by itself (`latest.json`) and installs signed updates
of its own files in the background; nothing here is meant to be downloaded by hand.

- `latest.json`: the newest version, its package, size and SHA-256.
- `latest.json.sig`: the Ed25519 signature of `latest.json`. Still only accepts updates signed with its release key.
- `packages/still-layer-<version>.zip`: Still's own files only (its interface layer, the `Still.exe` launcher, icons
  and branding). No Firefox files: Firefox updates itself through Mozilla.

No installers are published here.

Still is not officially associated with Mozilla. Firefox is a trademark of the Mozilla Foundation.
