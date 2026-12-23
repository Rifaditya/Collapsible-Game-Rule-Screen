<p align="center">
  <img src="https://raw.githubusercontent.com/Rifaditya/Collapsible-Game-Rule-Screen/main/Images/2026-08-04_11.06.33.png" alt="Collapsible Game Rules Banner" width="85%">
</p>
<p align="center">
  <a href="https://www.curseforge.com/minecraft/mc-mods/fabric-api"><img src="https://img.shields.io/badge/Requires-Fabric_API-blue?style=for-the-badge&amp;logo=fabric" alt="Requires Fabric API"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/dasik-libary"><img src="https://img.shields.io/badge/Requires-Dasik_Library-purple?style=for-the-badge" alt="Requires Dasik Library"></a>
  <img src="https://img.shields.io/badge/Environment-Client--Side-brightgreen?style=for-the-badge" alt="Client-Side">
  <img src="https://img.shields.io/badge/Language-Java_25-orange?style=for-the-badge&amp;logo=java" alt="Java 25">
  <a href="https://rifaditya.github.io/DSRL/license.html"><img src="https://img.shields.io/badge/License-DSRL_v1.0-green?style=for-the-badge" alt="License DSRL v1.0"></a>
  <img src="https://img.shields.io/badge/Minecraft-26.2%20|%2026.3+-brightgreen?style=for-the-badge" alt="Minecraft 26.2 to 26.3+">
</p>
<h2>Collapsible Game Rules</h2>
<blockquote><p><strong>"Tame the Edit Game Rules screen with collapsible category drawers, search expansion, and bounded sliders."</strong></p></blockquote>
<h2>Introduction</h2>
<p>Minecraft's default <strong>Edit Game Rules</strong> screen turns into a long flat list as soon as gameplay mods add custom rules. Finding a specific rule requires scrolling past dozens of unrelated entries.</p>
<p><strong>Collapsible Game Rules</strong> reorganizes that screen on the client side into collapsible category drawers with global expand/collapse controls, search auto-expansion with highlighted matches, bounded sliders for common numeric rules, per-category default resets, and saved drawer layout memory across sessions.</p>
<p>Part of the <strong>Universal UI Overhaul</strong> companion utilities.</p>
<blockquote><p><strong>1 Jar 1 Version Policy &amp; Dependencies:</strong> - <strong>1 Jar 1 Version Policy:</strong> I build <strong>1 dedicated JAR for each Minecraft version</strong> (<code>26.2</code> and <code>26.3+</code>). Download the build matching your Minecraft installation. - <strong>Modern Requirements:</strong> Current <code>26.3+</code> releases require <strong>Fabric API</strong> and <strong>Dasik Library</strong> (<code>&gt;=1.11.2</code>). - <strong>Client-Side Only:</strong> Runs entirely on your client with zero server installation required. Compatible with singleplayer worlds, LAN, and servers without installing it server-side.</p></blockquote>
<hr>
<h2>Features</h2>
<h3>Hierarchical Collapsible Categories</h3>
<ul>
  <li><strong>Category Drawers:</strong> Groups vanilla and modded GameRules into folding drawers (<code>Player</code>, <code>Mobs</code>, <code>Spawning</code>, <code>Updates</code>, and modded namespaces).</li>
  <li><strong>Single-Pass Tree Builder:</strong> <code>CategoryTreeBuilder</code> constructs immutable <code>CategoryGroup</code> entries with cached headers and rule counts for fast drawer toggling.</li>
</ul>
<h3>Interactive Headers &amp; Expand/Collapse Controls</h3>
<ul>
  <li><strong>Visual State Indicators:</strong> Each header shows expand/collapse carets and the total rule count inside that folder.</li>
  <li><strong>Mouse &amp; Keyboard Support:</strong> Left-click any category header or press <code>Enter</code> / <code>Space</code> / <code>Left</code> / <code>Right</code> while focused to fold or unfold that drawer.</li>
