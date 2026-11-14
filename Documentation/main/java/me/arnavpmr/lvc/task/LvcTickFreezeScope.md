# LvcTickFreezeScope

> **Software Detailed Documentation:** [LvcTickFreezeScope_SDD.md](./LvcTickFreezeScope_SDD.md)  
> **Source File:** [LvcTickFreezeScope.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/task/LvcTickFreezeScope.java)

## Table of Contents

- [Usage](#usage)
- [Decomposition Diagram](#decomposition-diagram)
- [Fields](#fields)
- [LvcTickFreezeScope (Constructor)](#lvctickfreezescope-constructor)
- [acquire](#acquire)
- [clearScheduledActivity](#clearscheduledactivity)
- [close](#close)
- [trackedWorldBounds](#trackedworldbounds)
- [See Also](#see-also)


## Usage

`LvcTickFreezeScope` freezes the integrated server's tick loop for the duration of an authoritative discard, so random ticks, scheduled block ticks, fluid ticks and block events cannot mutate the tracked area while blocks are being restored. `LvcSemanticDiscardTask` acquires it in `init()` only when its journal operation is `LvcOperationJournal.Operation.DISCARD`, calls `clearScheduledActivity` from its world-mutation hook, and `close()`s it in `stop()`. Because it implements `AutoCloseable`, the same instance may be closed more than once. Acquiring it suspends world simulation until `close`, so it must only be held for the few ticks a restore takes.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTickFreezeScope.java`, generated from the source by the decomposition generator. Every internal call between the file's own functions is drawn as a directed edge, and each external API the file depends on is shown as a cloud at the edge of the graph.

```plantuml
@startuml

'
' Light theme
'

'
' Colors
'
!$color_bg = "#FFFFFF"
!$color_fg = "#000000"
!$color_arrow = "#6b7280"

!$color_primary = "#333333"
!$color_sydd_bg = "#f0f7ff"
!$color_sydd_border = "#a9baccff"
!$color_sydd_main_border = "#2b6cb0"

!$color_srs_bg = "#fffbea"
!$color_srs_border = "#b7791f"

!$color_component_bg = "#e2e8f0"
!$color_component_border = "#4a5568"
!$color_external_component_bg = "#8eb2c0"
!$color_external_component_border = "#355360"

skinparam {
  BackgroundColor $color_bg

  DefaultFontName "Segoe UI"
  DefaultFontColor $color_fg

  ArrowColor $color_arrow
  ArrowFontSize 10
  ArrowFontStyle bold

  RectangleBackgroundColor $color_bg
  RectangleBorderColor $color_primary
  RectangleBorderThickness 2

  ComponentBackgroundColor $color_sydd_bg
  ComponentBorderColor $color_sydd_main_border
  ComponentBorderThickness 2

  ComponentStereotypeFontColor $color_fg
  Shadowing false
}

skinparam rectangle<<ZC>> {
  BackgroundColor $color_bg
  BorderColor $color_primary
  BorderThickness 2
}

skinparam rectangle<<SyDD>> {
  BackgroundColor $color_sydd_bg
  BorderColor $color_sydd_border
  BorderThickness 2
  BorderStyle dashed
}

skinparam rectangle<<SyDDMain>> {
  FontStyle plain
  BackgroundColor $color_sydd_bg
  BorderColor $color_sydd_main_border
  BorderThickness 2
  BorderStyle solid
}

skinparam rectangle<<SRS>> {
  BackgroundColor $color_srs_bg
  BorderColor $color_srs_border
  BorderThickness 2
  BorderStyle solid
}

skinparam rectangle<<SRSMain>> {
  FontStyle plain
  BackgroundColor $color_srs_bg
  BorderColor $color_srs_border
  BorderThickness 2
  BorderStyle solid
}

skinparam component<<External>> {
  BackgroundColor $color_external_component_bg
  BorderColor $color_external_component_border
  BorderThickness 2
  BorderStyle dashed
}


skinparam rectangle<<FileLevel>> {
  BackgroundColor #dbeafe
  BorderColor #2b6cb0
  BorderThickness 2
}
skinparam rectangle<<ClassLevel>> {
  BackgroundColor #eff6ff
  BorderColor #5b7fb6
  BorderThickness 1
}
skinparam component<<FunctionLevel>> {
  BackgroundColor #f8fbff
  BorderColor #6b8bbd
  BorderThickness 1
}

hide stereotype
left to right direction
title Function Call Decomposition: main/java/me/arnavpmr/lvc/task/LvcTickFreezeScope.java
skinparam packageStyle rectangle

rectangle "LvcTickFreezeScope.java" <<FileLevel>> as file_LvcTickFreezeScope {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTickFreezeScope {
    component "LvcTickFreezeScope.java::<b>LvcTickFreezeScope()</b>" <<FunctionLevel>> as m_1
    component "LvcTickFreezeScope.java::<b>acquire()</b>" <<FunctionLevel>> as m_2
    component "LvcTickFreezeScope.java::<b>clearScheduledActivity()</b>" <<FunctionLevel>> as m_3
    component "LvcTickFreezeScope.java::<b>close()</b>" <<FunctionLevel>> as m_4
    component "LvcTickFreezeScope.java::<b>trackedWorldBounds()</b>" <<FunctionLevel>> as m_5
  }
}

cloud "count()" as ext_2
cloud "debug()" as ext_1
cloud "fromList()" as ext_6
cloud "id()" as ext_5
cloud "run()" as ext_3
cloud "warn()" as ext_4

m_1 --> ext_1
m_2 --> m_1
m_3 --> ext_2
m_3 <--> m_5
m_3 --> ext_1
m_4 --> ext_1
m_4 --> ext_3
m_4 --> ext_4
m_4 --> ext_5
m_5 --> ext_6
m_5 --> ext_5
@enduml
```

PlantUML sources: [light theme](LvcTickFreezeScope_decomposition_light.puml) · [dark theme](LvcTickFreezeScope_decomposition_dark.puml)

---

## Fields

- `world` (`ServerLevel`)  -  The authoritative level whose tick state is frozen and whose tick lists are cleared.
- `handle` (`LvcOperationHandle`)  -  Operation handle used for diagnostics tagging and for the `id()` in the restore-failure warning.
- `manager` (`ServerTickRateManager`)  -  `world.getServer().tickRateManager()`, captured once so every call targets the same manager.
- `wasFrozen` (`boolean`)  -  `isFrozen()` value observed before the scope froze the server; restored by `close()`.
- `frozenTicksToRestore` (`int`)  -  `frozenTicksToRun()` observed before the scope froze the server, i.e. how many ticks the previous freeze still owed.
- `scheduledActivityCleared` (`boolean`)  -  Idempotence latch for `clearScheduledActivity`; set only after every region succeeded.
- `closed` (`boolean`)  -  Idempotence latch for `close()`; the restore logic runs at most once.

---

## LvcTickFreezeScope (Constructor)

### Signature
```java
private LvcTickFreezeScope(ServerLevel world, LvcOperationHandle handle)
```

### Description
Captures the whole previous tick state before changing anything: `manager`, `wasFrozen` and `frozenTicksToRestore` are read first, then `setFrozen(true)` is applied and any in-progress stepping is cancelled with `stopStepping()` when `isSteppingForward()` reports it. A debug line records `previousFrozen` and `previousStepTicks`. Neither argument is null-checked; callers go through `acquire`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `ServerLevel` | Level whose server tick rate manager is frozen; must have a running `MinecraftServer`. |
| `handle` | `LvcOperationHandle` | Operation handle used for diagnostics. |

### Returns
`LvcTickFreezeScope` instance with the server now frozen.

---

## acquire

### Signature
```java
static LvcTickFreezeScope acquire(ServerLevel world, LvcOperationHandle handle)
```

### Description
The only construction path: returns a new scope, which freezes the server as a side effect of construction. The method is package-private, so only code in `me.arnavpmr.lvc.task` can take the freeze; today that is `LvcSemanticDiscardTask` alone.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `world` | `ServerLevel` | Level to freeze. |
| `handle` | `LvcOperationHandle` | Operation handle used for diagnostics. |

### Returns
A live `LvcTickFreezeScope`.

---

## clearScheduledActivity

### Signature
```java
void clearScheduledActivity(List<LvcManifest.Region> regions, LvcIntPosition origin) throws IOException
```

### Description
Removes pending scheduled work inside the site's tracked regions: for each region it computes the world bounds with `trackedWorldBounds`, then calls `world.getBlockTicks().clearArea`, `world.getFluidTicks().clearArea` and `world.clearBlockEvents` on those bounds. It records block/fluid tick counts before and after and logs how many ticks were removed. A second call is a no-op because of `scheduledActivityCleared`, and any `RuntimeException` from the world is wrapped in `IOException("Failed to clear scheduled activity inside LVC tracking bounds", e)` with the latch left unset so the failure is not swallowed as success.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `regions` | `List<LvcManifest.Region>` | Manifest regions of the site being restored; each contributes one bounding box. |
| `origin` | `LvcIntPosition` | Site origin used to convert project-space region bounds into world coordinates. |

### Returns
`void`

---

## close

### Signature
```java
public void close()
```

### Description
Restores the tick state captured at acquisition. The restore action cancels any stepping that somehow started, calls `setFrozen(wasFrozen)`, and — when the server was already frozen and owed ticks — calls `stepGameIfPaused(frozenTicksToRestore)` so the previous freeze is not silently consumed. Dispatch depends on the calling thread: on the server thread the action runs inline, off-thread it is handed to `server.executeIfPossible` while the server is still running, and when the integrated server is stopping it is skipped with a debug line. A `RuntimeException` during dispatch is downgraded to a warning containing `handle.id()`; `close()` never throws, and repeated calls do nothing.

### Parameters
None.

### Returns
`void`

---

## trackedWorldBounds

### Signature
```java
private static BoundingBox trackedWorldBounds(LvcManifest.Region region, LvcIntPosition origin) throws IOException
```

### Description
Converts a manifest region into world bounds. It decodes `region.min()` and `region.size()` with `LvcIntPosition.fromList` and computes `min + origin` and `min + origin + size - 1` per axis using `Math.addExact` and `Math.subtractExact`; any `ArithmeticException` from those exact operations is rethrown as `IOException("LVC tracking bounds overflow for region " + region.id(), e)`, naming the offending region. Both ends are inclusive, matching `BoundingBox`.

### Parameters
| Name | Type | Description |
|------|------|-------------|
| `region` | `LvcManifest.Region` | Region with three-element `min` and `size` lists. |
| `origin` | `LvcIntPosition` | Site origin in world coordinates. |

### Returns
A `BoundingBox` covering the region in world space.

---

## See Also

- **Software Detailed Design:** [LvcTickFreezeScope_SDD.md](./LvcTickFreezeScope_SDD.md)
