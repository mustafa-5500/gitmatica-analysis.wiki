# LvcProjectEditorState — Software Detailed Design

> **API Documentation:** [LvcProjectEditorState.md](./LvcProjectEditorState.md)  
> **Source File:** [LvcProjectEditorState.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/semantic/LvcProjectEditorState.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)


## Usage

Editor state is read synchronously on demand: `GuiLvcProjectEditor` calls `LvcSemanticProjectEditor.readState` on GUI refresh, and `LvcVersionWorkflow` calls it before deriving an update-areas region set. The read touches the manifest and the tracking-overlay placement on disk; it throws `IOException` when the project is not semantic, and a missing placement is reported through the `IOException` subtype `LvcUserActionException`. Callers treat any failure as "editor unavailable" and keep a null state. The record itself is a short-lived immutable snapshot with no lifecycle, epoch, or thread-affinity requirements.

---

## 1. Overview

`LvcProjectEditorState` decouples the project-editor GUI from the storage and overlay layers. The editor needs three values together — the project name for its title, the placement origin for the coordinate editor, and the region list for the sub-region widget — and it needs them to agree. Instead of letting the GUI re-read `LvcManifest` and `LvcSitePlacement` separately, `LvcSemanticProjectEditor.readState` resolves the active semantic project once and returns the values in this record. The unmodifiable region copy keeps the snapshot stable while the screen is open; edits are written back through `LvcSemanticProjectEditor` operations, which re-read the project, and the GUI then refreshes its state.

The record enforces only one structural invariant: `regions` is non-null, non-aliased and immutable. `projectName` and `placementOrigin` are trusted from the manifest and the required site placement; a blank manifest name or a malformed origin would be a storage bug or would already have been rejected upstream, so this type does not duplicate those checks. The owning GUI tolerates an absent state (`null`) and renders an empty region list in that case.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcProjectEditorState.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/semantic/LvcProjectEditorState.java
skinparam packageStyle rectangle

rectangle "LvcProjectEditorState.java" <<FileLevel>> as file_LvcProjectEditorState {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcProjectEditorState {
    component "LvcProjectEditorState.java::<b>LvcProjectEditorState()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcProjectEditorState_decomposition_light.puml) · [dark theme](LvcProjectEditorState_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.semantic;
```

```java
import java.util.List;
import net.minecraft.core.BlockPos;
import me.arnavpmr.lvc.model.LvcManifest;
```

- `java.util.List`  -  type of the `regions` component and its implicit accessor.
- `net.minecraft.core.BlockPos`  -  Minecraft block-position type used for the placement origin so the GUI can hand it straight to position widgets.
- `me.arnavpmr.lvc.model.LvcManifest`  -  supplies the nested `LvcManifest.Region` element type stored in the list.

The record depends on Minecraft only through `BlockPos`; it has no storage or overlay dependency, so the GUI can hold it without keeping a repository open.

---

## 3. Class Declaration

```java
public record LvcProjectEditorState(String projectName, BlockPos placementOrigin, List<LvcManifest.Region> regions)
{
```

A `public` record with three components, implicitly final and implementing no interfaces. The compact constructor below is the only declared member; the components are exposed through the implicit accessors `projectName()`, `placementOrigin()` and `regions()`.

---

## 4. Instance Fields

```java
private final String projectName;
private final BlockPos placementOrigin;
private final List<LvcManifest.Region> regions;
```

| Field | Type | Description |
|-------|------|-------------|
| `projectName` | `String` | Manifest project name; never mutated, expected non-blank. |
| `placementOrigin` | `BlockPos` | World-space origin of the active site placement; immutable value. |
| `regions` | `List<LvcManifest.Region>` | Unmodifiable snapshot of the site's sub-regions; replaced only by the constructor's copy. |

The three fields are the private final fields generated for the record components; their accessors are implicit.

---

## 5. Constructor

```java
public LvcProjectEditorState
```

Compact canonical constructor with a single piece of logic: `regions = List.copyOf(regions)`. `List.copyOf` rejects a null list or any null element with `NullPointerException`, so the snapshot can never contain a null region, and it copies the contents so later edits to the manifest's live list cannot leak into the open editor. `projectName` and `placementOrigin` are assigned by the compiler-generated field writes with no checks; validation of the name belongs to `LvcManifest` and validation of the origin to `LvcSitePlacement` plus the private `blockPosFromList` helper in `LvcSemanticProjectEditor`.
