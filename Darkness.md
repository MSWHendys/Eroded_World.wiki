# Darkness

Darkness in Eroded World is a survival condition. It is meant to make caves, nights and low-light environments dangerous even when players try to bypass vanilla brightness.

---

## Server-side danger darkness

The server checks whether the player is in dangerous darkness and synchronizes darkness state to the client. The client then applies visual and audio feedback.

This split keeps the gameplay decision server-side while allowing smooth client effects.

---

## Visual feedback

The darkness overlay can fade in and out, using local light sampling, eye adaptation smoothing and configurable maximum alpha.

Important client settings include:

- `visualDarknessEnabled`
- `fadeSpeed`
- `eyeSmoothing`
- `graceTicks`
- `darknessMaxAlpha`
- `darknessVignetteEnabled`

---

## Heartbeat and calm-down audio

When danger darkness is active, the player may hear heartbeat effects. After leaving darkness, a calm-down effect can play if enabled.

Players can tune heartbeat behavior with:

```mcfunction
/eroded sound volume <1-10>
/eroded sound delay <1-10>
/eroded sound info
/eroded sound reset
```

---

## Mob light behavior

Hostile mobs can react to light. Depending on configuration, mobs may:

- become startled by light,
- flee from bright areas,
- suppress attacks near light,
- extinguish nearby light sources if they are mutated Light Eaters.

---

## Warding Lamp

The **Warding Lamp** (`eroded:eroded_lamp`) is a special emergency lamp. When placed, it creates a strong soul/explosion effect, removes nearby hostile mobs in a radius and then breaks itself.

The lamp also has configuration for duration and underground/darkness conditions used by the lamp support handler.

See [Darkness & Atmosphere Config](Darkness-&-Atmosphere-Config).
