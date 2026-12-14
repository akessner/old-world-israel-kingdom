## Recommended Windows toolchain


1. **Unity Editor 6000.3.15f1** for the AssetBundle. This exact version is recorded by the working Ancient Rus Old World bundle in this workspace. Do not use the newest Unity version automatically.
	- Official release page: https://unity.com/releases/editor/whats-new/6000.3.15f1
	- Windows installer: https://download.unity3d.com/download_unity/c1aa84e375f6/Windows64EditorInstaller/UnitySetup64-6000.3.15f1.exe
	- Unity Hub/archive: https://unity.com/releases/editor/archive
2. **AssetRipper 2.0.0** for inspecting known-good Old World bundles, not for building the final bundle: https://github.com/AssetRipper/AssetRipper/releases/latest
3. **UABEA v8** for inspecting object types and serialized fields when debugging a bundle: https://github.com/nesrak1/UABEA/releases/latest
4. **UnityPy 1.25.4** for optional automated inspection/QA: https://pypi.org/project/UnityPy/
	- Install only if needed with `pip install UnityPy==1.25.4`.

GIMP 3.2.8 is a valid free alternative to Krita for compositing and color correction: https://www.gimp.org/downloads/. Blender is optional and is not required for a 2D painted background.

## Critical Old World requirement

Old World does not load a raw PNG as a character-selection asset. The final Unity bundle must contain a `TMP_SpriteAsset`, its material and shader, the texture, and the named sprite. A normal Unity `Sprite` alone is insufficient. The builder names each material `TextMeshPro/Sprite`, which lets Old World apply its local TMP shader; if Unity does not have the TMP sprite shader imported, the builder uses UGUI's `UI/Default` shader as the bundle placeholder.

Build these files with Unity 6000.3.15f1. The `BuildIsraelAssets.Build` editor command stages the five rendered PNGs from `Assets/source/rendered`, imports them as transparent single sprites, generates one `TMP_SpriteAsset` per image, and puts all five sprite assets and textures in the bundle:

- `Assets/israelassets`
- `Assets/israelassets.manifest`
- `CHARACTER_SELECT_JACOB`
- `CHARACTER_JACOB_ADULT`
- `CHARACTER_JACOB_TEEN`
- `CHARACTER_JACOB_SENIOR`
- `PORTRAIT_BACKGROUND_ISRAEL`

The mod must register the selection portrait as `ASSET_SPRITE_SHEET_CHARACTER_SELECT_JACOB`; the four portrait/background sheets must also be registered in `Infos/asset-add.xml`. Add the three Jacob age sheets to `SPRITE_GROUP_CHARACTER_PORTRAITS`, the background to `SPRITE_GROUP_CHARACTER_PORTRAIT_BACKGROUNDS`, and the selection portrait to `SPRITE_GROUP_CHARACTER_SELECT_BACKGROUNDS` in `Infos/spriteGroup-append.xml`.

Use the lookup paths `israelassets/<SPRITE_NAME>` for each sprite sheet. Build for Windows with `StandaloneWindows64`, keep the bundle dependencies empty if possible, and copy only the named bundle and named manifest into the mod. Do not copy Unity's root `AssetBundles.manifest`.