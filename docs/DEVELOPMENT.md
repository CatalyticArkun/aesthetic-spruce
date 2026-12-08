# Developing Aesthetic Spruce

Everything a contributor needs to build, run, change and test the app. Facts here were measured on
spruceOS 4.3.6 (Development nightly of 2026-09-04), 4.4.0 and 4.4.3 on the devices listed at the
end, and checked against the 4.5 source: base version 4.5.2 stable / 4.5.3 nightly, whose theme
loaders are byte-identical (PyUI reads the same layout from 4.3.0 to 4.5.3); where something is an
assumption it says so.

## 1. What the app is

- A LÖVE 11.5 (LuaJIT, Lua 5.1 semantics) application for aarch64 spruceOS handhelds. The runtime
  ships inside the app: `bin/love`, `lib/liblove-11.5.so`, `lib/libluajit-5.1.so.2` (the same build
  spruce bundles with its Moonlight app), plus `lib/fallback/` media libraries used only when the
  device rootfs lacks one.
- spruce launches apps by writing `cd <dir>; ./launch.sh` to `/tmp/cmd_to_run.sh` and exiting PyUI;
  `principal.sh` runs the file and restarts PyUI when we return. So the app owns the screen for its
  whole life, and "apply theme" is just writing the folder name into the `theme` key of the device's
  system json before exiting. No frontend restart command is needed.
- Output is a PyUI theme folder: `Themes/<name>/config.json` + `skin/` + `icons/` (640x480 base set),
  `config_<W>x<H>.json` + `skin_<W>x<H>/` + `icons_<W>x<H>/` for the device's native size, a `.ttf`,
  `preview.png`, `README.md`.

## 2. Repository map

| path | what |
|---|---|
| `src/main.lua` | LÖVE callbacks, crash handler (logs + returns to PyUI), autobuild/tour/screenshot hooks |
| `src/conf.lua` | window from `WIDTH`/`HEIGHT`/`ROTATION`, fullscreen desktop on device |
| `src/display.lua` | renders the logical frame into a canvas and rotates it on portrait panels (Miniloong, RG28XX, Zero28) and the upside-down XU20 (180) |
| `src/state.lua` | the theme model: `THEME_FIELDS`, `COLOR_FIELDS`, `exportTheme`/`importTheme`, defaults |
| `src/paths.lua` | every path, derived from the environment contract below |
| `src/theme_creator.lua` | the build pipeline (coroutine yielding progress) and `activateTheme` |
| `src/utils/skin_renderer.lua` | draws every `skin/*.png` from `src/spruce/pyui_assets.lua` rules at `src/spruce/skin_spec.lua` sizes |
| `src/utils/icon_renderer.lua` | draws `icons/<system>.png`, `icons/sel/`, `icons/app/` (glyph or letter tiles) |
| `src/utils/pyui_config.lua` | builds `config.json` / `config_<W>x<H>.json` from state |
| `src/utils/image_generator.lua` | canvases, gradient mesh, preview, `encodeCanvas` (alpha post-processing) |
| `src/spruce/` | `compat.lua` (version/loader check), `pyui_assets.lua`, `system_glyphs.lua` (families, names), `skin_spec.lua` (generated) |
| `src/screens/` | one module per screen; `main_menu.lua` is the hub, `spruce_options.lua`, `bars.lua`, `icons.lua`, `home_screen_layout.lua` are option screens |
| `src/ui/` | components (button, list, modal, slider, tab bar, header), controllers (input, focus), `theme_preview.lua` |
| `src/utils/{settings,presets,theme_file}.lua` | auto-restore and presets, one serializer |
| `src/gamepad_layout.lua`, `src/input.lua`, `src/ui/controllers/input_manager.lua` | input; see §6 |
| `src/autobuild.lua`, `src/tour.lua` | headless build and screen tour used for device tests |
| `src/presets/*.lua` | the built-in presets (theme-file format, §4) |
| `spruce/` | `launch.sh`, `config.json` (PyUI app manifest), `icon.png` |
| `assets/` | fonts (TTF + licences), Lucide/Kenney/Material SVGs; `assets/icons/png/` is generated and ignored |
| `utils/` | host tools: `generate_ui_icon_pngs.py`, `generate_skin_spec.py`, `check_lua_syntax.py`, `validate_theme.py` |
| `build.sh`, `dev_launch.sh` | package for the card; run on a workstation |
| `lib/fallback/PROVENANCE.md` | where each bundled library came from and its licence |

