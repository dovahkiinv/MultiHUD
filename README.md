<div align="center">
  <img src="README_assets/dova-logo.png" alt="DOVA logo" width="88">
  <h1>MultiHUD</h1>
  <p><strong>A player guide to every dashboard and overlay in CarX Drift Racing Online.</strong></p>
  <p>Choose a live driving HUD, add a radar or track minimap, and arrange the screen to suit your setup.</p>
  <p>
    <a href="https://github.com/dovahkiinv/MultiHUD/releases"><img src="https://img.shields.io/badge/version-2.2.5%20alpha-e94560?style=for-the-badge" alt="Version 2.2.5 alpha"></a>
    <img src="https://img.shields.io/badge/game-CarX%20Drift%20Racing%20Online-202733?style=for-the-badge" alt="CarX Drift Racing Online">
    <img src="https://img.shields.io/badge/loader-KSL%20%2F%20Kino-5865f2?style=for-the-badge" alt="KSL / Kino">
  </p>
</div>

---

## What does MultiHUD do?

MultiHUD is a **visual dashboard and race-overlay mod** for CarX Drift Racing Online. It lets you choose a custom dashboard, then optionally add separate tools for nearby-car awareness, the track map, and the player list. It changes what you see on screen—not your car's handling, grip, or performance.

**You can use one main dashboard at a time.** The radar, minimap, and Players List are separate overlays, so you can turn them on or off independently and combine them with your chosen dashboard.

## What each part is for

| Part | What it shows | When it is useful |
|---|---|---|
| **Custom HUDs** | A replacement dashboard with live speed, RPM and gear. A turbo gauge is shown on supported designs when the car has a turbo. The selected custom dashboard hides CarX's stock speedometer while active. | Choose the display style and instrument layout you prefer. |
| **NFS Gauges** | The NFS Underground 2-style gauge set: the default design plus ten custom tachometer/boost-gauge designs. | For a classic NFSU2 look without changing the dashboard data source. |
| **DovaRadar** | A top-down proximity dial. Your car is at the center; nearby cars appear around it according to their relative direction and distance. Optional road trace, view cone, and blind-spot highlighting are available. | Quickly check whether another car is close, alongside, or approaching. It is **not** the track map. |
| **Minimap** | A separate view of the game's track map with directional car markers. Choose **North Up** or **Follow Car**, then adjust zoom, size, position, and opacity. | Keep track of your position and orientation on the circuit. It is **not** the proximity radar. |
| **Players List** | A list of detected players, sorted alphabetically, with platform tags and an optional ping display. Your own name is marked **YOU**. | Identify who is in the current session and check available ping information. It is not the game's race-position leaderboard or finishing order. |
| **Position & Scale / Drag Editor** | Move and resize the active HUD, DovaRadar, minimap, and Players List. Snap guides, center, reset, and save/exit controls are included. | Keep overlays clear of the road view, mirrors, or other UI. |
| **Colors** | Change supported HUD elements individually with a color picker or HEX value, including element opacity. | Match a HUD to your car, setup, or preferred contrast. |
| **Layout Presets** | Save, load, rename, and delete named layouts. A preset stores the selected HUD and supported HUD/overlay settings and positions. | Keep different screen layouts for different cars or preferences. |
| **Settings & Hotkeys** | Select Auto, KM/H, or MPH; change the menu key; assign individual HUD toggle keys; set HUD/menu opacity and the menu accent theme. | Make the controls and display fit your setup. |

### DovaRadar vs. Minimap

- Need to know **where nearby cars are relative to you**? Use **DovaRadar**.
- Need to see **the circuit map and your direction on it**? Use the **Minimap**.
- They are independent and can both be enabled. Changing one does not change the settings of the other.

The radar detection range is adjustable from **5–25 m**. Its optional **Show Only When Close** setting hides the radar when no car is within the chosen near distance. The minimap has its own **0–5 zoom control**: `0` is the farthest view (`0.25×` map scale), `1` is `1×`, and `2–5` correspond to `2×–5×`. With **Follow Car**, the map rotates to keep your heading pointing up; **North Up** keeps the map fixed.

