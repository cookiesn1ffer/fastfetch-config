# fastfetch-config

A custom `fastfetch` configuration built to visually match the **default Omarchy fastfetch look** — but with the Arch Linux logo instead of the Omarchy maze logo.

## Why

I'm running Omarchy on my machine, and I like the layout/style of its default `fastfetch` output (Gruvbox colors, module grouping, the section dividers), but I wanted the ASCII art to show Arch Linux branding rather than the Omarchy logo. This config recreates that same look and feel while swapping in the classic Arch logo.

## Preview

**This config (Arch logo):**

```
~ ) fastfetch
                                 ────────────── Hardware ──────────────
              -`                 OMEN by HP Gaming Laptop 16-xd0xxx
             .o+`                AMD Ryzen 7 7840HS (16) @ 5.14 GHz
            `ooo/                NVIDIA GeForce RTX 4060 Max-Q / Mobile [Discrete]
           `+oooo:                AMD Radeon 780M Graphics [Integrated]
          `+oooooo:               1920x1080 in 16", 165 Hz [Built-in]
          -+oooooo+:              1920x1080 in 24", 240 Hz [External]
        `/:-:++oooo+:             25.65 GiB / 951.85 GiB (3%) - btrfs
       `/++++/+++++++:            4.22 GiB / 14.90 GiB (28%)
      `/++++++++++++++:           0 B / 29.81 GiB (0%)
     `/+++ooooooooooooo/`
    ./ooosssso++osssssso+`                ────────────── Software ──────────────
   .oossssso-````/ossssss+`      Arch Linux
  -osssssso.      :ssssssso.     stable
 :osssssss/        osssso+++.    Linux 7.1.9-arch1-2
/ossssssss/        +ssssooo/-    Hyprland 0.56.2 (Wayland)
`/ossssso+/:-        -:/+osssso+-  foot 1.27.0
 `+sso+:-`             `.-/+oso:   1014 (pacman)
  `++:.                   `-/+/    Gruvbox
   `:                        `/    JetBrainsMono Nerd Font (9pt)
```

**Omarchy default (for comparison):**

Same layout, colors, and module order — just the Omarchy maze logo instead of the Arch logo.

## Installation

1. Install `fastfetch`:
   ```bash
   sudo pacman -S fastfetch
   ```

2. Copy the config to your fastfetch config directory:
   ```bash
   mkdir -p ~/.config/fastfetch
   cp config.jsonc ~/.config/fastfetch/config.jsonc
   ```

3. Run it:
   ```bash
   fastfetch
   ```

## What's included

- `config.jsonc` — the fastfetch config file
- Matches the Omarchy default's:
  - Module grouping and section headers (Hardware / Software / Age-Uptime-Update)
  - Gruvbox color scheme
  - Overall spacing and structure
- Uses the standard Arch Linux ASCII logo instead of Omarchy's

## Tested on

- Omarchy 4.0.1-1 (Arch-based, Hyprland 0.56.2, Wayland)
- foot terminal, JetBrainsMono Nerd Font

## License

MIT
