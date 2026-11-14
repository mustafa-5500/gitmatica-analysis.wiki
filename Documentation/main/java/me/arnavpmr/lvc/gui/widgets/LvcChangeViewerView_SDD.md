# LvcChangeViewerView — Software Detailed Design

> **API Documentation:** [LvcChangeViewerView.md](./LvcChangeViewerView.md)  
> **Source File:** [LvcChangeViewerView.java](../../../../../../../../../src/main/java/me/arnavpmr/lvc/gui/widgets/LvcChangeViewerView.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. `spatialGroups()`](#4-spatialgroups)
- [5. `isGroupVisible()`](#5-isgroupvisible)
- [6. `isGroupExpanded()`](#6-isgroupexpanded)
- [7. `isKindExpanded()`](#7-iskindexpanded)
- [8. `isKindVisible()`](#8-iskindvisible)
- [9. `toggleExpanded()`](#9-toggleexpanded)
- [10. `verifier()`](#10-verifier)
- [11. `hideMismatch()`](#11-hidemismatch)
- [12. `lockedInventoryPreview()`](#12-lockedinventorypreview)


## Usage

The interface sits between the change-viewer widgets and the screen that owns the verifier, so the widget package never depends on [`GuiLvcChangeViewer`](../GuiLvcChangeViewer.md) directly. `GuiLvcChangeViewer` is the only implementor; it passes `this` to `WidgetListLvcChangeViewerEntries`, which passes it on to every `WidgetLvcChangeViewerEntry`. Everything runs on the client thread during GUI init, input and rendering: there is no JGit work, no task scheduling and no off-thread access, and the returned group list is a snapshot of state the screen rebuilt on the render thread.

---

## 1. Overview

`LvcChangeViewerView` exposes the read side of the change-viewer screen (the grouped mismatch data, the active category filter and the expansion state) plus two actions the rows perform (toggling disclosure and hiding a mismatch). The widgets only need these eight operations, so narrowing them to an interface keeps row/list rendering testable and free of GUI class dependencies.

The data model comes from [`LvcVerifierDiffGroups`](../../diff/LvcVerifierDiffGroups.md): the screen calls `LvcVerifierDiffGroups.build(verifier)` to obtain `List<Group<Entry>>`, where groups are spatial clusters of mismatches and each group holds entries bucketed by `Kind`. Rows are derived from that list by `WidgetListLvcChangeViewerEntries`; the view supplies filtering (`isKindVisible`, `isGroupVisible`), expansion (`isGroupExpanded`, `isKindExpanded`) and selection-derived inventory previews (`lockedInventoryPreview`). Invariants: group anchors are immutable `BlockPos` values, group/entry lists are immutable snapshots, and no query method may trigger verifier work or blocking I/O.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcChangeViewerView.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/gui/widgets/LvcChangeViewerView.java
skinparam packageStyle rectangle

rectangle "LvcChangeViewerView.java" <<FileLevel>> as file_LvcChangeViewerView {
}

@enduml
```

PlantUML sources: [light theme](LvcChangeViewerView_decomposition_light.puml) · [dark theme](LvcChangeViewerView_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.gui.widgets;
```

```java
import java.util.List;
import javax.annotation.Nullable;
import net.minecraft.core.BlockPos;

import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.Group;
import me.arnavpmr.lvc.diff.LvcSpatialDiffGroups.Kind;
import me.arnavpmr.lvc.diff.LvcVerifierDiffGroups.Entry;

import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier.BlockMismatch;
import me.arnavpmr.lvc.integration.litematica.verifier.VerifierInventoryPreview;
```

- `java.util.List` and `BlockPos`  -  shape of the group snapshot and the anchor/position type used by the queries.
- `javax.annotation.Nullable`  -  marks `lockedInventoryPreview()` as allowed to return `null`.
- `Group` / `Kind`  -  the spatial grouping model produced by `LvcSpatialDiffGroups` and consumed from `LvcVerifierDiffGroups`.
- `Entry`  -  one aggregated mismatch row (a mismatch plus all positions it covers).
- `SchematicVerifier` / `BlockMismatch`  -  Litematica verifier instance and the individual mismatch record that hide/data rows operate on.
- `VerifierInventoryPreview`  -  the pinned before/after inventory comparison exposed to the tooltip renderer.

---

## 3. Class Declaration

```java
public interface LvcChangeViewerView
{
```

A plain interface: no super-interfaces, no constants, no default implementations. All eight members are abstract, and every implementation concern (caching, filtering, persistence) lives in `GuiLvcChangeViewer`.

---

## 4. `spatialGroups()`

```java
List<Group<Entry>> spatialGroups();
```

Returns the group snapshot the screen keeps in its `spatialGroups` field. The screen replaces it wholesale with `LvcVerifierDiffGroups.build(this.verifier)` in `refreshSpatialGroups()` (called from `initGui`), and resets it to `List.of()` when an overlay switch completes. `WidgetListLvcChangeViewerEntries.refreshBrowserEntries()` iterates it in order, assigning 1-based group numbers and skipping groups that fail `isGroupVisible`; `GuiLvcChangeViewer.allChangeEntries()`, `changeCounts()` and the selection helpers iterate it as well. The returned list is never null and must not be mutated.

---

## 5. `isGroupVisible()`

```java
boolean isGroupVisible(Group<Entry> group);
```

Iterates `Kind.values()` in declaration order and returns `true` as soon as a kind is accepted by `isKindVisible(kind)` and `group.entries(kind)` is non-empty. The screen therefore hides a whole group when the category filter excludes every kind it contains, even if the group still exists in the spatial snapshot. Expansion state is deliberately not consulted: a collapsed group with visible kinds remains visible so its row still renders.

---

## 6. `isGroupExpanded()`

```java
boolean isGroupExpanded(BlockPos groupAnchor);
```

Looks the anchor up in the screen's `Map<BlockPos, Boolean> groupExpanded` and returns `true` when absent, so newly discovered groups start expanded. The map is seeded per group with `putIfAbsent(anchor, true)` during `refreshSpatialGroups()`, populated from `LvcChangeViewerStateStore` by `restoreExpansionState()` in the constructor, and saved back by `saveExpansionState()` after every toggle and when an overlay switch completes.

---

## 7. `isKindExpanded()`

```java
boolean isKindExpanded(BlockPos groupAnchor, Kind kind);
```

Reads `kindExpanded`, keyed by the screen's `GroupKindKey` record of anchor plus kind, and returns `false` when the key is missing. `refreshSpatialGroups()` seeds each kind of each group with `putIfAbsent(key, LvcChangeEntry.mismatchCount(group, kind) > 0)`, so kinds that actually have mismatches open by default while empty ones stay closed; saved state restored in the constructor wins because it is written before the first `initGui()`.

---

## 8. `isKindVisible()`

```java
boolean isKindVisible(Kind kind);
```

Delegates to the screen's `filter.includes(kind)`. The filter is initialized from `LvcChangeViewerStateStore.filter(verifier, ChangeFilter.ALL)` and replaced by `setFilter(ChangeFilter)`, which also persists it, resynchronizes the selected mismatch positions and updates the render-through mismatch filter. This is the only place the category filter is consulted; `isGroupVisible` builds on it, and the list widget skips filtered-out kind rows before creating widgets.

---

## 9. `toggleExpanded()`

```java
void toggleExpanded(LvcChangeEntry entry);
```

Called by `WidgetLvcChangeViewerEntry.onMouseClickedImpl` when the click lands on the disclosure arrow. For a `GROUP` row with a non-null `groupAnchor`, it flips the `groupExpanded` entry; for a `KIND` row with non-null anchor and kind it flips the `kindExpanded` entry under `GroupKindKey`. Both branches then call `saveExpansionState()` and `getListWidget().refreshEntries()`. Any other row type, or a row missing its anchor/kind, is silently ignored, so no state is written and the list is not refreshed.

---

## 10. `verifier()`

```java
SchematicVerifier verifier();
```

Returns the screen's current `SchematicVerifier` field. It is assigned from `placement.getSchematicVerifier()` in the constructor and replaced in `finishOverlaySwitch()` when the placement and verifier are swapped for the new overlay revision; `hideMismatch()` and the Gitmatica verifier extension calls use the same field. Widgets rely on it for sort criteria and mismatch metadata, and it is non-null for the whole lifetime of the screen.

---

## 11. `hideMismatch()`

```java
void hideMismatch(BlockMismatch mismatch);
```

Delegates to `GitmaticaVerifiers.extension(this.verifier).gitmatica$hideMismatch(mismatch)` and then calls `initGui()` so `refreshSpatialGroups()` rebuilds the list without the hidden mismatch and the selection state is restored against the new rows. `WidgetLvcChangeViewerEntry.HideButtonListener` performs the null check on `entry.mismatch()` before calling, so this method assumes a non-null mismatch and does not validate it.

---

## 12. `lockedInventoryPreview()`

```java
@Nullable
VerifierInventoryPreview lockedInventoryPreview();
```

Walks `inventoryPreviewSelections` from the newest entry backwards and returns the first non-null `LvcChangeEntry.inventoryPreview()` it finds, otherwise `null`. That selection list is refreshed by the screen's selection handling and cleared when an overlay switch completes. `WidgetListLvcChangeViewerEntries` uses a non-null result to render the pinned comparison tooltip every frame and to disable hover previews (`shouldRenderHoverStuff()` returns false), which keeps the tooltip stable while the player moves the mouse.
