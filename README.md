# Reflexor IDE Releases

This repository publishes the official Reflexor IDE app bundles. The IDE is
proprietary. It is a Code-OSS white-label build and does not require a
separate extension install after installation.

## Supported platforms

The same platforms as [cli-releases](https://github.com/Reflexor-app/cli-releases):

- macOS Apple Silicon — `Reflexor-IDE-darwin-arm64.zip`
- macOS Intel — `Reflexor-IDE-darwin-x64.zip`
- Linux x64 — `Reflexor-IDE-linux-x64.tar.gz` and `Reflexor-IDE-linux-x64.deb`
- Linux ARM64 — `Reflexor-IDE-linux-arm64.tar.gz` and `Reflexor-IDE-linux-arm64.deb`
- Windows x64 — `Reflexor-IDE-windows-x64.zip` and `Reflexor-IDE-windows-x64-setup.exe`
- Windows ARM64 — `Reflexor-IDE-windows-arm64.zip` and `Reflexor-IDE-windows-arm64-setup.exe`

Every release also includes `SHA256SUMS` and `release-manifest.json`.

## Downloads

Use the latest release for your platform:

- [macOS Apple Silicon](https://github.com/Reflexor-app/ide-releases/releases/latest/download/Reflexor-IDE-darwin-arm64.zip)
- [macOS Intel](https://github.com/Reflexor-app/ide-releases/releases/latest/download/Reflexor-IDE-darwin-x64.zip)
- [Linux x64 archive](https://github.com/Reflexor-app/ide-releases/releases/latest/download/Reflexor-IDE-linux-x64.tar.gz)
- [Linux x64 .deb](https://github.com/Reflexor-app/ide-releases/releases/latest/download/Reflexor-IDE-linux-x64.deb)
- [Linux ARM64 archive](https://github.com/Reflexor-app/ide-releases/releases/latest/download/Reflexor-IDE-linux-arm64.tar.gz)
- [Linux ARM64 .deb](https://github.com/Reflexor-app/ide-releases/releases/latest/download/Reflexor-IDE-linux-arm64.deb)
- [Windows x64 zip](https://github.com/Reflexor-app/ide-releases/releases/latest/download/Reflexor-IDE-windows-x64.zip)
- [Windows x64 installer](https://github.com/Reflexor-app/ide-releases/releases/latest/download/Reflexor-IDE-windows-x64-setup.exe)
- [Windows ARM64 zip](https://github.com/Reflexor-app/ide-releases/releases/latest/download/Reflexor-IDE-windows-arm64.zip)
- [Windows ARM64 installer](https://github.com/Reflexor-app/ide-releases/releases/latest/download/Reflexor-IDE-windows-arm64-setup.exe)

## Installation

### macOS

1. Open the zip and move `Reflexor IDE.app` to `/Applications`.
2. These builds are **not signed with an Apple Developer ID and are not
   notarized**. Gatekeeper will block a normal double-click.
3. Right-click the app, choose Open, and confirm the warning. After that
   first launch, macOS remembers your choice.

### Linux

Install the `.deb` with your package manager, or unpack the `.tar.gz` and
run `reflexor-ide` from the `Reflexor-IDE` folder. The packages are
unsigned.

### Windows

Run the setup installer, or unpack the zip and run `Reflexor IDE.exe`
(or `reflexor-ide.exe`) from the `Reflexor-IDE` folder. The builds have
no Authenticode signature, so SmartScreen may warn on first launch.

## What is bundled

Each build ships the matching published Reflexor extension from Open VSX
and the matching Reflexor CLI from
[cli-releases](https://github.com/Reflexor-app/cli-releases), both
sha256-checked at build time. The first release (v0.1.0) bundles
extension **0.7.11** and CLI **0.2.9**, on Code-OSS **1.146.0**.

The CLI is already on the integrated terminal `PATH`. You do not need a
separate CLI installer inside Reflexor IDE.

## Verification

Download `SHA256SUMS` from the same release and verify the artifact before
installation:

```bash
shasum -a 256 -c SHA256SUMS
```

On Linux, `sha256sum -c SHA256SUMS` is equivalent.

## License

Reflexor is proprietary software. Open-source dependencies, including
Code-OSS, remain under their respective licenses and notices.
