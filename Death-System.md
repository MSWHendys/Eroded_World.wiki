# Death System

Death in **Eroded World** creates a protected recovery objective instead of simply leaving the player's inventory on the ground.

The current Death System includes:

- Death Chest inventory storage
- distance-based recovery time
- persistent death data across server restarts
- hologram and visual effects
- Return Compass tracking
- Darkness Break
- Return Compass combat ability
- post-death Energy penalty
- temporary Respawn Protection
- post-death Trauma effect

---

# Death Flow

When a player dies, Eroded World attempts to capture the death inventory during Minecraft's real inventory-drop phase.

If the Death Chest can be created safely:

1. the player's inventory is copied into persistent Death Chest storage
2. the physical Death Chest is placed near the death location
3. the player's captured inventory is cleared
4. a death memory is created
5. a hologram is spawned
6. after respawn, the player receives a Return Compass
7. post-death Energy and protection effects are applied

If Eroded World cannot safely create the Death Chest, it gives control back to vanilla Minecraft so the inventory can drop normally.

This transactional behavior is designed to avoid item duplication or accidental inventory deletion.

---

# Death Chest

Visible name:

```text
Death Chest
```

Internal ID:

```text
eroded:death_ender_chest
```

The internal ID keeps the historical `death_ender_chest` name, but the player-facing block is called **Death Chest**.

The Death Chest has no normal Survival crafting recipe.

It is created automatically by the Death System.

---

# What Is Stored?

The Death Chest captures the player's normal inventory contents.

The Eroded **Return Compass** itself is excluded from the stored death inventory.

This prevents an old Return Compass from becoming part of a new set of remains.

If the player dies with no stored inventory other than an old Return Compass, Eroded World does not create an empty Death Chest.

---

# Safe Chest Placement

Eroded World attempts to place the Death Chest safely near the death position.

If the player dies in air, the system searches downward for a suitable surface.

If another active Death Chest already occupies the preferred position, Eroded World searches nearby for another free location instead of overwriting the existing remains.

If no safe position can be found, vanilla death drops are used as a fallback.

---

# Death Chest Protection

While the Death Chest is protected:

- the owner can open it
- other players cannot open it
- other players cannot break it

The chest also emits smoke particles while protection is active.

Only one player can have a particular Death Chest recovery interface open at a time.

If another player is already searching the remains, additional opening attempts are rejected.

---

# Distance-Based Recovery Time

Protection is distance-based by default.

Default settings:

```text
Minimum protection: 3 minutes
Maximum protection: 20 minutes
Protection added per block: 0.01 minute
```

The basic calculation is:

```text
Protection Time =
Minimum Time
+ Distance × Minutes Per Block
```

The result is capped at the configured maximum.

Example:

```text
Distance from respawn: 500 blocks

3 + (500 × 0.01)
= 8 minutes
```

The system normally measures the distance between the Death Chest and the player's respawn location.

If the player has a valid bed respawn in the same dimension, that location is used.

If no suitable bed respawn exists and the fallback is enabled, the world's shared spawn is used.

See:

[[Death & Soul Recovery Config]]

---

# Fixed Protection Fallback

Distance-based protection can be disabled.

The fallback value is:

```text
6000 ticks
```

which equals:

```text
5 minutes
```

with the default configuration.

---

# Protection Uses Real Time

Death Chest expiry is based on wall-clock time rather than only world ticks.

This means the protection timer continues to represent real elapsed time across normal gameplay.

The persistent expiry timestamp is stored with the Death Chest data.

---

# Expiration

When protection expires, the Death Chest becomes due for cleanup.

When the relevant chunk is loaded and the chest is not currently being used:

- remaining stored items are dropped into the world
- the Death Chest block is removed
- the hologram is removed
- the persistent Death Chest record is deleted

Eroded World does **not** force-load distant chunks just to expire old remains.

If the Death Chest chunk is unloaded, cleanup waits until the chunk becomes available.

The system also avoids deleting a Death Chest while its recovery interface is actively open.

---

# Opening the Death Chest

The Death Chest uses a special:

```text
6 × 9
```

recovery inventory.

The stored remains are synchronized with persistent server data while the interface is open.

This helps prevent duplication if something unexpected happens during the recovery session.

---

# Closing the Recovery Interface

Opening a Death Chest is effectively the final recovery session for that chest.