## 3. Environment contract

`spruce/launch.sh` sources spruce's `helperFunctions.sh` and exports, for `bin/love`:

| variable | meaning |
|---|---|
| `WIDTH`, `HEIGHT` | logical size (`DISPLAY_WIDTH` x `DISPLAY_HEIGHT`); landscape everywhere but the Zero40 (480x800) |
| `ROTATION` | `DISPLAY_ROTATION`; 90/270 makes the physical window portrait, 180 flips it (XU20); `display.lua` rotates |
| `ROOT_DIR` | the app folder; holds `userdata/` (settings, presets, logs, `last_crash.txt`) and `theme_working/` |
| `SOURCE_DIR` | `.aesthetic/`, the Lua tree love runs |
| `THEME_PRESETS_DIR` | built-in presets |
| `SPRUCE_THEMES_DIR` | `/mnt/SDCARD/Themes` |
| `SPRUCE_SYSTEM_JSON` | spruce's `$SYSTEM_JSON`, whose `theme` key names the active theme |
| `SPRUCE_PLATFORM`, `SPRUCE_VERSION`, `SPRUCE_VERSION_COMPLEX` | for the compatibility check |
| `AESTHETIC_SWAP_AB`, `AESTHETIC_SWAP_XY` | button-label remap per platform (§6) |
| `LD_LIBRARY_PATH` | `.aesthetic/lib` first, then the platform's path, then `.aesthetic/lib/fallback` last |
| `SDL_*` | per platform, mirroring `App/PyUI/launch.sh` (kmsdrm+alsa on Miniloong/RGB30; mali SDL and `SDL_JOYSTICK_DISABLE_UDEV=1` on Anbernic) |

Test hooks (any run): `AESTHETIC_AUTOBUILD=1` builds and quits (`AESTHETIC_PRESET=<name>` loads a preset
first, `AESTHETIC_AUTOAPPLY=1` also activates), `AESTHETIC_TOUR=1` visits every screen, presses
Right on the option screens and checks the state changed, `AESTHETIC_SCREENSHOT=/abs/path.png` grabs
the window after a second and quits, `AESTHETIC_COMPAT_WARN=1` makes the compatibility check warn
(the modal a card on an unsupported spruce release sees; a tour then covers that path too). `DEV=true` (set by `dev_launch.sh`) windows the app and points
the card paths at `.dev/`.

## 4. The theme model and how to add an option

`src/state.lua` declares every option once:

```lua
{ key = "showClock", type = "boolean", default = true }, -- in THEME_FIELDS
{ key = "background", default = "#1E40AF" },             -- in COLOR_FIELDS
```

`state.exportTheme()` / `state.importTheme(t)` are the only serialisation path; `utils/theme_file.lua`
writes and reads the Lua-table files used by both the settings file and presets:

```lua
return {
	themeName = "DMG", fontFamily = "Retro Pixel", homeScreenLayout = "Grid", systemIcons = false, ...
	colors = { background = "#9BBC0F", foreground = "#0F380F", ... },
	source = "built-in",
}
```

Unknown fields are ignored and missing ones take the default, so old presets keep loading.

To add an option:

1. Add the field to `THEME_FIELDS` (or `COLOR_FIELDS`).
2. Expose it on a screen. For a list of choices copy a row in `src/screens/spruce_options.lua`
   (`ROWS` table: key, label, option strings, `bool`/`minutes` mapping). Note the List/Button quirk
   in §6: read the value back from the button every frame; the list's cycle callback never fires.
3. Consume it: a config key goes in `utils/pyui_config.lua` (only keys PyUI reads, exact enum
   spellings), a visual change goes in `skin_renderer.lua` / `icon_renderer.lua`.
4. Update the built-in presets if the default is not what a preset should carry.
5. Add a `tour.lua` step (`{ screen = ..., press = "right", field = ... }`) so device runs check it.

## 5. The build pipeline

