
<div align="center">

# ⚡ xVI - Features & Technical Documentation

### Performance. Stability. Innovation.

![Status](https://img.shields.io/badge/STATUS-EXPERIMENTAL-FF9800?style=for-the-badge)
![Platform](https://img.shields.io/badge/PLATFORM-WINDOWS-0078D6?style=for-the-badge)
![Graphics](https://img.shields.io/badge/GRAPHICS-DIRECTX_12-22D3EE?style=for-the-badge)

[📦 Releases](https://github.com/rexu253-max/xVI/releases) •
[🏠 Main Page](../README.md) •
[🐛 Issues](https://github.com/rexu253-max/xVI/issues)

</div>

---

## 📦 Installation

The `xVI-port-VILauncher.zip` archive contains the source code of xVI.

### Installation through VILauncher

1. Download the latest xVI release.
2. Open VILauncher.
3. Select **Add Build**.
4. Select the downloaded ZIP archive.
5. Name the build **xVI**.
6. Select the directory containing your legally obtained game files.
7. Launch the project.

[![Download xVI](https://img.shields.io/badge/DOWNLOAD-xVI-00C8FF?style=for-the-badge&logo=github)](https://github.com/rexu253-max/xVI/releases)

---

## 🎛️ Graphics & Display Settings

Press **F1** during gameplay to open the main settings menu.

Additional configuration options are available under **More Settings**.

After selecting a graphics preset, use **Save and Restart Now** to apply your changes.

### Graphics Presets

| Setting | 🟢 LOW | 🟡 MEDIUM | 🔴 HIGH |
| :--- | :---: | :---: | :---: |
| Console Profile | Series S | Series S | Series S |
| Output Resolution | 1920x1080 | 1920x1080 | 1920x1080 |
| DLSS Mode | Performance | Balanced | Quality |
| Internal Resolution | 540p | 626p | 720p |
| Texture Limit | 2048 | Unlimited | Unlimited |
| Render FPS Limit | 30 | 30 | 30 |
| Frame Generation | 2X | 2X | 2X |
| Ray Tracing | OFF | OFF | OFF |

The Frame Generation technology is selected according to the available graphics hardware.

### 🟢 LOW

Designed for users who prioritize performance over graphical quality.

- Lower internal rendering resolution.
- Reduced texture memory requirements.
- Maximum texture resolution of 2048 pixels per side.

### 🟡 MEDIUM

The recommended starting point for comparing performance and graphical quality on the RTX 4080 development system.

- Balanced rendering resolution.
- Full-resolution textures.
- Balanced image quality and performance.

### 🔴 HIGH

Designed for users who prefer higher image quality.

- DLSS Quality.
- Higher internal rendering resolution.
- Full-resolution textures.
- Potentially higher GPU and VRAM requirements.

### 🔵 CUSTOM

Allows users to manually configure individual graphics settings.

Changing a preset-controlled setting manually will automatically switch the current profile to **Custom**.

---

## 🖥️ Display Modes

xVI provides three configurable display modes:

| Mode | Description |
| :--- | :--- |
| Windowed | Runs inside a standard desktop window |
| Borderless Fullscreen | Fullscreen display without window borders |
| Stretched Fullscreen | Stretches the image to fill the display |

Display Mode and Terrain Textures settings are preserved when switching between graphics presets.

---

## ⚡ Performance Improvements

### CPU Translation & Multithreading

The default xVI configuration on the AMD Ryzen 9 7950X3D development system uses four translation threads.

Current configuration priorities:

- Reduced CPU-side overhead.
- Improved frame time consistency.
- Reduced unnecessary frame pacing overhead.
- Stable rendering performance.

The default rendering limit is set to **30 FPS**.

Adaptive frame smoothing is disabled by default because previous testing showed reduced performance in demanding scenes.

### Particle Light Atlas Optimization

xVI skips the following particle lighting shader by default:

`2561af9577c47289`

This shader has been identified upstream as a cause of severe performance drops in certain shops and interiors.

To restore the original rendering pass:

**F1 > More Settings > Particle Light Atlas > ON**

A restart is required.

> [!NOTE]
> Disabling Particle Light Atlas may affect the appearance of smoke, dust and other illuminated particles.

Reference: [VIctory-Neo Issue #25](https://github.com/KyleS98/VIctory-Neo/issues/25)

---

## 🌊 Water Physics Improvements

xVI includes changes targeting river currents, waves and swimming pool physics.

The implementation forwards selected GPU-written water simulation data to the game's physics system.

A Direct3D 12 test confirmed that a GPU-written value representing calm water was correctly transferred into game memory.

### Areas targeted by this improvement

- River currents.
- Water surface simulation.
- Swimming pool behavior.
- GPU-to-game memory synchronization.

> [!IMPORTANT]
> The underlying data transfer has been verified through a D3D12 test. Full gameplay validation is still required.

Reference: [River and Pool Physics Fix](https://git.gtahub.st/github/trustno1-coder--VIctory-NVIDIA/pulls/4675)

---

## 🎨 Terrain & Texture Improvements

### Black Terrain Fix

xVI includes a targeted shader modification addressing black terrain surfaces near the player.

The fix affects two terrain-layer shaders identified in the development system's logs.

It preserves the sign of infinity values during color output, allowing the result to saturate as expected on the original console hardware.

Other shaders retain their existing translation behavior.

> [!WARNING]
> This modification invalidates the relevant shader cache.
> Additional stuttering may occur during the first gameplay session while shaders are being rebuilt.

Reference: [Black Terrain Fix - Technical Findings](https://github.com/SmXme/Victory-NVIDIA#black-sand-near-the-player-solved-2026-11-29-runs-o51-o91)

### Terrain Texture Compatibility Mode

A dedicated compatibility option is available in the F1 settings menu.

| Mode | Description |
| :--- | :--- |
| Standard | Creates eligible shader-written textures early up to 1 MiB per texture |
| Compatibility (default) | Raises the threshold to 256 MiB per texture, including larger resources used near shorelines |

Compatibility Mode is intended for users experiencing missing or incorrectly rendered terrain textures.

Potential trade-offs:

- Increased VRAM usage.
- Higher graphics memory pressure.
- Possible performance differences depending on hardware.

Reference: [Terrain Texture Improvements](https://github.com/SmXme/Victory-NVIDIA#what-is-improved-here)

---

## 📊 Performance & Testing

### Primary Development Hardware

| Component | Specification |
| :--- | :--- |
| CPU | AMD Ryzen 9 7950X3D |
| GPU | MSI RTX 4080 Gaming X Trio 16GB |
| RAM | 64GB DDR5 5200MHz |
| Motherboard | Gigabyte B650E AORUS ELITE AX ICE |
| Storage | 3x Samsung 990 PRO 1TB NVMe |
| Monitor Resolution | 2560x1440 |
| Monitor Refresh Rate | 240Hz |

### Recorded Performance

| Test Scenario | Rendered FPS | Status |
| :--- | :---: | :--- |
| Scene affected by black terrain | ~22 FPS | Before fix |
| Less demanding gameplay scene | ~30 FPS | Before fix |
| Black terrain fix benchmark | Pending | Requires testing |
| Water physics gameplay test | Pending | Requires testing |

### Performance Targets

| Metric | Target |
| :--- | :---: |
| Rendered FPS | 30 FPS |
| Frame Generation | 2X |
| Displayed FPS | 60 FPS |

These are development targets, not guaranteed benchmark results.

Generated frames do not increase the native simulation or rendering rate.

---

## 🔬 Development & Verification Status

| Feature | Status |
| :--- | :--- |
| Graphics Presets | 🟢 Implemented |
| Custom Graphics Settings | 🟢 Implemented |
| Display Modes | 🟢 Implemented |
| Particle Light Atlas Toggle | 🟢 Implemented |
| CPU Translation Configuration | 🟢 Implemented |
| Water Physics Fix | 🟡 D3D12 test passed |
| Black Terrain Fix | 🟡 Gameplay verification pending |
| Terrain Texture Compatibility | 🟡 Experimental |
| Indoor Performance | 🟡 Under development |
| Texture Flickering | 🟡 Under investigation |
| Native Ray Tracing | 🔴 Incomplete |

Status legend:

- 🟢 Implemented
- 🟡 Experimental / Testing required
- 🔴 Incomplete

---

## 🚧 Known Limitations

xVI is an experimental compatibility layer.

Users may encounter:

- Flickering or disappearing textures.
- Incorrect terrain rendering.
- Performance drops in shops and interiors.
- Lighting and reflection inaccuracies.
- Shader compilation stuttering.
- Increased VRAM usage.
- Frame Generation artifacts.
- Unexpected crashes or freezes.

Performance and stability may vary depending on hardware, drivers and configuration.

---

## 💬 Community & Technical Support

If you experience bugs, crashes, graphical issues or performance problems, please report them on our Discord server or GitHub.

When submitting a report, include:

- xVI build version.
- CPU, GPU and RAM specifications.
- Graphics driver version.
- Graphics preset and console profile.
- Resolution and upscaling settings.
- Frame Generation configuration.
- Average rendered FPS.
- Description and location of the issue.
- Steps to reproduce the problem.
- Relevant application logs.

Application logs are available at:

`%LOCALAPPDATA%\victory\logs`

[![Discord](https://img.shields.io/badge/JOIN_OUR-DISCORD-5865F2?style=for-the-badge&logo=discord&logoColor=white)](YOUR_DISCORD_INVITE_LINK)

[![GitHub Issues](https://img.shields.io/badge/REPORT_A-BUG-FF5555?style=for-the-badge&logo=github)](https://github.com/rexu253-max/xVI/issues)

Do not submit copyrighted game files, extracted assets, shader dumps or other unauthorized materials.

---

## 💙 Credits & Upstream

xVI is based on [KyleS98/VIctory-Neo](https://github.com/KyleS98/VIctory-Neo).

**Base commit:** `35de989`

Credit goes to all original developers, upstream contributors and community members whose work made this project possible.

See:

- [Main README](../README.md)
- [Original Documentation](../README.upstream.md)
- [Asset Policy](asset-policy.md)
- [GPL-3.0-or-later License](../LICENSE)

xVI is an independent experimental project and is not affiliated with or endorsed by Rockstar Games or Take-Two Interactive.

---

<div align="center">

## ⚡ xVI PROJECT

**Performance. Stability. Innovation.**

Built for performance. Improved by the community.

[GitHub](https://github.com/rexu253-max/xVI) •
[Releases](https://github.com/rexu253-max/xVI/releases) •
[Discord](YOUR_DISCORD_INVITE_LINK)

**xVI Project © 2026**

</div>
