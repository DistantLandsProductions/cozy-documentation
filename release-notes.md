---
icon: quote-left
---

# Release Notes

## v4.1.6

* Fixed an issue that caused the MicroSplat integration to not display in the integrations window
* Fixed a few regressions in the volumetric cloud shadow shader
* Fixed an issue that caused the ambience and weather module to dirty the scene unnecessarily
* Added a render to cubemap feature

## v4.1.5

* Fixed an issue that left the CozyFrameData uninitialized at runtime
* Fixed an issue with the VFX Graph import helper
* Fixed scene leak issue with the FX system

## v4.1.4

* Cloud dome radius is now exposed for the volumetric clouds override
* FX block renderer will now no longer accept the URP defaults for a suitable renderer. You may need to re-complete this setup step
* The reflections module now supports spreading face rendering out over up to 6 frames
* Reflections rendering now occurs after a 1 frame delay
* Fixed a bug in the demo terrain that caused a warning on certain Unity versions on import
* Added a check to reimport VFX graphs when necessary
* MSAA is no longer applied to render passes
* Added a null ref check to the Audio FX
* Fixed broken test case

## v4.1.3

* Improved depth reprojection for the clouds
* Increased speed by which flares are blocked by the volumetric clouds

## v4.1.2

* Added a setup check to ensure that styles are copied correctly when setting up a project for the first time
* Fixed issue with volumetric cloud shadows
* Volumetric clouds no longer assign an empty resource when unused preventing a Render Graph error when toggled off
* Minor bug fixes

## v4.1.1

* Re-implemented reprojection for the voluemtric clouds
* Fixed a bug that caused some hardware to have flickering in the clouds based on texture mipmaps
* Fixed a bug that created minor ghosting artifacts when slowly moving the camera
* Improved cloud performance

## v4.1.0

#### Improved volumetric clouds

* Added new cohesion property to blend nearby clouds together
* Added new 3D noise placement
* Added new cloud lighting support using the new cloud light component
* Add your own custom clouds in the sky using the cloud volume component
* Fixed an issue that caused cloud edges to become noisy due to a lack of temporal accumulation for the depth texture
* Default clouds are significantly whiter than 4.0

#### Improved VFX

* Updated rain particle with new shaders
* Added support for shifting world origins for VFX

#### Bugfixes

* Fixed an issue that caused shaking in the demo vegetation shaders
* Shader variants are now saved locally in resources allowing for loading styles at runtime.
* Settings, preferences, and integrations are now stored locally in the assets folder to prevent overwriting settings when updating COZY 4.

#### Misc

* Updated wind module to pass a wind position out to the shader along with the wind direction
* Renderer feature more aggressively culls unused passes for better performance
* Added in-editor preview for VFX graphsFlares are blocked by clouds in edit-mode as well

## v4.0.9

* Resolved an issue that kept point caches from importing along with lightning VFX<br>

## v4.0.8

* Added integration for <a href="https://assetstore.unity.com/packages/tools/particles-effects/dynamic-stylized-water-all-in-one-stylized-water-system-431230#description" target="_blank">Dynamic Stylized Water</a>
* Increased default quality of volumetric clouds to reduce raymarching artifacts

## v4.0.7

* Fixed an issue with the additive fog shader functions (fixes water shader integrations)
* Cloud noise speed now moves based on a local time speed
* Fixed a bug that broke climate UI when changing month data
* Fixed a bug when using custom water solutions with COZY 4
* Fixed a bug that made tiling artifacts in the volumetric clouds on certain GPUs
* Fixed an issue with the atmosphere module on biomes

## v4.0.6

* Fixed bug with biome blending
* Fixed bug that prevented FX stopping when transitioning to a new weather instantly
* Added partial support for floating origin with VFX Graph support coming soon.

## v4.0.5

* Added list item for Stylized Water 3 integration
* Improved performance for volumetric fog froxel
* Fixed missing features in Reflections module
* Setup checks will now pass the renderer feature to all quality levels
* Fixed minor bugs with lightning and thunder
* Fixed a bug that made editor tests fail when the system was not using English
* Added offset parameters for the sky pitch and rotation so that these can be edited at runtime without leaking into your data
* Updated documentation links
* Minor bug fixes

## v4.0.4

* NEW: Added support for GigaLights. When GigaLights is installed, your sun and moon lights will automatically be replaced with their proprietary lighting system.
* Added save to profile function to the atmosphere module UI. Save your custom overrides to a new profile for easy assignment.
* Added "None" for weather initialization behavior. When selected, the editor preview weather will be selected as the starting profile
* Raised precision on shader graphs for better XR support
* Added custom eye-based TAA for clouds using XR
* Fixed minor bugs

## v4.0.3

Thank you for all of your wonderful comments, feedback, and bug reports for version 4 so far! It is only through your help that a lot of these small issues can be found and taken care of. Thanks for continuing to support Distant Lands and the development of COZY through this!

* (New!) Material keywords will now be stored on copies of the main shaders to prevent dirtying the change history with runtime changes
* Updated setup checks to include Unity 6.3 URP as a supported version
* Fixed a major bug with thunder audio source playing
* Updated renderer features to be better suited for VR/XR
* Fixed a missing reference with the demo
* Added setup checks for Visual Effects Graph package and FX Blocking renderer
* Fixed an issue that prevented the Buto integration from working properly
* Runtime Events are now serializable and can be saved
* Fixed an issue that prevented saving and loading certain data with the Save/Load methods
* Minor bug fixes

