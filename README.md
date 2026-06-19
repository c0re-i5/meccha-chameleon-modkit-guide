# Meccha Chameleon — Windows Map-Making Setup Guide

A beginner-friendly, start-to-finish guide for making a custom map for **Meccha
Chameleon** on **Windows** and publishing it to the Steam Workshop.

This rewrites the official manual into plain steps with the "gotchas" called out,
so you don't get stuck. If you only read one thing, read the **Golden Rules** box.

---

## 🟡 Golden Rules (the kit will reject your map if you break these)

1. **Unreal Engine version must be exactly `5.6.1`.** Not 5.5, not 5.7.
2. Your map lives inside a **Content-Only plugin** you create — *not* in the
   main project content.
3. There must be **exactly ONE map**, inside `Plugins/<YourPlugin>/Content/Maps/`.
4. The map must use **World Partition**, and **`Enable Streaming` must be OFF**
   (World Settings).
5. Players spawn at world coordinates **X=0, Y=0, Z=100**. Build around that.
   For big maps, extend in the **−X / −Y** direction.
6. Walls the camera shouldn't pass through use the **`CameraBlockWall`**
   collision profile.
7. **Do not change any Project Settings during packaging.** Package `FullGame`
   first, then `MyMod`, without touching anything in between.

Keep this list handy — most failed uploads trace back to one of these.

---

## Part 0 — What you're building (1 minute of context)

Meccha Chameleon is a hunters-vs-hiders game. A "mod" here is **just a map** —
a level players load into. You don't write game code; the game already supplies
the rules, the characters, and the chameleon blend-in mechanic. Your job is to
build an interesting *place* for that to happen.

---

## Part 1 — Install Unreal Engine 5.6.1

1. **Install the Epic Games Launcher**
   Download from <https://www.epicgames.com/store/download> and sign in (create a
   free Epic account if needed).
2. In the launcher, go to the **Unreal Engine** tab (left side) → **Library**.
3. Click the **`+`** next to "ENGINE VERSIONS".
4. In the version dropdown, **choose `5.6.1` specifically**. If you only see 5.6,
   click the dropdown arrow to pick the exact `.1` hotfix.