`theme_creator.createThemeCoroutine()` yields a progress string per step:

1. Clear `theme_working/`.
2. For each resolution (`paths.BASE_RESOLUTION`, plus the native one when different and SPRUCE has a
   skin set for it; all eight when
   `state.allResolutions`): render the skin, render the icons (if `systemIcons`, and only where
   SPRUCE keeps an `icons_<W>x<H>` set: at 480x800 and 720x480 PyUI reads `icons/`), write the config.
3. Copy the chosen TTF, render `preview.png` (640x480 with the theme name), write `README.md`.
4. `mv` the folder into `Themes/<sanitised name>` (next free `(n)` suffix), `sync`.

Every asset is written by `imageGenerator.encodePngRGBA` (8-bit RGBA, filter 0, zlib through
`love.data.compress`), never `ImageData:encode("png")`. LÖVE hands any image with 256 colours or
fewer to lodepng's palette path, and a theme built on a handheld hits that constantly: flat plates,
two-stop gradients, mono icons. Some device image loaders render those indexed files wrong — on a
Brick Pro a red-to-blue gradient came out red, black, blue, and `bg-title` lost the alpha it keeps
in a `tRNS` chunk, so the bar drew opaque. Host builds usually exceeded 256 colours and stayed
truecolour, which is why this only ever showed on device-built themes (fixed in 1.2.0).

Skin: `pyui_assets.lua` lists the ~47 assets PyUI actually reads (grep of every `"<name>.qoi|png"`
literal in `App/PyUI/main-ui`) with a `kind` (background, bar, plate, frame, panel, pictogram,
tile, empty) and options; `skin_spec.lua` gives each asset's size per resolution (regenerate it when spruce changes SPRUCE:
the 4.4.3 tree added the Zero 40's 480x800 set and `ic-cheevos-mark`, and 4.5.3 added art for
fbneo, fake08, vic20, coco, j2me and pc98 and resized the saturn, atomiswave and naomi tiles; Development
6861c2b56, 4.5.7, added the 720x540 set, loopy and the cheevos and zitch app tiles, deleted 34 assets
nothing read, and dropped the 480x800 and 720x480 icon sets that duplicated `icons/`; 4.6.0 and the 4.6.1 nightly left
SPRUCE as it was until Development b43e8baf9, 2026-11-18, added the 3DS and Gamate system art and the seven
`context-*` hint buttons; Development 155b8cd23, 4.7.1, added PC-88 art and 8cac67b6b widened the
720x720 `app_loading_*` frames), generated from
spruce's SPRUCE theme by `utils/generate_skin_spec.py` (regenerate when spruce changes SPRUCE).
Exceptions: `background` is always the full screen (PyUI's patcher rule; SPRUCE's own 1280x720 file
is 960x720), `icon-A-54`/`icon-B-54` are compact buttons (SPRUCE ships transparent 640x54 strips).

Bottom-bar hints: since Development b43e8baf9 PyUI draws `skin/context-<button>.png` (a, b, x, y,
start, select, menu) at its natural size before each hint label when a theme sets
`hint.contextbuttons: true`, and prints the bare label where a button image is missing (SPRUCE does
this; 683465aa4, d8b63744d). Generated themes do the same: `pyui_config.lua` writes a `hint` section
(theme font, size 25 at 640x480 times the font-size option, foreground colour, `contextbuttons`) and
the `button` kind in `skin_renderer.lua` draws each button at SPRUCE's size as a foreground circle
(face buttons) or pill (START/SELECT/MENU) with its label cut out in the theme font, composed on the
CPU so the capsule edge and the label are exact. Older PyUI reads no `hint` section and keeps
`icon-A-54`/`icon-B-54`, which are still emitted. `tests/test_skin_assets.py` pins the seven buttons
against SPRUCE's sizes.

