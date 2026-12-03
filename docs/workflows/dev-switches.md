# Workflow: engine switches (command line, settings file, environment)

How to steer a `rerac` run: its two command-line options, the settings file, and the `RC_*` environment switches.
All of them work the same under `cargo dev` (`cargo dev -- <options>`) and on a built `rerac`.

## Command line

| Option | Effect |
|---|---|
| `--data-dir <folder>` (also `--data-dir=<folder>`) | The game data folder; how the launcher starts the game. Selection order and exit codes: `docs/workflows/game-data.md` "How the engine finds its data" |
| `--version-json` | Prints the launcher contract line (`{"name":"rerac","version":"0.2.0","game":"rac1","data_format":1}`) and exits without touching any data |

## Settings file

Port settings (MSAA, the "Port Options" page) live in `~/Library/Application Support/rerac/settings.toml` (macOS),
`$XDG_CONFIG_HOME/rerac/settings.toml` (else `~/.config/rerac/`, Linux) or `%APPDATA%\rerac\settings.toml`
(Windows). When that file is missing, a pre-rename `randcrw/settings.toml` there is copied over once on the first start
(the old one is kept). `RC_SETTINGS_FILE=<path>`
picks another file; `RC_SETTINGS_FILE=0` (or empty) disables it. Frame-exact runs (`RC_DETERMINISTIC=1`,
`RC_SCREENSHOT_FRAME`, `RC_DUMP_FRAMES`) neither read nor write the default file; an explicit `RC_SETTINGS_FILE` still
applies to them (`crates/rc-engine/src/render_settings.rs`).

A `settings.toml` beside the executable (`rerac.exe` / `rerac`; under `cargo dev`, `target/<profile>/`) overrides
the keys it sets, so a build can ship with its own settings and a run can temporarily change a few without editing
the default file. Only the keys it lists are taken from it; every other key still comes from the default file. A
change on the Port Options page to a key it sets is written there, any other change to the default file. A relative
`memcard_dir` in it is taken from the executable's folder. It is not read when `RC_SETTINGS_FILE` is set or in
frame-exact runs. Example, saves beside the build:

```toml
memcard_dir = memcard
```

Where the memory card goes, first match wins: `RC_SAVE_DIR` (`0`: no card), `memcard_dir` (the file beside the
executable, else the default file), a packaged build's `memcard/` beside its `data/` folder (or a `memcard/` that
already exists beside the executable), else `memcard/` in the default settings folder (`crates/rc-engine/src/saves.rs`).

## Environment switches

Boolean switches are on with `1` (or off with `0` where the default is on).

This table lists the switches for everyday development. The engine reads more (trace, dump and survey switches added
by individual ports, e.g. `RC_AUDIO_TRACE`, `RC_MOVIE_TRACE`, `RC_SCREENSHOT_FRAME`); each is documented in the
module that reads it: `grep -rn '"RC_' crates/` lists them all.

