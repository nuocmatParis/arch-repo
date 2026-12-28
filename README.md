# Personal CachyOS / Arch Binary Repository

Automated personal `pacman` binary repository (`x86-64-v3`) built on **GitHub Actions** inside `cachyos/cachyos-v3` and published to **GitHub Releases**.

> Built on the automated workflow template from [`nhktmdzhg/my-arch-repo`](https://github.com/nhktmdzhg/my-arch-repo).

## Requirements

- Arch Linux / CachyOS on an **`x86-64-v3`** (or newer) CPU.

## Usage

Add the following section to the bottom of `/etc/pacman.conf` *(keep it below official Arch / CachyOS repos)*:

```ini
[nanoka]
SigLevel = Optional TrustAll
Server = https://github.com/nuocmatParis/arch-repo/releases/download/repository
```

*(Want a custom repo name instead of `[nanoka]`? Edit `REPO_DB_NAME` in `.github/workflows/build-release.yml` on GitHub and match the `[name]` header in `/etc/pacman.conf`.)*

Then sync and install packages directly with `pacman`:

```bash
sudo pacman -Sy
sudo pacman -S <package-name>
```

> **Note:** `SigLevel = Optional TrustAll` skips GPG signature verification. Only use this repository if you own and control it.

## Packages

### Caelestia & Hyprland Desktop
| Package | Description |
|---|---|
| `caelestia-shell` · `caelestia-cli` · `caelestia-sddm-git` | Caelestia Shell, CLI & SDDM theme |
| `caelestia-lib` · `libcava` · `qt6-m3shapes-git` · `ttf-rubik-vf` | AUR dependencies required to build Caelestia |
| `quickshell-git` | Wayland desktop shell toolkit powering Caelestia |
| `hyprshell-bin` | Visual window switcher & overview for Hyprland |
| `linux-wallpaperengine-git` | Live wallpapers from Steam Wallpaper Engine |
| `fcitx5-lotus` | Vietnamese input method for Fcitx5 |
| `darkly-bin` · `papirus-folders` · `qtengine` | Qt styling & Papirus folder icon tools |
| `liner-bin` | Liner desktop app |

### Vietnamese & Fonts
| Package | Description |
|---|---|
| `zalo-for-linux-git` | Zalo for Linux (Electron + ZaDark) |
| `ttf-ms-win11-base` | Microsoft Windows 11 base TrueType fonts |
| `ttf-vietnamese-tcvn3` · `ttf-vietnamese-vni` | Classic Vietnamese TCVN3 & VNI fonts |

### Utilities & Dev Tools
| Package | Description |
|---|---|
| `localsend` | Cross-platform local network file sharing (AirDrop alternative) |
| `ripdrag` | Drag-and-drop files to/from the terminal |
| `yuzufox-git` | Minimal privacy-focused Firefox configuration |
| `rscode` | Rust / GPUI code editor |
| `pyrefly` | Fast Python type checker |
| `omp-bun` | Terminal AI coding agent (`oh-my-pi`) |
| `magika` | AI-powered file type detection |
| `nmtui-go` | Terminal Wi-Fi manager for NetworkManager |
| `anpan-git` | Minimal terminal downloader |
| `all-contributors-cli` | Automated GitHub contributor tables |

## Managing Packages

1. Edit [`packages.txt`](./packages.txt) (one AUR `PackageBase` name per line; prefix custom local folders with `local:`).
2. Commit and push to `main`.
3. **`sync-aur.yml`** tracks upstream AUR / CachyOS-PKGBUILDS updates and opens clean Pull Requests; **`build-release.yml`** builds updated `.pkg.tar.zst` binaries and refreshes the `repository` GitHub Release.
