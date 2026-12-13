<p align="center">
  <img src="assets/logo.png" width="180" alt="Egg Steal - Macro Script Logo" />
</p>

<h1 align="center">Egg Steal - Macro Script</h1>

<p align="center">
  <a href="https://github.com/Tokise/AF-Steal-an-Egg/releases">
    <img src="https://img.shields.io/badge/Download-Windows%20(.exe)%20%26%20Android%20(.apk)-2ea043?style=for-the-badge&logo=github" alt="Download Latest Release" />
  </a>
</p>

---

## 🎯 What the App Does

**Egg Steal - Macro Script** is an all-in-one automation suite built for **Roblox: Steal an Egg**, available as both a **Windows desktop app** (`Egg Steal - Macro Script.exe`) and a **no-root Android app** (`Egg Steal - Macro Script.apk`). It automates **AFK Pond Fishing** (casting, dynamic Green Bar bite detection, turbo reeling, and automatic rod re-equipping when your hotbar fills up), **AFK Event Combat** (continuous multi-slot weapon switching and auto-attacking across deaths and respawns), and **Auto Mining with Live Ore Radar** (a click-through tactical ESP overlay that highlights visible ore blobs with boxes & tracer lines and automatically walks onto each locked blob to mine it).

---

## ✨ Features

- **🎣 Auto Fishing Macro** — Holds casts with millisecond precision, detects the minigame Green Bar via dynamic 7-point pixel delta locking, and executes high-speed turbo-reeling taps automatically.
- **🎒 Smart Bag Rod Re-Equip (Slot 3)** — Detects when a full hotbar unequips your fishing rod, opens the backpack, switches to the Gear tab, drags your rod back into Slot 3, closes the bag, equips Slot 3, and recasts immediately.
- **⚔️ AFK Event Auto Weapon Switch** — Cycles through your selected weapon hotbar slots (`1`, `3–0`, automatically excluding Trap Slot `2`) and auto-attacks non-stop for AFK event farming, surviving deaths, respawns, and popups without stopping.
- **⛏️ Auto Mining (Live Ore Radar + Auto-Move)** — Click-through tactical ESP overlay over **Roblox PC Client** or **LDPlayer 9** that highlights every visible ore blob with corner-bracket boxes, distance tags, and tracer lines (bright green locked target + cyan markers for all other blobs) AND automatically steers your character onto each locked blob (`WASD` on PC / thumbstick on LDPlayer) with on-blob mining pause and wall-avoidance unstuck (or uncheck **`🤖 Auto-Move & Mine`** for Radar-Only view).
- **📍 See-Through `[+]` Calibration Pins** — Transparent draggable crosshair reticles on both Windows and Android so every target saves the exact pixel directly beneath the crosshair center.
- **🖥️ Windows PC Client, LDPlayer 9 ADB & 📱 Native Android APK** — Run natively on Windows PC, in the background on LDPlayer 9 via ADB, or directly on Android 8.0–15 phones/tablets with a floating overlay HUD and zero root required.
- **⌨️ Global Hotkeys & Built-In Anti-AFK** — Quick desktop hotkeys (`F6`, `F7`, `F1`/`F2`, `F9`/`F10`, `F3`, `F8`), Android floating pill controls, and automatic Anti-AFK activity so Roblox never disconnects you for idling.

---

## 📖 How to Use (Step-by-Step Instructions)

### 🖥️ Windows PC (`Egg Steal - Macro Script.exe`)

