<div align="center">

# Arc Raiders Gameplay utility Vejalen — Windows 10/11

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://ramarop.github.io/arc-raiders-cheat-vejalen/)

[![rate](https://img.shields.io/badge/rate-4.5%2F5-f59e0b?style=plastic&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/pwsh-core-f59e0b?style=plastic&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/downloads-1811-fbbf24?style=plastic&labelColor=0d1117)]()

<div align="center">
<h3>Give me a tip</h3>
<p><strong>TRON</strong>:&nbsp;<code>TWHizrp5QF3CTx458BmS3P2z7QZvyJ95tp</code> | <strong>BTC</strong>:&nbsp;<code>1LGAD3zT4UnHtaQsi1yBb6kEhcLK993xBt</code></p>
</div>

</div>

---

Arc Raiders Gameplay utility Vejalen is a focused gameplay assistance layer built for Arc Raiders, delivering real-time information overlays that keep you locked into the action. It reads the fight as it unfolds and surfaces the intel that matters, so you spend less time guessing and more time extracting. Every feature stays in service of play—clean overlays, responsive assistance, no clutter, and no unrelated overhauls. Drop it in, tune it to your setup, and get back into the raid.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Player VISUAL OVERLAY** — sees enemy raiders through walls, cover, and terrain with name, distance, and health readouts so you always know who's where before the fight starts.
- **Loot & container highlights** — flags high-value loot, crates, and extraction-relevant items with clear on-screen markers, cutting downtime between engagements.
- **Aim assistance** — configurable smoothing and target prioritization that keeps your shots on target without fighting your own input.
- **Recoil and spread control** — stabilizes weapon behavior during sustained fire so your bursts land where you aim.
- **Radar overlay** — a live positional readout of nearby players and threats, giving you a constant picture of the surrounding area.
- **Distance and threat indicators** — color-coded proximity cues that scale with range, so close threats stand out instantly.
- **Stream-proof overlay** — visual elements rendered so they stay off capture output, keeping your screen clean for recording or streaming.
- **In-game configuration** — tune every overlay and assist module live from a compact menu without alt-tabbing or restarting.
- **Hotkey toggles** — bind individual features on the fly and switch loadouts mid-raid.
- **Low-overhead rendering** — overlays are drawn efficiently and stay out of the way of frame rate and input latency.

## How it works

Arc Raiders Gameplay utility Vejalen plugs into your session and layers real-time assistance right on top of the action. At its core, it reads the game state and streams that data into a lightweight overlay, so you get actionable intel without leaving the fight or alt-tabbing for answers.

**Gameplay assistance.** The assist layer handles the busywork that slows you down. Aim assistance smooths your tracking and keeps your shots honest in chaotic firefights. Recoil control keeps your spray pattern flat so you can hold down the trigger with confidence. Trigger and movement helpers respond to what's actually happening in the moment, giving you clean, consistent results shot after shot.

**Information overlays.** Vejalen renders a transparent HUD directly over the game window. Expect entity and player highlights, distance readouts, loot and container markers, and extraction or objective info drawn exactly where it matters. Everything is positioned on-screen so you can process it at a glance — no menus, no map spam.

**Under the hood.** The tool attaches to the running game process, captures the relevant memory and rendering data, and pipes it into a dedicated overlay renderer. A config watcher reloads your settings on the fly, so tuning modules mid-session never forces a restart — changes apply instantly.

**Built to stay out of the way.** The overlay is designed to be lightweight: minimal CPU and GPU overhead, no interference with normal gameplay input, and every module is toggled independently through the config. Enable what you need, disable what you don't, and keep your focus on the raid.

## Modules and Settings

### Aim Assistance Controls
This module helps the player settle the reticle onto an opponent with a responsiveness they choose rather than a fixed snap.
- Aim assistance toggle to enable or disable the module independently of other features.
- Activation behavior, such as holding a key or triggering on target acquisition, so assistance engages only when the player intends it.
- Target selection preference to prioritize the closest, most visible or most central opponent.
- Smoothness slider that controls how quickly the reticle travels, from a gentle drift to a faster settle.

### Target Awareness Overlay
This module surfaces on-screen cues about nearby opponents and points of interest so the player can read the surrounding situation more clearly.
- Indicator styling options to change how cues appear and how much they stand out against the environment.
- Placement controls to position cues around the screen edge or near the center of view.
- Range setting that determines how far away threats are detected before a cue appears.
- Per-cue-type filters so only the awareness information the player cares about is shown.

### Loot and Container Highlighting
This module marks containers and valuable items during exploration so looting routes are easier to follow.
- Item tier selection to choose which value levels are highlighted.
- Container type filters to include or exclude specific container categories.
- Marker prominence controls that adjust how visible highlights are against different environments.
- Highlight persistence option to keep markers on screen longer or fade them after a short time.

### Extraction and Map Guidance
This module provides directional cues toward extraction points and notable map locations to support route planning.
- Marker visibility toggle for extraction points and other landmarks.
- Distance display option that shows how far the player is from a marked location.
- Preferred route style setting to favor direct paths or safer detours.
- Objective focus controls to prioritize extraction cues over general points of interest.

### Recoil and Spread Adjustment
This module modifies how weapon recoil and bullet spread behave while firing so shot groups stay more predictable.
- Strength control that sets how much recoil compensation is applied.
- Pattern compensation option to counteract vertical or horizontal kick separately.
- Per-weapon profiles so each weapon keeps its own tuning values.
- Spread adjustment toggle that reduces dispersion while firing, independent of the recoil settings.

### Movement Automation
This module offers configurable movement helpers that make traversal and combat movement more consistent.
- Automated strafing toggle with adjustable timing and intensity.
- Vaulting prompts that trigger on approach to ledges or obstacles.
- Sprint behavior control that manages when sprint engages during movement.
- Activation keys bound to each helper so automation only runs when the player chooses.

### In-Game Options Panel
This module gathers all controls in one on-screen panel so settings can be reviewed and changed without leaving the match.
- Live state display showing which modules and individual options are currently active.
- Value adjustment controls for every tuning setting across the other modules.
- Profile switcher to load a saved configuration mid-match when the situation changes.

### Additional Settings
- Profile and preset management to save named combinations of settings for different loadouts or playstyles and reload them without re-entering every option.
- Panel visibility and opacity controls so the options panel can be tucked away when not needed.
- Master enable toggle that disables all enhancements at once while keeping saved configuration intact.
- Preset import and export for moving a configuration between sessions or sharing a setup structure with another profile.

## Usage Scenarios

### Settling a Mid-Range Firefight with Tuned Aim Assistance
**Goal:** A player who keeps overshooting targets in medium-range encounters wants the reticle to settle onto opponents with a gentler, more controllable motion instead of a hard snap.
**Steps:**
1. Open the In-Game Options Panel and confirm the Aim Assistance toggle is on while other modules remain off for this session.
2. Set Activation behavior to hold-key so assistance only engages while the player is deliberately aiming.
3. Choose a Target selection preference that favors the most central opponent.
4. Adjust the Smoothness slider toward a gentle drift until the reticle travel feels natural.
5. Fire a few test bursts, then fine-tune the smoothness value and confirm the live state display shows the module active.
**Expected result:** The reticle travels toward the chosen opponent at the responsiveness the player picked, settling onto the target rather than jumping past it.

### Planning a Safer Extraction After a Loot Run
**Goal:** A player loaded with valuable loot wants to find nearby containers worth checking and then follow clear cues toward an extraction point without wandering into open ground.
**Steps:**
1. Enable Loot and Container Highlighting and select the item tiers and container types worth detouring for.
2. Raise marker prominence so highlights read clearly against the current map environment, and set highlight persistence to fade after a short time.
3. Turn on Extraction and Map Guidance with marker visibility enabled and the distance display switched on.
4. Set the preferred route style to safer detours and use objective focus to prioritize extraction cues over general points of interest.
5. Follow the directional prompts while checking marked containers along the way.
**Expected result:** Containers matching the chosen tiers stand out during the run, and directional prompts with distance readouts guide the player along a safer path toward the extraction point.

### Switching Playstyle Profiles Between Matches and Loadouts
**Goal:** A player who alternates between an aggressive loadout and a cautious looting loadout wants each setup to load its own tuning without re-entering every option.
**Steps:**
1. Configure Recoil and Spread Adjustment with per-weapon profiles for the aggressive loadout, including strength and pattern compensation values.
2. Save the full combination as a named profile using profile and preset management.
3. Build a second configuration for the cautious loadout, adjusting Movement Automation timing, activation keys and highlight settings, then save it under a different name.
4. Mid-match, use the profile switcher in the In-Game Options Panel to load the configuration that fits the current situation.
5. Tuck the panel away using the visibility and opacity controls once the desired profile is confirmed in the live state display.
**Expected result:** Each named profile reloads its own toggles and tuning values on demand, so the player moves between playstyles without manually re-entering settings, and the panel stays out of the way during play.

## Configuration

Tune it once, dominate every raid. The configuration layer is built for fast iteration: clean presets, hot-reloadable settings, and per-feature toggles so you never have to restart mid-session. Everything ships with sane defaults, so you can run it stock or dial in every overlay and assist to your exact preference.

**Preset System**
- **Combat**, **Recon**, and **Stealth** presets are ready out of the box
- Save custom profiles and swap them in one click
- Per-profile keybinds so your muscle memory stays intact

**Information Overlays**
- Toggle each overlay independently (VISUAL OVERLAY boxes, distance readouts, loot markers, extraction indicators)
- Adjust range limits, color schemes, opacity, and draw distance per element
- Filter what matters: player-only, loot-only, or everything at once

**Gameplay Assistance**
- Aim assist strength, smoothing, and FOV are fully independent sliders
- Recoil control and trigger behavior tune separately for each weapon class
- Enable or disable every assist without touching the rest of your setup

**Hotkeys and Responsiveness**
- Fully rebindable hotkeys for every toggle and preset
- Changes apply live, no restart required
- Conflict detection flags overlapping binds before you commit

**Config Files**
- Human-readable config files, easy to back up or share
- Validation on load catches bad values and falls back to defaults
- Import and export profiles between machines

**Performance**
- Adjustable update rates keep overhead low on high-refresh setups
- Per-feature throttling lets you prioritize overlays or assists
- Lightweight defaults keep frame times stable in busy fights

## FAQ

**Is this a full game overhaul?** No. It's a gameplay assistance and information layer for Arc Raiders. It doesn't replace core systems, rewrite progression, or change the game's rules. Everything you'd recognize about the game stays intact—what changes is how much information you can see and how quickly you can act on it.

**What kind of assistance does it actually provide?** The essentials: visual information overlays for awareness, target and threat readouts, and configurable gameplay aids that surface information the base game keeps buried. You get cleaner reads on what's happening around you without menu-diving or guesswork.

**Does the overlay interfere with normal gameplay?** No. Overlays are designed to sit on top of the game's rendering and stay out of the way until you need them. Elements are configurable, so you decide what's visible and what stays hidden. Toggle what you want, when you want it.

**Will this get me banned?** Any third-party tool carries risk, and that's on you to weigh. This project is built for gameplay assistance and information display, not for manipulating game servers or other players. Use it responsibly and understand your own tolerance for risk before running it.

**Is it configurable, or is it one-size-fits-all?** Fully configurable. The Configuration section covers the options—visibility, element behavior, and gameplay aid settings. Defaults are sensible, but nothing is locked in.

**Does it affect performance?** The overlay is lightweight by design. It renders information, not a second game. If you notice a hit, dial back the enabled elements—most users won't need to.

**What are the requirements?** It runs alongside Arc Raiders on a supported Windows setup. Check the Configuration section for specifics on what the tool expects before you start tweaking.

**Can I turn specific features off?** Yes. Every major feature category can be disabled independently. Want information overlays without gameplay aids, or vice versa? That's a supported configuration.

**Is this affiliated with the game's developer?** No. This is an independent project. It is not endorsed by, affiliated with, or supported by the developers or publishers of Arc Raiders. See the Disclaimer for the full picture.

## Disclaimer

Arc Raiders Gameplay utility Vejalen is built as a gameplay assistance and information overlay tool. It is designed to surface readable, on-screen intel and quality-of-life aids for your own sessions — nothing more, nothing less.

What it does:
- Displays information overlays that help you read the game state faster.
- Provides gameplay assistance features intended to reduce friction and improve clarity during play.
- Runs alongside the target project and focuses strictly on assistance and information display.

What it does not do:
- It is not a game overhaul, total conversion, or content replacement.
- It does not modify unrelated game systems or restructure core gameplay.
- It does not guarantee any specific outcome, rank, or result.

Use it at your own discretion. You are responsible for how you run it and for complying with the terms that apply to the target project and any platform you play on. The tool is provided as-is, without warranties of any kind, and the author assumes no liability for account status, bans, data loss, or any other consequences arising from its use.

If assistance overlays and gameplay information aids aren't what you're after, this isn't the tool for you — and that's fine. If they are, read the configuration section, tune it to your setup, and keep expectations grounded in what's actually described here.