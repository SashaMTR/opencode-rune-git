# opencode-rune-git

Arch Linux package for [OpenCode (Rune)](https://github.com/anomalyco/opencode),
built from `packages/desktop` in the upstream `dev` branch (the desktop client was imported there from the former anomalyco/opencode-rune repo).

## Install

    paru -S opencode-rune-git

## Update

    paru -Syu --devel

## Notes

- The desktop client now lives in `packages/desktop` of the upstream `dev` branch; there is no stable desktop channel yet.
- Conflicts with `opencode-rune-bin`; provides `opencode-rune`.
- Requires the `opencode` CLI.
- The desktop entry starts the app with `OPENCODE_FLAGS=full_codemode`.
- Build time is about 4 minutes; installed size is about 148 MiB.
- `!lto` is required; makepkg's LTO breaks the `ring` link.

AUR: https://aur.archlinux.org/packages/opencode-rune-git

License: MIT

## CI

- autoupdate checks the latest desktop commit on upstream `dev`, updates pkgver, validates package metadata
  with namcap and makepkg --printsrcinfo, then pushes to AUR.
- build-test builds the package in a clean Arch container weekly, after each
  update (dispatched by autoupdate), and on demand.
