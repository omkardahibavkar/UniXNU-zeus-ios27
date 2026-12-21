# zeus firmware overlay

The firmware is the current Mu-Silicium checkout (`UniXNU/uefi-sheng`). This
directory carries only the board-specific overlay copied into the checkout
before building:

- `Platforms/Xiaomi/zeusPkg/` — the Xiaomi 12 Pro (`zeus`, SM8450, `1440x3200`)
  platform package derived from `amethyst8118/uefi-zeus` (`zeus` branch,
  commit `1d75849df30f80a5e78e3e0f6043b147eeafbd7b`), with `MemoryMapLib.c`
  updated for the live 12 GB `zeus` `/proc/iomem` layout.
- `Resources/Configs/zeus.toml` — the FD window (`0xA7000000 + 0x2A2000`) and
  header v4 boot-image settings.

`board.toml [firmware]` names the copied paths; nothing here is built in
place. See `.github/workflows/macos.yml` for the copy step.