Icons: `system_glyphs.lua` groups system ids into families (handheld, console, arcade, computer)
with one glyph each, `overrides` for engines and ports, `apps` for app icons, `names` for the
Letter style. `@handheld`, `@console` and `@tv` are drawn procedurally in `icon_renderer.lua`; every
other name is a PNG under `assets/icons/png/lucide/{glyph,ui}/`. Unknown ids get the controller.
The system tiles rendered are SPRUCE's icon list (`skin_spec.lua`) plus
`icon_renderer.EXTRA_SYSTEM_ICONS`, systems SPRUCE ships no art for (PC-FX since the Development
commit 54fbd0c69; COCO, J2ME and PC-98 left it when 4.5 added their art), at the common tile size; `EXTRA_APP_ICONS` does the same for apps
(ours and Songo#5). Ids are the basename of
the `icon` field in `Emu/<SYS>/config.json` or `App/<name>/config.json`.

The *SPRUCE Art* style (`systemIconStyle = "SPRUCE Art"`) takes each system's art from spruce's own
SPRUCE theme on the card (`paths.SPRUCE_REFERENCE_THEME`, `icons_<W>x<H>/` for the resolution, else
`icons/`; override with `SPRUCE_REFERENCE_THEME=<dir>` on a workstation) and redraws it as a two-tone
gradient map: luminance, stretched per icon, runs from the background colour (held back by
`ART_BG_HOLD` so silhouettes never vanish) to the foreground, flipped on light themes so light parts
stay light. *SPRUCE Mono* (`systemIconStyle = "SPRUCE Mono"`) reads the same art and shares that
normalisation, but writes the foreground colour on every pixel and puts the ramp in the alpha
channel instead, so the tile is one colour over whatever PyUI draws behind it (and transparent
pixels carry the foreground too, or scaling would fringe them).
Unselected tiles use SPRUCE's grey art at `ART_DIM` contrast, selected tiles its colour
art at full contrast. Systems without SPRUCE art (PC-FX) fall back to glyph tiles.

Composition rules learned from PyUI (`views/grid_view.py`, photos on device):

- PyUI draws the label under main-menu and system tiles at a fixed height, so tile plates occupy
  only the top square of the image and the band below stays transparent.
- Selection is the inverted tile; `bg-game-item-f` / `bg-game-item-single-f` (drawn behind the
  selected cell at 1.05x) are thin frames. Grid labels sit on the background, so
  `grid.selectedcolor` is the foreground; list rows sit on a filled plate, so `list.selectedcolor`
  is the background.
- App icons are filled plates with a background-coloured glyph so they survive on the filled
  selected row.
- `image_generator.encodeCanvas` un-premultiplies canvas pixels and writes the shape's colour into
  fully transparent pixels. Without that, PyUI's bilinear scaling drags black into every edge and
  rounded corner.

Icons are rasterised on the host: `utils/generate_ui_icon_pngs.py` (cairosvg) turns the SVG sets
into 128 px white masks under `assets/icons/png/`; `build.sh` runs it when missing. TÖVE, the
runtime SVG library upstream used, needs glibc 2.38 and is gone.

## 6. Input, display, and two quirks that bite

- **Button labels.** SDL's built-in gamepad maps are positional (bottom = "a"); most spruce
  handhelds print Nintendo labels (right = A). PyUI reads evdev with per-device tables
  (`App/PyUI/main-ui/devices/*mapping_provider*.py`); we export the same facts from `launch.sh` and
  `gamepad_layout.lua` maps "a" to the SDL name to poll. TrimUI, Flip: swap A/B and X/Y.
  Miniloong, Pixel2: swap A/B. Anbernic, RGB30, MagicX (Zero28, Zero40, XU20): none (spruce's own
  map strings are label-based; the MagicX cfgs export `a:b0`, BTN 304, the button labelled A).
  Getting this wrong makes A act as Back, which on the main menu exits the app.
- **Option screens poll their buttons.** `List:handleInput` hands Left/Right to the focused
  `Button`, which cycles its own option and reports handled, so `onItemOptionCycle` never fires.
  Every option screen reads `button:getCurrentOption()` back into state each frame.
- **Rotation.** On the Miniloong LÖVE sees 720x960; `display.lua` draws the 960x720 frame into a
  canvas (`stencil = true`, screens use stencils) and draws it rotated the way PyUI does
  (`display.py:960-1016`). Never call `love.graphics.reset()` inside draw code: it unbinds that canvas.
- The palette tab still uses the older `src/input.lua` poller; everything else uses
  `InputManager`. Both go through `gamepad_layout`.

## 7. Build, run, test

```
python3 -m pip install cairosvg lupa           # rasteriser + LuaJIT parser for the syntax check
python3 utils/check_lua_syntax.py              # every src/*.lua through LuaJIT 2.1's parser
./build.sh                                      # dist/sd-overlay/App/AestheticSpruce, _sd-overlay.zip, .7z
LOVE=/path/to/love ./dev_launch.sh 1280 720     # interactive on a workstation (keyboard map in src/input.lua)
AESTHETIC_AUTOBUILD=1 AESTHETIC_PRESET=dmg ./dev_launch.sh 1280 720
python3 utils/validate_theme.py .dev/Themes/DMG # dims vs SPRUCE, config keys PyUI reads, spruce's prebake --check
AESTHETIC_TOUR=1 ./dev_launch.sh 960 720        # ROTATION=270 in the env emulates the Miniloong
```

A LÖVE 11.5 AppImage works on Linux: extract it and point `LOVE` at `squashfs-root/AppRun`.
`validate_theme.py` runs spruce's `tools/theme/prebake-theme-resolution.py --check` when a spruceOS
checkout is available (`--spruce`, `--prebake`).

The 7z is built with `-mf=off`: spruce's on-device `7zr` cannot extract archives with the ARM64/BCJ
executable filters 7-Zip applies by default.

On a device (over SSH), the honest test is the same path PyUI uses:

```sh
/mnt/SDCARD/spruce/bin64/7zr x -y AestheticSpruce_vX.Y.Z.7z      # absolute path: the Flip's PATH lacks bin64
printf '#!/bin/sh\nexport AESTHETIC_TOUR=1\ncd /mnt/SDCARD/App/AestheticSpruce && ./launch.sh\n' > /tmp/cmd_to_run.sh
chmod +x /tmp/cmd_to_run.sh && killall MainUI                     # principal.sh runs it, then restarts PyUI
grep -E 'TOUR|CRASH|AUTOBUILD|COMPAT' App/AestheticSpruce/userdata/logs/*.log
```

`principal.sh` copies `cmd_to_run.sh` to `spruce/flags/lastgame.lock` (auto-resume); remove or restore
it afterwards. Keep `userdata/` across reinstalls if you want the logs. A crash writes
`userdata/last_crash.txt`, a line in spruce's log, and returns to PyUI on its own.

## 7a. Releases

Two manual GitHub Actions in `.github/workflows/`:

- **Nightly build** (`nightly.yml`): pick a ref; it stamps `version.prerelease` with
  `nightly.<date>.<sha>` (so the About screen and file names carry it), runs `build.sh`, uploads the
  archives as a workflow artifact and, unless `publish` is off, creates a pre-release tagged
  `nightly-<date>-<sha>` with the zip, the 7z and `SHA256SUMS.txt`.
- **Stable release** (`release.yml`): promotes a nightly to a stable release. The tag has to exist
  first, because a workflow token may not create a ref whose workflow files differ from the default
  branch's, which is exactly what pinning an older commit does (both `git push` and the Releases API
  refuse it). So:

  ```
  git fetch origin
  git tag -a v2.1.0 <nightly commit> -m "Aesthetic Spruce v2.1.0"
  git push origin v2.1.0
  ```

  then run the workflow with `version = 2.1.0` and the nightly tag. It checks the tag points at that
  nightly's commit, checks out the commit, sets `src/version.lua` to the clean version, rebuilds and
  publishes the release; `bump_main` also commits the version bump to `main` so later nightlies
  carry the new number. Add a `RELEASE_TOKEN` secret (a PAT with repo and workflow scope) and it
  creates the tag itself.

