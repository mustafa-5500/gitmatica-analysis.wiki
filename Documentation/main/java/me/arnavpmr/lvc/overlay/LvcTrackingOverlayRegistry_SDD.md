# LvcTrackingOverlayRegistry — Software Detailed Design

> **API Documentation:** [LvcTrackingOverlayRegistry.md](./LvcTrackingOverlayRegistry.md)  
> **Source File:** [LvcTrackingOverlayRegistry.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRegistry.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `entry()`](#6-entry)
- [7. `put()`](#7-put)
- [8. `remove()`](#8-remove)
- [9. `origin()`](#9-origin)
- [10. `putOrigin()`](#10-putorigin)
- [11. `removeOrigin()`](#11-removeorigin)
- [12. `key()`](#12-key)


## Usage

[`LvcTrackingOverlayService`](LvcTrackingOverlayService.md) uses this registry as a fast path in front of Litematica's placement manager: it asks `entry` before scanning for a placement, stores through `put` whenever an overlay is added, restored or re-wrapped, and drops entries with `remove` when a placement disappears. The origin map is written on every track and read when a project must be placed again without an existing placement. The registry is process-local and lost on restart; it is confined to the client thread that drives overlay operations, which is why plain `HashMap`s suffice.

---

## 1. Overview

The registry exists because Litematica's placement manager is the only durable owner of the tracking placement, and looking a placement up by repository requires scanning every loaded placement. Two maps, keyed by the normalized repository root, hold the derived state Gitmatica needs between frames: the `LvcTrackingOverlayEntry` currently attached to that repository and the last known `BlockPos` origin of its placement. Both are caches — every value can be reconstructed from Litematica plus the persisted overlay descriptor — so losing an entry only costs a lookup, never correctness.

Invariants: keys are always normalised absolute paths produced by `key`, so relative and absolute callers converge; values in `ORIGINS` are immutable copies; entries may carry a `null` descriptor (an overlay restored from the placement list before it can be described); and no method synchronizes, so callers must stay on the client thread. `LvcTrackingOverlayService` is the only production caller, and the class is package-private to this package.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackingOverlayRegistry.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRegistry.java
skinparam packageStyle rectangle

rectangle "LvcTrackingOverlayRegistry.java" <<FileLevel>> as file_LvcTrackingOverlayRegistry {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackingOverlayRegistry {
    component "LvcTrackingOverlayRegistry.java::<b>LvcTrackingOverlayRegistry()</b>" <<FunctionLevel>> as m_1
    component "LvcTrackingOverlayRegistry.java::<b>entry()</b>" <<FunctionLevel>> as m_2
    component "LvcTrackingOverlayRegistry.java::<b>key()</b>" <<FunctionLevel>> as m_3
    component "LvcTrackingOverlayRegistry.java::<b>origin()</b>" <<FunctionLevel>> as m_4
    component "LvcTrackingOverlayRegistry.java::<b>put()</b>" <<FunctionLevel>> as m_5
    component "LvcTrackingOverlayRegistry.java::<b>putOrigin()</b>" <<FunctionLevel>> as m_6
    component "LvcTrackingOverlayRegistry.java::<b>remove()</b>" <<FunctionLevel>> as m_7
    component "LvcTrackingOverlayRegistry.java::<b>removeOrigin()</b>" <<FunctionLevel>> as m_8
  }
}

cloud "normalize()" as ext_1

m_2 <--> m_3
m_3 --> ext_1
m_4 <--> m_3
m_5 --> m_5
m_5 <--> m_3
m_6 --> m_5
m_6 <--> m_3
m_7 <--> m_7
m_7 <--> m_3
m_8 <--> m_7
m_8 <--> m_3
@enduml
```

PlantUML sources: [light theme](LvcTrackingOverlayRegistry_decomposition_light.puml) · [dark theme](LvcTrackingOverlayRegistry_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.overlay;
```

```java
import java.nio.file.Path;
import java.util.HashMap;
import java.util.Map;
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;
```

- `java.nio.file.Path`  -  repository key type.
- `java.util.HashMap`, `java.util.Map`  -  the two backing maps.
- `javax.annotation.Nullable`  -  documents nullable `entry` and `origin` results.
- `net.minecraft.core.BlockPos`  -  cached placement origin.

---

## 3. Class Declaration

```java
final class LvcTrackingOverlayRegistry
{
```

Package-private and `final` with a private constructor: state owned by `me.arnavpmr.lvc.overlay` only, with no instances so that every caller shares the same two maps.

---

## 4. Instance Fields

```java
private static final Map<Path, LvcTrackingOverlayEntry> ENTRIES;
private static final Map<Path, BlockPos> ORIGINS;
```

| Field | Type | Description |
|-------|------|-------------|
| `ENTRIES` | `Map<Path, LvcTrackingOverlayEntry>` | Active overlay entry per normalized repository path; mutated by `put` and `remove`, read by `entry`. |
| `ORIGINS` | `Map<Path, BlockPos>` | Last known placement origin per normalized repository path; written by `putOrigin`, cleared by `removeOrigin`, read by `origin`. Values are always immutable. |

---

## 5. Constructor

```java
private LvcTrackingOverlayRegistry()
```

Empty private constructor; the registry is a static holder and must not be instantiated.

---

## 6. `entry()`

```java
@Nullable
static LvcTrackingOverlayEntry entry(Path repositoryDirectory)
```

Returns `ENTRIES.get(key(repositoryDirectory))`, i.e. the tracked entry or `null` when nothing is attached for that repository. The service calls it in `findTrackingPlacementUnsafe`, `getReusableSemanticTrackingOverlay`, `focusTrackingOverlay`, `updateTrackingOverlayOrigin`, `trackingOverlayRevision` and the refresh path, and treats `null` as a cue to inspect Litematica's placement list or the persisted descriptor.

---

## 7. `put()`

```java
static void put(Path repositoryDirectory, LvcTrackingOverlayEntry entry)
```

Stores the entry under the normalized key, replacing any previous value. `LvcTrackingOverlayService.trackOverlay` is the only caller; it wraps the overlay together with the descriptor that describes it and also calls `putOrigin` for the same placement, so the two maps stay consistent. The method performs no validation of the entry itself.

---

## 8. `remove()`

```java
@Nullable
static LvcTrackingOverlayEntry remove(Path repositoryDirectory)
```

Removes the entry for the normalized key and returns the previous value, or `null` when nothing was tracked. The service uses the returned entry to reach the Litematica placement that must be unregistered and its schematic released, and calls `remove` as a pure invalidation when a cached placement is no longer present in `DataManager.getSchematicPlacementManager()`.

---

## 9. `origin()`

```java
@Nullable
static BlockPos origin(Path repositoryDirectory)
```

Returns the cached origin, or `null`. `LvcTrackingOverlayService.resolveSitePlacementForTrackingOverlay` and `requireCurrentOrCachedSitePlacement` use it after a failed placement lookup, which lets an overlay be rebuilt at the position it used earlier in the same session without asking the player to move.

---

## 10. `putOrigin()`

```java
static void putOrigin(Path repositoryDirectory, BlockPos origin)
```

Stores `origin.immutable()` under the normalized key, copying the position so that callers passing a mutable `BlockPos` (or reusing one) cannot change the cached value afterwards. It is called from `cacheTrackingOverlayOrigin` on every track, from `seedTrackingOverlayOrigin`, and when the service creates a fallback placement at the player.

---

## 11. `removeOrigin()`

```java
static void removeOrigin(Path repositoryDirectory)
```

Drops the cached origin for the repository. `LvcTrackingOverlayService.removeTrackingOverlay(repositoryDirectory, false)` calls it through `closeTrackingOverlay`, which is used when a project is closed, switched or its placement row is closed; a plain reload passes `true` instead and refreshes the cached origin rather than deleting it.

---

## 12. `key()`

```java
static Path key(Path repositoryDirectory)
```

Returns `repositoryDirectory.toAbsolutePath().normalize()`. Every other method normalizes through this helper, so `LvcTrackingOverlayService.trackingOverlayKey` and direct callers cannot create duplicate entries for the same repository. A `null` argument fails in `toAbsolutePath`; the method does not touch the filesystem, so it works for directories that do not exist yet.