> **Race visibility:** DovaRadar, the minimap, and the Players List are race overlays. The minimap stays hidden in menus and while the game is loading, even if it is enabled in settings. It can be shown in the layout editor preview.

## Main dashboard library

There are **21 main HUD themes**. They use the same general purpose—present driving information in a different visual style—rather than adding 21 separate gameplay mods. Speed, RPM, and gear come from the game; the exact instrument arrangement varies by theme.

| HUD in the menu | What is different for the player |
|---|---|
| **ECUMaster ADU5** | Motorsport-display layout with three selectable screen designs: **ADU1 Rainbow**, **ADU4 Slanted**, and **ADU5 Arc**. Change the page from the active-HUD banner in the customizer. |
| **Haltech iC-7** | A motorsport dash layout with a large RPM display, shift LEDs, and secondary dashboard readouts. Some secondary values are estimates/placeholders; see the telemetry note below. |
| **DiRT 3** | Rally-game-inspired dashboard presentation. |
| **NFS Pro Street** | Need for Speed ProStreet-inspired dashboard presentation. |
| **2Faded** | 2Faded-inspired dashboard presentation. |
| **Assetto Corsa** | Assetto Corsa-inspired dashboard presentation. |
| **CMRT Team Vegas** | CMRT Team Vegas visual variant. |
| **Driveclub** | Driveclub-inspired dashboard presentation. |
| **FH4 Digital** | Digital Forza Horizon 4-inspired dashboard presentation. |
| **GT3** | GT3-style dashboard presentation. |
| **GT4 Prologue** | Gran Turismo 4 Prologue-inspired dashboard presentation. |
| **GT7** | Gran Turismo 7-inspired dashboard presentation. |
| **Minimalista** | Minimal, reduced-clutter dashboard presentation. |
| **NFSMW05UI 2.0** | Need for Speed: Most Wanted (2005)-inspired UI presentation. |
| **OMNI** | OMNI dashboard presentation. |
| **CMRT** | CMRT dashboard presentation. |
| **FH4** | Forza Horizon 4-inspired dashboard presentation. |
| **GranTurismo** | Gran Turismo-inspired presentation; this theme is **KM/H only**. |
| **InitialD** | Initial D-inspired dashboard presentation. |
| **NFS2015** | Need for Speed (2015)-inspired dashboard presentation. |
| **WM3** | Wangan Midnight 3-inspired dashboard presentation. |

## NFS Underground 2 gauge library

The separate **NFS Gauges** page contains one default set and **10 custom gauge designs**. These are visual gauge choices, not different vehicle upgrades:

| Menu option | Gauge design |
|---|---|
| NFS U2 Default | Default NFS Underground 2-style gauges |
| NFS U2 Custom #1 | Flames |
| NFS U2 Custom #2 | Griffin |
| NFS U2 Custom #3 | Tabby |
| NFS U2 Custom #4 | Bulls Eye |
| NFS U2 Custom #5 | Supersport |
| NFS U2 Custom #6 | Retro |
| NFS U2 Custom #7 | Phantom |
| NFS U2 Custom #8 | Invader |
| NFS U2 Custom #9 | Circuit |
| NFS U2 Custom #10 | Bling |

## HUD previews

A few examples from the built-in theme gallery:

<table>
  <tr>
    <td align="center" width="50%"><img src="README_assets/hud-nfsu2.png" alt="NFS Underground 2 HUD preview" width="420"><br><sub><strong>NFS Underground 2</strong></sub></td>
    <td align="center" width="50%"><img src="README_assets/hud-fh4.png" alt="Forza Horizon 4 HUD preview" width="420"><br><sub><strong>Forza Horizon 4</strong></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="README_assets/hud-gt7.png" alt="Gran Turismo 7 HUD preview" width="420"><br><sub><strong>Gran Turismo 7</strong></sub></td>
    <td align="center"><img src="README_assets/hud-ecumaster-adu.png" alt="ECUMaster ADU HUD preview" width="420"><br><sub><strong>ECUMaster ADU5</strong></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="README_assets/hud-haltech-ic7.png" alt="Haltech iC-7 HUD preview" width="420"><br><sub><strong>Haltech iC-7</strong></sub></td>
    <td align="center"><img src="README_assets/hud-initial-d.png" alt="Initial D HUD preview" width="420"><br><sub><strong>Initial D</strong></sub></td>
  </tr>
