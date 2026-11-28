# core.G'MIC

A Hollow Knight post-processing mod that brings real-time GPU ports of [G'MIC](https://gmic.eu) image filters, color LUTs, and stylization effects directly onto the game's main camera.

---

## Overview

core.G'MIC provides 25 real-time GPU filters ported to Unity HLSL shaders and Compute Shaders with no native C++ G'MIC runtime dependencies. Post-processing attaches to the game's main camera and automatically bypasses `MAIN_MENU` so menus remain cleanly readable.

Every filter exposes its own parameter menu with dynamic visibility, step snapping, and instant reset to defaults. Any numeric parameter can also be automated through the built-in Slider Animation Mode, which supports `Oscillate` (smooth sine wave), `Infinite Loop` (seamless wrap from Min to Max), and `Reverse Loop` (Max to Min) curves, configurable frequency in Hz, `Anim Min` and `Anim Max` bounds, and `Synchronize Freq` across active animated sliders.

To keep key sprites crisp, an overlay camera sits between `mainCamera` and `hudCamera` so excluded entities render cleanly without post-processing. The mod menu's side panel provides built-in toggles for **Disable Player** (covering the Knight as well as normal and Nail Art slashes) and **Disable Tiktik**, along with any custom rules loaded from `exclusions.json`. The side panel also offers **No FastNoise** to disable Hollow Knight's built-in screen grain pass, and **Experimental Shaders** to unlock experimental filters in the selector.

---

## Included Filters

### Color LUT

**Trigonometry LUT** (`test_sin_lut`) remaps RGB channels through `|sin|`, `|tan|`, or `|sec| - 1` oscillations with optional highlight preservation and blend intensity.

### Standard

**Pixelate** (`fx_pixelate`) averages `N×N` pixel blocks, **Cubism** (`fx_cubism`) scatters rotated textured squares with optional correlated random-walk animation (`Max Step`, `No-Repeat Steps`, and `Direction Persistence`), and **Cutout** (`fx_cutout`) reduces the frame into flat paper-cutout color layers using GPU K-Means, connected-component area filtering, and Jump Flooding (JFA) hole inpainting. **Array [Random Colors]** (`fx_array_color`) overlays randomized colored tiles with optional animation and random tile sizing.

For edge and contour extraction, **Edges** (`fx_edges`) computes gradient-norm edge distance maps using JFA Euclidean distance and GPU histogram equalization, **Gradient Norm** (`fx_gradient_norm`) visualizes gradient magnitude with a linearity curve and percentile cuts, and **Isophotes** (`fx_isophotes`) renders brightness contour lines in `Transparent` mode or region-averaged topographic bands in `Colors` mode.

Geometric and screen-space stylization effects include **Player Swirl** (`fx_player_swirl`), an aspect-corrected vortex centered on the Knight or screen center (`dist^2`, `dist^8 * 0.1`, or a custom exponent), and **Frame [Cube]** (`fx_frame_cube`), an analytic 3D perspective tunnel mapping the image onto inner cube walls. **Halftone Shapes** (`iain_halftone_shapes`) screens the frame with `Circle`, `Star`, `Triangle`, or `Heart` patterns supporting 4×4 oversampling, rotation, and twirl, while **3D Image Object** (`fx_imageobject3d`) projects the frame onto `Plane`, `Cube`, `Pyramid`, `Sphere`, `Torus`, `Gyroid`, `Weird`, `Cup`, or `Rubik` geometry with `Dots`, `Wireframe`, `Flat`, `Flat-Shaded`, `Gouraud`, or `Phong` shading.

Simulation and per-pixel filters include **Edges on Fire** (`fx_fire_edges`), which drives an animated flame simulation rising from detected edges, and **CRT Sub-Pixels** (`fx_gcd_crt`), which builds a 24×14 RGB phosphor sub-pixel lattice with mean-curvature flow, separable phosphor blur, an optional screen vignette, and histogram equalization. **Noise [Additive]** (`fx_noise`) injects `Gaussian`, `Uniform`, `Salt and Pepper`, or `Poisson` noise, and **Warp by Intensity** (`fx_warp_by_intensity`) displaces pixels according to their channel or Euclidean norm intensity across any supported color space.

### GPU Heavy

**Barbouillage Daub** (`samj_barbouillage_paint_daub`) combines painterly engraving, GPU histogram equalization, and anisotropic paint-daub smoothing with optional fractal plasma HSL remixing, while **Chalk It Up** (`samj_chalkitup`) pairs local luminance normalization and CIE Lab chroma boosting with JFA watershed segmentation, morphology, and chalk scatter. **UltraWarp++++** (`fx_ultrawarp4plus`) chains randomized plasma, watershed segmentation, quadtree decomposition, noise, iterative intensity warping, negation, and HSV scaling.

**Pack Ellipses** (`fx_pack_ellipses`) performs GPU SLIC contour analysis and multi-round conflict-free ellipse packing rendered via `DrawProceduralIndirect`. **Lava** (`fx_lava`) modulates fractal plasma by image norm with anisotropic flow, histogram equalization, and a `hot` colormap lookup, and **Stencil** (`fx_stencil`) runs iterative unsharp-mask contrast thresholding in `Black & White`, `RGB`, or shape-averaged `Color` modes.

### Experimental

Unlocked through the **Experimental Shaders** side-panel toggle, **Quadtree Variations** (`fx_quadtree`) performs adaptive GPU quadtree decomposition into `Squares`, `Sierpinski Design` triangles, or `Ellipse Painting`. **Vector Painting** (`fx_vector_painting`) segments regions by gradient direction with coherent temporal IIR stabilization, and **Oldschool 8bits** (`fx_8bits`) applies downscaled Otsu-dithered connected-component color quantization.

---

## Requirements & Installation

core.G'MIC requires Hollow Knight (`1.5.78+`) with the Modding API, **Satchel**, and a GPU supporting DirectX 11 / Shader Model 4.5+ and Compute Shaders; filters that rely on compute shaders display `[N/A]` if unsupported.

Installation is easiest through **Lumafly** or **Scarab**, which handle the Satchel dependency automatically. For manual installation, download the latest release archive from GitHub Releases, confirm **Satchel** is installed, and copy `core.GMIC.dll`, `LICENSE`, and `THIRD-PARTY-NOTICES.md` into `<Hollow Knight>/hollow_knight_Data/Managed/Mods/core.GMIC/`.

---

## Custom Entity Exclusions (`exclusions.json`)

On first run, an `exclusions.json` file is generated automatically next to `core.GMIC.dll` inside `Managed/Mods/core.GMIC/`. Open the `core.G'MIC` mod menu and click **Open Exclusion Settings** in the bottom-right corner to edit it. Copy an entry from `_Examples` into `Rules`, adjust `ExactNames`, `NameContains`, `SceneContains`, `IncludeChildren`, and `PollIntervalSeconds`, save the file, and press **Reload Exclusions** in-game to apply the new rules.

---

## Building from Source

Building requires the .NET SDK targeting `net472`, the Hollow Knight, Modding API, and Satchel assemblies, and Unity **2020.2.2f1** whenever `.shader`, `.compute`, or `.cginc` files are changed. To rebuild the shader AssetBundle, open `CoreGMIC_ShaderBuilder/` in Unity 2020.2.2f1, run **`CoreGMIC -> Build Windows Shader Bundle`**, and copy `CoreGMIC_ShaderBuilder/Assets/BundleOutput/win/gmicshaders` to `Assets/Build/win/gmicshaders`.

Next, copy `LocalBuildProperties_example.props` to `LocalBuildProperties.props`, configure your `ModdingAPI`, `VanillaFiles`, and `HollowKnightModsDirectory` paths, and run the shader validation and mod build commands:

```bash
dotnet build CoreGMIC_ShaderBuilder/CoreGMIC_ShaderBuilder.csproj
dotnet build core.GMIC.csproj
```

---

## Licensing & Credits

Unless noted otherwise, **core.G'MIC** is distributed under the **CeCILL Free Software License Agreement v2.1** — see [`LICENSE`](LICENSE-CeCILL_V2.1). As a strictly non-commercial exception, `src/Heavy/HalftoneShapesFilter.cs` and `CoreGMIC_ShaderBuilder/Assets/Shaders/GmicHalftoneShapes.shader` are ported from Iain Fergusson's `iain_halftone_shapes` (`gmic-community`) and remain governed by **CC BY-NC-SA 3.0 NZ**, requiring attribution to Iain Fergusson and prohibiting commercial distribution.

Full third-party copyright notices, upstream attributions (David Tschumperlé / GREYC CNRS, Joan Rake, Sylvie Alexandre / `samj`, Andy Kelday, Iain Fergusson, and Satchel), and CeCILL warranty disclaimers are listed in [`THIRD-PARTY-NOTICES.md`](LICENSE-THIRD-PARTY-NOTICES.md). Source code is publicly available at [Pikatyu8/core.G-MIC](https://github.com/Pikatyu8/core.G-MIC) in accordance with CeCILL v2.1 source disclosure terms.

---

## Internal API for Mod Developers

Other Hollow Knight mods can reference `core.GMIC.dll` (with `<Private>false</Private>`) to toggle shaders, switch filters, adjust or animate parameters, exclude custom sprites, or reuse core.G'MIC's shader bundle and GPU utilities at runtime.

### Switching and Toggling Filters (`CoreGMIC.Core.FilterManager`)

`PostProcessBridge` (attached to `GameCameras.instance.mainCamera`) checks `FilterManager.IsEnabled` and `FilterManager.ActiveFilter` every frame, automatically skipping post-processing while the game is in `MAIN_MENU`. You can enable or disable post-processing for the current session via `FilterManager.IsEnabled`, and persist the state if desired by also updating `CoreGMICMod.Settings.Enabled`. To activate a filter, call `FilterManager.SetActiveById(string filterId)` using any filter ID listed above (or `"none"` to turn off the active effect), or `FilterManager.SetActiveIndex(int index)` against `FilterManager.Filters`. Note that `SetActiveById` and `SetActiveIndex` also update `CoreGMICMod.Settings.SelectedFilterId`, and filters in `FilterCategory.Experimental` require `FilterManager.EnableExperimentalShaders` to be `true` before they can be activated. You can inspect `FilterManager.ActiveFilter`, `FilterManager.Filters`, and `FilterManager.GetFilterById(string filterId)` at any time to check `IsAvailable`, `Category`, or parameter definitions.

### Modifying Parameters and Refreshing the Menu (`FilterParameter`, `CoreGMIC.UI.ModMenu`)

Use `FilterManager.GetFilterParameter(string filterId, string paramKey)` (or iterate `filter.Parameters`) to retrieve a `FilterParameter`. Each parameter exposes `Key`, `Kind` (`Float`, `Int`, `Bool`, `Choice`, `Button`), `MinValue`, `MaxValue`, `DefaultValue`, `Step`, `Choices`, `BaseValue`, `Value`, `IntValue`, and `BoolValue`. Assigning `param.Value = newValue` automatically clamps and snaps the value to `Step` and `Kind`, updates `BaseValue`, and invokes the filter's internal setter. For `FilterParamKind.Button` parameters such as `"recompute"` on `fx_lava` and `fx_ultrawarp4plus`, call `param.InvokeButton()`. Call `FilterManager.SaveFilterParameters(filter)` to write changes into `CoreGMICMod.Settings`, `FilterManager.ResetFilterParameters(filter)` to restore defaults and clear animations, and `ModMenu.RefreshFromManager()` so the in-game menu reflects your changes immediately.

### Controlling Slider Animations (`CoreGMIC.Core.FilterAnimationManager`)

Numeric parameters (`Float` and `Int`) can be animated programmatically through `FilterAnimationManager`. Use `SetFilterAnimationEnabled(filter, true)` and `SetParamEnabled(filter, param, true)` to turn animation on, `SetParamMode(filterId, param, mode)` with `ParameterAnimationMode.Oscillate`, `Loop`, or `ReverseLoop` to select the curve, `SetParamFrequency(filter, param, hz)` to adjust speed, `SetParamMin` / `SetParamMax` to bound the sweep, `SetSynchronizeFreq(filter, true)` to lock frequencies across enabled parameters, and `ResetFilter(filter)` to clear animation state and restore `BaseValue`. While animation is enabled on a parameter, `FilterAnimationManager` drives its live `Value` every frame without overwriting its saved `BaseValue`.

```csharp
using CoreGMIC;
using CoreGMIC.Core;
using CoreGMIC.UI;

void EnableAnimatedSwirl()
{
    FilterManager.IsEnabled = true;
    FilterManager.SetActiveById("fx_player_swirl");

    IFilter swirl = FilterManager.GetFilterById("fx_player_swirl");
    FilterParameter mode = FilterManager.GetFilterParameter("fx_player_swirl", "mode");
    FilterParameter strength = FilterManager.GetFilterParameter("fx_player_swirl", "strength");

    if (mode != null)
    {
        mode.Value = 0; // Classic (dist^2)
    }

    if (swirl != null && strength != null)
    {
        FilterAnimationManager.SetFilterAnimationEnabled(swirl, true);
        FilterAnimationManager.SetParamEnabled(swirl, strength, true);
        FilterAnimationManager.SetParamMode(swirl.Id, strength, ParameterAnimationMode.Oscillate);
        FilterAnimationManager.SetParamMin(swirl.Id, strength, -3.0f);
        FilterAnimationManager.SetParamMax(swirl.Id, strength, 3.0f);
        FilterAnimationManager.SetParamFrequency(swirl, strength, 0.5f);
    }

    ModMenu.RefreshFromManager();
}

void DisableFilter()
{
    FilterManager.SetActiveById("none");
    ModMenu.RefreshFromManager();
}
```

### Registering Custom Filters & Reusing Shaders (`FilterBase`, `ShaderManager`, `CoreGMIC.Core`)

To integrate your own post-processing effect into the core.G'MIC menu and pipeline, subclass `FilterBase` (or implement `IFilter`), declare parameters in the constructor with `AddParameter(...)`, load materials or compute shaders in `Initialize()` via `TryCreateMaterial` / `TryLoadComputeShader` (or directly from the embedded `gmicshaders` AssetBundle via `ShaderManager.GetShader` and `ShaderManager.GetComputeShader`), and implement `Apply(RenderTexture source, RenderTexture destination)`. Override `SuppressFastNoise => true` on `FilterBase` if your effect needs Hollow Knight's `FastNoise` disabled while active (or toggle `CoreGMICMod.Settings.NoFastNoise` globally). Register your instance with `FilterManager.Register(filter)`; if `core.GMIC` has already finished `CoreGMICMod.Initialize()`, also call `filter.Initialize()`, `FilterManager.LoadFilterParameters(filter)`, and `ModMenu.RefreshFromManager()`.

Mods implementing custom shaders can also call core.G'MIC's GPU building blocks in `CoreGMIC.Core` directly—including `GpuBlur`, `GpuJfa`, `GpuNormalize`, `GpuChannelOps`, `GpuAnisoSmooth`, `GpuNorm`, `GpuGradientNorm`, `GpuNoise`, `GpuWarp`, `GpuStats`, `GpuWatershed`, `GpuShapeAverage`, `GpuQuadtree`, `GpuUtils`, and `PlasmaGenerator`, as well as `CoreGMIC.LUT.LutTextureGenerator` in `CoreGMIC.LUT`.

### Entity Exclusions & Menu Extensions (`EntityExclusionManager`, `ModMenu`)

Other mods can toggle built-in exclusions via `EntityExclusionManager.DisablePlayer`, `EntityExclusionManager.DisableTiktik`, or `EntityExclusionManager.SetEnabled(ruleId, enabled)` (using `EntityExclusionManager.PlayerRuleId` or `EntityExclusionManager.TiktikRuleId`), and register dynamic `ExclusionRule` instances via `EntityExclusionManager.RegisterRule` and `UnregisterRule` (calling `rule.AddRenderer` or `rule.AddRenderersInChildren` inside the rule's refresh callback, or triggering `EntityExclusionManager.RefreshAll()`). To add custom utility buttons to the bottom-right corner of the `core.G'MIC` settings screen, call `ModMenu.RegisterCornerButton(id, labelFunc, onSubmit, isVisible)` and remove them later with `ModMenu.UnregisterCornerButton(id)`.