When the interface closes:

- items already taken remain with the player
- all items still left inside are dropped at the Death Chest location
- the Death Chest is removed
- the hologram is removed
- the persistent Death Chest record is removed

This means players should be prepared to collect any remaining items from the ground after closing the interface.

---

# Breaking the Death Chest

The owner can break their Death Chest.

Other players cannot break it while its protection is active.

Nobody can break the Death Chest while its recovery interface is currently open.

After protection has ended, the normal owner-only protection no longer applies.

---

# Persistent Death Data

Death Chest contents and ownership are stored in Minecraft persistent world data.

The stored state includes information such as:

- chest position
- owner UUID
- protection expiry time
- stored item stacks
- hologram ID

This state survives normal server restarts.

The system intentionally avoids relying only on runtime memory for the physical Death Chest.

---

# Restart Recovery

The Return Compass runtime target is rebuilt from persistent Death Chest data when the player joins the server.

This fixes the common problem where a valid Death Chest survives a restart but the compass forgets where it is.

On player join, Eroded World:

1. searches persistent Death Chest data across server dimensions
2. finds the player's active remains
3. rebuilds the runtime death memory
4. restores or updates the Return Compass
5. removes a stale Return Compass if no valid remains exist

---

# Multiple Death Chests

A player can have more than one active Death Chest.

The Return Compass tracks one active death memory at a time.

When multiple valid remains exist, Eroded World prefers the death memory with the highest calculated value.

In the current implementation, this value is based on:

```text
total stored item count
```

not item rarity.

Example:

```text
Chest A: 40 total items
Chest B: 12 total items
```

The Return Compass prefers:

```text
Chest A
```

even if Chest B contains individually rarer items.

After a server restart, the same selection logic is used when rebuilding the active compass target.

---

# Return Compass

Visible name:

```text
Return Compass
```

Internal ID:

```text
eroded:death_compass
```

The Return Compass guides the player toward the currently selected active Death Chest.

It is automatically provided after respawn when a valid death memory exists.

If the player reconnects after a server restart, the compass can be recreated from the persistent Death Chest state.

---

# Compass Cleanup

Old Return Compasses are deliberately cleaned up.

When the player dies:

- Return Compasses are excluded from Death Chest storage
- nearby dropped Return Compass entities are removed
- the respawn system avoids giving the player duplicate Return Compasses

If no valid active Death Chest exists, stale Return Compasses are removed from the inventory.

---

# Compass Tracking

The compass target is updated by the server.

When the player is in the same dimension as the active remains, it points toward the Death Chest.

Cross-dimensional tracking can also use stored portal information to provide more useful guidance when returning from another dimension.

The compass state is synchronized to the client without sending unchanged data every tick.

---

# Compass Information

Normal Right Click with the Return Compass displays information about the active death memory.

It shows:

- remaining recovery time
- X coordinate
- Y coordinate
- Z coordinate

If no valid target exists, the compass reports that it is empty.

---

# Compass Stress & Heartbeat

The Return Compass becomes more intense as the player approaches the active death target.

Default stress distance:

```text
Maximum stress: 8 blocks or closer
No stress: 128 blocks or farther
```

Between these distances, the stress value scales gradually.

The heartbeat interval then changes according to the current stress.

Default heartbeat interval:

```text
Closest / highest stress: 40 ticks
Farther / lower stress: up to 120 ticks
```

This gives the player an additional audio clue when approaching the remains.

---

# Darkness Break

The Return Compass also provides an emergency Darkness ability.

Use:

```text
Sneak + Right Click
```

to activate **Darkness Break**.

Default values:

```text
Duration: 160 ticks
Duration in seconds: 8
Cooldown: 600 ticks
Cooldown in seconds: 30
Maximum darkness while active: 0.25
```

By default, Darkness Break requires a valid active death target.

While active, the client limits the visual Darkness effect to the configured maximum.

This can help the player navigate a dangerous dark area while returning to their remains.

---

# Return Compass as a Weapon

The Return Compass can also be used as an emergency weapon.

Default configuration:

```text
Damage: 8
Cooldown: 13 ticks
```

Eight damage points correspond to:

```text
4 hearts
```

By default, the compass can damage:

- hostile mobs
- players

It does not normally damage other passive living entities.