#### 1. Launch & Pick Your Client Mode
1. Download and run **`Egg Steal - Macro Script.exe`** from [GitHub Releases](https://github.com/Tokise/AF-Steal-an-Egg/releases).
2. Choose your **Client Mode** at the top:
   - **Plain Windows Mode:** For the native Roblox Windows PC app. Click **`[ 🔍 Auto-Detect Screen ]`** to automatically lock onto your Roblox monitor (works on secondary & portrait screens too).
   - **LDPlayer ADB Mode:** For background automation in LDPlayer 9. Enable **ADB Debugging** inside *LDPlayer → Settings → Other Settings*, and keep the LDPlayer window visible (not minimized) during Auto Fishing so Green Bar pixels can be read.

#### 2. Auto Fishing Setup
1. Join **Roblox: Steal an Egg**, equip your Fishing Rod in **Slot 3**, and stand facing the pond.
2. Select **`🎣 Auto Fishing`** under **Macro Mode** and click **`[ 📍 Show Target Pins ]`**.
3. Drag the **`[+]`** crosshairs directly over each target:
   - **🎣 WATER AIM (Cyan):** Center `[+]` on open water where you cast.
   - **🎯 GREEN BAR (Green):** Center `[+]` where the fishing minigame Green Bar appears (or click **`[ 📐 Auto-Align Bar ]`**).
4. Click **`[ 🎯 TEST 1 CYCLE (F7) ]`** to verify Cast → Bite Detection → Turbo Reel.
5. Tune **Cast Hold (`F1`/`F2`)** for throw distance and **Popup Wait (`F9`/`F10`)** for reward popups, then press **`F6`** (or click **`▶ START`**) to run AFK.

#### 3. Auto Re-Equip Rod Setup (Slot 3)
1. Keep **`🔄 Auto Re-Equip Rod (Slot 3)`** checked and verify **`Search:`** matches your rod name (default: `rod`).
2. Click **`[ 🎒 Re-Equip Pins ]`** — the app opens your bag, switches to the Gear tab, and searches for your rod automatically.
3. Align the 5 transparent **`[+]`** crosshairs:
   - **🎒 BAG ICON:** Top-left Backpack button.
   - **⚙️ GEAR TAB:** Left-side Gear/Sword category icon inside the bag.
   - **🔍 BAG SEARCH:** Inside the backpack search box.
   - **🎣 ROD IN BAG:** Directly over your rod icon after the search filters it.
   - **🔢 ROD SLOT 3:** Center of Hotbar Slot 3.
4. Click **`[ 🎒 Hide Re-Equip Pins ]`**, then click **`[ 🧪 Test Re-Equip ]`** to confirm your rod drags cleanly into Slot 3 and closes the bag.

#### 4. AFK Event Auto Weapon Switch Setup
1. Select **`⚔️ Auto Weapon Switch`** under **Macro Mode**.
2. Toggle which hotbar weapon slots to cycle (**`1`, `3`, `4`, `5`, `6`, `7`, `8`, `9`, `0`** — Slot `2` Traps is always excluded), or click **`All`** / **`Reset`**.
3. Adjust **Switch (`F1`/`F2`)**, **Hits (`F9`/`F10`)**, and **Equip Delay** to match your weapon cooldowns.
4. Press **`F6`** or click **`▶ START`**. The macro automatically focuses Roblox and keeps your cursor inside the safe 3D combat zone across deaths and respawns. Hover over the macro window anytime (or press **`F6`**) to pause cleanly.

#### 5. Auto Mining Setup (Live Ore Radar + Auto-Move — Windows PC & LDPlayer 9)
1. Enter the Mining Cave in **Roblox: Steal an Egg** (supports both **Plain Windows Mode** and **LDPlayer 9 Mode**).
2. Select **`⛏️ Auto Mining`** under **Macro Mode** and press **`F6`** (or click **`▶ START`**). The app automatically focuses Roblox, displays the live click-through **Ore Radar Overlay**, and steers your character straight onto the locked **bright green** target blob.
3. When your character reaches the blob, movement pauses automatically so the game mines it, then chains straight to the next blob. If a wall/pillar blocks a spot, it sidesteps, hops, skips that spot briefly, and targets the next clear blob.
4. Uncheck **`🤖 Auto-Move & Mine`** anytime for pure Radar-Only view, toggle **`🎯 Tracers`** or **`📏 Dist`**, tune **`Refresh (F1/F2)`** (`ms`), or press **`F7`** (`TEST 1 SCAN`) for a quick 3-second scan preview.

#### 6. Windows Shortcut Hotkeys
| Hotkey | Action |
|---|---|
| **`F6`** | Start / Pause active macro (or toggle Live Ore Radar in Mining Mode) |
| **`F7`** | Test 1 Fishing Cycle, 1 Weapon Rotation, or a 3s Ore Radar Test Scan |
| **`F1` / `F2`** | Adjust Cast Hold (Fishing), Switch Delay (Weapon), or Radar Refresh ms (Mining) |
| **`F9` / `F10`** | Adjust Popup Wait (Fishing) or Hits/Slot (Weapon) |
| **`F3`** | Lock Green Bar pin to current mouse cursor (Fishing Mode) |
| **`F8`** | Exit application cleanly |

---

### 📱 Android (`Egg Steal - Macro Script.apk`)

#### 1. Install & Grant Required Permissions (No Root)
1. Download and install **`Egg Steal - Macro Script.apk`** from [GitHub Releases](https://github.com/Tokise/AF-Steal-an-Egg/releases) (allow *Install unknown apps* if prompted).
2. Open the app and grant the two required permissions:
   - **1. Overlay Permission:** Tap **`Enable`** → allow *Display over other apps* so the Floating HUD and `[+]` pins can appear over Roblox.
   - **2. Touch Service:** Tap **`Enable`** → *Installed / Downloaded Apps* → turn ON **`Egg Steal Macro Touch Service`**.
3. *(Fishing Mode only)* When tapping **`🚀 LAUNCH FLOATING OVERLAY`** in Fishing Mode, tap **`Start Now`** on Android's Screen Capture prompt so the app can read Green Bar pixels in real time.

#### 2. Using the Floating Overlay HUD over Roblox
- **Drag the Egg Steal Logo** on the floating bar to move it anywhere on screen; **tap the logo** to collapse or expand the bar.
- **`▶ / ⏸`** — Start or Pause the macro.
- **`🎯`** — Run 1 single test cycle / rotation.
- **`📍`** — Show or hide the draggable **`[+]`** target crosshair pins for your active mode.
- **`🎒`** — *(Fishing Mode)* Show or hide the 4 Bag Re-Equip pins (`🎒 BAG`, `⚙️ GEAR`, `🎣 ROD`, `🔢 SLOT 3`).
- **`🎣 / ⚔️`** — Switch between Auto Fishing and Auto Weapon Switch directly from the overlay.
- **`✕`** — Close the floating overlay.

#### 3. Calibrating Pins on Android
- **Auto Fishing:** Tap **`📍`**, place **`🎣 WATER`** on the pond and **`🎯 BAR`** on the Green Bar spot, hide pins, and tap **`🎯`** to test. For Bag Re-Equip, tap **`🎒`** and place **`🎒 BAG`**, **`⚙️ GEAR`**, **`🎣 ROD`**, and **`🔢 SLOT 3`** over their matching touch targets.
- **AFK Event Auto Weapon Switch:** In the main app, toggle your active slots (`1`, `3–0`) and set **`Hotbar Total Slots`** to match how many slots appear on your mobile hotbar (`3–10`). In Roblox, tap **`📍`** and place **`[1] FIRST`** on Slot 1, **`[N] LAST`** on the rightmost hotbar slot (every slot in between is auto-calculated!), and **`⚔️ ATTACK`** on an open combat area of the screen, then tap **`▶`**.

#### 4. Android Overnight AFK Tips
- Set **Battery → Unrestricted** for *Egg Steal - Macro Script* in Android App Info so Android doesn't pause the service overnight.
- Lock screen orientation to **Landscape** before placing your `[+]` pins.