5. Click **Install**. (It's large — budget ~50 GB of free disk space.)

> 💡 **Why exact version matters:** mods are packaged binaries. If your engine
> version doesn't match what the game shipped with, the map won't load. This is
> the #1 cause of "my map doesn't show up."

**Rough hardware expectations** (UE5 uses Lumen lighting):
- A dedicated GPU (NVIDIA GTX 1660 / RTX 2060 or better recommended)
- 16 GB RAM minimum, 32 GB comfortable
- SSD strongly recommended

---

## Part 2 — Open the Mod Kit project

1. Download the **MecchaChameleonUGC** mod-kit project (the `.zip` provided with
   the game's modding tools) and **extract it somewhere with a short path**,
   e.g. `C:\Modding\MecchaCModKit_Load`.

   > 📦 **Mod kit download (Google Drive):**
   > <https://drive.google.com/drive/folders/159PP9eONr9CULPiPfSARWMbdcssMCArD?usp=sharing>

   > ⚠️ Avoid deep folders or OneDrive-synced folders — long paths cause cooking
   > errors later.
2. Open the extracted folder and **double-click the `.uproject` file**
   (`MecchaCModKit_Load.uproject`).
3. If Windows asks which program, or if it says "select engine version," pick
   **5.6.1**.
4. First open is slow (it compiles shaders). Let it finish.

---

## Part 3 — Create your mod plugin (this is where your map goes)

1. In the editor menu: **Edit → Plugins**.
2. Click **`+ Add`** (top-left of the Plugins window) → choose **Content Only**.
3. Give it a name (letters/numbers, no spaces), e.g. `MyCoolMap`. Remember this
   name — **you'll need it exactly later** when packaging.
4. Click **Create Plugin**. The editor may ask to restart — let it.

**Make the plugin visible in the Content Browser:**
- In the Content Browser, click the **Settings (gear) icon** (top-right) →
  enable **Show Plugin Content**.
- You'll now see your plugin folder in the Content Browser's source list.

---

## Part 4 — Create your ONE map

1. In the Content Browser, open **your plugin's folder**.
2. Right-click → **New Folder**, name it exactly **`Maps`**.
3. Create the level: **File → New Level → "Empty Open World"** (this gives you
   World Partition, which is required).
4. **File → Save Current Level As…** and save it **inside your plugin's `Maps`
   folder**. This is the only map the game will load.

**Now apply the required settings** (do these once, right away):

- **World Settings panel** (Window → World Settings):
  - Find **`Enable Streaming`** → **uncheck it** (OFF). *Required.*
- **Player spawn:** place a **Player Start** actor at **X=0, Y=0, Z=100**
  (drag a Player Start from the Place Actors panel, then type the coordinates in
  the Details panel). Both hunters and survivors spawn here.
- **Big maps:** extend the playable area toward **negative X and negative Y**.

> 🕳️ **Gotcha — pitch-black map:** "Empty Open World" ships with **no lights**,
> so the Lit viewport looks completely black. That's normal. Add a
> **Directional Light** (the sun), a **Sky Atmosphere**, a **Sky Light**, and an
> **Exponential Height Fog** from the **Place Actors** panel (search each by
> name and drag it in). Set the lights' **Mobility to Movable** so you don't need
> to "Build Lighting." Even, consistent lighting matters because the game's
> color-matching is fairer when brightness is uniform.

**Collision for walls:** select a wall mesh → Details → **Collision** →
**Collision Presets** → set to **`CameraBlockWall`** so the camera can't clip
through it.

---

## Part 5 — Build it, light it, walk it

- Put your meshes, materials, and textures **inside your plugin folder** (not in
  the main `/Game` content, or they won't package).
- Press **Play ▶** (or `Alt+P`) to walk around and check scale and layout.
  - Controls (default fly pawn): **WASD** move, **mouse** look, **E/Q** up/down,
    **Shift+F1** to free the cursor, **Esc** to stop.
  - This in-editor test only checks the *space* — the real hunt/hide gameplay
    happens once it's published and loaded through the actual game.
- **Save everything:** **File → Save All** (not just Ctrl+S) before packaging.

> 🕳️ **Gotcha — assets landing in the engine folder:** if you *drag a material
> onto a surface* of an engine basic shape, UE can create a hidden copy inside
> `/Engine/…`, which **won't package**. Instead, select the actor and set its
> material in **Details → Materials → Element 0**. Keep all your assets inside
> your plugin folder.

---

## Part 6 — Package the map (Legacy Project Launcher)

You package **twice**, in order: **FullGame**, then **MyMod**.

1. Open the **Project Launcher**: **Window → Project Launcher** (this is the
   "Legacy" launcher).
2. **Create the `FullGame` profile** (custom launch profile). Match the official
   settings *exactly* as shown in the kit manual's FullGame screenshot.
3. **Create the `MyMod` profile.** In its options, set
   **"Name of the DLC to Build"** to your **plugin's name** from Part 3
   (e.g. `MyCoolMap`) — spelled identically.
4. **Package `FullGame` first.** Wait for it to finish.
5. **Then package `MyMod`.**

> ⚠️ **Do not change any Project Settings between the two packages.** Changing
> settings mid-process corrupts the build.

---

## Part 7 — Collect the 5 upload files

Make an upload folder, e.g. `C:\Steamworkshop\MyProject`.

Copy these **5 files** into it:

**Three Pak files** from:
```
MecchaCModKit_Load\Plugins\<YourPlugin>\Saved\StagedBuilds\Windows\MecchaCModKit_Load\Plugins\<YourPlugin>\Content\Paks\Windows\
```
- `<YourPlugin>MecchaCModKit_Load-Windows.pak`
- `<YourPlugin>MecchaCModKit_Load-Windows.ucas`
- `<YourPlugin>MecchaCModKit_Load-Windows.utoc`

**One asset registry** from:
```
MecchaCModKit_Load\Plugins\<YourPlugin>\Saved\Cooked\Windows\MecchaCModKit_Load\Plugins\<YourPlugin>\
```
- `AssetRegistry.bin`

**One thumbnail you make yourself:**
- `Preview.png` — your Workshop thumbnail.
  > ⚠️ **Keep it small.** If `Preview.png` is too large, the upload **fails**.
  > A modest size (e.g. 512×512 or 1024×1024, well under a few MB) is safe.

That's all 5 files in one folder.

---

## Part 8 — Upload to the Steam Workshop

1. **Get SteamCMD:**
   - Docs: <https://developer.valvesoftware.com/wiki/SteamCMD>
   - Download: <https://steamcdn-a.akamaihd.net/client/installer/steamcmd.zip>
   - Unzip it, then run **`steamcmd.exe`** (a console window opens).
2. **Log in** inside the SteamCMD console:
   ```
   login YourSteamAccountName
   ```
   It will prompt for your password and Steam Guard code. **Type these directly
   into the console** — never paste credentials anywhere else.
3. **Edit the upload description file (`.vdf`):**
   - Find **`Sample.vdf`** in the kit at `MecchaCModKit_Load\SampleFile\`.
   - **Copy** it (keep the original), and edit the copy. Fill in:

   | Field | What to put |
   |---|---|
   | `appid` | **Leave unchanged** (it's the game's app id). |
   | `publishedfileid` | **Leave unchanged** — auto-filled after first upload. |
   | `contentfolder` | Full path to your upload folder (the one with the 5 files). |
   | `previewfile` | Full path to your `Preview.png`. |
   | `visibility` | `0` = public. **Start with `2` (hidden)** — you can flip it public on the Workshop page later. |
   | `title` | Display name in the shop and in-game. |
   | `description` | Shop description. |
   | `changenote` | Optional; what changed this update. |

4. **Upload**, from the SteamCMD console:
   ```
   workshop_build_item "C:\path\to\your\edited.vdf"
   ```
5. **Success check:** when it finishes without errors, your item appears on the
   Steam Workshop. Because you set `visibility 2`, it's hidden — open its
   Workshop page to review, then change visibility to public when ready.

---

## 🛟 Troubleshooting cheat-sheet

| Symptom | Likely cause / fix |
|---|---|
| Map doesn't appear in-game | Engine wasn't exactly **5.6.1**, or more/less than one map in `Maps/`. |
| Viewport is black | "Empty Open World" has no lights — add Directional Light + Sky Atmosphere + Sky Light (Part 4). |
| Assets missing after packaging | Assets were in `/Game` or `/Engine` instead of **inside your plugin** folder. |
| Cooking/packaging errors | Project path too long / OneDrive folder. Move project to `C:\Modding\…`. Also: you changed settings between FullGame and MyMod. |
| Upload fails immediately | `Preview.png` too large — shrink it. |
| Wrong DLC packaged | "Name of the DLC to Build" must equal your **plugin name** exactly. |
| Camera clips through walls | Set wall collision preset to **`CameraBlockWall`**. |
| Players spawn in a weird spot | Player Start must be at **X=0, Y=0, Z=100**. |

---

## Quick checklist before you package

- [ ] Engine is **5.6.1**
- [ ] Map is inside `Plugins/<YourPlugin>/Content/Maps/` and there is **only one**
- [ ] **World Partition** map, **Enable Streaming OFF**
- [ ] **Player Start at (0, 0, 100)**
- [ ] Lights added (map isn't black)
- [ ] Walls use **CameraBlockWall**
- [ ] All your assets live **inside your plugin folder**
- [ ] **File → Save All** done
- [ ] Package **FullGame**, then **MyMod**, settings untouched in between
- [ ] 5 files gathered (`.pak`, `.ucas`, `.utoc`, `AssetRegistry.bin`, `Preview.png`)
- [ ] `.vdf` edited, `visibility` = `2` for the first upload

Good luck — once the first upload works, every update afterward is just
re-package → copy the 5 files → `workshop_build_item` again.