`build.sh` reads `version.prerelease` and writes `dist/SHA256SUMS.txt`, so local builds name their
files the same way.

## 8. Devices and libraries

Verified on hardware (tour + build, 2026-09-09, spruceOS 4.3.6 nightly): TrimUI Smart Pro S
(1280x720), TrimUI Brick Pro (1024x768), Miyoo Flip (640x480), Miniloong Pocket 1 (960x720
rotated), Anbernic RG35XX SP (`AnbernicXX640480NoStick`), an Anbernic 720x480 unit
(`AnbernicXX720480NoStick`). On spruceOS 4.4.0 (2026-09-12): Miyoo Flip, tour with the real
version check and with `AESTHETIC_COMPAT_WARN=1`, then build + apply against the real
`flip-system.json` (only the theme line changed). On spruceOS 4.4.3 (2026-09-27): MagicX Zero 28
(640x480; the panel is rotated in the kernel now, so `DISPLAY_ROTATION` is 0 and the app renders
upright without rotating anything itself) and MagicX Zero 40 (480x800 portrait, which builds its
own `skin_480x800` set), both tour + build + apply against the real system json. On spruceOS 4.5.3
nightly (2026-10-09, base version 4.5.2 stable / 4.5.3 nightly): MagicX Zero 28 (`192.168.68.85`)
and Zero 40 (`192.168.68.83`), installed from the 7z with the card's own `7zr`, tour OK on both with
no compatibility warning, then a headless build from a new preset each - RetroArch Dracula on the
Zero 28 (87 system tiles, the three bluetooth icons, screensaver widgets) and MinUI on the Zero 40
(base plus its native `skin_480x800`, no `icons/` because the preset turns system icons off).
Expected: Brick,
Smart Pro, Pixel2, other Anbernic RG XX, RGB30 and the MagicX XU20. On the
RGB30 spruce keeps the system json at `App/PyUI/config/rgb30-system.json`, which a Full spruce
update deletes, so the active theme falls back to SPRUCE (the theme folder is kept). Not supported:
A30 and the Mini family (32-bit).

