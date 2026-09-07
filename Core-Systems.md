<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Energy &amp; Stamina</h1><p>Energy is the main physical resource that limits how much demanding activity a player can perform.</p><p>It affects movement, combat actions, mining, crafting and recovery. The system is server-authoritative: the client displays synchronized information, but the server decides Energy consumption, recovery and restrictions.</p><hr><h2>What consumes Energy</h2><p>Depending on configuration and enabled systems, Energy can be consumed by:</p><ul><li><p>sprinting,</p></li><li><p>dodging,</p></li><li><p>mining,</p></li><li><p>crafting,</p></li><li><p>anvil and smithing actions,</p></li><li><p>other Energy-integrated survival actions.</p></li></ul><p>Different actions use Energy in different ways.</p><p>For example, sprinting drains Energy continuously, dodging has a fixed cost, while mining accumulates work and consumes Energy according to the type of block and tool being used.</p><hr><h2>Energy states</h2><p>With the default configuration, the maximum Energy is:</p><pre><code class="language-text">100
</code></pre><p>The current Energy percentage determines the player's state:</p>
State | Default range | Meaning
-- | -- | --
Normal | 51–100% | Normal performance.
Tired | 21–50% | Warning state. Mining speed is reduced.
Exhausted | 1–20% | Critical Energy level. Mining becomes very slow and demanding actions become difficult to maintain.
Empty | 0% | The player enters Energy Collapse.

<p>The default configuration allows mining at zero Energy:</p><pre><code class="language-json">"allowMiningAtZero": true
</code></pre><p>This means reaching zero Energy does not permanently prevent the player from breaking blocks.</p><p>However, mining remains extremely slow and reaching zero also triggers Energy Collapse.</p><p>Passive Energy regeneration is normally paused while the player is actively mining. This prevents slow mining from regenerating more Energy than the mining itself consumes.</p><hr><h2>Energy Collapse</h2><p>When Energy reaches exactly <code inline="">0</code>, the player enters a temporary Energy Collapse.</p><p>Default collapse duration:</p><pre><code class="language-text">5 seconds
</code></pre><p>During the collapse:</p><ul><li><p>sprinting is forcibly stopped,</p></li><li><p>movement speed is reduced,</p></li><li><p>Energy remains at zero,</p></li><li><p>normal passive recovery does not occur until the collapse ends.</p></li></ul><p>Default movement multiplier:</p><pre><code class="language-text">50%
</code></pre><p>After the collapse expires, the player automatically recovers to:</p><pre><code class="language-text">1 Energy
</code></pre><p>and normal Energy regeneration can continue.</p><p>Energy Collapse is separate from the cave-collapse system.</p><hr><h2>Sprinting</h2><p>Sprinting consumes Energy continuously.</p><p>With the default combat configuration:</p><pre><code class="language-text">1 Energy every 10 ticks
</code></pre><p>The player must normally have at least:</p><pre><code class="language-text">2 Energy
</code></pre><p>to continue sprinting.</p><p>When Energy becomes too low, sprinting is stopped.</p><p>Sprint settings are configured in <code inline="">combat.json</code>.</p><p>See [[Combat &amp; Movement Config]].</p><hr><h2>Dodging</h2><p>Dodging also consumes Energy.</p><p>Default dodge cost:</p><pre><code class="language-text">15 Energy
</code></pre><p>If the player cannot afford the Energy cost, the dodge does not occur.</p><p>Dodge cost, cooldown and movement distance are configured separately in <code inline="">combat.json</code>.</p><hr><h2>Recovery</h2><p>Energy can recover in several ways.</p><h3>Passive regeneration</h3><p>Passive regeneration is enabled by default.</p><p>Default regeneration:</p><pre><code class="language-text">+1 Energy every 15 seconds
</code></pre><p>Passive regeneration continues until maximum Energy is reached.</p><p>Active mining can pause the passive regeneration timer.</p><h3>Sleep</h3><p>Sleeping restores Energy completely by default.</p><pre><code class="language-json">"sleepRestoresFull": true
</code></pre><h3>Food</h3><p>Eating food can restore additional Energy.</p><p>Food is evaluated by category, including:</p><ul><li><p>fruit,</p></li><li><p>vegetables,</p></li><li><p>grain,</p></li><li><p>meat,</p></li><li><p>fish,</p></li><li><p>meals,</p></li><li><p>special foods.</p></li></ul><p>Raw, cooked and processed foods can use different multipliers.</p><p>Dangerous or poisonous food can instead reduce Energy and cause negative effects.</p><p>The exact values can be changed in <code inline="">energy.json</code>.</p><hr><h2>Energy Drink</h2><p>The <strong>Energy Drink</strong> is a special recovery item.</p><pre><code class="language-text">eroded:energy_drink
</code></pre><p>When consumed, it restores Energy directly to:</p><pre><code class="language-text">100%
</code></pre><p>The Energy Drink cannot be consumed while Energy is already full.</p><p>It is intended as a powerful emergency recovery item.</p><hr><h2>Energy Stabilizer</h2><p>The <strong>Energy Stabilizer</strong> uses the internal item ID:</p><pre><code class="language-text">eroded:adrenaline_shot
</code></pre><p>When consumed, it temporarily prevents Energy consumption.</p><p>Default immunity duration:</p><pre><code class="language-text">120 seconds
</code></pre><p>During this immunity window, Energy-consuming actions normally do not reduce the player's Energy.</p><p>The Stabilizer does not permanently disable the Energy system and does not replace normal recovery.</p><p>It is designed as an emergency survival item.</p><hr><h2>HUD</h2><p>The Energy HUD displays the player's synchronized Energy status.</p><p>By default, the HUD is hidden while Energy is completely full and appears when Energy starts decreasing.</p><p>The HUD also changes its visual state as Energy falls.</p><p>Default HUD thresholds include:</p><pre><code class="language-text">Green:  51%+
Yellow: 35%+
Orange: 25%+
Blink:  below 20%
</code></pre><p>The HUD position can be changed with:</p><pre><code class="language-text">/eroded icon &lt;position&gt;
</code></pre><p>Available positions:</p><pre><code class="language-text">left_down
right_down
center_down
left_up
right_up
center_up
</code></pre><p>Changing the HUD position briefly displays the Energy indicator so the new position can be previewed.</p><hr><h2>Configuration</h2><p>Most Energy behavior is configured in:</p><pre><code class="language-text">config/ErodedWorld/energy.json
</code></pre><p>Movement-related Energy settings such as sprinting and dodging are configured in:</p><pre><code class="language-text">config/ErodedWorld/combat.json
</code></pre><p>For a complete list of Energy configuration options, see:</p><p>[[Energy &amp; Stamina Config]]</p><p>For sprint and dodge configuration, see:</p><p>[[Combat &amp; Movement Config]]</p></body></html><!--EndFragment-->
</body>
</html>