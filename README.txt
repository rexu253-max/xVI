GTA 6 xVI

xVI is an experimental Windows compatibility layer based on VIctory-Neo.
It uses Direct3D 12 and can be added to VILauncher as a custom build.
The game window is titled GTA 6 xVI.

Running xVI in VILauncher

1. Choose Add Build and select the xVI source ZIP.
2. Name the build GTA 6 xVI and select the folder containing your own,
   legally obtained game files.
3. Wait for the build to finish, start xVI, and press F1 to open settings.

The first session can stutter while shaders and graphics pipelines are
compiled. VILauncher builds xVI with Windows MSVC and the Rust version
specified in the project.

After a session, close the game. To prepare the loading and slow pipelines
already recorded on this PC, run victory.exe preload --library-only with
the same adapter and VICTORY_CACHE_DIR that VILauncher uses for this build.
For a fresh cache, use the regular Preload Shaders action in F1.

Settings and controls

- F1 opens or closes settings. Esc returns to the previous view.
- Left-click changes a setting or activates the selected action.
- Right-click cycles back to the previous value.
- The mouse wheel changes pages in longer lists.
- The arrow keys and Enter also work throughout the menu.
- F3 toggles the detailed performance panel.

F1 includes Low, Medium and High presets, a Series S or Series X profile,
frame generation, and display mode. Settings marked LIVE apply immediately.
Use Save and Restart Now to apply the other changes. Terrain Textures is
available under More Settings. Fresh installs use Compatibility for shorelines
and dirt tracks. Select Standard to reduce video memory use. An existing
saved choice takes precedence.

The compact counter shows render FPS, frame time, 95th-percentile frame time,
and estimated FPS with frame generation. F3 also shows the console profile,
resolution, active upscaler, draw count, and RAM and VRAM usage.

Development hardware

- AMD Ryzen 9 7950X3D
- NVIDIA GeForce RTX 4080 with 16 GB VRAM
- 64 GB RAM
- Windows, Direct3D 12 and VILauncher

Series S with Quality upscaling and 2x frame generation is a starting point
for this setup. DLSS, AMD FSR, and frame generation availability depend on
the GPU and installed libraries. Frame rates vary by scene, graphics profile,
and whether shader compilation has finished.

Changes in this build

- The renderer checks whether a texture has all the mip levels its view
  requires. When a new view reuses the same memory range, the older view
  keeps its current contents while it waits for rechecking. These changes
  address cases that may cause black patches on gravel and near water.
- Buffer-copy planning reuses scratch memory and the existing batch index.
- F1 supports mouse clicks and scrolling. F3 has a refreshed layout and
  identifies the AMD FSR upscaler when it is active.

Credits and license

xVI is based on KyleS98's VIctory-Neo. The texture fixes were adapted from
ByBogdy 0.2.0-beta.19, which credits MTrv0/VIctory-AMD-UM (0074263a).

VIctory-Neo https://github.com/KyleS98/VIctory-Neo
VIctory Bogdy https://github.com/ByBogdy/victory-bogdy

xVI source code is licensed under GPL-3.0-or-later. Users supply their own
game files. See LICENSE and docs/asset-policy.md for details.