## v4.0.2

* Fixed an issue that prevented proper camera stacking with volumetric clouds
* Fixed an issue with the Zephyr integration at launch
* The wind module will now assign the wind zone automatically if a sibling has a wind zone component
* Lowered rotational threshold for volumetric cloud TAA

## v4.0.1

* Fixed a few issues when importing COZY 4 into Unity 6.3

## v4.0.0

### Overview

The fourth major update to COZY: Weather is finally here! This update brings many new features, quality-of-life changes, and performance improvements to the asset that you love.

### What’s New

#### Visual & Rendering Systems

* Raymarched Volumetric Clouds: Brand-new raymarched volumetric cloud system along with updated 2D cloud algorithms for better visuals, performance, and artistic freedom.
* Froxel-Based Volumetric Fog: Complete overhaul bringing realistic, high-performance froxel fog into your scenes.
* Screenspace Sunshafts: Dedicated screenspace sunshafts feature for dynamic atmosphere lighting.
* Renderer Feature Architecture: Moved from nested spheres to a Renderer Feature approach for seamless integration and rendering with Unity 7.
* VFX Graph Integration: Most particle systems (including stylized lightning effects) have been migrated to Unity's VFX Graph.
* Lighting Tweaks:
  * Added light quantization for the sun and moon to prevent light jitter.
  * Sun/moon minimum angles to ensure scenes never become unnaturally dark.
  * Two-tone fog and sky coloring for better depth perception.
  * Twinkling stars and constellation effects.
  * Moon lighting now reacts dynamically to active atmosphere modules and phases.

#### Gameplay & Functionality

* Lightning Attractor System: Summon lightning strikes on customizable `Lightning Attractor` components placed in your scene. Calls events on hit (e.g., set trees on fire, damage players, or trigger gameplay mechanics).
* Climate & Seasonal Data Model: Replaced simple animation curves with 4 distinct, interpolating seasons.
  * Tracks temperature, humidity, air pressure, UV index, and air quality with min/max bounds and daily offset modulators.
  * Split rain probabilities into stratiform rain chance (light rain) and convective rain chance (heavy rain).
* Track Point System: COZY is no longer forced to strictly follow the main camera. Use the new `Track Point` component to easily set anchor locations for VFX and biome calculations.
* Event System Overhaul: Retired the standalone Events Module in favor of module-native events and no-code Event Listener helper scripts.
  * Time Events: Static repeating patterns, runtime dynamic events, world-condition events (e.g., coldest day of the year, full moon, season start), and simple time triggers (minute/hour/day/year).
  * Weather & Ambience Events: Direct hooks for changing weather and ambient states.

#### Meridiem System

* Deeply integrated data storage architecture introduced across the entire asset:
  * `MeridiemDate`: Handles structured date storage (Month, Day, Year).
  * `MeridiemTime`: Supports exact AM/PM or Military time setting in both code and inspector (e.g., `11:59 PM`).
  * `MeridiemBlock`: Defines daytime blocks used for events, blocks, and transitions.
  * `MeridiemTimeDelta`: Represents duration lengths independent of clock rules.
  * `MeridiemEvent`: Defines calendar events executed by the Time Module.

#### Integrations System

* Integrations are moved into Project Settings rather than existing as scene modules.
* Automatically updates ShaderGraph files when needed.
* Includes dedicated developer documentation for writing custom integrations.

### Improvements & Tweaks

#### UX & Workflow Improvements

* Atmosphere Browser Workflow: Dedicated profile browser lets you quickly search, select, preview, and edit atmosphere styles on the fly.
* Updated COZY Home UX:
  * Interactive Widgets: Modify settings directly from the main view without navigating deep into individual modules. Support for multiple widgets per module and right-click visibility toggling.
  * Module Header Navigation: Module selection row remains fixed at the top of the editor for instant switching.
* Module-Specific Inspector UI Improvements:
  * Atmosphere: Clean modular layouts that automatically warn you if computation is being wasted on disabled/unused features.
  * Time: Integrated calendar view, AM/PM vs. military time toggle, and scheduled event tracker.
  * Weather & Forecasting: New forecast profile view identifying error states, showing sequence profiles, tracking lateral weather shifts (e.g., switching rain to snow when temperatures drop), and showing condition chances.

#### Localization

* True System Localization: Convert unit displays for time, temperature (°F/°C), pressure, and dates dynamically in the editor without altering or breaking underlying project data.

#### API & Codebase

* Interface-Driven Architecture: Modules now implement dedicated interfaces (`ITime`, `ICalendar`, `ICalendarEvents`, etc.) rather than hard-coded script references, enabling drop-in custom systems.
* Zero GC Allocation: Core runtime functions called per-frame are strictly garbage-free.

### Migration Notes

#### Deprecations & Removed Systems

* Interactions Module: Temporarily deprecated; a complete replacement will be created in the future.
* Habits & Plume Modules: Discontinued. Core functionality has been natively merged into the COZY 4 base package.
* Legacy Demo Scenes: Old demo assets have been removed and replaced with a modern demo suite.

#### API & Upgrade Steps

* No Backwards Compatibility: COZY 4 is a complete rewrite and cannot be automatically upgraded over COZY 3.
* Migration Requirement: You must fully delete the COZY 3 folder from your project before importing COZY 4.