MagicX: PyUI shows an app when its `devices` list names any token the device reports
(`get_device_names()`). The MagicX boards report their own name (`MAGICX_ZERO28`, `MAGICX_ZERO40`,
`MAGICX_XU20`) plus a family token: `MAGICX_A133P` up to 4.5.6, `OAKMOSS_A133P` since
#1937 (2026-11-01, first released in 4.6.0). `spruce/config.json` lists the three board names, which every version reports,
and keeps `MAGICX_A133P`; it does not list `OAKMOSS_A133P`, which would also show the app on the
untested Powkiddy V90S and V20. The Zero40 runs 480x800 portrait: SPRUCE has a skin set for it but
serves its icons from `icons/`, and the app lays itself out portrait. Their rootfs libraries (glibc,
the SDL2 in `/usr/magicx/lib`, the LÖVE media libraries) have not been measured.

oakMOSS Brick: the `BrickOakMOSS` platform (4.6.0) (`PLATFORM_PARENT=Brick`) reports `TRIMUI_BRICK`
too, so the app shows there. Its pad is TrimUI's own `trimui_inputd` "TRIMUI Player1" (045e:028e), as
on the stock Brick, so `spruce/launch.sh` puts it in the same both-swaps group. Not run on hardware.

liblove links against SDL2, freetype, openal, z, modplug, vorbisfile/vorbis/ogg, theoradec, mpg123,
stdc++, gcc_s, c. Bundled and loaded first: liblove, luajit. Never bundled: SDL2 (each platform's
carries its video driver), libz, libstdc++, libgcc_s, libc. Bundled as a last-resort fallback:
openal (+ libatomic, which the Anbernic BaseOS rootfs lacks), freetype, vorbis, vorbisfile, ogg,
theoradec, mpg123, modplug; all taken from the spruce release tree, see `lib/fallback/PROVENANCE.md`.
Fleet glibc floor for spruce's own binaries is 2.29; measured devices run 2.33 (TrimUI) and 2.38
(Flip, Miniloong).

`src/spruce/compat.lua`: `SUPPORTED_FAMILIES` (4.3 to 4.7) and `TESTED_VERSIONS`; it also probes
`App/PyUI/main-ui/themes/theme.py` for the asset and layout names the generator depends on. Add a
family only after `git diff --ignore-cr-at-eol <last supported tag> <new tag> --
App/PyUI/main-ui/themes/theme.py App/PyUI/main-ui/themes/theme_patcher.py` shows no layout change
(without the flag the CRLF churn hides the real diff). Add a tested version in the commit a
verified nightly is built from. `AESTHETIC_COMPAT_WARN=1` forces the warning modal.

