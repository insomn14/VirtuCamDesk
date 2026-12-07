# Third-Party Software Notices

VirtuCamDesk is proprietary personal-use software that dynamically links against
the following third-party libraries provided by the host operating system or
distribution environment:

1. **Qt 6** (`Qt6Core`, `Qt6Gui`, `Qt6Widgets`, `Qt6Concurrent`, `Qt6DBus`, `Qt6Svg`)
   - License: GNU Lesser General Public License v3.0 (LGPL-3.0)
   - Website: https://www.qt.io/
   - Notice: Dynamically linked; users may replace or relink compatible Qt 6 shared libraries on their system in accordance with LGPL-3.0.

2. **PipeWire** (`libpipewire-0.3`)
   - License: MIT License
   - Website: https://pipewire.org/

3. **FFmpeg** (`libavformat`, `libavcodec`, `libavdevice`, `libavutil`, `libswscale`, `libswresample`, `libavfilter`)
   - License: LGPL v2.1+ / GPL (depending on the host system's FFmpeg build configuration)
   - Website: https://ffmpeg.org/
   - Notice: Dynamically linked against system FFmpeg shared libraries.
