# VpsDeck Releases

Public signed update feed and installers (Windows & macOS) for **VpsDeck**.

This repository intentionally contains **no application source code, signing private keys, API tokens, or user data**. Source code is maintained in a separate private repository.

## Release Assets

- `latest.json`: Tauri 2 multi-platform update manifest (`windows-x86_64`, `darwin-aarch64`, `darwin-x86_64`) containing Ed25519/minisign signatures and official GitHub Release download URLs.
- `.dmg`, `.msi`, `-setup.exe`, `.app.tar.gz`, and `.sig` files: published as assets under **GitHub Releases**, never committed to Git history.

The VpsDeck desktop client verifies HTTPS download host allowlists, SemVer precedence, and the Ed25519 signature before installing any update.
