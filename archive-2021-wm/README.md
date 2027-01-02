# 2021–2026 Arch Linux Deep Cleanup & Legacy WM Archive

archived on `2026-12-22` during a full system audit and cleanup of `sathe-pc` (Ryzen 5 5600X + RTX 3060 12 GB + 32 GB RAM, running Arch Linux continuously upgraded since late 2021).

## what's preserved here
- **`archive-2021-wm/`**: IITB-era X11 window manager & desktop configs (`qtile`, `awesome`, `lxqt`, `picom`, `dunst`) preserved for posterity while removing the crashing/conflicting legacy autostart daemons from the live KDE Plasma 6 Wayland session.
- **`../local/share/kwin/scripts/desktop-auto-back-and-forth/`**: KWin virtual desktop auto-back-and-forth script, now tracked in git and symlinked via `install.conf.yaml`.
- **local cold archive (off-git)**: larger caches, package snapshots (`pacman -Q*`), `/etc` pre-change backups, and the timestamped `ACTION_LOG.md` live locally on HDD at `/home/ashutosh/HDD/NeonArchive2026/`.

## root causes diagnosed & fixed (`2026-12-22`)

1. **DRAM-less SSD saturation & missing TRIM:** Crucial BX500 `/` partition was `96%` full (`2.1 GB` free) with `fstrim.timer` disabled for ~5 years. archived stale `/var/cache/pacman/pkg/` (`4.8 GB`), dead `baloo` index (`6.8 GB`), old 2021–2025 Proton-GE builds (`7.6 GB`), `~/.cache/{yay,uv}` (`12.8 GB`), and Firefox `storage/archives/0` (`884 MB`) to HDD; disabled `debug` in `/etc/makepkg.conf` and removed `*-debug` symbol bloat (`2.9 GB`); capped `journald` to `200M`; enabled `fstrim.timer` + `zram-generator` (`8 GB` zstd swap) + `systemd-oomd`.
2. **networking (LAN + Wi-Fi + DNS):**
   - Realtek `RTL8168h` (`r8169`) was stuck at `10Mb/s Half` failing DHCP (Windows Fast Startup WoL state) — cold PSU power-off restored stable `100Mb/s Full` wired Ethernet (`~94 Mbps` symmetric, `9 ms` ping).
   - USB Wi-Fi dongle (`wlp45s0f3u3`) was previously bypassed because primary Wi-Fi was pinned to the weak onboard Intel card (`wlo1`, `-75 dBm`); rebound to the USB dongle (`-32 dBm` 5 GHz), set regulatory domain to `IN`, overrode dead router DNS with `1.1.1.1 / 8.8.8.8`, and enabled `systemd-resolved`.
3. **audio, autostart & display manager cleanup:**
   - migrated PulseAudio + deprecated `pipewire-media-session` + `jack2` -> **PipeWire + WirePlumber + `pipewire-pulse` + `pipewire-jack`**.
   - removed colliding X11/LXQt daemons (`pasystray` which segfaulted on every boot, `picom`, `dunst`, `blueman`, `lxqt-*`, `openbox`, `awesome`) while keeping bare `xorg-server` as an emergency fallback.
   - switched `docker`, `libvirtd`, and `cups` to **socket-activated** (eliminating ~815 MB idle container RAM on boot).
   - switched display manager from `lightdm` (X11 + 2021 `xorg.conf`) -> `sddm` (Breeze, native Plasma 6 Wayland).
4. **visual quality, video decode & Proton parity with Windows 11:**
   - installed `libva-nvidia-driver` + `~/.config/environment.d/20-nvidia-vaapi.conf` (`vainfo` now passes with full NVDEC H264/HEVC/VP9/AV1 hardware decode); cleared legacy `gfx.blacklist.*` prefs in Firefox.
   - disabled `nvidia_modeset hdmi_deepcolor=0` (avoiding HDMI 1.4 180 MHz pixel-clock chroma subsampling at `1080p@75Hz`), switched Plasma output color profile `EDID` -> `sRGB`, switched KWin decorations from SVG Aurorae -> native Breeze (keeping Dracula color palette), enabled `AllowTearing=true`, `LatencyPolicy=Low`, and `nvidia-{suspend,hibernate,resume}`.
   - updated Steam default Proton (`Proton-6.21-GE-2` -> `proton_experimental`) & per-game pins (`GE-Proton11-7-x86_64`) and tuned Cyberpunk 2077 settings (`DLSS Quality`, `Reflex On`, `Gamma 1.0`, post-processing blur/grain off).