</ul>
<p align="center">
  <img src="https://raw.githubusercontent.com/Rifaditya/Collapsible-Game-Rule-Screen/main/Images/2026-08-04_11.06.33.png" alt="Collapsible Game Rules Screen In-Game Preview" width="85%"><br><br>
  <img src="https://raw.githubusercontent.com/Rifaditya/Collapsible-Game-Rule-Screen/main/Images/2026-08-04_10.59.57.png" alt="Expanded and Collapsed Categories Overview" width="85%">
</p>
<h3>Global Action Toolbar</h3>
<ul>
  <li><strong><code>[ Expand All ]</code> and <code>[ Collapse All ]</code>:</strong> Sticky header controls let you open all drawers at once or fold the entire list down to category headers.</li>
  <li><strong>Ko-fi Button:</strong> Includes a compact Ko-fi support button on the toolbar linking to the creator page.</li>
</ul>
<h3>Search Integration &amp; Substring Highlighting</h3>
<ul>
  <li><strong>Auto-Expanding Matches:</strong> Typing in vanilla's Game Rules search box automatically unfolds categories containing matching rules, displays match counts, and collapses non-matching drawers. Clearing the search box restores your saved layout.</li>
  <li><strong>Match Highlighting:</strong> <code>SearchHighlightHelper</code> highlights matching substrings in rule labels and descriptions.</li>
</ul>
<h3>Per-Category Defaults Reset</h3>
<ul>
  <li><strong>Scoped Reset Button:</strong> Each category header includes a reset button (<code>gui.collapsible-game-rules.reset_category</code>) that reverts only the rules in that category back to their default values without touching other categories.</li>
</ul>
<h3>Boolean Toggles &amp; Bounded Sliders</h3>
<ul>
  <li><strong>Clean Toggles &amp; Sliders:</strong> Replaces plain boolean buttons with styled ON/OFF toggle plates and adds bounded sliders via <code>GameRuleSliderHelper</code> for 8 common numeric rules (<code>randomTickSpeed</code> <code>0–20</code>, <code>spawnRadius</code> / <code>respawn_radius</code> <code>0–32</code>, <code>playersSleepingPercentage</code> <code>0–100%</code> step <code>5</code>, <code>maxEntityCramming</code> <code>0–100</code>, <code>playersNetherPortalCreativeDelay</code> <code>0–100</code>, <code>playersNetherPortalDefaultDelay</code> <code>0–100</code> step <code>5</code>, <code>snowAccumulationHeight</code> / <code>max_snow_accumulation_height</code> <code>0–8</code>, and <code>maxMinecartSpeed</code> <code>1–1000</code>), while keeping direct text input for unbounded rules.</li>
</ul>
<h3>Persistent Layout Memory</h3>
<ul>
  <li><strong>Key-Based Persistence:</strong> Saves expanded/collapsed categories to <code>config/collapsible-game-rules-state.json</code> keyed by translation key so changing client language does not reset your drawer layout.</li>
  <li><strong>Write-on-Dirty Exit:</strong> Writes layout changes on screen exit (<code>saveIfDirty()</code>), migrates unversioned JSON arrays to <code>schemaVersion: 1</code>, and resets cleanly if the file is malformed.</li>
</ul>
<h3>Modded Rule Compatibility</h3>
<ul>
  <li><strong>Dynamic Rule Grouping:</strong> Reads vanilla and modded GameRules directly from the screen's rule list and formats unlocalized category keys into readable titles (<code>DasikMetadataHelper</code>).</li>
