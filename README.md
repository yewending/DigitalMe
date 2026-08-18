# DigitalMe

DigitalMe keeps user-confirmed AI memory local and carries it into the next AI without automatically sending anything.

## Chrome v1.0.0

The first public release supports one focused path:

- Explicitly capture the current DeepSeek conversation or the visible recent 10.
- Review four local memory-card kinds and the generated `Memory.md`.
- Fill an empty Kimi new draft once; DigitalMe never clicks Send.
- Export/import a validated V1 backup for migration and recovery.

DigitalMe does not collect on install, browser startup, or refresh. V1 does not collect Kimi history and has no DigitalMe cloud sync.

## Install

1. Download `DigitalMe-Chrome-v1.0.0.zip` and its `.sha256` file from Releases.
2. Verify the SHA-256: `a36e5e257f0a54dc9d6e757043e304f3f7011ac2dbad32ca737b15aa06c80035`.
3. Extract the ZIP.
4. Open `chrome://extensions`, enable Developer mode, and load the extracted directory.
5. Expected fixed extension ID: `ifjdlhfbkbbegkelhhgmaekmpmjnpdia`.

## Distribution model

This repository intentionally contains release documentation and checksums only. The visible extension runtime is distributed under the proprietary terms in [LICENSE.md](LICENSE.md), not an open-source license.
