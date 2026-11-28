# core.G'MIC

A Hollow Knight post-processing mod that brings real-time GPU ports of [G'MIC](https://gmic.eu) image filters, color LUTs, and stylization effects directly onto the game's main camera.

---

## Features

- **25 Real-Time GPU Filters** ported to Unity HLSL shaders and Compute Shaders with no native C++ G'MIC runtime dependencies.
- **Per-Filter Parameter Menus** with dynamic visibility, step snapping, and instant reset to defaults.
- **Slider Animation Mode** for any numeric parameter, supporting `Oscillate`, `Infinite Loop`, and `Reverse Loop` curves, configurable **Frequency (Hz)**, **Anim Min / Max** bounds, and **Synchronize Freq** across active animated sliders.
- **Entity Exclusions** rendered cleanly via an overlay camera between `mainCamera` and `hudCamera`, including built-in toggles for **Disable Player** (Knight + nail/nail-art slashes) and **Disable Tiktik**, plus custom `exclusions.json` rules managed with **Open Exclusion Settings** and **Reload Exclusions**.
- **Side-Panel Toggles** for **No FastNoise** (disables Hollow Knight's built-in screen grain pass) and **Experimental Shaders** (unlocks experimental filters in the selector).
- **Main Menu Safe** behavior that automatically bypasses `MAIN_MENU` so menus stay readable.

---

## Included Filters

**Performance Note:** Filters in the **GPU Heavy** category are demanding and may reduce framerates on modest GPUs. Standard filters can also cause lag under unusual or extreme settings (such as high iteration counts, large radii, or heavy multi-pass configurations).

### Color LUT

- **Trigonometry LUT** — RGB channel mapping via `|sin|`, `|tan|`, or `|sec| - 1` oscillations.

### Standard

- **Pixelate** — Spatial `N×N` pixel block averaging.
- **Cubism** — Randomized rotated textured squares with optional correlated random-walk animation (`Max Step`, `No-Repeat Steps`, `Direction Persistence`).
- **Cutout** — Paper-cutout color quantization via GPU K-Means, connected-component area filtering, and Jump Flooding (JFA) hole inpainting.
- **Array [Random Colors]** — Grid overlay of randomized colored tiles (static or animated, uniform or random tile sizes).
- **Edges** — Gradient-norm edge extraction using JFA Euclidean distance and GPU histogram equalization.
- **Gradient Norm** — Magnitude of image gradients with linearity curve and percentile cuts.
- **Isophotes** — Brightness contour lines (`Transparent`) or region-averaged topographic bands (`Colors`).
- **Player Swirl** — Aspect-corrected swirl centered on the Knight or screen center (`dist^2`, `dist^8 * 0.1`, or custom power).
- **Frame [Cube]** — Analytic 3D perspective tunnel mapping the frame onto inner cube faces.
- **Halftone Shapes** — Patterned halftone screening (`Circle`, `Star`, `Triangle`, `Heart`) with 4×4 oversampling, rotation, and twirl.
- **3D Image Object** — Maps the frame onto shaded 3D geometry (`Plane`, `Cube`, `Pyramid`, `Sphere`, `Torus`, `Gyroid`, `Weird`, `Cup`, `Rubik`) with `Dots`, `Wireframe`, `Flat`, `Flat-Shaded`, `Gouraud`, and `Phong` rendering.
- **Edges on Fire** — Real-time animated flame simulation rising from image edges.
- **CRT Sub-Pixels** — 24×14 RGB phosphor sub-pixel lattice with mean-curvature flow, anisotropic phosphor blur, optional screen border, and histogram equalization.
- **Noise [Additive]** — `Gaussian`, `Uniform`, `Salt and Pepper`, and `Poisson` noise in any supported color space.
- **Warp by Intensity** — Displaces pixels based on their own channel or Euclidean norm intensity in any supported color space.

### GPU Heavy

- **Barbouillage Daub** — Painterly engraving, GPU histogram equalization, and anisotropic paint-daub smoothing with optional fractal plasma HSL remix.
- **Chalk It Up** — Local luminance normalization, anisotropic smoothing, CIE Lab chroma boost, JFA watershed segmentation, morphology, and chalk spread.
- **UltraWarp++++** — Multi-iteration randomized pipeline combining plasma, watershed, quadtree, noise, intensity-warp, negation, and HSV scaling.
- **Pack Ellipses** — GPU SLIC contour analysis and multi-round conflict-free ellipse packing rendered via `DrawProceduralIndirect`.
- **Lava** — Fractal plasma modulated by image norm, anisotropic flow, histogram equalization, and `hot` colormap lookup.
- **Stencil** — Iterative unsharp-mask contrast stencil in `Black & White`, `RGB`, or shape-averaged `Color` modes.

### Experimental *(enable via side panel)*

- **Quadtree Variations** — Adaptive GPU quadtree decomposition (`Squares`, `Sierpinski Design`, `Ellipse Painting`).
- **Vector Painting** — Gradient-direction region segmentation with coherent temporal IIR stabilization.
- **Oldschool 8bits** — Downscaled Otsu-dithered connected-component color quantization.

---

## Requirements & Installation

### Requirements

- **Hollow Knight** (`1.5.78+`) with the **Modding API**
- **Satchel**
- A GPU supporting **DirectX 11 / Shader Model 4.5+** and **Compute Shaders** (filters requiring compute shaders will show `[N/A]` if unsupported)

### Installation

**Mod Manager *(Recommended)*:** Install **core.G'MIC** directly from **Lumafly** or **Scarab**.

**Manual Installation:**

1. Download the latest release `.zip` from GitHub Releases.
2. Copy the archive contents (`core.GMIC.dll`, `LICENSE`, and `THIRD-PARTY-NOTICES.md`) into `<Hollow Knight>/hollow_knight_Data/Managed/Mods/core.GMIC/`.

---

## Custom Entity Exclusions (`exclusions.json`)

An `exclusions.json` file is generated automatically in the mod folder (`Managed/Mods/core.GMIC/exclusions.json`) on first run.

1. Open the `core.G'MIC` mod menu and click **Open Exclusion Settings** (in the bottom-right corner).
2. Copy an entry from `_Examples` into `Rules` and customize `ExactNames`, `NameContains`, `SceneContains`, `IncludeChildren`, and `PollIntervalSeconds`.
3. Save `exclusions.json` and click **Reload Exclusions** in-game.

---

## Building from Source

### Prerequisites

- .NET SDK (targeting `net472`)
- Unity **2020.2.2f1** (only needed when modifying `.shader`, `.compute`, or `.cginc` files)
- Hollow Knight + Modding API + Satchel assemblies

### 1. Rebuild the Shader AssetBundle *(if shaders were modified)*

1. Open `CoreGMIC_ShaderBuilder/` in **Unity 2020.2.2f1**.
2. Run menu item **`CoreGMIC -> Build Windows Shader Bundle`**.
3. Copy `CoreGMIC_ShaderBuilder/Assets/BundleOutput/win/gmicshaders` to `Assets/Build/win/gmicshaders`.

### 2. Configure Local Paths & Compile

1. Copy `LocalBuildProperties_example.props` to `LocalBuildProperties.props` and set your `ModdingAPI`, `VanillaFiles`, and `HollowKnightModsDirectory` paths.
2. Run the shader validation and mod build commands below.

```bash
dotnet build CoreGMIC_ShaderBuilder/CoreGMIC_ShaderBuilder.csproj
dotnet build core.GMIC.csproj
```

---

## Licensing & Credits

- Unless noted otherwise, **core.G'MIC** is distributed under the **CeCILL Free Software License Agreement v2.1** — see [`LICENSE`](LICENSE-CeCILL_V2.1).
- **Non-Commercial Exception:** `src/Heavy/HalftoneShapesFilter.cs` and `CoreGMIC_ShaderBuilder/Assets/Shaders/GmicHalftoneShapes.shader` are ported from Iain Fergusson's `iain_halftone_shapes` (`gmic-community`) and remain under **CC BY-NC-SA 3.0 NZ** (strictly non-commercial).
- Full third-party copyright notices, upstream attributions (David Tschumperlé / GREYC CNRS, Joan Rake, Sylvie Alexandre / `samj`, Andy Kelday, Iain Fergusson, Satchel), and CeCILL warranty disclaimers are listed in [`THIRD-PARTY-NOTICES.md`](LICENSE-THIRD-PARTY-NOTICES.md).
- Source code is publicly available at [Pikatyu8/core.G-MIC](https://github.com/Pikatyu8/core.G-MIC) in accordance with CeCILL v2.1 source disclosure terms.

---

## Internal API for Mod Developers

Other Hollow Knight mods can reference `core.GMIC.dll` (with `<Private>false</Private>`) to toggle post-processing, switch active filters, configure or animate parameters, exclude custom objects, or reuse core.G'MIC's shader bundle and GPU utilities at runtime. `PostProcessBridge` (attached to `GameCameras.instance.mainCamera`) checks `FilterManager.IsEnabled` and `FilterManager.ActiveFilter` on every frame and automatically bypasses rendering during `MAIN_MENU`.

### Filter & Parameter Control

| Member | Type / Signature | Purpose |
| --- | --- | --- |
| `FilterManager.IsEnabled` | `bool` | Master runtime toggle checked by `PostProcessBridge` (also set `CoreGMICMod.Settings.Enabled` to persist). |
| `FilterManager.EnableExperimentalShaders` | `bool` | Allows activating `FilterCategory.Experimental` filters (persisted); clears an active experimental filter when set to `false`. |
| `FilterManager.Filters` | `IReadOnlyList<IFilter>` | All registered filters sorted by `FilterCategory`. |
| `FilterManager.ActiveFilter` | `IFilter` | Currently active filter instance, or `null` when off. |
| `FilterManager.ActiveFilterIndex` | `int` | Index of the active filter in `FilterManager.Filters`, or `-1`. |
| `FilterManager.SetActiveById` | `(string filterId)` | Activates a filter by ID (use `"none"` to turn off); also updates `CoreGMICMod.Settings.SelectedFilterId`. |
| `FilterManager.SetActiveIndex` | `(int index)` | Activates a filter by index (`-1` turns off). |
| `FilterManager.GetFilterById` | `IFilter (string filterId)` | Returns a registered filter by ID. |
| `FilterManager.GetFilterParameter` | `FilterParameter (string filterId, string paramKey)` | Looks up a parameter on a filter by filter ID and parameter key. |
| `FilterParameter.Value` | `float` | Clamps and snaps to `Step` and `Kind`, updates `BaseValue`, and invokes the filter's setter immediately. |
| `FilterParameter.InvokeButton` | `void ()` | Triggers a `FilterParamKind.Button` parameter (such as `"recompute"`). |
| `FilterManager.SaveFilterParameters` | `(IFilter filter)` | Saves current parameter `BaseValue`s to `CoreGMICMod.Settings`. |
| `FilterManager.ResetFilterParameters` | `(IFilter filter)` | Resets all parameters and animations on `filter` to defaults and saves. |
| `CoreGMICMod.Settings.NoFastNoise` | `bool` | Suppresses Hollow Knight's built-in `FastNoise` screen grain component. |
| `ModMenu.RefreshFromManager` | `void ()` | Updates the in-game menu and side panels after external state changes (safe no-op if the menu is not built yet). |

### Slider Animation API (`CoreGMIC.Core.FilterAnimationManager`)

While animation is enabled on a numeric parameter (`FilterParamKind.Float` or `FilterParamKind.Int`), `FilterAnimationManager` drives its live `Value` every frame inside `PostProcessBridge.OnRenderImage` without overwriting its stored `BaseValue`.

UI loop mode mapping: **Oscillate** → `ParameterAnimationMode.Oscillate` (`0`), **Infinite Loop** → `ParameterAnimationMode.Loop` (`1`), **Reverse Loop** → `ParameterAnimationMode.ReverseLoop` (`2`).

| Method | Parameters | Purpose |
| --- | --- | --- |
| `SetFilterAnimationEnabled` | `(IFilter filter, bool enabled)` | Enables or disables parameter animation for `filter`; restores `BaseValue`s when disabled. |
| `IsFilterAnimationEnabled` | `(string filterId)` | Checks whether animation mode is enabled on `filterId`. |
| `SetParamEnabled` | `(IFilter filter, FilterParameter param, bool enabled)` | Enables or disables animation for a specific numeric parameter. |
| `IsParamEnabled` | `(string filterId, FilterParameter param)` | Checks whether animation is enabled for `param`. |
| `SetParamMode` | `(string filterId, FilterParameter param, ParameterAnimationMode mode)` | Sets curve mode (`Oscillate`, `Loop`, or `ReverseLoop`). |
| `SetParamFrequency` | `(IFilter filter, FilterParameter param, float frequency)` | Sets oscillation frequency in Hz (updates all enabled parameters when `SynchronizeFreq` is on). |
| `SetParamMin` / `SetParamMax` | `(string filterId, FilterParameter param, float value)` | Sets animation sweep bounds clamped to `[param.MinValue, param.MaxValue]`. |
| `SetSynchronizeFreq` | `(IFilter filter, bool enabled)` | Synchronizes frequencies across all enabled animated parameters of `filter`. |
| `ResetFilter` | `(IFilter filter)` | Clears all animation settings for `filter` and restores `BaseValue`s. |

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

### Built-in Filter IDs and Parameter Keys

All built-in filters can also be inspected dynamically at runtime via `FilterManager.Filters` and `filter.Parameters` (`Key`, `Kind`, `MinValue`, `MaxValue`, `DefaultValue`, `Step`, `Choices`).

| Filter ID | Display Name | Category | Parameter Keys |
| --- | --- | --- | --- |
| `test_sin_lut` | Trigonometry LUT | `Lut` | `trig_mode`, `sin_osc`, `tan_osc`, `sec_osc`, `force_white`, `intensity` |
| `fx_pixelate` | Pixelate | `Standard` | `block_size` |
| `fx_cubism` | Cubism | `Standard` | `iterations`, `density`, `thickness`, `angle`, `opacity`, `smoothness`, `animate`, `drift_radius`, `history_steps`, `persistence`, `step_rate` |
| `fx_cutout` | Cutout | `Standard` | `num_levels`, `edge_simplicity`, `edge_fidelity`, `normalize` |
| `fx_array_color` | Array [Random Colors] | `Standard` | `x_tiles`, `y_tiles`, `opacity`, `animate`, `update_rate`, `random_sizes` |
| `fx_edges` | Edges | `Standard` | `smoothness`, `threshold`, `negative_colors` |
| `fx_gradient_norm` | Gradient Norm | `Standard` | `smoothness`, `linearity`, `min_threshold`, `max_threshold`, `negative_colors` |
| `fx_isophotes` | Isophotes | `Standard` | `levels`, `smoothness`, `filling` |
| `fx_player_swirl` | Player Swirl | `Standard` | `mode`, `strength`, `exponent`, `center_mode`, `boundary` |
| `fx_frame_cube` | Frame [Cube] | `Standard` | `depth`, `center_x`, `center_y`, `orient_left`, `orient_right`, `orient_up`, `orient_down` |
| `iain_halftone_shapes` | Halftone Shapes | `Standard` | `scale`, `negative`, `shape`, `oversample`, `warp_it`, `rotate`, `twirl` |
| `fx_imageobject3d` | 3D Image Object | `Standard` | `type`, `match_screen`, `width`, `height`, `size`, `x_angle`, `y_angle`, `z_angle`, `fov`, `x_light`, `y_light`, `z_light`, `spec_lightness`, `spec_shininess`, `rendering`, `antialiasing` |
| `fx_fire_edges` | Edges on Fire | `Standard` | `edges`, `attenuation`, `smoothness`, `threshold`, `starting_frame`, `frame_skip`, `step_rate` |
| `fx_gcd_crt` | CRT Sub-Pixels | `Standard` | `horiz_blur`, `vert_blur`, `screen_border`, `equalize` |
| `fx_noise` | Noise [Additive] | `Standard` | `amplitude`, `noise_type`, `channels`, `value_action`, `animate` |
| `fx_warp_by_intensity` | Warp by Intensity | `Standard` | `x_factor`, `y_factor`, `x_offset`, `y_offset`, `correlated`, `interpolation`, `boundary`, `channels` |
| `samj_barbouillage_paint_daub` | Barbouillage Daub | `Heavy` | `iterations`, `amplitude`, `sharpness`, `anisotropy`, `sigma`, `dl`, `equalize`, `plasma`, `scale_plasma` |
| `samj_chalkitup` | Chalk It Up | `Heavy` | `abstraction`, `details_scale`, `color`, `smoothness`, `sharpen_shades`, `action`, `size`, `invert_colors`, `shape`, `channel_morpho`, `x_variations`, `y_variations`, `channel_spread` |
| `fx_ultrawarp4plus` | UltraWarp++++ | `Heavy` | 54 parameters (including `recompute`, `plasma_texture`, `segmentation`, `blur`, `quadtree`, `noise_type`, `warp_iterations`, `warp_intensity`, `overall_channels`, `global_hue_shift` — inspect `filter.Parameters`) |
| `fx_pack_ellipses` | Pack Ellipses | `Heavy` | `min_radius`, `max_radius`, `radius_dilation`, `min_isotropy`, `max_isotropy`, `isotropy_levels`, `orientation`, `region_analysis`, `bg_r`, `bg_g`, `bg_b`, `bg_a`, `render_factor` |
| `fx_lava` | Lava | `Heavy` | `recompute`, `perturbation`, `smoothness`, `scale`, `sharpness` |
| `fx_stencil` | Stencil | `Heavy` | `radius`, `smoothness`, `iterations`, `aliasing`, `stencil_type`, `transparency` |
| `fx_quadtree` | Quadtree Variations | `Experimental` | `mode`, `precision`, `homogeneity`, `outline`, `radius1`, `radius2`, `anisotropy`, `only_leaves` |
| `fx_vector_painting` | Vector Painting | `Experimental` | `details`, `color_threshold`, `min_alpha` |
| `fx_8bits` | Oldschool 8bits | `Experimental` | `scale`, `dithering`, `levels` |

### Custom Filters, Shaders & GPU Primitives

To register a custom filter, subclass `FilterBase` (or implement `IFilter`), declare parameters in the constructor via `AddParameter(...)`, load shaders inside `Initialize()` with `TryCreateMaterial` / `TryLoadComputeShader`, and implement `Apply(RenderTexture source, RenderTexture destination)`. Override `SuppressFastNoise => true` if the effect should disable Hollow Knight's `FastNoise` while active. Because `CoreGMICMod.Initialize()` invokes `FilterManager.InitializeAll()` once at startup, mods registering a filter afterwards should call `FilterManager.Register(filter)`, `filter.Initialize()`, `FilterManager.LoadFilterParameters(filter)`, and `ModMenu.RefreshFromManager()`.

| Class / Member | Namespace | Purpose |
| --- | --- | --- |
| `FilterBase` / `IFilter` | `CoreGMIC.Core` | Base class and interface for custom filters (`AddParameter`, `TryCreateMaterial`, `TryLoadComputeShader`, `Apply`, `SuppressFastNoise`). |
| `FilterManager.Register(filter)` | `CoreGMIC.Core` | Registers a custom `IFilter` instance into `FilterManager.Filters` (ignores duplicate `Id`). |
| `FilterManager.LoadFilterParameters(filter)` | `CoreGMIC.Core` | Applies previously saved values from `CoreGMICMod.Settings` onto `filter`. |
| `ShaderManager` | `CoreGMIC.Core` | `GetShader(name)` (`"CoreGMIC/..."`) and `GetComputeShader(name)` (`"GmicStats"`, `"GmicShapeAverage"`, `"GmicCutout"`, `"GmicCubismStep"`, `"GmicPackEllipses"`) from the embedded `gmicshaders` bundle. |
| `GpuBlur` | `CoreGMIC.Core` | Separable Gaussian blur (`Blur`, `BlurSeparable`, `BlurInPlace`) with pyramid downsampling for large sigmas. |
| `GpuJfa` | `CoreGMIC.Core` | Euclidean Jump Flooding (`Run`, `ResolveDistance`). |
| `GpuNormalize` | `CoreGMIC.Core` | GPU min/max range normalization (`Normalize`) and `[0, 1]` clamping (`Cut01`). |
| `GpuChannelOps` | `CoreGMIC.Core` | Color-space encoding and per-channel pipeline wrapper (`ApplyInChannelSpace`, `Encode`, `DecodeAndMerge`, `ChannelChoices`). |
| `GpuAnisoSmooth` | `CoreGMIC.Core` | Structure tensor computation (`ComputeStructureTensor`) and curved-streamline LIC anisotropic smoothing (`Smooth`, `SmoothPasses`). |
| `GpuNorm` / `GpuGradientNorm` | `CoreGMIC.Core` | Per-pixel RGB Euclidean norm and centered gradient norm. |
| `GpuNoise` / `GpuWarp` | `CoreGMIC.Core` | Procedural noise (`Gaussian`, `Uniform`, `Salt and Pepper`, `Poisson`) and intensity-driven displacement warping. |
| `GpuStats` | `CoreGMIC.Core` | Compute-shader min/max reduction, per-channel min/max, 256-bin histogram CDF, and Otsu thresholding with optional temporal smoothing. |
| `GpuWatershed` / `GpuShapeAverage` / `GpuQuadtree` | `CoreGMIC.Core` | JFA geodesic watershed segmentation, 4-connected region averaging, and adaptive quadtree decomposition. |
| `GpuUtils` / `PlasmaGenerator` / `LutTextureGenerator` | `CoreGMIC.Core`, `CoreGMIC.LUT` | Temporary `RenderTexture` / `ComputeBuffer` helpers, Diamond-Square plasma generation, and 3D LUT strip generation. |

### Entity Exclusions & Menu Extensions

| Member | Parameters / Type | Purpose |
| --- | --- | --- |
| `EntityExclusionManager.DisablePlayer` | `bool` | Gets or sets the built-in `"player"` exclusion rule. |
| `EntityExclusionManager.DisableTiktik` | `bool` | Gets or sets the built-in `"tiktik"` exclusion rule. |
| `EntityExclusionManager.SetEnabled` / `IsEnabled` | `(string ruleId, bool enabled)` / `(string ruleId)` | Enables or queries any built-in, JSON, or custom exclusion rule and updates `CoreGMICMod.Settings`. |
| `EntityExclusionManager.RegisterRule` / `UnregisterRule` | `(ExclusionRule rule)` / `(string ruleId)` | Registers or removes a custom `ExclusionRule` whose refresh callback adds renderers via `AddRenderer` or `AddRenderersInChildren`. |
| `EntityExclusionManager.RefreshAll` | `void ()` | Re-runs renderer collection across all registered exclusion rules. |
| `EntityExclusionManager.ReloadJsonRules` | `(bool applyJsonEnabledState)` | Reloads rules from `exclusions.json`. |
| `ModMenu.RegisterCornerButton` | `(string id, Func<string> label, Action onSubmit, Func<bool> isVisible = null)` | Adds or updates a custom button in the bottom-right panel of the `core.G'MIC` menu. |
| `ModMenu.UnregisterCornerButton` | `(string id)` | Removes a custom corner button by ID. |