## 9. PyUI facts the generator depends on

- A directory under `Themes/` is a theme if it has `config.json`; the picker shows the folder name.
- `config_<W>x<H>.json` + `skin_<W>x<H>/` + `icons_<W>x<H>/` are the per-resolution set; without
  them PyUI rescales the base set on device (`ThemePatcher`) and restarts, which is slow.
- Assets resolve `.qoi` then `.png`; misses are cached.
- PyUI's system grid defaults to 4 columns by 2 rows; SPRUCE overrides it per panel (4x3 at
  720x720, 3x3 at 480x800) and `pyui_config.SYSTEM_GRID` follows, leaving the default elsewhere.
- Config enums must be spelled exactly (`GRID`, `TEXT_ONLY`, `TEXT_AND_IMAGE`, `ICON_AND_DESC`,
  `FULLSCREEN_GRID`, `CAROUSEL`); anything else silently falls back to PyUI defaults.
- The active theme is the folder name in the `theme` key of `$SYSTEM_JSON`; PyUI applies it live or
  on its next start. `screensaver.screensaverTimeoutSec <= 0` disables the screensaver.
- App icons are keyed by the app's `config.json` `icon` filename: ours is `aestheticspruce.png`.

### Main-menu defaults

PyUI draws the main menu as `mainMenuRowCount` rows (default 1) of `mainMenuColCount` tiles
(default `int(4 * width_multiplier)`: 4 on every panel this app supports except 16:9, where it is
5). Six tiles exist — Recents, Collections, Favorites, Games, Apps, Settings — and only Games is
unconditional, so more enabled tiles than columns x rows means the extras are simply not drawn.
SPRUCE overrides the grid on one panel: since 2026-09-25 (7d9cd10f9) its `config_480x800.json`
gives the Zero 40 2 columns x 3 rows with Recents and Collections on, plus
`multiRowGridTextYOffset: -16`. `state.MAIN_MENU_GRID` carries that override (checked against
4.6.1); `state.mainMenuGrid(w, h)` returns it, or one row of PyUI's own count elsewhere.