</table>

<details>
  <summary><strong>Show previews of all 21 main HUD themes</strong></summary>
  <br>
  <table>
    <tr>
      <td align="center"><img src="Resources/MenuPreviews/ECUMasterADU.png" alt="ECUMaster ADU5" width="160"><br><sub><strong>ECUMaster ADU5</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/HaltechIC7.png" alt="Haltech iC-7" width="160"><br><sub><strong>Haltech iC-7</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/DiRT3.png" alt="DiRT 3" width="160"><br><sub><strong>DiRT 3</strong></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="README_assets/hud-nfs-pro-street.png" alt="NFS Pro Street" width="160"><br><sub><strong>NFS Pro Street</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/Two_Faded.png" alt="2Faded" width="160"><br><sub><strong>2Faded</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/AssettoCorsa.png" alt="Assetto Corsa" width="160"><br><sub><strong>Assetto Corsa</strong></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="Resources/MenuPreviews/CMRT_TeamVegas.png" alt="CMRT Team Vegas" width="160"><br><sub><strong>CMRT Team Vegas</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/Driveclub.png" alt="Driveclub" width="160"><br><sub><strong>Driveclub</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/FH4_Digital.png" alt="FH4 Digital" width="160"><br><sub><strong>FH4 Digital</strong></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="Resources/MenuPreviews/GT3.png" alt="GT3" width="160"><br><sub><strong>GT3</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/GT4_Prologue.png" alt="GT4 Prologue" width="160"><br><sub><strong>GT4 Prologue</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/GT7.png" alt="GT7" width="160"><br><sub><strong>GT7</strong></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="Resources/MenuPreviews/Minimalista.png" alt="Minimalista" width="160"><br><sub><strong>Minimalista</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/NFSMW05UI.png" alt="NFSMW05UI 2.0" width="160"><br><sub><strong>NFSMW05UI 2.0</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/OMNI.png" alt="OMNI" width="160"><br><sub><strong>OMNI</strong></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="Resources/MenuPreviews/cmrt.png" alt="CMRT" width="160"><br><sub><strong>CMRT</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/FH4.png" alt="FH4" width="160"><br><sub><strong>FH4</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/granturismo.png" alt="GranTurismo, KM/H only" width="160"><br><sub><strong>GranTurismo · KM/H only</strong></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="Resources/MenuPreviews/InitialD.png" alt="Initial D" width="160"><br><sub><strong>Initial D</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/NFS2015.png" alt="NFS2015" width="160"><br><sub><strong>NFS2015</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/WM3.png" alt="Wangan Midnight 3" width="160"><br><sub><strong>WM3 · Wangan Midnight 3</strong></sub></td>
    </tr>
  </table>
</details>

