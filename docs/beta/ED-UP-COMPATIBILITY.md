# Cloudwright + ED-UP: DX11 compatibility

If using EDHM too, follow [EDHM-COMPATIBILITY.md](EDHM-COMPATIBILITY.md) first. The order is EDHM, then Cloudwright, then ED-UP.

This build retains Cloudwright's weather and precipitation fixes and adds support for updating a Cloudwright loader that ED-UP has renamed. It does not implement ED-UP's native DX12 plugin interface. The beta.47-edup.1 flight confirmed the DLL chain, but ED-UP paused temporal AA when weather was enabled. This version keeps the original depth-stencil view attached during the four direct scene composites, with depth testing and depth/stencil writes disabled. The depth-view reference is verified in a Direct3D WARP fixture; Beta.61 has been tested in VR with EDHM and ED-UP by the project maintainer. Other upscaler and headset configurations may need additional testing. The accompanying 3DMigoto source archive includes this change, and 3dmigoto-edup-depth.patch applies after the original patch.


## Changes in beta.47-edup.3

- Scene selection accepts reduced game render targets when backed by matching scene depth or terrain data, including 65% and 50% scale at 1920 x 1080. Smaller auxiliary targets are excluded.
- The original depth attachment is retained for weather composites as in beta.47-edup.2.
- ED-UP 0.25.2 DX11 only. Native EDUP-next DX12 is not supported.
- Disable XeSS Frame Generation. It attempts to create its own DX12 swap chain, which conflicts with 3DMigoto. Use the non-frame-generation upscaling path.
- Turn off Elite's built-in anti-aliasing. First verify weather at 75% or 100% before checking 65% and 50% with temporal upscaling. Scene-scale changes passed offline checks. Verify the visual result at your chosen scale.
- This is the combined DX11 compatibility beta. The standard Cloudwright release remains the recommended version without ED-UP.

## Installation (Windows)

1. Close Elite and Cloudwright. Unpack the entire ZIP. Keep `3DMigoto` next to `Cloudwright.exe`.
2. If ED-UP is already installed without Cloudwright: use ED-UP's launcher to uninstall ED-UP, retaining its settings if offered. Install this Cloudwright build through **Game > Install**, then use ED-UP's launcher to install ED-UP again. Do not overwrite either DLL by hand. If Cloudwright is already installed with ED-UP's chain, use **Game > Update** in this compatibility build instead.
3. ED-UP's launcher should keep Cloudwright as a renamed loader (usually `d3d11_other.dll` or `d3d11_edhm.dll`) and leave its own `d3d11.dll` beside the game executable. Check that `advanced.real_dll` points to that renamed DLL in the ED-UP settings (`edup.ini`, formerly `edvr.ini`; a flat profile can override it in `edup-flat.ini` / `edvr-flat.ini`). The chain must not be set to `none` for the profile being tested. Do not enable ED-UP's optional 2DMigoto replacement; Cloudwright requires its own patched 3DMigoto.
4. Select ED-UP's VR-capable installation for VR, or flat only for flat-screen play. Start with temporal upscaling disabled if troubleshooting. Start Elite normally, then open Cloudwright. Verify both tools are active. Turn on **Game > Test effects** while near an atmospheric planet; check that clouds, rain and HUD all render correctly. Try Cloudwright Game > Picture quality (Performance, Balanced, Full or Auto), then enable ED-UP temporal upscaling one mode at a time. VR was tested with ED-UP and EDHM on Quest 2 using Virtual Desktop and DLAA. Other hardware and upscaler modes have not all been validated. Native DX12 is unsupported.
5. To remove Cloudwright, close Elite, use **Game > Uninstall** in this build, then run ED-UP's launcher **Repair** to refresh its chain. Do not use an earlier Cloudwright installer to update or uninstall while ED-UP owns the `d3d11.dll` slot. For a standalone rollback, first remove ED-UP through its launcher, then use the previous Cloudwright package.

## Reporting problems

If Elite fails to launch or the weather is missing, close it and keep `d3d11_log.txt` and ED-UP's logs (`edvr_logs` or `edup_logs`, if present). If the game launches but the effects look wrong, a Cloudwright weather capture and screenshot are useful. Include the ED-UP version, rendering mode and upscaler used.

ED-UP documentation: https://github.com/characterecho-sean/ed-unofficial-patch/wiki/Other-mods

## VR in beta.61

Weather depth and terrain inputs are matched per eye, avoiding the earlier stretched cockpit and mismatched eye resolution. Packed, array and multisampled scene target layouts remain unsupported.
