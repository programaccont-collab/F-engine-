# Forge

A game project editor built with [Bevy](https://bevyengine.org) 0.20: a 3D scene
editor, a Java code editor, a terminal, scenes, settings and a main menu, with an
orange theme. It runs on desktop and on Android phones.

## Screens

- **Main menu:** New Project, your projects, Settings and Quit.
- **Editor:** sidebar with **Scenes** and **Files**, a toolbar, the view area,
  an optional terminal, and a status bar.
  - **Scene:** the 3D editor. On phones, a bottom bar holds the buttons.
  - **Code:** the Java editor for files in `src/`.
- **Settings:** language (English / Español), FPS counter, shadows. Saved between runs.
- **Terminal:** colored output, Up/Down to recall commands, Tab completes
  command names, Ctrl+L clears. Commands: `help`, `ls`, `cat`, `scenes`,
  `models`, `import <path>`, `pwd`, `version`, `clear`, and `run` (desktop only,
  needs a JDK).
- **Models:** `.glb` and `.gltf` files in `models/` appear in the sidebar. Click
  one to place it in the scene. Select it to Play, Stop, or pick another animation
  clip with `<` and `>`.
- **Blocks (no code):** the Blocks tab builds stacks by tapping buttons; no typing or code.
  A stack has a trigger (When the game starts, When Space is pressed, Every second)
  and blocks that run top to bottom: Move forward/back, Turn left/right, Grow,
  Shrink, Wait, and Say. Press **Play** in the toolbar to run the stacks on the
  selected object. Stacks are saved in `blocks.json` at the project root.
- **Shadow control:** the Shadows card in the scene view has three buttons:
  on/off, quality (low to ultra, which sets the shadow map resolution), and
  distance (20 to 160 m, the range where shadows are drawn). Settings are saved.
- **Code (C++):** new projects start with `src/main.cpp`. The editor highlights
  C++ keywords and `#include` lines. Terminal `run` compiles with g++ (or clang++)
  and runs the program on desktop. Phones can edit C++ but can't compile it yet.
- **Export settings:** the Export button (or `export` in the terminal) sets the app
  name, package id, version, and icon. They're saved in `export.json`. Package ids
  look like `com.yourname.game`. The version code is set from the version number
  when the APK is built, not typed in by hand.
- **Editor settings:** Settings has a code font size and a tab size.
- **Origin guide:** a wireframe box sits at 0, 0, 0 so you always see the center.

## Project layout

```
MyGame/
  project.json        name and format version
  src/Main.java       Java code (files in src/ show up in the sidebar)
  models/hero.glb     imported 3D models
  scenes/main.json    a scene; each extra scene is scenes/<name>.json
```

To import a model on desktop, type `import /path/to/hero.glb` in the terminal.
A copy goes into `models/`. Phones have no file path to type, so importing on a
phone needs the Android file picker, which is not built yet.

Desktop projects live in `ForgeProjects/` in your home folder. On Android they
live in the app's private storage.

## Controls

**Desktop keys**

| Key | Action |
|---|---|
| Ctrl+S | Save the open file and the scene |
| Right-drag | Look around |
| W A S D, Q / E | Move the camera target |
| Z / X | Zoom out / in |
| 1 / 2 / 3 | Add cube / sphere / cylinder |
| Tab | Select next shape |
| Arrows, PageUp / PageDown | Move selected |
| R, [ / ] | Rotate, shrink / grow selected |
| C | Change color |
| Delete | Remove selected |
| F5 / F9 | Save / reload the scene |

**Phone (touch)**

- One finger drags to look around; two fingers pinch to zoom.
- The bottom bar adds shapes, selects, deletes, recolors, saves, and moves the
  selected shape with the pad (`<  ^  v  >  Up  Dn`). Hold a pad button to move.
- The Files button opens the sidebar. On phone-sized screens it starts closed.

**Code editor:** arrows, Home, End, Enter (keeps indentation), Backspace,
Delete, Tab (four spaces), Ctrl+S.

## Run on desktop

Requires Rust (stable). On Linux you also need Bevy's system packages (see the
[Bevy setup guide](https://bevyengine.org/learn/quick-start/getting-started/setup/)).

```sh
cargo run --release
```

## Build an APK (64-bit and 32-bit)

The project builds one APK that contains both 64-bit ARM (most phones) and
32-bit ARM (older phones). Install the 32-bit target with the 64-bit one:

```sh
rustup target add aarch64-linux-android armv7-linux-androideabi
```


Install the Android SDK and NDK (Android Studio does this), set `ANDROID_HOME`
and `ANDROID_NDK_ROOT`, then:

```sh
rustup target add aarch64-linux-android
cargo install cargo-apk --locked
cargo apk build --release
```

The GitHub Actions workflow in `.github/workflows/android.yml` builds the APK and
uploads it as an artifact. Export is a build step, not an in-app button: the phone
has no Android SDK to build an APK with. The APK is signed with a debug key, which is enough to
install on your own phone. Publishing to the Play Store needs a release keystore.

`cargo-apk` is marked deprecated by its authors in favour of `xbuild`. It works for
this project today. If it stops building, switching to `xbuild` is the next step.

## Performance

- Shape meshes are created once and shared, not per placed shape.
- Only the selected shape's material changes each frame.
- Phones use no multisampling and start with shadows off. Desktop uses 4x MSAA.
- Release builds use thin LTO, one codegen unit, and no debug info.
- Turn on the FPS counter in Settings to check.

## Icon

The launcher icon is in `res/mipmap-*/ic_launcher.png`. Regenerate it with
`python3 tools/make_icon.py`.

## Sounds

- Import with `import <file>` in the terminal (`.ogg`, `.wav`, `.mp3`). Copies go into `sounds/`.
- `sounds` lists them. Clicking a sound in the sidebar plays it once.
- In the Blocks view, **Next sound** picks one and **Add sound** adds a
  "Play sound" block to the selected stack.

## What each game type needs

Forge can make small 2D and 3D demos today. The games you named need more
engine systems. Here is what each one needs, and which ones exist:

| Game type | Needs | Status |
|---|---|---|
| Snake | grid movement, food spawn, self-collision, score text | Blocks can move and grow; no grid, collisions, or score yet |
| Subway Surfers | endless lane runner, spawning and despawning, lane switching, collisions, camera follow | Not built |
| Shooter (FPS) | first-person camera, raycast shooting, enemies, health, HUD | Camera exists (orbit only); no raycasts, enemies, or HUD |
| Minecraft-style | voxel chunks, block placement, world generation, saving chunks | Not built (a separate large project) |
| GTA-style open world | streaming world, vehicles with physics, NPCs, AI, missions | Not built (a multi-year project) |

The shared systems that would unlock most of these, in order:

1. **Physics:** colliders, rigidbodies, and collision events. Needed by almost every game type.
2. **Prefabs and spawning:** save an object once and spawn copies from blocks.
3. **Game variables and UI:** score, health, and text on screen.
4. **Input and cameras:** touch swipe, first-person and follow cameras.
5. **Blocks upgrades:** if/else, repeat, variables, and per-object stacks.
6. **Voxel and world tools** (Minecraft) and **streaming and vehicles** (GTA) come last.

## Known limits

- **Version code** can't be set separately from the version number. The Android
  build tool (cargo-apk) derives it, and it rejects a manual value.
- **Export** saves the settings. Forge doesn't yet turn a scene into a game that
  builds to an APK. The snake and voxelarena templates read `export.json` when they build.
- **Blocks** run on the object you selected when you press Play. Each stack
  can't pick its own object yet. Blocks have no drag-and-drop; tap to add and
  Remove last to undo. Block text is English only.
- **Shadow control** changes the sun only. Other lights are not yet supported.

- **Animation** plays a glTF clip by index. The app doesn't show the clip names yet.
- **32-bit builds** are configured but not verified on a real device or build here.
- **Models** load from `models/` inside the project. Non-glTF formats (FBX, OBJ) are not supported.
- **Terminal style:** I don't know which "itmagicengine" look you meant. If you
  describe it or send a screenshot, I'll match it.

- **2D editor: not built yet.** Scenes are 3D only.
- **Typing on a phone** needs the Android soft keyboard to send text to the app.
  Bevy's support for this on Android has not been verified here, so the code
  editor and terminal may be hard to use on a phone until that is tested.
- **`run` needs a desktop JDK.** It can't run Java on a phone.
- **Language:** the interface is translated (English and Spanish). Some status
  messages and file/scene names are still English.
- **Code editor:** no autocomplete or compile errors shown in the editor.
  Multi-line `/* */` comments are only colored on their first and last lines.
- **Keys don't repeat**: holding Backspace or an arrow acts once.
- **Long lists** in the sidebar don't scroll yet.
- **Rotate and scale** on phones are not on the bar yet (desktop keys only).
- **Not compiled here.** The code was reviewed by hand against the Bevy 0.20 source,
  but not built. Expect a few compile fixes on the first build.