<details>
  <summary><strong>Show previews of the NFS U2 gauge designs</strong></summary>
  <br>
  <table>
    <tr>
      <td align="center"><img src="Resources/MenuPreviews/NFSU2.png" alt="NFS U2 Default gauges" width="160"><br><sub><strong>NFS U2 Default</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/NFSU2Custom.png" alt="NFS U2 Flames gauges" width="160"><br><sub><strong>#1 · Flames</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/NFSU2Custom2.png" alt="NFS U2 Griffin gauges" width="160"><br><sub><strong>#2 · Griffin</strong></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="Resources/MenuPreviews/NFSU2Custom3.png" alt="NFS U2 Tabby gauges" width="160"><br><sub><strong>#3 · Tabby</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/NFSU2Custom4.png" alt="NFS U2 Bulls Eye gauges" width="160"><br><sub><strong>#4 · Bulls Eye</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/NFSU2Custom5.png" alt="NFS U2 Supersport gauges" width="160"><br><sub><strong>#5 · Supersport</strong></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="Resources/MenuPreviews/NFSU2Custom6.png" alt="NFS U2 Retro gauges" width="160"><br><sub><strong>#6 · Retro</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/NFSU2Custom7.png" alt="NFS U2 Phantom gauges" width="160"><br><sub><strong>#7 · Phantom</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/NFSU2Custom8.png" alt="NFS U2 Invader gauges" width="160"><br><sub><strong>#8 · Invader</strong></sub></td>
    </tr>
    <tr>
      <td align="center"><img src="Resources/MenuPreviews/NFSU2Custom9.png" alt="NFS U2 Circuit gauges" width="160"><br><sub><strong>#9 · Circuit</strong></sub></td>
      <td align="center"><img src="Resources/MenuPreviews/NFSU2Custom10.png" alt="NFS U2 Bling gauges" width="160"><br><sub><strong>#10 · Bling</strong></sub></td>
      <td align="center"><sub>Each option changes the gauge artwork and styling.</sub></td>
    </tr>
  </table>
</details>

## Getting started

1. Download the latest **`.zip`** from the [Releases](https://github.com/dovahkiinv/MultiHUD/releases) page and extract the **`.ksm`** mod file.
2. Put the `.ksm` file in your KSL mods folder (commonly `CarX Drift Racing Online/Mods/`), or install it through KSL if your setup supports that.
3. Launch CarX Drift Racing Online and enter a race.
4. Open the MultiHUD window with **F5** (the default key; change it under **Settings & Themes** if needed).
5. Choose one item in **Custom HUDs** or **NFS Gauges**. Select the active item again or use the top-bar **HUD** button to turn the main dashboard off.
6. Open **Position & Scale → Start Drag Editor** to move or resize overlays. Drag an item to move it, drag a corner or use the mouse wheel to resize it, then choose **Save & Exit**.
7. Turn on and configure **DovaRadar**, **Minimap**, or **Players List** only if you want those extra overlays.

### What the customizer tabs do

- **Custom HUDs** — browse and select the 21 main dashboard themes.
- **NFS Gauges** — browse the NFS Underground 2 default gauge set and ten custom designs.
- **Colors** — select a category or individual object, set a color/HEX value and opacity, or restore defaults.
- **Radar** — enable DovaRadar and adjust its range, size, background, blind-spot warnings, view cone, road trace, and show-only-when-close behavior.
- **Minimap** — enable the separate track map, set opacity and zoom, and choose North Up or Follow Car.
- **Position & Scale** — open the drag editor, configure the Players List and its ping display, and manage named layout presets.
- **HUD Hotkeys** — assign a unique toggle key to each dashboard. Press **Delete** while assigning a key to clear that binding; **Esc** cancels.
- **Settings & Themes** — choose Auto/KM/H/MPH, set the menu key, adjust dashboard/menu opacity, and choose the red or gold menu accent.

## Important telemetry note

The dashboard reads **speed, RPM, and gear** from the game. Turbo display behavior depends on the selected HUD and the car's turbo. Some additional values drawn by the **ECUMaster ADU5** and **Haltech iC-7** themes—such as certain temperature, fuel, battery, pressure, trip, or lap-style fields—are estimated, fixed, or generated for the visual dashboard. They are **not authoritative CarX vehicle sensors or race results**; use the game's actual telemetry for those values.

## Requirements and support

- CarX Drift Racing Online for PC.
- [KSL / Kino mod loader](https://github.com/kin4stat/kino).
- Questions and community support: [DOVA Discord](https://discord.gg/ARBvXNvCXP).
- Suggestions: [MultiHUD feedback board](https://feedbackhi.com/b/multihud).

## Disclaimer

MultiHUD is a fan-made community mod and is **not affiliated with or endorsed by CarX Technologies or the companies whose games and products inspired individual dashboard designs**. Third-party names and trademarks belong to their respective owners.

---

<div align="center"><sub>Made by DOVA · MultiHUD for CarX Drift Racing Online</sub></div>
