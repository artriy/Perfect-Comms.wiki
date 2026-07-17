# Listener Origin & Filter

Listener origin changes **where the local player hears task-phase spatial audio from**. Listener filter changes **how the local player hears all incoming audio** by applying a muffle filter.

← Back to **[Mod Integration](Mod-Integration)**

---

## Listener origin

Register a callback for the local `PlayerControl`. Return an origin override while the effect is active, or `null` for normal hearing:

```csharp
PerfectCommsApi.RegisterListenerOrigin("com.me.mymod", local =>
{
    if (MyRoles.IsSpiritWalking(local) &&
        MyRoles.SpiritTarget(local) is PlayerControl ghost)
    {
        return new VoiceListenerResult(
            (Vector2)ghost.transform.position,
            LightRadius: MyRoles.SpiritLightRadius(local),
            Mode: VoiceListenerMode.Additive);
    }

    return null;
});
```

The callback is evaluated only for the local player. The first non-null origin wins; later origin callbacks are not consulted for that snapshot. A throwing callback is treated as `null`.

### `VoiceListenerResult`

```csharp
new VoiceListenerResult(
    Origin,        // Vector2 task-world position
    LightRadius,   // radius used for sight-limited hearing at Origin
    Mode);         // Replace or Additive
```

| Mode | Current behavior |
| :--- | :--- |
| `Replace` | Task-phase hearing is calculated entirely from `Origin`. |
| `Additive` | Task-phase hearing is calculated from both the player's body and `Origin`; the more audible result wins per speaker. |

`LightRadius` is used when the host limits hearing to vision. Supply the radius you want applied at the override origin. Values less than or equal to zero currently disable vision-radius limiting at that origin and fall back to the host's maximum distance; `-1` does **not** inherit the local player's radius.

Listener-origin routing is task-phase only. Meetings do not use world-position listener routing.

### Precedence

Built-in control hearing, such as an active supported Parasite or Puppeteer control effect, takes precedence. A third-party listener origin is used only when no built-in control-hearing override is active for that snapshot.

### No host-option context

The listener-origin delegate is `Func<PlayerControl, VoiceListenerResult?>`, not a `VoiceRuleContext` callback. It therefore has no `GetOption` or `GetEnumOption` accessor. If an origin must follow a host option, keep that option's effective state in your integration code and have this callback read the already-resolved state. Do not perform networking or expensive lookups here.

---

## Listener filter

A listener filter muffles all incoming Perfect Comms audio for the local player while any registered predicate returns `true`:

```csharp
PerfectCommsApi.RegisterListenerFilter(
    "com.me.mymod",
    local => MyRoles.IsBlinded(local));
```

This is a listener-side low-pass filter. It changes what the local player hears; it does not muffle what that player transmits and does not identify a particular speaker.

Listener filters:

- receive only the local `PlayerControl`, with no phase or host-option context;
- are frame-cached by the audio route, so they may be evaluated once per rendered frame;
- compose as “any true”: one active filter muffles the listener;
- treat a throwing predicate as `false`;
- work on audible incoming routes in both meetings and tasks.

The public `VoiceListenerFilterResult` record is not consumed by API 1.1. Do not use it; `RegisterListenerFilter` requires `Func<PlayerControl, bool>`.

---

## Working patterns

**Replace hearing with a remote-control target:**

```csharp
PerfectCommsApi.RegisterListenerOrigin("com.me.mymod", local =>
    MyRoles.ControlledTarget(local) is PlayerControl target
        ? new VoiceListenerResult(
            (Vector2)target.transform.position,
            MyRoles.TargetLightRadius(target),
            VoiceListenerMode.Replace)
        : null);
```

**Add a second hearing point:**

```csharp
PerfectCommsApi.RegisterListenerOrigin("com.me.mymod", local =>
    MyRoles.LinkedSpiritPosition(local) is Vector2 position
        ? new VoiceListenerResult(
            position,
            MyRoles.SpiritLightRadius(local),
            VoiceListenerMode.Additive)
        : null);
```

---

## Lifecycle

Register callbacks once, keep them cheap and allocation-light, and return the neutral value (`null` or `false`) whenever the effect does not apply. Call `PerfectCommsApi.Unregister(modId)` from your unload path; duplicate registrations accumulate.

---

## Next

- **[Overlay Privacy](Mod-Integration-Overlay-Privacy)** — hide, dim, or alias identity-bearing voice UI.
- **[Host Options & Tabs](Mod-Integration-Host-Options)** — add synchronized host controls.
- **[API Reference](Mod-Integration-API-Reference)** — complete API 1.1 signatures and limitations.
