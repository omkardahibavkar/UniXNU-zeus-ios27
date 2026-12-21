# UniXNU — Xiaomi 12 Pro (`zeus`, SM8450) — iOS 27.0.1 (`24A446`)

Experimental **Stage 0** bare-metal **iOS 27.0.1 (`24A446`, `arm64e`, `iPhone17,2 / D94AP`)**
bring-up repository for **Xiaomi 12 Pro (`zeus`, SM8450, 12 GB RAM)**.

> **Honest status:** Bring-up R&D only. First target is compiling the `arm64e`
> XNU kernel, prelink, `zeusPkg` UEFI (`1440x3200`), `payload.img`, and `boot.img`
> on a GitHub Actions `macos-26` (Xcode 26) runner, then verifying `launchd` and
> `AppleKeyStore` on a secondary `zeus` device. Display UI/SpringBoard, touch,
> Wi-Fi, cellular, audio, camera, and GPU acceleration do **not** work yet.

## Sources & Credits
- **iOS 27.0.1 SM8450 base:** [`obaosp/UniXNU-cupid`](https://github.com/obaosp/UniXNU-cupid)
- **`zeus` DTS / live FDT build script:** [`amethyst8118/UniXNU-zeus`](https://github.com/amethyst8118/UniXNU-zeus)
- **`zeusPkg` UEFI overlay (`1440x3200`):** [`amethyst8118/uefi-zeus`](https://github.com/amethyst8118/uefi-zeus) (`zeus` branch, commit `1d75849df30f80a5e78e3e0f6043b147eeafbd7b`)
- **Framework & loader:** [`UniXNU/UniXNU`](https://github.com/UniXNU/UniXNU) (`82b847c4ac3f68a57024b3082ffa3a03442defd9`)

## Key `zeus` Changes
- `board.toml`: `name = "zeus"`, `kit = "sheng"` (required by `build-sheng-source-storage.py`),
  verified `userdata` geometry (`sda38`, `first_lba = 3170304`, `last_lba = 61528058`, `4096 B`),
  `volume = "ZEUSESP"`, and `dtb_node` removed (live FDT already contains `/reserved-memory/splash_region`).
- `firmware/Platforms/Xiaomi/zeusPkg/`: `1440x3200` `SimpleFbDxe` (`0xB8000000 + 0x2B00000`),
  `MemoryMapLib.c` updated for the live 12 GB `zeus` `/proc/iomem` map (`0x840000000 + 0x229B68000`
  contiguous Conv RAM before reserved tail `0xA69B68000`).
- `patches/unixnu/0002-ramdisk-find-fat-in-initrd.patch`: volume-label scan updated to `"ZEUSESP "`.
- `dts/live/zeus-live.dtb`: live `/sys/firmware/fdt` dumped from `zeus` (`84f3afd7`, 2026-12-21,
  `819,608` bytes, SHA-256 `5ed72b38f0a8d0837d8348b898ab5d115c189aaed37cc8e71c544589ad3cd873`).

## GitHub Actions Setup
1. Create a repository and push this tree to `main`.
2. Add repository secret **`UNIXNU_UNIQUE_CHIP_ID`** (8 hex digits platform seed, e.g. generated with `openssl rand -hex 4`).
3. Run workflow **`macOS kernel build`** (`macos-26`, Xcode 26.6).

## Apple Inputs Notice
No Apple IPSW images, kernelcaches, trust caches, or Data seeds are committed to Git.
