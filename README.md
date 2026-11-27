# Reflexor IDE Releases

This repository publishes the official Reflexor IDE app bundles. The IDE is
proprietary. It is a Code-OSS white-label build and does not require a
separate extension install after installation.

## Supported platforms

- macOS Apple Silicon — `Reflexor-IDE-darwin-arm64.zip`

Windows, Linux, and macOS Intel are not supported by this release train.

## Downloads

Use the latest release for your platform:

- [macOS Apple Silicon](https://github.com/Reflexor-app/ide-releases/releases/latest/download/Reflexor-IDE-darwin-arm64.zip)

Every release also includes `SHA256SUMS` and `release-manifest.json`.

## macOS installation

1. Open the zip and move `Reflexor IDE.app` to `/Applications`.
2. The first-release builds are **not signed with an Apple Developer ID
   and are not notarized**. Gatekeeper will block a normal double-click.
3. Right-click the app, choose Open, and confirm the warning. After that
   first launch, macOS remembers your choice.

## What is bundled

Each build ships a published Reflexor extension from Open VSX and the
Reflexor CLI from [cli-releases](https://github.com/Reflexor-app/cli-releases),
both sha256-checked at build time. The first release (v0.1.0) bundles
extension **0.7.11** and CLI **0.2.9**, on Code-OSS **1.146.0**.

The CLI is already on the integrated terminal `PATH`. You do not need a
separate CLI installer inside Reflexor IDE.

## Verification

Download `SHA256SUMS` from the same release and verify the artifact before
installation:

```bash
shasum -a 256 -c SHA256SUMS
```

## License

Reflexor is proprietary software. Open-source dependencies, including
Code-OSS, remain under their respective licenses and notices.
