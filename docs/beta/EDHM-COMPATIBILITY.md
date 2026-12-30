# Cloudwright + EDHM + ED-UP (DX11)
DX11 compatibility beta. Verified against the supplied EDHM Odyssey v23.00 install files in an isolated game folder. EDHM, Cloudwright and ED-UP are separate downloads; EDHM and ED-UP are not bundled.

## Installation order

1. Close Elite, Cloudwright, and EDHM UI. If ED-UP is installed, uninstall it with its launcher, retaining settings if offered. If Cloudwright is installed without EDHM, uninstall Cloudwright using the matching ED-UP-compatible app after removing ED-UP.
2. Install EDHM through its official installer/UI. Make sure the current Odyssey EDHM works first. Close Elite and EDHM UI again.
3. Extract this entire Cloudwright ZIP. Launch Cloudwright.exe, open Game, and choose Install. Cloudwright backs up EDHM's loader and d3dx.ini, preserves its shader files and profile, and uses a shared patched 3DMigoto with live theme refresh.
4. Optional: install ED-UP 0.25.2 (DX11) through its launcher. Select the VR-capable installation if you play in VR, or flat only for flat-screen play. Its real_dll must point to the renamed Cloudwright loader (often d3d11_edhm.dll). Do not enable 2DMigoto or XeSS Frame Generation. For ED-UP settings see ED-UP-COMPATIBILITY.md.
5. Start Elite and Cloudwright. Start EDHM UI for theme changes only. Check HUD colours and weather together, then change a theme while playing. The shared loader watches EDHM's theme notification file and reloads after changes settle. A reload can briefly pause rendering. Test ED-UP temporal upscaling only after confirming both mods work without it.

If EDHM and Cloudwright are already installed in this order and ED-UP has chained Cloudwright, close all apps and choose Game > Update in this build.

## Updating or removing

Use EDHM UI to change themes, not to install, update, repair, disable, or uninstall EDHM while Cloudwright owns the shared loader. Those operations can overwrite or delete the shared DLL and config. To update EDHM or remove a combined setup, close Elite and both apps, uninstall ED-UP first if present, then uninstall Cloudwright from Game. This puts the original EDHM DLL and config back. Update EDHM if needed, reinstall Cloudwright, then reinstall ED-UP. Do not manually swap DLLs or use earlier Cloudwright installers while ED-UP owns the root loader.

## Limits

The tested stock EDHM shader set has no replacement hashes that overlap Cloudwright's. Other modified shader packs may conflict; Cloudwright leaves foreign replacements untouched instead of overwriting them. The combined configuration loaded all 35 Cloudwright shader caches in a Direct3D test, and the EDHM theme notification caused one debounced config reload with weather parameters restored. Installer and rollback tests use isolated game folders. The project maintainer has tested the combined setup in VR with ED-UP and EDHM. Other upscaling modes, headsets and third-party themes have not all been validated. Native EDUP-next DX12 is not supported.

EDHM: https://github.com/BlueMystical/EDHM_UI
ED-UP: https://github.com/characterecho-sean/ed-unofficial-patch

Beta.61 isolates weather and terrain depth by eye. Packed, array and multisampled scene target layouts remain unsupported.