</ul>
<hr>
<h2>Quick Reference Matrix</h2>
<table>
  <thead>
    <tr>
      <th>Feature Area</th>
      <th>Vanilla Game Rules Screen</th>
      <th>Collapsible Game Rules</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Structure</strong></td>
      <td>Flat scrolling list</td>
      <td>Collapsible hierarchical category drawers</td>
    </tr>
    <tr>
      <td><strong>Global Controls</strong></td>
      <td>None</td>
      <td>Sticky <code>[ Expand All ]</code> &amp; <code>[ Collapse All ]</code> buttons</td>
    </tr>
    <tr>
      <td><strong>Resetting</strong></td>
      <td>Resets entire screen/world defaults</td>
      <td>Per-category reset button</td>
    </tr>
    <tr>
      <td><strong>Search Behavior</strong></td>
      <td>Flat filter</td>
      <td>Auto-expands matching drawers with highlighted matches</td>
    </tr>
    <tr>
      <td><strong>Layout Persistence</strong></td>
      <td>Resets on close</td>
      <td>Saved per key in <code>config/collapsible-game-rules-state.json</code></td>
    </tr>
    <tr>
      <td><strong>Server Requirement</strong></td>
      <td>N/A</td>
      <td>Client-side only (no server install required)</td>
    </tr>
  </tbody>
</table>
<hr>
<h2>Controls &amp; Quick Start</h2>
<table>
  <thead>
    <tr>
      <th>Input Action</th>
      <th>Target Element</th>
      <th>Behavior</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Left-Click</strong></td>
      <td>Category Header</td>
      <td>Expands or collapses the drawer.</td>
    </tr>
    <tr>
      <td><strong>Left-Click</strong></td>
      <td><code>[ Expand All ]</code></td>
      <td>Expands every category drawer.</td>
    </tr>
    <tr>
      <td><strong>Left-Click</strong></td>
      <td><code>[ Collapse All ]</code></td>
      <td>Collapses all drawers and resets scroll position.</td>
    </tr>
    <tr>
      <td><strong>Left-Click</strong></td>
      <td>Reset Category Button</td>
      <td>Resets rules inside that category to defaults.</td>
    </tr>
    <tr>
      <td><strong>Left-Click</strong></td>
      <td>Ko-fi Toolbar Button</td>
      <td>Opens external support page.</td>
    </tr>
    <tr>
      <td><strong>Right Arrow</strong></td>
      <td>Focused Category</td>
      <td>Expands the selected category.</td>
    </tr>
    <tr>
      <td><strong>Left Arrow</strong></td>
      <td>Focused Category</td>
      <td>Collapses the selected category.</td>
    </tr>
    <tr>
      <td><strong>Enter / Space</strong></td>
      <td>Focused Category</td>
      <td>Toggles the selected category.</td>
    </tr>
    <tr>
      <td><strong>Search Input</strong></td>
      <td>Search Bar</td>
      <td>Filters rules, highlights substrings, and auto-expands matches.</td>
    </tr>
  </tbody>
</table>
<hr>
<h2>Configuration &amp; Persistence</h2>
<blockquote><p><strong>Config vs. In-Game GameRules:</strong> <code>config/collapsible-game-rules-state.json</code> stores UI drawer expansion state only. Actual GameRule values are saved inside your world (<code>level.dat</code> / <code>game_rules.dat</code>).</p></blockquote>
<pre><code>{
  &quot;schemaVersion&quot;: 1,
  &quot;expandedCategories&quot;: [
    &quot;gamerule.category.player&quot;,
    &quot;gamerule.category.spawning&quot;,
    &quot;gamerule.category.updates&quot;
  ]
}</code></pre>
<hr>
<h2>Operational Playbook</h2>
<ol>
  <li><strong>Access:</strong> Open <strong>Create New World -> Game Rules</strong> or <strong>Edit World -> Edit Game Rules</strong> from singleplayer.</li>
  <li><strong>Navigate Large Modpacks:</strong> Click <strong><code>[ Collapse All ]</code></strong> to condense the list into category headers, then open only the mod category you need.</li>
  <li><strong>Search Fast:</strong> Type keywords like <code>tick</code> or <code>spawn</code> in the search box to reveal matching rules immediately, then clear the search box to return to your saved layout.</li>
  <li><strong>Reset One Category:</strong> Click a category header's reset control to restore defaults for that category alone.</li>
