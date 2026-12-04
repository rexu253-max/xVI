
<div align="center">

# ⚡ xVI PROJECT

### Performance. Stability. Innovation.

An independent Windows compatibility layer based on VIctory-Neo.

Focused on performance, graphical compatibility, stability and customization.

![Version](https://img.shields.io/github/v/release/rexu253-max/xVI?include_prereleases&style=for-the-badge&color=00C8FF)
![Platform](https://img.shields.io/badge/PLATFORM-WINDOWS-0078D6?style=for-the-badge)
![Language](https://img.shields.io/badge/LANGUAGE-RUST-DEA584?style=for-the-badge)
![License](https://img.shields.io/badge/LICENSE-GPL--3.0+-22C55E?style=for-the-badge)
![Status](https://img.shields.io/badge/STATUS-ALPHA-FF9800?style=for-the-badge)

[![Downloads](https://img.shields.io/github/downloads/rexu253-max/xVI/total?style=for-the-badge&color=22D3EE)](https://github.com/rexu253-max/xVI/releases)
[![Stars](https://img.shields.io/github/stars/rexu253-max/xVI?style=for-the-badge&color=FFD700)](https://github.com/rexu253-max/xVI/stargazers)
[![Issues](https://img.shields.io/github/issues/rexu253-max/xVI?style=for-the-badge&color=FF5555)](https://github.com/rexu253-max/xVI/issues)

[📦 Download](https://github.com/rexu253-max/xVI/releases) •
[📖 Documentation](docs/xvi.md) •
[🐛 Report a Bug](https://github.com/rexu253-max/xVI/issues)

</div>

---

## 📌 About xVI

**xVI** is an independent Windows compatibility layer based on
[VIctory-Neo](https://github.com/KyleS98/VIctory-Neo), starting from commit
`35de989`.

The project translates Xbox Series graphics operations to Direct3D 12
while allowing compatible x86-64 code to execute on Windows.

Our goal is to deliver a smoother, more stable and customizable experience
through continuous development, optimization and community feedback.

> [!IMPORTANT]
> xVI is currently in experimental development.
> Performance, graphical accuracy and compatibility may vary depending
> on your hardware and the selected configuration.

---

## ✨ Features

### ⚡ Performance

- Xbox Series X and Series S graphics profiles.
- CPU translation and multithreading optimizations.
- Configurable frame rate limits.
- Adaptive frame pacing.
- GPU and system memory management.
- Shader and pipeline preloading.
- Particle Light Atlas toggle for problematic indoor scenes.

### 🎨 Graphics & Rendering

- Direct3D 12 rendering.
- NVIDIA DLSS upscaling.
- AMD FSR upscaling.
- NVIDIA DLSS Frame Generation.
- AMD FSR 3 Frame Generation.
- Configurable DLSS models.
- Configurable texture resolution limits.
- Experimental lighting and reflection approximations.

### 🎮 Gameplay & Controls

- Controller support.
- Native mouse aiming.
- Keyboard and mouse controls.
- Customizable keyboard mappings.
- Adjustable mouse sensitivity.
- Keyboard-specific in-game prompts.

### ⚙️ Customization

- In-game settings through the F1 menu.
- Performance statistics through the F3 menu.
- Environment variable configuration.
- Custom launch arguments.
- Configurable resolution and upscaling.
- VILauncher custom build integration.

---

## 💻 System Requirements

| Component | Recommended | Preferred |
| :--- | :--- | :--- |
| Operating System | Windows 10 / 11 | Windows 11 |
| Processor | Modern 6-core CPU | 8+ core CPU |
| Graphics Card | DX12 GPU with mesh shaders | NVIDIA RTX / AMD Radeon |
| VRAM | 8 GB - Series S | 12-16 GB or more |
| RAM | 32 GB | 64 GB |
| Storage | SSD | NVMe SSD |
| Page File | System managed | System managed |
| Shader Model | 6.6 | 6.6 or newer |

> [!WARNING]
> Systems with only 16 GB of RAM may experience crashes,
> memory limitations or severe performance issues.
> Compatibility with all hardware configurations is not guaranteed.

---

## 📦 Installation

### 1. Download xVI

Download the latest available build from the official releases page.

[![Download xVI](https://img.shields.io/badge/DOWNLOAD-xVI-00C8FF?style=for-the-badge&logo=github)](https://github.com/rexu253-max/xVI/releases)

### 2. Import into VILauncher

1. Download the xVI release archive.
2. Open VILauncher.
3. Select the custom build import option.
4. Select the downloaded xVI archive.
5. Configure the path to your legally obtained game files.
6. Configure your preferred graphics settings.
7. Launch xVI.

Additional information is available in the
[xVI documentation](docs/xvi.md).

### 3. Shader Preloading

Shader preloading is recommended before starting a new build.

The first launch may experience stuttering while shaders and graphics
pipelines are being compiled.

Repeat the preload when required by a new build or graphics driver update.

---

## 🎛️ Graphics Profiles

| Profile | Description |
| :--- | :--- |
| Series S | Lower rendering requirements and improved performance |
| Series X | Higher graphical quality and increased hardware requirements |

### Recommended Starting Configuration

| Setting | Performance | Balanced | Quality |
| :--- | :---: | :---: | :---: |
| Console Profile | Series S | Series X | Series X |
| Resolution | 1080p | 1440p | 1440p |
| Upscaling | Performance | Balanced | Quality |
| Frame Generation | Optional | 2X | 2X |
| Particle Light Atlas | OFF | OFF | Optional |

These are suggested starting points, not guaranteed performance results.

---

## ⌨️ Useful Controls

| Key | Function |
| :--- | :--- |
| F1 | Graphics and configuration menu |
| F3 | Performance statistics |
| F5 | Toggle native mouse capture |
| F6 | Toggle vehicle camera recentering |
| [ | Decrease mouse sensitivity |
| ] | Increase mouse sensitivity |

Some controls require native mouse support to be enabled.

---

## 📊 Performance & Benchmarks

Performance depends on your processor, graphics card, available memory,
graphics settings and the current development build.

### Primary Development Hardware

| Component | Specification |
| :--- | :--- |
| CPU | AMD Ryzen 9 7950X3D |
| GPU | MSI RTX 4080 Gaming X Trio 16GB |
| RAM | 64GB DDR5 5200MHz |
| Motherboard | Gigabyte B650E AORUS ELITE AX ICE |
| Storage | 3x Samsung 990 PRO 1TB NVMe |
| Resolution | 2560x1440 |

### Development Targets

- Improved native rendering performance.
- More consistent frame times.
- Reduced stuttering in shops and interiors.
- Improved texture stability.
- Better VRAM and RAM utilization.
- Improved compatibility across different hardware configurations.

Generated frames and native rendered frames should always be reported
separately when submitting benchmarks.

No specific FPS result is guaranteed.

---

## 🚧 Development Roadmap

- [x] VILauncher custom build integration
- [x] Series X and Series S profiles
- [x] Configurable graphics settings
- [x] DLSS and FSR integration inherited from upstream
- [x] Frame Generation support inherited from upstream
- [x] Configurable Particle Light Atlas
- [ ] Improved indoor performance
- [ ] Reduced texture flickering
- [ ] Improved terrain rendering
- [ ] Further shader optimizations
- [ ] Improved CPU and GPU synchronization
- [ ] Improved AMD and Intel compatibility
- [ ] Comprehensive community benchmarks
- [ ] Long-term stability improvements

The roadmap may change depending on development progress and testing.

---

## 🐛 Known Issues

As xVI is based on an experimental compatibility layer,
the following issues may occur:

- Flickering or disappearing textures.
- Black or incorrectly rendered surfaces.
- Severe performance drops in certain interiors.
- Incorrect lighting and reflections.
- Shader compilation stuttering.
- Frame Generation artifacts.
- High memory usage during initial loading.
- Occasional crashes and freezes.
- Incomplete ray tracing support.

Please report reproducible issues to help improve future releases.

---

## 💬 Discord Community

Join our official Discord community to participate in development,
share your feedback and stay up to date with new releases.

### Our community includes:

- Official releases and changelogs.
- Experimental and community builds.
- Recommended configurations.
- Technical support.
- Bug reporting.
- Performance benchmarks.
- Community suggestions.

[![Discord](https://img.shields.io/badge/JOIN_OUR-DISCORD-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/pu5xrJ3vXu)

---

## 📝 Reporting Bugs

If you encounter a bug, crash, graphical issue or performance problem,
please report it on our Discord server or GitHub Issues.

Include the following information:

- xVI build version.
- CPU, GPU and RAM specifications.
- Graphics driver version.
- Windows version.
- Console profile and resolution.
- Upscaling and Frame Generation settings.
- Average rendered FPS.
- Detailed description of the problem.
- Steps to reproduce the issue.
- Relevant application logs.

Logs can be found in:

```text
%LOCALAPPDATA%\victory\logs
```

Do not attach copyrighted game files, game assets, shader dumps or other
unauthorized materials.

---

## 🛠️ Contributing

Community contributions are welcome.

You can help by:

- Reporting bugs and reproducible issues.
- Providing performance benchmarks.
- Testing experimental builds.
- Suggesting new features.
- Improving documentation.
- Submitting code improvements.

All contributions must respect the project's license and asset policy.

Experimental changes should be tested before being merged into the
main development branch.

---

## 📚 Documentation

| Document | Description |
| :--- | :--- |
| [xVI Documentation](docs/xvi.md) | xVI changes and import instructions |
| [Original Documentation](README.upstream.md) | Original VIctory-Neo README |
| [Neo Changes](docs/neo-changes.md) | Upstream technical improvements |
| [Memory Management](docs/memory.md) | RAM and VRAM management |
| [DLSS Documentation](docs/dlss.md) | Upscaling and Frame Generation |
| [Performance Findings](docs/findings.md) | Technical findings |
| [Asset Policy](docs/asset-policy.md) | Distribution and copyright policy |
| [License](LICENSE) | Project license |

---

## 💙 Credits

xVI would not exist without the work of the original developers,
contributors and the compatibility layer community.

Special thanks to:

- **KyleS98** - VIctory-Neo.
- **Marvisak** - Original VIctory project.
- **fxceless** - VIctory fork.
- **trustno1-coder** - VIctory-NVIDIA.
- **readmet3xt-lab** - Foxhound.
- **ZigZagBoi1** - ScarlettPort.
- All upstream developers, contributors and testers.

The full original credits and technical history are preserved in
[README.upstream.md](README.upstream.md).

---

## 📜 License & Disclaimer

This project is distributed under the GPL-3.0-or-later license,
subject to the exceptions documented in the asset policy.

See [LICENSE](LICENSE) and [Asset Policy](docs/asset-policy.md)
for more information.

xVI is an independent experimental project.

It is not affiliated with, endorsed by or associated with Rockstar Games,
Take-Two Interactive, Microsoft, NVIDIA or AMD.

This repository does not distribute copyrighted game files,
original game executables, decryption keys or unauthorized game assets.

Users must provide their own legally obtained files.

---

<div align="center">

## ⚡ xVI PROJECT

**Performance. Stability. Innovation.**

Built for performance. Improved by the community.

⭐ If you like the project, consider starring the repository!

[GitHub](https://github.com/rexu253-max/xVI) •
[Releases](https://github.com/rexu253-max/xVI/releases) •
[Discord](https://discord.gg/pu5xrJ3vXu)

**xVI Project © 2026**

</div>
