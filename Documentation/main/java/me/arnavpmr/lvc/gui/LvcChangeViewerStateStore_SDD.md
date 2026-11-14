# LvcChangeViewerStateStore — Software Detailed Design

> **API Documentation:** [LvcChangeViewerStateStore.md](./LvcChangeViewerStateStore.md)  
> **Source File:** [LvcChangeViewerStateStore.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/LvcChangeViewerStateStore.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. `selections()`](#5-selections)
- [6. `saveSelections()`](#6-saveselections)
- [7. `expansion()`](#7-expansion)
- [8. `saveExpansion()`](#8-saveexpansion)
- [9. `filter()`](#9-filter)
- [10. `saveFilter()`](#10-savefilter)
- [11. `inventoryPreviewSelections()`](#11-inventorypreviewselections)
- [12. `saveInventoryPreviewSelections()`](#12-saveinventorypreviewselections)
- [13. `clearInventoryPreviewSelections()`](#13-clearinventorypreviewselections)


## Usage

`GuiLvcChangeViewer` constructs one instance as the static `SAVED_STATE` field and uses it from the client thread while the screen is open, so there is no scheduling, I/O, or locking involved. Reads happen while the viewer is being set up (filter, preview selections, expansion state, and the selection restore); writes happen on every selection, expansion, filter, and preview change, and when an overlay switch transfers state. The weak keys deliberately give the state the lifetime of the placement's `SchematicVerifier`, not the screen: closing and reopening the viewer preserves the view, while releasing the placement drops the state.

---

## 1. Overview

The store exists so the Change Viewer can be closed and reopened without losing the user's place: which mismatch entries are selected, which groups and kinds are expanded, which `ChangeFilter` is active, and which entries are pinned for the inventory preview. Putting that data in static fields of the screen would either leak per-placement state forever or lose it on every close; keying it by the verifier that owns it gives exactly the previous lifetime semantics, since `WeakHashMap` entries vanish when the verifier is no longer strongly reachable. The class is a pure in-memory holder: it never renders, touches Git, or schedules tasks.

The four maps are separate rather than one composite record so each accessor can apply its own default: filters and preview selections fall back to a caller-supplied value or an empty list, while selections and expansions return `null` to signal "never saved". All writes store immutable copies, so the viewer's mutable working collections can be updated freely after a save.

Nested types: `Expansion<G>`  -  immutable snapshot of expansion state with components `groups` (`Map<?, Boolean>`, keyed by `BlockPos` in current use) and `kinds` (`Map<G, Boolean>`, keyed by `GroupKindKey` in current use). Its compact constructor reassigns both components to `Map.copyOf(...)`, which rejects null maps and null keys and makes the snapshot safe to hand back later. The wildcard on `groups` lets callers pass a map whose key type they do not care to expose.

---

## Decomposition Diagram

Function-level call decomposition for `LvcChangeViewerStateStore.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/LvcChangeViewerStateStore.java
skinparam packageStyle rectangle

rectangle "LvcChangeViewerStateStore.java" <<FileLevel>> as file_LvcChangeViewerStateStore {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcChangeViewerStateStore {
    component "LvcChangeViewerStateStore.java::<b>clearInventoryPreviewSelections()</b>" <<FunctionLevel>> as m_1
    component "LvcChangeViewerStateStore.java::<b>expansion()</b>" <<FunctionLevel>> as m_2
    component "LvcChangeViewerStateStore.java::<b>filter()</b>" <<FunctionLevel>> as m_3
    component "LvcChangeViewerStateStore.java::<b>inventoryPreviewSelections()</b>" <<FunctionLevel>> as m_4
    component "LvcChangeViewerStateStore.java::<b>saveExpansion()</b>" <<FunctionLevel>> as m_5
    component "LvcChangeViewerStateStore.java::<b>saveFilter()</b>" <<FunctionLevel>> as m_6
    component "LvcChangeViewerStateStore.java::<b>saveInventoryPreviewSelections()</b>" <<FunctionLevel>> as m_7
    component "LvcChangeViewerStateStore.java::<b>saveSelections()</b>" <<FunctionLevel>> as m_8
    component "LvcChangeViewerStateStore.java::<b>selections()</b>" <<FunctionLevel>> as m_9
  }
}

cloud "of()" as ext_2
cloud "put()" as ext_3
cloud "remove()" as ext_1

m_1 --> ext_1
m_4 --> ext_2
m_5 --> ext_3
m_6 --> ext_3
m_7 --> ext_1
m_7 --> ext_3
m_8 --> ext_3
@enduml
```

PlantUML sources: [light theme](LvcChangeViewerStateStore_decomposition_light.puml) · [dark theme](LvcChangeViewerStateStore_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui;
```

```java
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.WeakHashMap;
```

- `java.util.List`, `Map`, `Set`  -  signatures of the accessors and the four backing maps.
- `java.util.WeakHashMap`  -  the weak-key lifetime that ties each entry to its owning verifier.

The class has no Gitmatica imports and no dependency on Minecraft or malilib, so it stays unit-testable and cannot accidentally pull GUI state into repository code.

---

## 3. Class Declaration

```java
final class LvcChangeViewerStateStore<K, E, G, F>
{
```

Package-private and `final`: only `me.arnavpmr.lvc.gui` classes can use it, and it is not designed for extension. The four type parameters are the owner key `K`, the entry type `E`, the kind key `G`, and the filter type `F`; `GuiLvcChangeViewer` instantiates it as `LvcChangeViewerStateStore<SchematicVerifier, LvcChangeEntry, GroupKindKey, ChangeFilter>`.

---

## 4. Instance Fields

```java
private final Map<K, Set<E>> selections;
private final Map<K, Expansion<G>> expansions;
private final Map<K, F> filters;
private final Map<K, List<E>> inventoryPreviewSelections;
```

| Field | Type | Description |
|-------|------|-------------|
| `selections` | `Map<K, Set<E>>` | Weak-keyed selection snapshots written by `saveSelections`; read-only from the outside, never removed explicitly. |
| `expansions` | `Map<K, Expansion<G>>` | Weak-keyed expansion snapshots written by `saveExpansion`. |
| `filters` | `Map<K, F>` | Weak-keyed last filter written by `saveFilter`. |
| `inventoryPreviewSelections` | `Map<K, List<E>>` | Weak-keyed preview lists; entries are removed when saved empty or cleared. |

All four are created empty at construction and are never reassigned; only their contents change. `WeakHashMap` is not thread-safe, so every access is expected on the client thread.

---

## 5. `selections()`

```java
Set<E> selections(K owner)
```

Looks up `owner` in `selections` and returns the stored immutable set, or `null` when the key is absent. The `null` return is meaningful, not an error: `GuiLvcChangeViewer.restoreSelections` uses it to skip the restore path entirely when nothing was saved for that verifier. No copy is made on read because the stored set came from `Set.copyOf`.

---

## 6. `saveSelections()`

```java
void saveSelections(K owner, Set<E> selectedEntries)
```

Stores `Set.copyOf(selectedEntries)` under `owner`, replacing any previous snapshot. `Set.copyOf` both defends against later mutation of the viewer's selection set and rejects null input, so a null set throws `NullPointerException` rather than storing an invalid value. The viewer calls this whenever the selection changes and again after a restore prunes entries that no longer exist.

---

## 7. `expansion()`

```java
Expansion<G> expansion(K owner)
```

Returns the stored `Expansion` for `owner`, or `null` when expansion state was never saved. `GuiLvcChangeViewer.restoreExpansionState` null-checks the result, copies `groups` entries whose key is a `BlockPos` into its own map, and puts all `kinds` entries back. Because `Expansion` holds immutable copies, the viewer can keep restoring from it without defensive copying.

---

## 8. `saveExpansion()`

```java
void saveExpansion(K owner, Map<?, Boolean> groups, Map<G, Boolean> kinds)
```

Constructs a new `Expansion` from the two maps and stores it under `owner`. The record's compact constructor copies each map with `Map.copyOf`, so subsequent toggles in the viewer's `groupExpanded` and `kindExpanded` maps do not affect the saved snapshot; null maps or null keys throw `NullPointerException` at this point. This is called from `toggleExpanded` and after an overlay switch.

---

## 9. `filter()`

```java
F filter(K owner, F defaultFilter)
```

Returns `filters.getOrDefault(owner, defaultFilter)`, so an owner with no saved filter yields the caller's default. `GuiLvcChangeViewer` passes `ChangeFilter.ALL` and stores the result in its instance field, guaranteeing a non-null filter for a fresh screen. The lookup does not distinguish a saved `null` from a missing entry; callers should not save null filters.

---

## 10. `saveFilter()`

```java
void saveFilter(K owner, F filter)
```

Puts `filter` into `filters` under `owner`, replacing the previous value. The viewer calls it when the user picks a filter and again when an overlay switch transfers state to the new verifier. No validation or copying is performed; the enum-like filter value is immutable.

---

## 11. `inventoryPreviewSelections()`

```java
List<E> inventoryPreviewSelections(K owner)
```

Returns the stored preview list for `owner`, or `List.of()` when nothing is saved, so the caller can copy it without a null check. `GuiLvcChangeViewer` uses it in its constructor to seed the live `inventoryPreviewSelections` list before the entries exist. The stored list is immutable, so returning it directly is safe.

---

## 12. `saveInventoryPreviewSelections()`

```java
void saveInventoryPreviewSelections(K owner, List<E> selectedEntries)
```

If the list is empty, the key is removed so the map does not retain an owner for a state that is equivalent to "never saved"; otherwise `List.copyOf(selectedEntries)` is stored, isolating the snapshot from later pruning in the viewer. `List.copyOf` rejects null elements, so the caller must pass a clean list. The viewer calls this from `pruneInventoryPreviewSelections` after every change to the preview selection.

---

## 13. `clearInventoryPreviewSelections()`

```java
void clearInventoryPreviewSelections(K owner)
```

Removes the preview list for `owner` unconditionally; a missing key is a no-op. `GuiLvcChangeViewer.finishOverlaySwitch` calls it on the outgoing verifier before reassigning `this.verifier` to the new overlay, so an inventory preview does not follow the user to another placement. Other state (selections, expansion, filter) is intentionally left untouched by this method.
