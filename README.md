# opencode-rune-git

Arch Linux package for [OpenCode (Rune)](https://github.com/anomalyco/opencode-rune),
built from the upstream `dev` branch.

## Install

    paru -S opencode-rune-git

## Update

    paru -Syu --devel

## Notes

- Upstream has no stable desktop channel; `dev` is the only one. A stable package will be added if upstream starts one.
- Conflicts with `opencode-rune-bin`; provides `opencode-rune`.
- Requires the `opencode` CLI.
- The desktop entry starts the app with `OPENCODE_FLAGS=full_codemode`.
- Build time is about 4 minutes; installed size is about 148 MiB.
- `!lto` is required; makepkg's LTO breaks the `ring` link.

AUR: https://aur.archlinux.org/packages/opencode-rune-git

License: MIT

## CI

- autoupdate checks upstream dev, updates pkgver, validates package metadata
  with namcap and makepkg --printsrcinfo, then pushes to AUR.
- build-test builds the package in a clean Arch container weekly, after each
  update (dispatched by autoupdate), and on demand.
