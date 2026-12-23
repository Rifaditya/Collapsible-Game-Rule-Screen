<p align="center">
  <img src="https://raw.githubusercontent.com/Rifaditya/Collapsible-Game-Rule-Screen/main/Images/2026-08-04_11.06.33.png" alt="Collapsible Game Rules Banner" width="85%">
</p>

<p align="center">
  <a href="https://modrinth.com/mod/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://modrinth.com/mod/dasik-library"><img src="https://img.shields.io/badge/Requires-Dasik_Library-purple?style=for-the-badge" alt="Requires Dasik Library"></a>
  <img src="https://img.shields.io/badge/Environment-Client--Side-brightgreen?style=for-the-badge" alt="Client-Side">
  <img src="https://img.shields.io/badge/Language-Java_25-orange?style=for-the-badge&logo=java" alt="Java 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-26.2%20|%2026.3+-brightgreen?style=for-the-badge" alt="Minecraft 26.2 to 26.3+">
</p>

# Collapsible Game Rules

> **"Tame the Edit Game Rules screen with collapsible category drawers, search expansion, and bounded sliders."**

## Introduction

Minecraft's default **Edit Game Rules** screen turns into a long flat list as soon as gameplay mods add custom rules. Finding a specific rule requires scrolling past dozens of unrelated entries.

**Collapsible Game Rules** reorganizes that screen on the client side into collapsible category drawers with global expand/collapse controls, search auto-expansion with highlighted matches, bounded sliders for common numeric rules, per-category default resets, and saved drawer layout memory across sessions.

Part of the **Universal UI Overhaul** companion utilities.

> [!IMPORTANT]
> **1 Jar 1 Version Policy & Dependencies:**
> - **1 Jar 1 Version Policy:** I build **1 dedicated JAR for each Minecraft version** (`26.2` and `26.3+`). Download the build matching your Minecraft installation.
> - **Modern Requirements:** Current `26.3+` releases require **Fabric API** and **Dasik Library** (`>=1.11.2`).
> - **Client-Side Only:** Runs entirely on your client with zero server installation required. Compatible with singleplayer worlds, LAN, and servers without installing it server-side.

---

## Features

### Hierarchical Collapsible Categories
- **Category Drawers:** Groups vanilla and modded GameRules into folding drawers (`Player`, `Mobs`, `Spawning`, `Updates`, and modded namespaces).
- **Single-Pass Tree Builder:** `CategoryTreeBuilder` constructs immutable `CategoryGroup` entries with cached headers and rule counts for fast drawer toggling.

### Interactive Headers & Expand/Collapse Controls
- **Visual State Indicators:** Each header shows expand/collapse carets and the total rule count inside that folder.
- **Mouse & Keyboard Support:** Left-click any category header or press `Enter` / `Space` / `Left` / `Right` while focused to fold or unfold that drawer.

<p align="center">
  <img src="https://raw.githubusercontent.com/Rifaditya/Collapsible-Game-Rule-Screen/main/Images/2026-08-04_11.06.33.png" alt="Collapsible Game Rules Screen In-Game Preview" width="85%"><br><br>
  <img src="https://raw.githubusercontent.com/Rifaditya/Collapsible-Game-Rule-Screen/main/Images/2026-08-04_10.59.57.png" alt="Expanded and Collapsed Categories Overview" width="85%">
</p>

### Global Action Toolbar
- **`[ Expand All ]` and `[ Collapse All ]`:** Sticky header controls let you open all drawers at once or fold the entire list down to category headers.
- **Ko-fi Button:** Includes a compact Ko-fi support button on the toolbar linking to the creator page.

### Search Integration & Substring Highlighting
- **Auto-Expanding Matches:** Typing in vanilla's Game Rules search box automatically unfolds categories containing matching rules, displays match counts, and collapses non-matching drawers. Clearing the search box restores your saved layout.
- **Match Highlighting:** `SearchHighlightHelper` highlights matching substrings in rule labels and descriptions.

### Per-Category Defaults Reset
- **Scoped Reset Button:** Each category header includes a reset button (`gui.collapsible-game-rules.reset_category`) that reverts only the rules in that category back to their default values without touching other categories.

### Boolean Toggles & Bounded Sliders
- **Clean Toggles & Sliders:** Replaces plain boolean buttons with styled ON/OFF toggle plates and adds bounded sliders via `GameRuleSliderHelper` for 8 common numeric rules (`randomTickSpeed` `0–20`, `spawnRadius` / `respawn_radius` `0–32`, `playersSleepingPercentage` `0–100%` step `5`, `maxEntityCramming` `0–100`, `playersNetherPortalCreativeDelay` `0–100`, `playersNetherPortalDefaultDelay` `0–100` step `5`, `snowAccumulationHeight` / `max_snow_accumulation_height` `0–8`, and `maxMinecartSpeed` `1–1000`), while keeping direct text input for unbounded rules.

### Persistent Layout Memory
- **Key-Based Persistence:** Saves expanded/collapsed categories to `config/collapsible-game-rules-state.json` keyed by translation key so changing client language does not reset your drawer layout.
- **Write-on-Dirty Exit:** Writes layout changes on screen exit (`saveIfDirty()`), migrates unversioned JSON arrays to `schemaVersion: 1`, and resets cleanly if the file is malformed.

