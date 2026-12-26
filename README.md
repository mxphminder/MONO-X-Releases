# MONO X Releases

This public repository hosts signed MONO X Desktop update packages and updater metadata.

The MONO X application source code is maintained separately in the private repository:
https://github.com/mxphminder/MONO---X

## Release assets

Each stable release is published as a GitHub Release and must include:
- the signed Windows installer/update bundle produced by Tauri;
- the updater manifest `latest.json` with the release version, notes, publication date, platform download URL, and Minisign signature.

Only packages signed with the MONO X updater signing key are trusted by the application.

## Security

Do not commit private signing keys, signing passwords, access tokens, or application source code to this repository.