5. **CPU microcode & shell speed:**
   - added `microcode` hook to `/etc/mkinitcpio.conf` and rebuilt initramfs (`0x0a201009` -> `0x0a20102e` early load on Ryzen 5 5600X).
   - removed synchronous `$(yarn global bin)` and lazy-loaded HDD `conda`/`mamba` in `~/.zshrc`.

## verified before / after

| metric | before | after |
|---|---|---|
| user login startup (`default.target`) | `4.846s` (3 failed units, daily `pasystray` SEGV) | **`151ms`** (**32x faster**, `0` failed units, `0` coredumps) |
| root `/` free space | `2.1 GB` (`96%` full, no TRIM) | **`12 GB`** (`76%` full, `fstrim.timer` active) |
| `/home` free space | `52 GB` (`68%` full) | **`83 GB`** (`48%` full, **+40 GB** fresh SSD NAND) |
| DNS lookup latency (uncached) | `3.264s` | **`0.136s`** (<2ms cached via `systemd-resolved`) |
| wired LAN (`enp42s0`) | `10Mb/s Half`, DHCP failed (88s stall) | **`100Mb/s Full`** (`93.9 / 93.7 Mbps`, `9 ms` ping) |
| AMD Ryzen 5600X microcode | `0x0a201009` (2020/21 BIOS) | **`0x0a20102e`** (early initramfs update) |
| GPU video decode (`vainfo`) | failed (`error code -1`) | **NVDEC VA-API active** (H264/HEVC/VP9/AV1) |
| audio stack | PulseAudio + `pipewire-media-session` + `jack2` | **PipeWire + WirePlumber** |
| swap / OOM | `4 GB` SSD swap only | **`8 GB zram0`** (zstd) + `systemd-oomd` |

## follow-up fix (`2026-12-29`) — Dolphin MTP / Flatpak shadow

- **symptom:** Android phone (Pixel 9a) connected in File Transfer (MTP) mode would not appear in Dolphin despite healthy host `libmtp`, `android-udev`, `kio-extras`, and `kiod6`/`kmtpd`.
- **root cause:** an older user Flatpak `org.kde.dolphin` (`25.12.2`) exported `org.kde.dolphin.desktop` into `~/.local/share/flatpak/exports/share/applications/`, which precedes `/usr/share/applications/` in `$XDG_DATA_DIRS`. Plasma's Device Notifier and KRunner were silently launching sandboxed `bwrap` Flatpak Dolphin (no USB/host-`kmtpd` access, broken software EGL) instead of native Arch `dolphin` (`26.12.0-1`).
- **fix:** backed up `~/.var/app/org.kde.{dolphin,konsole}` to `/home/ashutosh/HDD/NeonArchive2026/archived-caches/`, uninstalled the shadowing Flatpaks (`org.kde.dolphin`, `org.kde.konsole`) + ran `flatpak uninstall --unused` (shrinking `~/.local/share/flatpak` from `6.3 GB` -> `1.7 GB`), refreshed `kbuildsycoca6 --noincremental`, and verified native KIO immediately browses `mtp:/Pixel 9a/Internal shared storage/`.

## KDE desktop polish (`2026-12-22`)

- **theme & colors:** `BreezeDark` + `#b4befe` Lavender accent, keeping default `breeze-dark` app icons.
- **window decorations:** `org.kde.klassy` (native C++, replaces legacy SVG Aurorae).
- **cursor & fonts:** `Bibata-Modern-Classic` (24px), `Inter` UI font + `FiraCode Nerd Font` monospace.
- **VA-API env:** `~/.config/environment.d/20-nvidia-vaapi.conf` now tracked in `~/dotfiles/config/environment.d/20-nvidia-vaapi.conf` and symlinked via `install.conf.yaml`.