### Modded Rule Compatibility
- **Dynamic Rule Grouping:** Reads vanilla and modded GameRules directly from the screen's rule list and formats unlocalized category keys into readable titles (`DasikMetadataHelper`).

---

## Quick Reference Matrix

| Feature Area | Vanilla Game Rules Screen | Collapsible Game Rules |
| :--- | :--- | :--- |
| **Structure** | Flat scrolling list | Collapsible hierarchical category drawers |
| **Global Controls** | None | Sticky `[ Expand All ]` & `[ Collapse All ]` buttons |
| **Resetting** | Resets entire screen/world defaults | Per-category reset button |
| **Search Behavior** | Flat filter | Auto-expands matching drawers with highlighted matches |
| **Layout Persistence** | Resets on close | Saved per key in `config/collapsible-game-rules-state.json` |
| **Server Requirement** | N/A | Client-side only (no server install required) |

---

## Controls & Quick Start

| Input Action | Target Element | Behavior |
| :--- | :--- | :--- |
| **Left-Click** | Category Header | Expands or collapses the drawer. |
| **Left-Click** | `[ Expand All ]` | Expands every category drawer. |
| **Left-Click** | `[ Collapse All ]` | Collapses all drawers and resets scroll position. |
| **Left-Click** | Reset Category Button | Resets rules inside that category to defaults. |
| **Left-Click** | Ko-fi Toolbar Button | Opens external support page. |
| **Right Arrow** | Focused Category | Expands the selected category. |
| **Left Arrow** | Focused Category | Collapses the selected category. |
| **Enter / Space** | Focused Category | Toggles the selected category. |
| **Search Input** | Search Bar | Filters rules, highlights substrings, and auto-expands matches. |

---

## Configuration & Persistence

> [!IMPORTANT]
> **Config vs. In-Game GameRules:** `config/collapsible-game-rules-state.json` stores UI drawer expansion state only. Actual GameRule values are saved inside your world (`level.dat` / `game_rules.dat`).

```json
{
  "schemaVersion": 1,
  "expandedCategories": [
    "gamerule.category.player",
    "gamerule.category.spawning",
    "gamerule.category.updates"
  ]
}
```

---

## Operational Playbook

1. **Access:** Open **Create New World -> Game Rules** or **Edit World -> Edit Game Rules** from singleplayer.
2. **Navigate Large Modpacks:** Click **`[ Collapse All ]`** to condense the list into category headers, then open only the mod category you need.
3. **Search Fast:** Type keywords like `tick` or `spawn` in the search box to reveal matching rules immediately, then clear the search box to return to your saved layout.
4. **Reset One Category:** Click a category header's reset control to restore defaults for that category alone.

---

## Recommended Sister Mods

* [**Dasik Library**](https://modrinth.com/mod/dasik-library): Core foundation library required on modern builds.
* [**Stack Size Adjuster**](https://modrinth.com/mod/ig-stack-size-adjuster): Adjust stack limits across item tiers via organized GameRules.
* [**Natural Reproduction**](https://modrinth.com/mod/dg-natural-reproduction): Autonomous multi-species animal breeding and genetics configured via categorized GameRules.

---

## Support & Credits

<p align="center">
  <a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Ko-fi"></a>
  <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a>
  <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a>
</p>

> [!NOTE]
> **Indonesian Users:** SocioBuzz and Saweria support local payment methods (Gopay, OVO, Dana, etc.) if you want to support me without using PayPal or Ko-fi.

| Role / Property | Author / Link |
| :--- | :--- |
| **Creator / Author** | **Dasik** (Rifaditya) |
| **Community** | [Official Discord](https://discord.gg/EV99bgAFqb) |
| **Collection** | Universal UI Overhaul |
| **License** | [DSRL v1.0](https://rifaditya.github.io/DSRL/license.html) |
| **Documentation** | [Official Studio Docs](https://dasik-mc-studio.pages.dev/collapsible-gamerules/) |

> [!IMPORTANT]
> **Modpack Permissions & Distribution:**<br>
> You are welcome to include this mod in any modpack on active official platforms. However, the mod file must be downloaded directly through official distribution channels (**Modrinth** or **CurseForge**). Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites, scraper portals, or unauthorized launchers is prohibited.
> <br><br>
> **License & Fork Guidelines (DSRL v1.0):**<br>
> This project is licensed under [**DSRL v1.0**](https://rifaditya.github.io/DSRL/license.html). Substantial forks or community ports must credit Dasik (Rifaditya), remain under **DSRL v1.0**, and use a distinct name, ID, and icon.<br>
> **Zero-change 1:1 re-uploads or clone forks without meaningful functional changes are not permitted.**

---

<p align="center">
  <strong>Made for the Minecraft community</strong><br>
  <em>Part of the Universal UI Overhaul</em><br>
  <em>Last updated: December 9, 2026</em><br>
  <em>Description last updated: December 9, 2026</em>
</p>
