<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Territory System</h1><p>The Territory System has two different roles in Eroded World:</p><ol><li><p><strong>Environmental Territory Cells</strong> remember how players affect the world.</p></li><li><p><strong>Player Territory Claims</strong> protect player-built areas using Territory Anchors.</p></li></ol><p>These systems share the territory configuration file, but they are otherwise independent.</p><p>A highly damaged environmental territory does not automatically become a player claim, and placing a Territory Anchor does not reset environmental Threat.</p><hr><h1>Environmental Territory Cells</h1><p>The environmental Territory System acts as the memory of the world.</p><p>It records local player activity and uses that information for:</p><ul><li><p>Territory Threat,</p></li><li><p>ecosystem degradation and recovery,</p></li><li><p>Eroded mob spawning and strength,</p></li><li><p>cave-collapse danger,</p></li><li><p>long-term environmental consequences.</p></li></ul><hr><h2>Territory Cell Size</h2><p>The world is divided into fixed:</p><pre><code class="language-text">3 × 3 chunk
</code></pre><p>territory cells.</p><p>Each cell therefore covers:</p><pre><code class="language-text">48 × 48 blocks
</code></pre><p>horizontally.</p><p>All relevant activity inside those nine chunks contributes to the same environmental territory state.</p><hr><h1>What a Territory Cell remembers</h1><p>A cell tracks several independent values:</p><ul><li><p><code inline="">mining</code></p></li><li><p><code inline="">pollution</code></p></li><li><p><code inline="">forestation</code></p></li><li><p><code inline="">miningScore</code></p></li><li><p>recent mining activity,</p></li><li><p>last cave-collapse event,</p></li><li><p>last real player activity.</p></li></ul><p>These values serve different purposes.</p><hr><h1>Mining</h1><p>Player mining contributes to the environmental state in two ways.</p><p>Every successfully broken block increases:</p><pre><code class="language-text">miningScore
</code></pre><p>by:</p><pre><code class="language-text">+1
</code></pre><p>This persistent score is primarily used by:</p><ul><li><p>cave collapses,</p></li><li><p>Eroded mob progression,</p></li><li><p>some Threat calculation.</p></li></ul><p>Certain underground blocks also contribute additional mining pressure.</p><p>Examples:</p>
Block type | Additional mining value
-- | --
Ore | +3
Base stone above Y 0 | +1
Base stone below Y 0 | +2

<p>They can exist in the same physical location without replacing each other.</p><hr><h1>Configuration</h1><p>All of these systems are configured in:</p><pre><code class="language-text">config/ErodedWorld/territory.json
</code></pre><p>For the complete configuration reference, see:</p><p>[[Territory &amp; Ecosystem Config]]</p><p>For cave-collapse mechanics, see:</p><p>[[Mining &amp; Collapse]]</p><p>For Territory commands and debug tools, see:</p><p>[[Commands]]</p><p>For Territory Anchor and Territory Module recipes, see:</p><p>[[Special Items &amp; Blocks]]</p></body></html><!--EndFragment-->
</body>
</html>