| Variable | Effect |
|---|---|
| `RC_DATA_DIR` | Game data folder when `--data-dir` is not given (see "Command line") |
| `RC_EXTRACTED` | Development data tree (default `<repo>/extracted`); the engine's fallback when neither `--data-dir` nor `RC_DATA_DIR` is set and it is not a packaged build, and the tests' root |
| `RC_ISO` | Packaged build's first start: the disc image to extract into `data/` next to the executable, instead of asking (`docs/workflows/game-data.md`) |
| `RC_CACHE` | `0`: do not use or write the engine cache `<data>/cache/v1` (decompress in memory, once per process) |
| `RC_PERF_LOG` | `1`: print one line per game-data lump request (engine cache, memory or decompressed; MiB, ms) |
| `RC_AUDIO` | `0`: no audio (the level's sound bank and music are not loaded); the `cargo xtask test-*` commands set it |
| `RC_LEVEL` | Start straight in this level (skips the front end unless `RC_FRONTEND=1`). Without it the game boots into the front end; the level loaded behind it is Novalis (1) |
| `RC_LANDING` | `1`: the boot's level enters as after a level change (`entry`: the music pause / unpause and `ShipLandingStart`'s landing scene); default: the level's start in mode 0 (or `RC_HERO_AT`) |
| `RC_FRONTEND` | The front end (the card check, the logos, the title world, PRESS START, the main menu) is the default start. `0`: skip it and start in the level; `1`: keep it even with `RC_LEVEL` |
| `RC_UNPORTED` | `1`: every 600 ticks, print the calls the moby loop met without a port so far (`Services::unported`, by name and count) |
| `RC_LANG` | The start language slot (0 English, 2 French, 3 German, 4 Spanish, 5 Italian), over the saved choice. Without it: the Language choice saved in the settings file (`language = <slot>`), else the computer's display language (English when it is none of the five, or in frame-exact runs) |
| `RC_SKIP_LOGOS` | `1`: in the front end, skip the publisher logos movie and go straight to the title |
| `RC_UPDATE_AS` | `<X.Y.Z>`: the Update page compares the releases with this version instead of the build's, so a build is offered the newest release (testing the install; `crates/rc-engine/src/update.rs`) |
| `RC_SAVE_DIR` | the memory-card folder (`0` or empty: no card); without it, the `memcard_dir = <path>` key of the port settings file (relative: from the settings file's folder), else a `memcard/` folder beside the executable if it exists, else `<config>/rerac/memcard` (deterministic runs: no card). `RC_SAVE_TRACE=1` logs every card state change |
| `RC_MODS_DIR` | The mods folder (default: `mods/` beside the executable; docs/plan/mods.md §2.1b). Set, it also enables mods in deterministic runs, with the enabled set from `RC_SETTINGS_FILE`'s `mods = <id>, …` |
| `RC_TEXTURE_PACKS_DIR` | The PCSX2 texture packs folder (default: `texture_packs/` beside the executable; docs/plan/graphics_options.md "Texture packs"). Set, it also enables packs in deterministic runs, with the enabled set from `RC_SETTINGS_FILE`'s `mods = pack:<folder>, …` |
| `RC_CAM` | Starting camera `ex,ey,ez,tx,ty,tz` (eye and target, game units). Without it the fly camera starts behind and above Ratchet's start (else the ship spawn, else the whole level; `fly_cam::spawn_view`); it shows with `RC_PLAY=0` or `RC_PLAY_FLY=1` |
| `RC_SCREENSHOT` | Save a screenshot to this path, then exit |
| `RC_SCREENSHOT_DELAY` | Seconds before the screenshot (default 3) |
| `RC_DUMP_FRAMES` | `start..end`: save every frame from update `start` to `end` (inclusive) as `frame_NNNNN.png` into `RC_DUMP_DIR` (default `frames`), then exit (dev only; frame-exact, offscreen like `RC_SCREENSHOT_FRAME`) |
| `RC_DUMP_DIR` | Folder for `RC_DUMP_FRAMES` |
| `RC_DUMP_REALTIME` | `1`: `RC_DUMP_FRAMES` in real-time mode (wall-clock ticks as in play, not frame-exact; dev only) |
| `RC_DUMP_TICKS` | `n,m,…`: in frame-exact mode, update k runs the k-th entry's game ticks, cycled (`1,0` = a 120 Hz display, `2` = 30 Hz; dev only, for real-time pacing repros) |
| `RC_NOVSYNC` | `1`: present without vsync, so `fps:` measures headroom |
| `RC_FRAME_CAP` | `0`: no frame limiter, whatever the Port Options' FPS limit (`crate::frame_pace`; also off with `RC_NOVSYNC=1`); ticks then follow the wall clock. `1`: the limiter in frame-exact runs too (`RC_DUMP_FRAMES` / `RC_SCREENSHOT_FRAME` otherwise render as fast as they can) |
| `RC_FRAME_SMOOTH_HZ` | `<h>`: frames at h a second, without vsync, whatever the FPS limit and the display (crate::frame_pace); with Frame smoothing On and h above 60, each frame is interpolated between the last two ticks (crate::frame_smooth). For testing the option on a 60 Hz screen |
| `RC_FRAME_SMOOTH_DEBUG` | `1`: each Frame smoothing camera cut it did not interpolate across, and once a second the frames and ticks, the alpha range and the skipped discontinuities (camera cuts, moby records, joints, particles); `2`: also one line per frame (its ticks, alpha and the drawn eye). In frame-exact runs `RC_DUMP_TICKS` with fewer than one tick per update (`1,0` = 120 Hz) gives exact alphas (0, 0.5) |
| `RC_THREADS` | `n`: Bevy's task pools share n threads (fewer idle workers waking: ~25% less CPU at 3 on a Mac); default and `0`: Bevy's default by core count (3 was the default in v0.3.1 and showed a black window on a Windows PC on Vulkan) |
| `RC_RENDER_DIAG` | `1`: Bevy's per-pass render timings (CPU only on Metal) every 5 s, and the number of views rendered |
| `RC_DRAW_STATS` | `1`: every 300 frames, per material type the mesh entities, the visible ones and their distinct materials / meshes, and the active cameras (`crate::draw_stats`) |
| `RC_MOBY_DUMP_AT` | `<tick>`: print the **F9** moby dump once at that gameplay tick (headless runs); `RC_MOBY_DUMP_RADIUS` = its distance from the hero (default 12) |
| `RC_RESPAWN_PROBE_AT` | `<tick>`: print the respawn state once at that gameplay tick, as **F10** does in dev builds (the format of `work/scratch/respawn_probe.py`, which reads the same tables from a running PCSX2 over PINE: compare the two line by line) |
| `RC_TRACE_RESPAWN` | `1`: at every death reload, the spawn test's verdict for each Kerwan trooper (574) with the bits that decided it, and a line whenever a trooper blows up or is deleted (`respawn trace:`) |
| `RC_TRACE_BOTS` | `1`: Clank's gadgetbots and their pads (class 857 / 1302) on stderr: each bot merged into a pad with the count left, each knock-back home, each pad trigger with its count, mission and the class and state of each linked door (a door opens only from state 2) |
| `RC_ASPECT` | `4:3` (default: the original TV picture), `16:10`, `16:9` or `fill` (the window's own shape, never narrower than 4:3: the frame is the window's, so an ultrawide monitor has no black pillars, while a narrower window is letterboxed) (Hor+: the view widens, the HUD's side elements move to the frame's edges, the menus stay in the centred 4:3 box); sets both the gameplay and the cutscene aspect, overriding the Port Options values at start (crate::display) |
| `RC_QUIT_TO_TITLE` | `1`: Quit Game goes back to the boot's logos and title, as the game does; by default it closes the app (crate::menu_render). The port-only □ Main Menu line always goes to the front end at its still (no logos), whatever this switch; the main menu's port-only Quit Game always closes the app |
| `RC_CUTSCENE_ASPECT` | `4:3`, `16:10`, `16:9` or `fill`: the cutscenes' aspect only (over `RC_ASPECT`); the frame takes the wider of the two and the narrower view is pillarboxed (crate::display) |
| `RC_DUALSENSE` | `0`: do not read DualSense pads from their HID reports (crate::dualsense; they then go through Bevy's gamepads, which miss a Bluetooth pad in its extended report mode); no rumble or trigger effects either |
| `RC_DUALSENSE_TRACE` | `1`: print every DualSense report as decoded (sticks, buttons, R2's travel) |
| `RC_VIBRATION` | `0` / `1`: controller rumble off / on at start, over the Port Options value (crate::haptics) |
| `RC_DUMP_BUTTONS` | `<dir>`: write the fonts' button cells (codes 0x10..0x1f, 24×16 RGBA with raw GS alpha) and the port's PS5 / Xbox One art there, and print their glyph table entries (crate::button_icons) |
| `RC_GMS_TRACE` | `1`: every 120 ticks, the Gadgetron Movement System HelpDesk note's conditions (level, held buttons, the help box's state; crate::gms). The note shows once; `gms_help = shown` in the settings file records it |
| `RC_RESOLUTION` | `window` (default: the largest frame of the Aspect ratio that fits the window) or `416`, `720`, `1080`, `1440`, `2160` (a frame that many lines high at the Aspect ratio, scaled to the window); overrides the Port Options value at start (crate::display) |
| `RC_FULLSCREEN` | `1`: borderless fullscreen on the current monitor; `0`: windowed; overrides the Port Options value at start (F11 toggles in game) |
| `RC_GFX_<OPTION>` | A Port Options graphics value at start, over the settings file: `RC_GFX_ANTI_ALIASING`, `RC_GFX_DETAIL`, `RC_GFX_DRAW_DISTANCE=original\|far\|farther\|maximum`, `RC_GFX_TEXTURES`, `RC_GFX_HUD`, `RC_GFX_AMBIENT_OCCLUSION=original\|on`, `RC_GFX_WATER=original\|enhanced`, `RC_GFX_PARTICLES=original\|soft\|enhanced`, `RC_GFX_FOLIAGE=original|moderate|lush`, `RC_GFX_FUR=original|on`, |moderate\|lush`, `RC_GFX_LIGHTING=original\|simple\|enhanced`, `RC_GFX_FRAME_SMOOTHING=off\|on`; `RC_GFX_PRESET=original\|enhanced` sets them all but Lighting, Draw distance and Frame smoothing (docs/plan/graphics_options.md) |
| `RC_WATER_WAVES`, `RC_WATER_WAVES_SCALE` | Water Enhanced's sea swell (crate::water_waves): `RC_WATER_WAVES=0` turns it off (the Enhanced water without it); `RC_WATER_WAVES_SCALE=<k>` multiplies its height and slope (default 1; drawn only, the game's water height is untouched) |
| `RC_SHADOWS` | `0`: no shadows at all, whatever the Lighting option (a developer switch: the row has no Off), nor the sun's rays; the older values `1` and `dynamic` set Lighting Original / Enhanced at start (`RC_GFX_LIGHTING` wins over them; crate::shadow_render, crate::graphics) |
| `RC_LIGHT_SHAFTS` | `1` / `0`: Lighting Enhanced's light shafts (the sun rays, the volumetric light) on or off on every level and in the space scenes, over the per-level table `graphics::SHAFT_LEVELS` (docs/plan/graphics_options.md "Light shafts per level") |
| `RC_METAL`, `RC_METAL_LOG` | Lighting Enhanced's shiny metal (crate::metal): `RC_METAL=0` off, `all` every tfrag, tie and moby texture drawn as metal (testing the look); `RC_METAL_LOG=1` prints each listed texture a level resolves and every moby class's texture slots (for curating `metal::METAL`) |
| `RC_FUR_LOG` | `1`: the Fur option's shells (crate::fur): each furry part's triangles and Ratchet's texture slots |
| `RC_CLOUDS`, `RC_CLOUDS_STEPS` | The Clouds row's 3D clouds (crate::cloud_render; `RC_GFX_CLOUDS=original|on` is the row): `0` off, `<coverage>` (0..1) on every level at that coverage instead of `CLOUD_LEVELS` (docs/plan/graphics_options.md "Clouds per level"); the march steps per pixel (default 24) |
| `RC_QUICK_SELECT` | `classic` (default: the game's) or `modern`: the Port Options' Quick Select at start, over the settings file (frame-exact runs read no file, so this is how a scripted run or a capture gets Modern; docs/plan/quick_select_pause.md) |
| `RC_SUN_DIR`, `RC_SUN_FLOOR`, `RC_SUN_CASTERS`, `RC_SUN_DEBUG`, `RC_SUN_DUMP` | Lighting Simple / Enhanced sun-shadow checks: the sun's travel direction `x,y,z`; Enhanced's lowest sun elevation in degrees (default `30`; Simple always raises the key light to 60°); the renderers that cast (`tfrag,tie,shrub,moby`); `1`/`2` the receiver's cascades and shadow test in solid colours; `<n>` reads the shadow map and the frame back on the n-th frame into `work/fx/` (works where screenshots come back blank; use with `RC_MSAA=0`). See crate::sun_shadow |
| `RC_PARTICLE_LIGHTS_MAX`, `RC_PARTICLE_LIGHTS_SCALE`, `RC_PARTICLE_LIGHTS_DEBUG` | Particles Enhanced's lights: the cap `<n>` (default 32, at most 48); the intensity factor `<k>` (default 1); `1` draws each light's sphere (outline and centre), `2` also prints the lights once a second, each with its strongest source (`p<type>` a particle update type, `m<class>` a flash or fireball). See crate::particle_lights |
| `RC_UNDERWATER_FX`, `RC_UNDERWATER_FX_STRENGTH`, `RC_UNDERWATER_FX_DEBUG` | Water Enhanced under water (crate::underwater_render): `0` turns the pass off; `<k>` scales its absorption, light, caustics and shafts (default 1); `1` / `2` / `3` / `4` show the in-water ray length, the caustics, the shafts, the normals instead of the picture. `RC_UNDERWATER=1` forces the game's underwater flag (with `RC_PLAY_FLY=1` and `RC_CAM` below a water surface for captures) |
| `RC_VOLUMETRIC`, `RC_VOLUMETRIC_TUNE`, `RC_VOLUMETRIC_DEBUG` | Lighting Enhanced's volumetric light: `0` off, a number scales its strength (`2` twice as bright); `steps,density,g,length,sky,open,edge,shade,after_lit,flatten,flat_radius,iso,knee,blend` overrides the march, its shadow-contrast weighting, the share of the light common to its surroundings taken out, the isotropic share of the phase, the soft cap's knee and the temporal blend (an empty field keeps the default: `24,0.02,0.3,48,12,0.05,4,4,0.25,0.9,0.06,0.5,0.25,0.1`); `<gain>` shows the shafts alone, times the gain (`10` to see them). See crate::volumetric_light |
| `RC_SUN_RAYS_LOG` | `1`: at each level load, where the sky paints its sun (the Lighting Enhanced rays' source: shell, direction, elevation and bearing, size, brightness, strength) or why it has none, and an `RC_CAM` value facing it from the spawn view (raise the eye if the level blocks it); `2`: also the sky map as `work/fx/sky_sun_<level>.png` (crate::sky_sun) |
| `RC_SMOOTH_SEGMENTS`, `RC_SMOOTH_CREASE` | Ratchet model detail Enhanced (crate::model_detail): segments per edge of Ratchet's refined mesh (`1..4`, default 2; 1 = no refinement) and the crease angle in degrees (default 60) past which an edge or a normal split stays hard |
| `RC_GI`, `RC_GI_STRENGTH`, `RC_GI_DEBUG`, `RC_GI_CELL` | Lighting Enhanced's global illumination (one bounce between nearby surfaces): `0` off; the bounce's strength (default 3); `1` the bounce light alone in place of the frame (black where none); `2` half-resolution cells (default 4: quarter). Read at start; see crate::gi_render |
| `RC_POST`, `RC_POST_BLOOM`, `RC_POST_THRESHOLD`, `RC_POST_SKY`, `RC_POST_SCATTER`, `RC_POST_GRADE`, `RC_POST_CONTRAST`, `RC_POST_VIBRANCE`, `RC_POST_SHARPEN` | Lighting Enhanced's image post-process (crate::post_render), read at start: `RC_POST=0` none of it; the bloom's strength (`0`: no bloom), its threshold (the brightest linear channel), the sky's weight (`0..1`) and the scatter (`0..1`: each wider level's weight; higher is a wider glow); `RC_POST_GRADE=0` no grade, else its contrast power (`0.5..2`, `1` = none) and vibrance (`0..0.5`, `0` = none); the CAS sharpness (`0..1`, `0` = no sharpening). Defaults: `post_render.rs` constants. A run with any of them set prints `post:` with the values |
| `RC_FOG` | `0`: disable fog |
| `RC_NO_LIGHT` | `1`: skip the load-time lighting passes (tfrag, tie, shrub, moby); stored colours used |
| `RC_WORLD_LIGHTS` | `0`: point lights (explosions) do not relight tfrags, ties and shrubs |
| `RC_MAP_TRACE` | `1`: one line whenever the level's map state moves (into the page menu, back, or lost: a blank map page), with the frame, tick and mode (`menu_render::map_trace`) |
| `RC_WORLD_LIGHTS_TRACE` | `1`: print, every frame, the frame time, the point-light bank and the listed tfrag / tie / shrub counts |
| `RC_LOD` | `0`: force tfrag LOD 0 |
| `RC_LOD_TINT` | `1`: tint tfrag LOD 1 red, LOD 2 blue, clipping path green |
| `RC_TIE_LOD` | `0`: force tie LOD 0 with morph k = 0 (culling unchanged) |
| `RC_TIE_LOD_TINT` | `1`: tint tie LOD 1 red, LOD 2 blue |
| `RC_SEA` | `0`: do not draw the seas and liquid surfaces of the draw callbacks (crate::sea_render) |
| `RC_WATER_MIRROR` | Water Enhanced's planar reflection (crate::water_mirror): `0` no mirror view (the screen-space reflection everywhere); `debug` the mirror target as an inset at the top right (flipped as the water reads it) and a log line whenever the chosen plane or the count of flat regions changes; default on |
| `RC_WATER_MIRROR_LOG`, `RC_WATER_MIRROR_SWEEP` | Water Enhanced's planar reflection, checked frame by frame (crate::water_mirror `PlaneTrace`): `RC_WATER_MIRROR_LOG=1` prints the eye, the chosen and drawn plane and the weight every frame, `FAULT` on a frame where the drawn height cuts (more than `FOLLOW` 0.1 while it shows, other than a fade's change of plane) or steps back and forth; `RC_WATER_MIRROR_SWEEP=<frames>` (with `RC_PLAY_FLY=1`) flies the camera over the level's largest flat regions, three passes each of that many frames (`sweep_passes`), logs as above, prints the faults per pass and `stable` or `UNSTABLE` for the level, then quits ("no flat water" if none appears) |
| `RC_LIQUID_FX` | Water Enhanced's liquid looks (crate::liquid_render): `0` keeps lava, mud and sludge Original (clear water stays Enhanced); default on. The log's `sea:` lines name each liquid draw's judged colour and kind, its `water: fx texture … as another liquid` lines each ripple patch texture's that is not clear water, its `liquid: mud banks` line the quicksand's bank map (crate::liquid_render `shore_map`) |
| `RC_LIQUID_FX_KIND` | `water`, `lava`, `mud`, `sludge`, `ice` or `original`: force that kind on every liquid surface Water Enhanced may take, whatever its colour (tuning a look on any level; no colour is ice, Hoven's 1901 is ice by its port, and another kind forced there draws its layers as before). On the ripple patches and strips that are not clear water it forces lava, mud or sludge only; their clear water keeps its own test |
| `RC_NO_TIES` | `1`: do not draw ties |
| `RC_NO_SHRUBS` | `1`: do not draw shrubs |
| `RC_SWAY` | `0`: no wind sway on shrubs or ties (their per-frame shear stays zero) |
| `RC_SKY_ROT` | Sky rotation speed in ticks per 60 Hz tick (`0` freezes; default 1) |
| `RC_ANIM` | `0`: disable moby animation (bind pose) |
| `RC_MOBY_CPU_LIGHT` | `1`: use the bit-exact CPU moby lighting (bind pose) instead of the GPU path |
| `RC_MOBY_GLOW` | `0`: no moby glow list (glow packets drawn lit instead of in the moby's glow colour +0x90) |
| `RC_MOBY_LIGHT_CHECK` | `1`: compare GPU vs bit-exact CPU moby lighting at load and report |
| `RC_OCCL` | `0`: occlusion off; `1`: freeze the mask built from the starting camera |
| `RC_OCCL_STATS` | `1`: print occlusion cell and cull counts, at most once a second |
| `RC_GIVE_HYDROPACK` | `1`: own the Hydro-Pack (item 4) from the start (debug; the swim code reads it) |
| `RC_GIVE_ITEMS` | `id,id,…` (decimal or `0x` hex): own those items from the start (debug; `rc_game::inventory::debug_grant`, docs/plan/gadgets.md §6); the last back (2 Heli-Pack, 3 Thruster-Pack, 4 Hydro-Pack), feet (28 Magneboots, 29 Grindboots) and head item (5..7) among them are saved as equipped, and the last hand item (e.g. 12, the Swingshot) is requested into the hand. Unset: the game's own starting state |
| `RC_GIVE_ITEMS_EQUIP` | `0`: `RC_GIVE_ITEMS` only owns the items (nothing equipped; equip them in the pause menu's Gadgets page) |
| `RC_HERO_AT` | `x,y,z[,yaw]`: place Ratchet there at the level load, before the hero init's ground snap (debug; e.g. on a grind rail with `RC_GIVE_ITEMS=29`) |
| `RC_DEBUG_HUD` | `1`: the inspect overlay: F3 shows / hides it, F4 cycles its pages, F8 makes a repro line. **Player**: level, tick, Ratchet's position, facing (radians and degrees), state, speed, ground moby, the camera, the moby the camera looks at, the scene. **Mobys**: a label (id, class, state) over every moby within 15 of Ratchet, and the looked-at moby's uid, mode, distances, health and first pvar words. **Sound**: every busy sound slot (owner, sound, loop, volume, state, sound instance). **F8**: `RC_LEVEL=… RC_SCENE=0 RC_HERO_AT=x,y,z,yaw RC_GIVE_ITEMS=…` (hand item last), printed, copied to the clipboard and shown for 5 s. `show` / `mobys` / `sound`: shown from the start on that page (headless captures). F9's dump prints the player page |
| `RC_SHIP_ADOPTED` | `1`: a placed ship was adopted (0x160540) from the start: the boot's level 13 with `RC_SHIP=2` takes Gemlik's placed 533 as the ship at the load, as a death reload after the escape does (debug; the first level change clears it, as the game's level load does) |
| `RC_LEVEL_CAMERAS` | `0`: do not load the level's camera records (no class-17 regions: the follow camera alone, as before `rc_game::follow_camera::level`; for before / after comparisons) |
| `RC_GIVE_BOLTS` | `n`: start with n bolts (debug; e.g. to buy at the Gadgetron vendor) |
| `RC_GIVE_GOLD_BOLTS` | `n`: n gold bolts collected from the start (debug; e.g. to buy a gold weapon on Novalis) |
| `RC_GIVE_GOLD_WEAPONS` | `id,id,...`: those items' gold versions owned from the start (decimal or `0x` hex; debug: the gold look and effects; give the items with `RC_GIVE_ITEMS`) |
| `RC_COMPLETES` | `n` (≥ 0; a negative value is ignored): the times-completed count (0x15ee20, challenge mode) from the start (debug): the Novalis gold-weapon room's teleporter (pad 961) and the even gold-weapon offers appear. This is not `RC_GAME_BEATEN`, which only sets the Goodies flag |
| `RC_INTERACT_TRACE` | `1`: log the context prompt's owner changes, the "use" hand-offs (vendor, talkers), vendor purchases and sounds (docs/plan/interaction.md) |
| `RC_RECORD` | `0`: no play session. By default every run that is not frame-exact records `sessions/<start time>/` beside the settings file: the log, the pad input, the starting settings and card; **F8** adds a bug marker (picture, place, F9 dump) (docs/workflows/play-sessions.md) |
| `RC_REPLAY` | `<session folder>`: replay that session frame-exact (its `RC_*` variables, settings and card; the recorded steps, tick budget, pad and keys); exits after the last update (docs/workflows/play-sessions.md) |
| `RC_REPLAY_OUT` | The replay's output folder (its log, the copies it starts from, the markers' pictures); default `<session>/replay` |
| `RC_REPLAY_UNTIL` | `<update>`: end the replay after that update |

Examples:

```
RC_LEVEL=13 cargo dev                                  # start on Gemlik Base
RC_GIVE_ITEMS=2,12,29 RC_GIVE_BOLTS=5000 cargo dev     # Heli-Pack, Swingshot, Grindboots, 5,000 bolts
RC_DUMP_FRAMES=100..160 RC_DUMP_DIR=work/captures/run1 cargo dev
```