</ol>
<hr>
<h2>Recommended Sister Mods</h2>
<ul>
  <li><a href="https://www.curseforge.com/minecraft/mc-mods/dasik-libary"><strong>Dasik Library</strong></a>: Core foundation library required on modern builds.</li>
  <li><a href="https://www.curseforge.com/minecraft/mc-mods/ig-stack-size-adjuster"><strong>Stack Size Adjuster</strong></a>: Adjust stack limits across item tiers via organized GameRules.</li>
  <li><a href="https://www.curseforge.com/minecraft/mc-mods/dg-natural-reproduction"><strong>Natural Reproduction</strong></a>: Autonomous multi-species animal breeding and genetics configured via categorized GameRules.</li>
</ul>
<hr>
<h2>Support &amp; Credits</h2>
<p align="center">
  <a href="https://ko-fi.com/dasikigaijin/tip"><img src="https://img.shields.io/badge/Ko--fi-Support%20Me-FF5E5B?style=for-the-badge&amp;logo=ko-fi&amp;logoColor=white" alt="Ko-fi"></a>
  <a href="https://sociabuzz.com/dasikigaijin/tribe"><img src="https://img.shields.io/badge/SocioBuzz-Local_Support-7BB32E?style=for-the-badge" alt="SocioBuzz"></a>
  <a href="https://saweria.co/DasikIgaijinn"><img src="https://img.shields.io/badge/Saweria-Local_Support-FFA500?style=for-the-badge" alt="Saweria"></a>
</p>
<blockquote><p><strong>Indonesian Users:</strong> SocioBuzz and Saweria support local payment methods (Gopay, OVO, Dana, etc.) if you want to support me without using PayPal or Ko-fi.</p></blockquote>
<table>
  <thead>
    <tr>
      <th>Role / Property</th>
      <th>Author / Link</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Creator / Author</strong></td>
      <td><strong>Dasik</strong> (Rifaditya)</td>
    </tr>
    <tr>
      <td><strong>Community</strong></td>
      <td><a href="https://discord.gg/EV99bgAFqb">Official Discord</a></td>
    </tr>
    <tr>
      <td><strong>Collection</strong></td>
      <td>Universal UI Overhaul</td>
    </tr>
    <tr>
      <td><strong>License</strong></td>
      <td><a href="https://rifaditya.github.io/DSRL/license.html">DSRL v1.0</a></td>
    </tr>
    <tr>
      <td><strong>Documentation</strong></td>
      <td><a href="https://dasik-mc-studio.pages.dev/collapsible-gamerules/">Official Studio Docs</a></td>
    </tr>
  </tbody>
</table>
<blockquote><p><strong>Modpack Permissions &amp; Distribution:</strong><br> You are welcome to include this mod in any modpack on active official platforms. However, the mod file must be downloaded directly through official distribution channels (<strong>Modrinth</strong> or <strong>CurseForge</strong>). Re-uploading, mirroring, or redistributing the original mod JAR to third-party mirror sites, scraper portals, or unauthorized launchers is prohibited. <br><br> <strong>License &amp; Fork Guidelines (DSRL v1.0):</strong><br> This project is licensed under <a href="https://rifaditya.github.io/DSRL/license.html"><strong>DSRL v1.0</strong></a>. Substantial forks or community ports must credit Dasik (Rifaditya), remain under <strong>DSRL v1.0</strong>, and use a distinct name, ID, and icon.<br> <strong>Zero-change 1:1 re-uploads or clone forks without meaningful functional changes are not permitted.</strong></p></blockquote>
<hr>
<p align="center">
  <strong>Made for the Minecraft community</strong><br>
  <em>Part of the Universal UI Overhaul</em><br><em>Last updated: December 9, 2026</em><br><em>Description last updated: December 9, 2026</em></p>