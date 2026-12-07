# VirtuCamDesk

**VirtuCamDesk** is a native Linux Virtual Camera Studio that turns videos, photos, animated GIFs, physical webcams, and screen/window captures into a trusted virtual webcam across browsers (Chrome, Firefox, Edge), Zoom, Discord, OBS Studio, and Flatpak/Wayland apps.

> **Binary Release Only — Personal & Non-Commercial Use**
> Source code is proprietary and not publicly disclosed. See [LICENSE](LICENSE) for full terms.

---

## Features

- **Trusted Virtual Webcam Output**: `v4l2loopback` (`/dev/videoN` with `exclusive_caps=1`, `YUYV`/`I420`/`NV12`) and native `PipeWire` (`Video/Source`), plus optional **Virtual Microphone** (`PipeWire Audio/Source`).
- **Custom Official Camera Name**: Set your preferred device label (up to 31 characters) directly from Settings.
- **Digital PTZ & Framing**: Zoom (`1.0x–3.0x`), Pan X/Y, Rotation (`0°/90°/180°/270°`), `Fit` / `Fill` / `Stretch`, Blurred Fit Background, Mirror (`M`), and Flip.
- **Live Effects & Overlays**: Color Presets (`Warm`, `Cool`, `Cinema`, `Black & White`), Brightness/Contrast/Saturation, Gaussian Blur, Chroma Key, PNG Watermark, and Text Overlay.
- **Studio Workflow**: Video Trim Loop (`In [` / `] Out`), Smooth Crossfade transitions, Freeze Frame (`F`), Privacy Standby (`B`), Auto Slideshow, Scene Profiles, System Tray, and `virtucamctl` CLI remote control.

---

## Download & Installation (Linux `x86_64`)

Download the latest release from the **[Releases](https://github.com/insomn14/VirtuCamDesk/releases)** page.

### Arch / CachyOS (`pacman`)
```bash
sudo pacman -U virtucamdesk-0.1.0-1-x86_64.pkg.tar.zst
```

### Generic Linux Tarball
1. Ensure system runtime dependencies are installed (`qt6-base`, `qt6-svg`, `ffmpeg`, `libpipewire`, `polkit`, and `v4l2loopback` kernel module).
2. Extract and install:
   ```bash
   tar -xzf virtucamdesk-0.1.0-linux-x86_64.tar.gz
   sudo cp -r virtucamdesk-0.1.0-linux-x86_64/usr/* /usr/local/
   ```
3. Verify checksums:
   ```bash
   sha256sum -c SHA256SUMS.txt
   ```

---

## Quick Start

1. Launch **VirtuCamDesk** from your application menu (or run `virtucamdesk`).
2. Open **Settings & Driver**, set your **Official Camera Name**, and click **Setup / Reload Driver (pkexec)** once to initialize `/dev/videoN`.
3. Add a video, photo, GIF, physical webcam, or screen capture source and click **▶ Go Live**.

### Keyboard Shortcuts & CLI Remote (`virtucamctl`)
- `1`–`9`: Instant scene/media switch | `Space`: Play/Pause | `M`: Mirror | `F`: Freeze Frame | `B`: Standby
- CLI control (for Wayland/X11 global shortcuts):
  ```bash
  virtucamctl status
  virtucamctl toggle
  virtucamctl next
  virtucamctl slot 1
  virtucamctl freeze
  virtucamctl standby
  ```

---

## License

Copyright (c) 2026 `insomn14`. All Rights Reserved.
Licensed strictly for **personal, non-commercial use only**. Commercial use, redistribution, reverse engineering, or source disclosure is prohibited. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
