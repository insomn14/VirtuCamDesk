# Release Notes — VirtuCamDesk v0.1.0 (Linux x86_64)

## Highlights
- **Dual Virtual Camera Output**: V4L2 Loopback (`/dev/videoN` with `exclusive_caps=1`, `YUYV`/`I420`/`NV12`) and native PipeWire (`Video/Source`), plus optional PipeWire Virtual Microphone (`Audio/Source`).
- **Custom Official Camera Name**: Configurable up to 31 characters with automatic driver reload.
- **Digital PTZ & Framing**: Zoom (`1.0x–3.0x`), Pan X/Y, Rotation (`0°/90°/180°/270°`), Fit/Fill/Stretch, Blurred Fit Background, Mirror, Flip.
- **Effects & Overlays**: Color Presets (`Warm`, `Cool`, `Cinema`, `Black & White`), Brightness/Contrast/Saturation, Gaussian Blur, Chroma Key, PNG Watermark, and Text Overlay.
- **Studio Controls**: Video Trim Loop (`In [` / `] Out`), Crossfade transitions, Freeze Frame (`F`), Privacy Standby (`B`), Physical Webcam passthrough, Screen/Window Capture, Auto Slideshow, Scene Profiles, System Tray, and `virtucamctl` CLI remote.

## Packages Attached in Release `v0.1.0`
- `virtucamdesk-0.1.0-1-x86_64.pkg.tar.zst` (Arch / CachyOS native package)
- `virtucamdesk-0.1.0-linux-x86_64.tar.gz` (Portable Linux binary archive)
- `SHA256SUMS.txt` (SHA-256 verification checksums)

## License
Personal, non-commercial use only. See `LICENSE` and `THIRD_PARTY_NOTICES.md`.