`state.applyMainMenuDefaults()` therefore sizes the tile set to the device's slots (columns x rows):
Games, Apps and Settings always, then Favorites, then Recents, then Collections as slots allow. On a
4-wide row that is Favorites + the three, exactly the stock SPRUCE set (SPRUCE ships
`recentsEnabled: false`, and PyUI's own default for `collectionsEnabled` is already false); on 16:9
the fifth slot takes Recents; the Zero 40's 2x3 shows all six. A List layout scrolls, so it enables
all six too.

It runs on first start (when no settings file exists), whenever the home-screen layout changes, and
when a preset or settings snapshot is loaded that names none of the three tile flags (every built-in
preset; `state.importTheme`), so the Spruce Options rows always show what the layout will really
produce; the user can still change any of them afterwards. A snapshot naming any tile flag (saved
settings, user presets) keeps its own choice. Until 2026-11-08 a loaded preset fell back to the
static field defaults instead, which on 16:9 left the fifth slot empty and gave List presets
(minui, minui_light) Favorites only.

Each `config_<W>x<H>.json` carries the grid of its own resolution (`mainMenuColCount`, and
`mainMenuRowCount` / `multiRowGridTextYOffset` only where SPRUCE sets them). The base `config.json`
leaves the grid to PyUI, as SPRUCE's does: PyUI reads it on 640x480 (default 4) and patches it for
panels without their own set, where `int(4 * width_multiplier)` fits the real panel. Before
2026-11-08 every set carried the device's one-row count, so the Zero 40 got a 4x1 row with Favorites
only where stock SPRUCE shows 2x3. The tile flags stay theme-wide (the building device's); an
all-resolutions theme moved to a panel with fewer slots shows the first tiles that fit.

The stage-2 cases follow it: without tile flags they expect all three on in a List, and only
Favorites on in a Grid, leaving Recents and Collections unasserted because they depend on the panel.

Text on the Zero 40: SPRUCE's `config_480x800.json` is hand-tuned at "1x scale rather than 0.75x"
(7d9cd10f9) and names the sizes PyUI would otherwise derive (`listFontSize`, `descListFontSize`,
grid, index, message, top-bar and battery sizes, all 22). Scaled to 0.75x the app list's title ran
into its description there: PyUI sizes each row from the text and drops the title by 5 x its height
multiplier (~11 px on a portrait panel). `pyui_config.lua` therefore keeps a `TEXT_OVERRIDES` table
like `SYSTEM_GRID`: at 480x800 text uses scale 1.0 and SPRUCE's explicit sizes (x the font-size
option), while geometry (offsets, box-art width) keeps the panel's own scale (since 2026-11-18).

The in-app preview (`src/ui/theme_preview.lua`, shown on Home Screen Layout, Icons and Bars) draws
the same grid: `fitRect` takes the device's own shape and the Grid mock lays out
`state.mainMenuGrid` row by row with the tiles the options enable (since 2026-11-18; it was a
fixed 4:3 frame with one row of four).

## 9a. AccentColor, and what "friendly" would cost

`App/AccentColor` (spruce 4.5.x) recolours one accent across a theme, on the device. It only
touches themes that opt in with an `accent/` folder, and it checks for `accent/manifest.json`
before it reads or writes anything (`accent_picker.py:309`), so a generated theme is declined
cleanly: a message, exit 0, nothing altered. There is no way for the two to corrupt each other
today.

Opting in is possible, and the cost is lower than the README's "render with probe colours off
device" implies, because this app draws its own skin:

* **36 of the 55 skin assets are a single flat foreground fill with alpha** (plates, frames, bars,
  pictograms: `skin_renderer.lua` draws them with `setColor(withAlpha(fg, a))`). The NUTP template
  for those is derivable from the rendered PNG alone — the pixels are premultiplied, so
  `k_accent` is the pixel's alpha and `c0` is zero. No probe rendering, no second pass.
* **17 mix two colours** — the three `panel` assets (background fill, foreground outline) and the
  14 `tile` assets (the focused variant inverts). Those need the renderer to emit a foreground
  mask separately from the background part, which is a real change rather than a post-pass.
* `background` and `bg-game-item-n` carry no foreground at all and would stay out of the manifest.

Two things make this a product decision rather than a chore:

1. **Who owns the accent.** Rebuilding in Aesthetic rewrites every asset, so an accent the user
   set on the device is silently discarded on the next build. The theme would need to say so.
2. **A model mismatch in `grid.selectedcolor`.** On apply, AccentColor sets it from the manifest's
   static `palette.ink`, while this app sets it to the *foreground* — the very colour that would
   be the accent. So the selected tab and keyboard text would stay at the build-time colour while
   every highlight moved, and no value of `palette.ink` can express "track the accent".

**Decided 2026-10-25: Aesthetic stays untethered from AccentColor.** Generated themes are
incompatible with it and will not ship an `accent/` folder. The app declines them by itself, which
is the expected and supported outcome; every generated theme's README now says so. If anyone adds
an `accent/` folder to a generated theme by hand, the result is undefined and unsupported — the
templates would not match how these assets are drawn, and the next rebuild overwrites them anyway.
Colours are changed by rebuilding in Aesthetic, which is what it is for.

The costing above stays on record so the decision can be revisited with numbers rather than from
scratch. If it were ever revisited, it must be done whole — all 53 foreground assets — because a
partial manifest recolours the highlights and leaves the icons behind, which looks broken rather
than partial.

## 10. Gotchas

- spruce cards can be case-sensitive FAT32; `require` names must match file case exactly (an
  upstream `ui.Component` mismatch was fatal on Linux and on those cards).
- `commands.executeCommand` relies on Lua 5.1 `os.execute` returning a number; verified on the
  device LÖVE build.
- `App/PyUI/` files in the spruceOS repository are CRLF; do not reformat them when reading.
- Keep the original author's attribution, credits and Ko-fi intact in the README, the About screen
  and the generated theme README; this fork is not affiliated with either upstream.
- Never swap an asset writer back to `ImageData:encode("png")`: it silently palettises small-colour
  images and breaks them on some devices (see §5). Check a built theme with
  `python3 -c "from PIL import Image; print(Image.open('<asset>.png').mode)"` — it must not be `P`.
- Open work is tracked in `TODO.md`.
