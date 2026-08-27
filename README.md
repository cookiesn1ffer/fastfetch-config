# Fastfetch-config

A custom `fastfetch` configuration built to visually match the **default Omarchy fastfetch look** — but with the Arch Linux logo instead of the Omarchy maze logo.

## Why

I'm running Omarchy on my machine, and I like the layout/style of its default `fastfetch` output, but I wanted the ASCII art to show Arch Linux branding rather than the Omarchy logo. This config recreates that same look and feel while swapping in the classic Arch logo.

## Preview

**This config (Arch logo):**

<img width="835" height="548" alt="screenshot-2026-08-27_17-19-22" src="https://github.com/user-attachments/assets/73495b74-8b86-4d28-b94a-01a3918fa760" />


**Omarchy default (for comparison):**

<img width="835" height="548" alt="screenshot-2026-08-27_17-19-11" src="https://github.com/user-attachments/assets/1350a375-6e2b-409c-bf42-840ca66caa26" />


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
  - Dynamic color scheme
  - Overall spacing and structure
- Uses the standard Arch Linux ASCII logo instead of Omarchy's
