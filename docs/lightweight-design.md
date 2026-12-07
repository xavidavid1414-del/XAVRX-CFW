# Xavrx CFW — Lightweight Design Plan

## Purpose

Keep Xavrx's own files on the microSD card below the project's 10 MB target while preserving a clear distinction between a small data footprint and a bootable custom firmware. The target is aspirational until release artifacts are measured.

## Design rules

1. **No bundled game or system assets.** Themes, splash media, sound, and optional modules remain user-supplied and are not part of the minimal core package.
2. **Small text configuration.** Use the existing bounded key/value parser. Reject malformed known values and ignore unknown keys for forward compatibility.
3. **No duplicate runtime libraries.** Prefer the platform-provided system services and libraries where supported; do not copy shared system components to the SD card.
4. **Optional components stay optional.** Keep installer UI, themes, diagnostics, and future modules outside the minimum boot/runtime footprint.
5. **Measure every release.** Report compressed archive size and uncompressed Xavrx-owned SD footprint separately. Do not claim the <10 MB target until measured.
6. **Fail safely.** Early releases remain ordinary homebrew. Never overwrite boot.firm, Luma files, or NAND as part of an experimental update.

## Proposed package tiers

| Tier | Contents | Purpose |
|---|---|---|
| Minimal | Required Xavrx runtime files and default config only | Smallest possible footprint |
| Diagnostic | Minimal + diagnostic homebrew | Testing and troubleshooting |
| Customization | Minimal + optional themes/splash assets | Personalization |
| Developer | Minimal + test tools and development metadata | Development only |

## Size accounting

For each release, calculate:
- ZIP download size
- Total uncompressed bytes under the Xavrx-owned SD directory
- Largest individual file
- Optional asset bytes, reported separately

The project target applies to the minimal Xavrx-owned footprint, not the console's existing Luma3DS files, installed titles, saves, or user media.

## Work sequence

- [x] Define the storage target and avoid claiming it is already achieved.
- [x] Separate minimal, diagnostic, customization, and developer package tiers.
- [ ] Add a packaging report that measures actual output bytes.
- [ ] Add a CI guard that fails if the minimal package exceeds 10 MiB.
- [ ] Validate the package on a real New Nintendo 2DS XL without modifying boot-critical files.
- [ ] Research a future boot-chain implementation separately; do not treat a 3DSX diagnostic app as firmware.

## Current hardware target

New Nintendo 2DS XL, reference system version 11.17.0-50U. Development and validation must retain the known-good Luma3DS installation until a future boot-chain stage has a tested recovery path.
