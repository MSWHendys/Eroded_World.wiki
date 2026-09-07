<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Commands</h1><p>The main Eroded World command root is:</p><pre><code class="language-mcfunction">/eroded
</code></pre><p>Commands are divided into:</p><ul><li><p>administrative commands,</p></li><li><p>player HUD and audio settings,</p></li><li><p>Territory Claim administration,</p></li><li><p>Environmental Territory diagnostics.</p></li></ul><hr><h1>Administration</h1><h2><code inline="">/eroded reload</code></h2><p>Reloads all Eroded World configuration files.</p><pre><code class="language-mcfunction">/eroded reload
</code></pre><p><strong>Permission:</strong> OP level 2</p><p>Use this command after manually editing configuration files.</p><p>The current configuration system validates the new configuration before activating it.</p><p>If a configuration file is invalid, the reload is rejected rather than activating invalid values.</p><p>See:</p><p>[[Configuration Guide]]</p><hr><h2><code inline="">/eroded chest</code></h2><p>Gives the executing player an admin Eroded Loot Chest.</p><pre><code class="language-mcfunction">/eroded chest
</code></pre><p><strong>Permission:</strong> OP level 2</p><p>The received chest contains the internal Eroded Loot marker.</p><p>It can be used for:</p><ul><li><p>custom dungeons,</p></li><li><p>events,</p></li><li><p>admin-created loot locations,</p></li><li><p>testing the Eroded Loot system.</p></li></ul><p>The command must be executed by a player.</p><hr><h2><code inline="">/eroded energy &lt;player&gt; &lt;amount&gt;</code></h2><p>Sets a player's Energy.</p><pre><code class="language-mcfunction">/eroded energy &lt;player&gt; &lt;amount&gt;
</code></pre><p><strong>Permission:</strong> OP level 2</p><p>Example:</p><pre><code class="language-mcfunction">/eroded energy Steve 100
</code></pre><p>The minimum accepted command value is:</p><pre><code class="language-text">0
</code></pre><p>Values above the configured maximum Energy are automatically clamped to the player's maximum Energy.</p><p>For the default configuration:</p><pre><code class="language-text">Maximum Energy = 100
</code></pre><p>Setting Energy to:</p><pre><code class="language-text">0
</code></pre><p>also triggers the normal Energy Collapse state.</p><p>See:</p><p>[[Energy &amp; Stamina]]</p><hr><h1>Player HUD</h1><h2><code inline="">/eroded icon &lt;position&gt;</code></h2><p>Changes the player's Energy HUD position.</p><pre><code class="language-mcfunction">/eroded icon &lt;position&gt;
</code></pre><p><strong>Permission:</strong> Everyone</p><p>Available positions:</p><pre><code class="language-text">left_down
right_down
center_down
left_up
right_up
center_up
</code></pre><p>Example:</p><pre><code class="language-mcfunction">/eroded icon center_down
</code></pre><p>The HUD is briefly displayed after changing the position, even if Energy is currently full.</p><p>This allows the player to preview the selected location.</p><p>The setting is saved on the client.</p><hr><h1>Darkness Heartbeat Settings</h1><p>Players can individually adjust the heartbeat audio used by the Darkness system.</p><p>These commands do not require operator permission.</p><hr><h2><code inline="">/eroded sound volume &lt;1-10&gt;</code></h2><p>Changes heartbeat volume.</p><pre><code class="language-mcfunction">/eroded sound volume &lt;1-10&gt;
</code></pre><p>Example:</p><pre><code class="language-mcfunction">/eroded sound volume 7
</code></pre><p>Accepted values:</p><pre><code class="language-text">1–10
</code></pre><p>Internally this corresponds approximately to:</p>
Player value | Volume multiplier
-- | --
1 | 0.2×
10 | 1.0×

<hr><h1>Debug Keybind</h1><p>Default Eroded Debug key:</p><pre><code class="language-text">F6
</code></pre><p>The keybind can be changed in Minecraft Controls.</p><p>In the current build, F6 toggles the:</p><pre><code class="language-text">Territory Debug Overlay
</code></pre><p>The overlay displays information including:</p><h3>Territory</h3><ul><li><p><code inline="">miningScore</code></p></li><li><p>mining</p></li><li><p>pollution</p></li><li><p>forestation</p></li><li><p>Threat</p></li></ul><h3>Energy</h3><ul><li><p>current Energy,</p></li><li><p>maximum Energy,</p></li><li><p>current Energy state.</p></li></ul><h3>CG</h3><ul><li><p>Woodworking CG,</p></li><li><p>Smelting CG,</p></li><li><p>average CG.</p></li></ul><h3>Crafting Quality</h3><ul><li><p>Poor → Standard threshold,</p></li><li><p>Standard → Excellent threshold,</p></li><li><p>predicted crafting quality.</p></li></ul><blockquote><p>[!IMPORTANT]<br>The current Territory Debug Overlay is implemented for the integrated <strong>singleplayer server</strong>.</p><p>It does not currently render this server-state information while connected to a dedicated multiplayer server.</p></blockquote><hr><h1>Related Pages</h1><ul><li><p>[[Territory System]]</p></li><li><p>[[Territory &amp; Ecosystem Config]]</p></li><li><p>[[Energy &amp; Stamina]]</p></li><li><p>[[Darkness &amp; Atmosphere]]</p></li><li><p>[[Configuration Guide]]</p></li></ul></body></html><!--EndFragment-->
</body>
</html>