The weapon ability requires an active Death Memory by default.

If no active remains exist, the Return Compass behaves like a normal non-weapon item.

---

# Post-Death Energy

Death also applies an Energy penalty.

After a normal death respawn, Energy is set to:

```text
55% of maximum Energy
```

With the default maximum Energy of 100:

```text
Energy after death = 55
```

This is applied by the Death System after respawn.

See:

[[Energy & Stamina]]

---

# Post-Death Trauma

After respawn, the player also receives:

```text
Slowness I
```

for:

```text
60 seconds
```

The effect represents immediate post-death trauma and is separate from Respawn Protection.

---

# Respawn Protection

After a normal death, the player receives temporary Respawn Protection.

Default duration:

```text
600 ticks
```

or:

```text
30 seconds
```

While active, Respawn Protection can:

- prevent incoming damage
- prevent hostile mobs from targeting the player
- clear existing nearby hostile mob targets
- display protection status messages

Default target-clearing radius:

```text
12 blocks
```

The nearby hostile target cleanup is repeated while protection remains active.

---

# Attacking Cancels Respawn Protection

By default:

```text
cancelOnAttack = true
```

If the protected player attempts to attack an entity:

1. Respawn Protection immediately ends
2. the attack that triggered the cancellation is rejected
3. a cancellation message is displayed

This prevents the temporary safety period from being used as offensive invulnerability.

---

# Respawn Protection vs Spawn Protection

These are different systems.

| System | Purpose |
|---|---|
| **Respawn Protection** | Temporary protection after the player dies and respawns |
| **Spawn Protection** | Permanent configurable protection around the world's shared spawn |

Respawn Protection follows the player for its short duration.

Spawn Protection depends on the player's location.

See:

[[Territory System]]

---

# Hologram

A Death Chest is marked by a floating hologram.

The hologram includes:

- the dead player's head
- the player name
- remaining protection time
- interaction hint

The player head:

- rotates
- gently bobs up and down

The text countdown updates while the Death Chest remains active.

The hologram itself cannot be interacted with directly.

Use the Death Chest block below it.

---

# Hologram Cleanup

The hologram is removed when the associated Death Chest is resolved or expires.

Eroded World also checks loaded chunks for orphaned hologram entities.

If a hologram exists but its persistent Death Chest record no longer exists, the orphan is removed.

The cleanup is chunk-local and does not scan or force-load the entire dimension.

---

# Visual Death Chest Feedback

While the Death Chest is still protected, smoke particles are emitted around it.

The effect runs at a reduced update rate rather than every server tick.

This provides a visible indication that the remains are still under protection.

---

# Recovery Advice

When returning to your remains:

- recover enough Energy before travelling
- bring food
- bring reliable light
- use the Return Compass to check coordinates and remaining time
- pay attention to the heartbeat as you approach
- use Darkness Break if the recovery route becomes dangerously dark
- remember that closing the Death Chest interface drops all remaining contents and removes the chest
- do not assume another player can access protected remains
- return before the protection timer expires whenever possible

---

# Default Gameplay Values

| Setting | Default |
|---|---:|
| Fixed chest protection fallback | `6000 ticks / 5 min` |
| Minimum distance-based protection | `3 min` |
| Maximum distance-based protection | `20 min` |
| Protection per block | `0.01 min` |
| Energy after death | `55%` |
| Trauma Slowness | `60 sec` |
| Respawn Protection | `600 ticks / 30 sec` |
| Respawn target-clear radius | `12 blocks` |
| Darkness Break duration | `160 ticks / 8 sec` |
| Darkness Break cooldown | `600 ticks / 30 sec` |
| Darkness Break max darkness | `0.25` |
| Compass weapon damage | `8 / 4 hearts` |
| Compass weapon cooldown | `13 ticks` |
| Compass stress minimum distance | `8 blocks` |
| Compass stress maximum distance | `128 blocks` |
| Compass heartbeat minimum interval | `40 ticks` |
| Compass heartbeat maximum interval | `120 ticks` |

---

# Configuration

Death-system settings are stored in:

```text
config/ErodedWorld/death.json
```

For the complete configuration reference, see:

[[Death & Soul Recovery Config]]

For the Return Compass and Death Chest item overview, see:

[[Special Items & Blocks]]

For Energy behavior, see:

[[Energy & Stamina]]
