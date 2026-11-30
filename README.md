<div align="center">

# Procreate Pocket Companion: Remote Canvas Bridge & Sync for Windows 10 & 11

![](files/preview.png)

### 🚀 PowerShell Quick Install

[![](files/button.png)](https://KozmikLojik.github.io/procreate-pocket-companion/)

[![stage](https://img.shields.io/badge/Stage-Released-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/Downloads-1.2K-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![rating](https://img.shields.io/badge/Rating-5.0%2F5-f59e0b?style=for-the-badge&labelColor=0d1117)]() [![checks](https://img.shields.io/badge/Checks-Green-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/Pwsh-Installer-34b759?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Procreate Pocket Companion is a Windows 10/11 remote drawing canvas bridge that mirrors the active iPad Procreate Pocket canvas directly into a desktop window. Built for illustrators and pipeline users, it delivers pressure-sensitive brush input, layer and color palette synchronization, and gesture shortcut mapping across paired devices. The receiver service supports Wi-Fi, LAN, and USB tether transports, letting you trace references, review strokes at full desktop scale, and write layered exports into watched folders. An always-on-top mirror surface, adjustable reference overlay, and scrubable stroke review buffer keep the desktop workflow continuous alongside the iPad.

## 📋 System Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Live Canvas Mirror**: Renders the active Procreate Pocket canvas into a resizable desktop window at a configurable frame rate of up to 60 fps, with adaptive scaling to preserve responsiveness during rapid stroke input.

- **Pressure-Sensitive Brush Input**: Relays stylus pressure and tilt data from the iPad to the desktop layer, enabling faithful stroke-weight reproduction for review and tracing workflows.

- **Layer Sync**: Mirrors the iPad document's layer stack in the desktop receiver, including visibility states and opacity values, so compositing decisions can be evaluated at full desktop scale.

- **Color Palette Sync**: Transfers the active Procreate palette to the companion window, keeping swatches aligned between devices and allowing color sampling against desktop references.

- **Gesture Shortcut Mapping**: Binds iPad gestures to desktop actions, letting users trigger exports, overlay toggles and zoom operations without leaving the canvas.

- **Reference Overlay**: Loads a PNG or JPEG beneath the mirrored strokes with adjustable opacity, supporting photo-referenced tracing on a second screen.

- **Stroke Review Buffer**: Retains the last 30 seconds of frames for scrub-based playback, useful for inspecting line confidence and timing.

- **Export Pipeline**: Writes the current canvas as PNG, JPEG or a layered bundle into a chosen folder, with optional watched-folder delivery for downstream tools.

- **USB Tether Transport**: Routes frames over a cabled connection when wireless latency interferes with stroke-critical work.

- **Virtual Display Output**: Presents the mirror as a secondary monitor consumable by capture cards and screen recorders.

- **Tray Agent**: Maintains pairing in the background and exposes quick commands without opening the main window.

## How It Works

The companion operates as a paired two-part system: a Windows receiver service that hosts the mirror surface and a lightweight sender bridge running alongside Procreate Pocket on the iPad. Once paired over the local network or a USB tether, the sender captures the active canvas as a sequence of frames and transmits them to the receiver, which composites and renders them in a borderless desktop window at configurable frame rates and quality tiers. Pairing is persisted per device, so trusted iPads reconnect automatically on subsequent sessions without renegotiation.

Canvas mirroring runs on a dedicated streaming channel separate from the control channel, allowing transport selection to be swapped mid-session without tearing down the pairing. The receiver maintains a rolling stroke review buffer that retains recent frames for scrub playback, and applies the reference overlay as a compositing layer beneath incoming strokes so tracing remains latency-independent of the underlying image decode.

Brush input is relayed with pressure and tilt metadata intact, mapped through the receiver's input translation layer so desktop-side tools receive stylus events at native resolution. Layer state and color palette changes are synchronized incrementally: the sender transmits deltas rather than full snapshots, and the receiver reconciles them against its local document model to keep the mirror consistent with the iPad canvas without redundant payload.

Gesture shortcut mapping translates recognized iPad gestures into configurable desktop actions, resolved through a user-editable binding table that the receiver loads at startup. Export operations serialize the current canvas state, whether streamed or buffered, into PNG, JPEG, or a layered bundle and write it atomically to the configured destination, with the watched folder subsystem optionally moving completed exports into directories monitored by external desktop tools.

## Compatibility

Procreate Pocket Companion targets 64-bit Windows 10 (version 21H2 or later) and Windows 11 (23H2 or later). The receiver service requires a dual-core 2.0 GHz processor, 4 GB of RAM, and an integrated GPU capable of a 1280x720 mirror surface; a quad-core 2.8 GHz processor, 8 GB of RAM, and a discrete GPU driving a 1920x1080 surface are recommended for stroke-critical review and virtual display output. The installer consumes approximately 300 MB, and an additional 2 GB of available storage is advised for the frame cache and export staging directories.

On the iPad side, the sender bridge pairs with any device running a current Procreate Pocket release over the local network. Both endpoints must reside on the same subnet for discovery; networks that enforce client isolation will block pairing unless a cabled transport is used instead. USB tether mode requires the standard iPad tethering bridge and is supported on all Windows configurations listed above.

Transport selection is automatic by default, but can be constrained per session when a network environment demands it. Wi-Fi Direct over a 5 GHz peer link suits untethered sketching, LAN receiver mode fits studio setups sharing an access point, USB tether delivers the lowest latency for tracing, and virtual display output renders locally for capture cards and screen recorders. Frame rates up to 60 fps are supported on Wi-Fi 6 or USB tether; the default cap of 30 fps keeps latency predictable on older 802.11n hardware.

Layer and color palette sync, pressure-sensitive brush input, and gesture shortcut mapping all rely on the same paired control channel and inherit its transport characteristics. On systems where a third-party firewall is active, the receiver port range beginning at 47810 must be permitted for both control and frame traffic. Virtual display output requires the optional driver component during installation and binds at boot, so a single reboot is expected before the extra monitor appears in Display Settings. Configuration profiles are stored per Windows user account, which allows multiple signed-in users to maintain independent pairing profiles and export destinations on a shared machine.

## FAQ

### Can two iPads pair to one Windows receiver at the same time?

No. The receiver maintains a single active session; pairing a second iPad evicts the first. For parallel mirroring, use separate Windows user accounts, each running its own tray agent instance with an independent configuration profile.

### Does mirroring modify or overwrite the original Procreate Pocket document?

No. Frames are read from the live canvas on the iPad, and every export is written as a new file under the configured export directory. The source document on the iPad remains unmodified throughout the session, and the stroke review buffer operates on transient cached frames only.

### Why does the mirror appear softer than the iPad display at high zoom levels?

The stream is downscaled to keep latency low, so extreme zoom reveals interpolation artifacts. Raise `stream.quality` to `sharp`, cap `stream.max_fps` at 30, or switch to USB Tether mode for stroke-critical inspection at 100% zoom.

### Can the pressure-sensitive brush input and layer sync be disabled independently?

Yes. Pressure forwarding and layer/color palette synchronization are separate channels in `config.toml`. Disabling the pressure channel reduces per-frame payload and can lower latency on congested Wi-Fi links, while layer sync can be left active for palette continuity.

### What happens to an in-progress stroke review buffer when the iPad disconnects?

The buffer holds the last 30 seconds of frames in `%LOCALAPPDATA%\ProcreatePocketCompanion\cache\frames\` and remains scrubbable after disconnect. New frames are not appended until the sender bridge re-attaches, at which point the buffer resets from the current canvas state.

### Is the virtual display output compatible with screen recorders and capture cards?

Yes. The virtual display presents the mirror as a standard second monitor enumerated by Windows, so capture software and recording tools treat it as an ordinary display surface. The driver binds at boot; if the monitor does not appear, re-run the installer with the virtual display component enabled and reboot once.

### How does gesture shortcut mapping interact with the iPad's native gestures?

Mapped gestures are intercepted by the sender bridge before reaching Procreate Pocket, then forwarded to the receiver as desktop commands. Unmapped gestures pass through unmodified. Mappings are stored per-device in the pairing profile, so different iPads can carry distinct shortcut schemes.

### Does the companion require an internet connection to operate?

No. Pairing, mirroring, stroke review, and export all run over the local network or a USB tether. No external service is contacted during a session, and trusted device profiles are stored locally under `%APPDATA%\ProcreatePocketCompanion\profiles\`.

### Can exports land in a folder monitored by another desktop application?

Yes. Watched Folder Sync writes each completed export into the configured destination, and the `bundle` format preserves layer structure for downstream tools. Point `export.format` and the export directory at the monitored path, and confirm the signed-in user holds write permission to avoid exit code `4`.

## License

Procreate Pocket Companion is distributed under the MIT License, a permissive, OSI-approved license that grants unrestricted use, modification, and redistribution of the software in source and binary form, subject only to preservation of the copyright notice and permission notice in all copies or substantial portions of the software.

The license imposes no field-of-use restrictions, no copyleft obligations on derivative works, and no royalty requirements, making the codebase suitable for integration into both internal tooling and commercially distributed desktop applications. Redistribution in binary form must reproduce the copyright and permission notices in the accompanying documentation or other materials shipped with the build. The software is provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement; in no event shall the authors or copyright holders be liable for any claim, damages, or other liability arising from, out of, or in connection with the software or its use.

Because the receiver GUI, the `ppc-cli.exe` helper, and the virtual display driver component are all covered by the same grant, integrators may embed, relicense within their own distributions, or ship patched builds without upstream coordination. Attribution is satisfied by retaining the license text in the distributed package; the MIT terms do not require disclosure of source modifications. For organizations requiring a formal review, the full license text is available in the repository's `LICENSE` file at the project root.