# Niri Rice

<p align="center">
  A simple collection of my personal Linux desktop configurations.
  <br>
  Customized and used with <b>CachyOS + Niri</b>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OS-CachyOS-1793D1?style=flat-square&logo=arch-linux&logoColor=white">
  <img src="https://img.shields.io/badge/WM-Niri-8A7FFF?style=flat-square&logo=linux&logoColor=white">
  <img src="https://img.shields.io/badge/Configs-Personal-8A7FFF?style=flat-square&logo=linux&logoColor=white">
</p>

---

## About

Nothing too complicated here. Just my personal desktop customization that I use every day on **CachyOS with Niri**.

This repository contains the configurations, themes, and assets behind my setup. It's not intended to be a universal dotfiles collection or a one-size-fits-all desktop setup. It's simply what works for me.

## What's Included

| File / Directory | Description |
|:---|:---|
| `niri/` | Niri window manager configuration |
| `kitty/` | Kitty terminal configuration |
| `wofi/` | Wofi launcher configuration |
| `fastfetch/` | Fastfetch configuration and system information layout |
| `fastfetch-image.png` | Image used for Fastfetch customization |
| `starship.toml` | Starship prompt configuration |
| `wallpaper.png` | Desktop wallpaper |

## Desktop Environment & Tools

- **Window Manager:** Niri
- **Shell Prompt:** Starship
- **Terminal:** Kitty
- **Launcher:** Wofi
- **System Information:** Fastfetch
- **Desktop Shell:** Noctalia (default configuration)

> [!NOTE]
> Noctalia is used with its default settings. Its configuration files are intentionally not included in this repository since I haven't customized them.

## Before Using

> [!WARNING]
> Don't blindly copy everything without checking the configuration paths first.
>
> **Remember to change the username and other hardcoded paths in the configuration files.**

For example, in my Fastfetch configuration:

```json
"source": "/home/prawalcachy/Pictures/hk.png"
```

`prawalcachy` is my Linux username, and `hk.png` is the original image filename used in my configuration.

**Fastfetch image setup:**

1. Download `fastfetch-image.png` from this repository.
2. Place it in your `~/Pictures/` directory.
3. Check the filename after downloading.
4. Update the `source` path in your Fastfetch configuration to match the actual downloaded filename.

For example, if you keep the original filename:

```json
"source": "/home/your_username/Pictures/fastfetch-image.png"
```

Also check other hardcoded paths before applying the configurations.

## Credits

A special mention to [@ZeiBytes](https://github.com/ZeiBytes) for the inspiration behind my Kitty terminal logo and Starship prompt configuration.

Some elements of this rice are inspired by his work. Credit goes to the original creator for the inspiration.

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Made for my own desktop, shared for anyone who finds it useful.
  <br><br>
  <i>Rice it your way.</i>
</p>