<html>
<body>
<!--StartFragment--><html><head></head><body><h1>energy.json</h1><p>Configuration file:</p><pre><code class="language-text">config/ErodedWorld/energy.json
</code></pre><p>This file controls the main Energy system, mining Energy consumption, Energy-based mining speed, regeneration, food recovery, Energy Collapse, warnings and the Energy HUD.</p><blockquote><p>[!NOTE]<br>Sprinting and dodging use Energy as well, but their individual costs are configured in <code inline="">combat.json</code>.</p><p>See [[Combat &amp; Movement Config]].</p></blockquote><hr><h1>Server Settings</h1><h2>Global Energy settings</h2>
Setting | Default | Meaning
-- | -- | --
server.enabled | true | Master switch for the server-side Energy system.
server.fatigueWhenExhausted | true | Enables the legacy Mining Fatigue fallback when exhausted if Energy-based mining speed scaling is disabled.

<p>This intentionally makes more serious Energy states remain visible longer.</p><h3>Legacy warning duration</h3><pre><code class="language-text">client.hud.warningMessageTime = 60
</code></pre><p>is retained for other non-state HUD messages.</p><p>The Tired, Exhausted and Empty warnings use their dedicated millisecond values instead.</p><hr><h1>Recommended tuning</h1><h2>Make mining less demanding</h2><p>Increase:</p><pre><code class="language-text">hardBlocks.blocksPerEnergy
softBlocks.blocksPerEnergy
</code></pre><p>For example:</p><pre><code class="language-json">"hardBlocks": {
  "blocksPerEnergy": 6
}
</code></pre><p>means more hard blocks can be mined before one Energy is consumed.</p><hr><h2>Make wrong tools less punishing</h2><p>Decrease:</p><pre><code class="language-text">hardBlocks.wrongToolMultiplier
softBlocks.wrongToolMultiplier
</code></pre><hr><h2>Make low Energy less restrictive</h2><p>Increase:</p><pre><code class="language-text">reducedSpeedPercent
criticalSpeedPercent
</code></pre><p>Example:</p><pre><code class="language-json">"reducedSpeedPercent": 70,
"criticalSpeedPercent": 25
</code></pre><hr><h2>Allow faster recovery</h2><p>Decrease:</p><pre><code class="language-text">regenIntervalSeconds
</code></pre><p>or increase:</p><pre><code class="language-text">energyPerSegment
</code></pre><blockquote><p>[!WARNING]<br><code inline="">energyPerSegment</code> is also used by some Energy work costs, including anvil and smithing operations. Changing it has wider effects than changing only the regeneration interval.</p></blockquote><hr><h2>Prevent mining at zero Energy</h2><p>Set:</p><pre><code class="language-json">"allowMiningAtZero": false
</code></pre><p>When Energy-based mining speed scaling is active, mining speed becomes zero at 0 Energy.</p><hr><h1>Validation</h1><p>The current configuration system validates important Energy values during loading and <code inline="">/eroded reload</code>.</p><p>Examples include:</p><ul><li><p><code inline="">maxEnergy</code> must be at least <code inline="">1</code>,</p></li><li><p>mining block counts must be at least <code inline="">1</code>,</p></li><li><p>tool multipliers must be at least <code inline="">1</code>,</p></li><li><p>Energy percentages must remain between <code inline="">0</code> and <code inline="">100</code>,</p></li><li><p><code inline="">reducedSpeedFromPercent</code> must be lower than <code inline="">fullSpeedFromPercent</code>,</p></li><li><p><code inline="">movementSpeedMultiplier</code> must remain between <code inline="">0.0</code> and <code inline="">1.0</code>,</p></li><li><p>Energy state thresholds must remain in the correct order.</p></li></ul><p>Invalid configuration values are rejected rather than silently being activated.</p><hr><blockquote><p>[!NOTE]<br>Server settings control actual Energy gameplay.</p><p>Client HUD settings control presentation and warning visibility.</p></blockquote><p>See also:</p><ul><li><p>[[Energy &amp; Stamina]]</p></li><li><p>[[Combat &amp; Movement Config]]</p></li><li><p>[[Crafting &amp; Quality Config]]</p></li></ul></body></html><!--EndFragment-->
</body>
</html>