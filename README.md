# DigitalMe

DigitalMe keeps user-confirmed AI memory local and carries it into the next AI without automatically sending anything.

## Chrome v1.0.0 — Public Candidate / Conditional Release

Automated tests, the production whitelist, anonymous download, SHA-256 verification, and unpacked-artifact checks passed. This round did **not** re-complete:

- Manual installation in a real Chrome profile.
- Real migration from the v0.6.4 development extension.
- Signed-in DeepSeek current/recent-10 capture.
- The signed-in Kimi fill-without-send browser loop.

The package is therefore a public candidate/conditional release. The intended V1 path is:

- Explicitly capture the current DeepSeek conversation or the visible recent 10.
- Review four local memory-card kinds and the generated `Memory.md`.
- Fill an empty Kimi new draft once; DigitalMe never clicks Send.
- Export/import a validated V1 backup for migration and recovery.

DigitalMe is designed not to collect on install, browser startup, or refresh. V1 does not collect Kimi history and has no DigitalMe cloud sync. These product contracts are automated-test verified, but the complete real-browser path above remains pending manual acceptance for this artifact.

## Install

1. Download `DigitalMe-Chrome-v1.0.0.zip` and its `.sha256` file from Releases.
2. Verify the SHA-256: `e7b15b1f3f8be39d6f397bcca0589ccaeb5f7e216c840a677eac06857a897b50`.
3. Extract the ZIP.
4. Open `chrome://extensions`, enable Developer mode, and load the extracted directory.
5. Expected fixed extension ID: `ifjdlhfbkbbegkelhhgmaekmpmjnpdia`.

## Distribution model

This repository intentionally contains release documentation and checksums only. The visible extension runtime is distributed under the proprietary terms in [LICENSE.md](LICENSE.md), not an open-source license.
