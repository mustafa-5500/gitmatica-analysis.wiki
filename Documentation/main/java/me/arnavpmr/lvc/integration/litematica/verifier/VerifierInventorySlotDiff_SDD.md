# VerifierInventorySlotDiff — Software Detailed Design

> **API Documentation:** [VerifierInventorySlotDiff.md](./VerifierInventorySlotDiff.md)  
> **Source File:** [VerifierInventorySlotDiff.java](../../../../../../../../../../src/main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventorySlotDiff.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `getOverlayColor()`](#6-getoverlaycolor)
- [7. `getRenderColor()`](#7-getrendercolor)


## Usage

The enum sits between Litematica's verifier inventory comparison and Gitmatica's two render paths. `VerifierInventoryPreview` classifies slots while a preview is constructed, then [`VerifierInventoryOverlay`](./VerifierInventoryOverlay.md) reads the color during container-screen drawing, and the preview's `renderColor()` reads it for the in-world highlight. The constants are immutable and created at class initialization, so there is no lifecycle, no mutable state, and no thread affinity beyond the client UI/render thread that reads them.

---

## 1. Overview

`VerifierInventorySlotDiff` is the shared vocabulary for "how does this slot differ" plus the palette for drawing that difference. Folding the colors into the constants keeps the comparison code (`VerifierInventoryPreview.classify`) and the two drawing paths (`VerifierInventoryOverlay` for slots, `VerifierInventoryPreview.renderColor()` for the block-level highlight) from drifting: a single table decides that added is green, removed is red and changed is yellow.

The table itself is:

- `MATCH` - overlay `0`, render color `null`; the state means "draw nothing".
- `ADDED` - overlay `0x8030FF30`, render color `Color4f.fromColor(0x30FF30, 1f)`.
- `REMOVED` - overlay `0x80FF3030`, render color `Color4f.fromColor(0xFF3030, 1f)`.
- `CHANGED` - overlay `0x80FFFF30`, render color `Color4f.fromColor(0xFFFF30, 1f)`.

The invariant protected by the type is that `renderColor` may be `null` only for `MATCH`; every other constant supplies a color. Overlay colors carry `0x80` alpha so the item icon stays visible underneath, while render colors are built with `Color4f.fromColor(rgb, 1f)`, i.e. fully opaque.

Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `VerifierInventorySlotDiff.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/integration/litematica/verifier/VerifierInventorySlotDiff.java
skinparam packageStyle rectangle

rectangle "VerifierInventorySlotDiff.java" <<FileLevel>> as file_VerifierInventorySlotDiff {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_VerifierInventorySlotDiff {
    component "VerifierInventorySlotDiff.java::<b>getOverlayColor()</b>" <<FunctionLevel>> as m_1
    component "VerifierInventorySlotDiff.java::<b>getRenderColor()</b>" <<FunctionLevel>> as m_2
  }
}

@enduml
```

PlantUML sources: [light theme](VerifierInventorySlotDiff_decomposition_light.puml) · [dark theme](VerifierInventorySlotDiff_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.integration.litematica.verifier;
```

```java
import fi.dy.masa.malilib.util.data.Color4f;
```

- MaLiLib (`Color4f`)  -  render-side color holder shared with Litematica's overlay rendering code.

---

## 3. Class Declaration

```java
public enum VerifierInventorySlotDiff
{
```

A plain public enum with an explicit constructor: the four constants are the complete and only set of instances, and no interface is implemented.

---

## 4. Instance Fields

```java
private final int overlayColor;
private final Color4f renderColor;
```

| Field | Type | Description |
|-------|------|-------------|
| `overlayColor` | `int` | ARGB fill color for the GUI slot overlay; assigned once per constant by the constructor, never mutated. |
| `renderColor` | `Color4f` | Render-side color, assigned once per constant; `null` for `MATCH` only. |

---

## 5. Constructor

```java
VerifierInventorySlotDiff(int overlayColor, Color4f renderColor)
```

Called once for each constant in declaration order; it assigns both arguments directly to the fields with no validation or normalization. `MATCH` passes `0` and `null`, `ADDED`/`REMOVED`/`CHANGED` pass semi-transparent ARGB overlays and opaque `Color4f` values. As with every enum, the constructor is implicitly private, so no code outside the constant list can create additional diff states.

---

## 6. `getOverlayColor()`

```java
public int getOverlayColor()
```

Returns the stored `overlayColor` verbatim. `VerifierInventoryOverlay.drawStackInternal` uses it as the fill color of a 16x16 `RenderUtils.drawRect` over the slot, after returning early for `MATCH`; `setSlotToExpectedItem` instead compares against `REMOVED` before replacing a slot with its expected stack. No guard or conversion happens here, so callers are responsible for not painting `MATCH`.

---

## 7. `getRenderColor()`

```java
public Color4f getRenderColor()
```

Returns the stored `renderColor`, which is `null` only for `MATCH`. `VerifierInventoryPreview.renderColor()` scans the slot diffs, returns the `REMOVED` color immediately, and otherwise prefers `CHANGED` over `ADDED`, finally falling back to the `CHANGED` color, so the null value never reaches the renderer. The method has no side effects and is safe to call from the client render thread.
