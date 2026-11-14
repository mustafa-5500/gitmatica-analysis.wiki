# LvcTrackingOverlay — Software Detailed Design

> **API Documentation:** [LvcTrackingOverlay.md](./LvcTrackingOverlay.md)  
> **Source File:** [LvcTrackingOverlay.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlay.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)


## Usage

`LvcTrackingOverlay` is created and consumed on the client thread while a world is loaded: the service builds it when it adds, restores or refreshes a Litematica placement, and the GUI swaps its `placement`/`verifier` pair from it after a revision switch finishes. It is a pure value record with no registration, cleanup or scheduling side effects of its own; teardown is performed separately by `LvcTrackingOverlayService.removeTrackingOverlay`, which reads the placement from the record. Instances are short-lived handles and are replaced, not mutated, whenever verification restarts.

---

## 1. Overview

The record groups the three facts that must stay consistent for a tracking overlay: where it is drawn (`placement`), which verifier reports mismatches (`verifier`), and whether that verifier has a run worth observing (`verifierStarted`). The service creates it only after making the placement live — adding it to `DataManager.getSchematicPlacementManager()` and focusing it, or reusing a placement that is already registered — so the record doubles as evidence that the placement is live; `wrapExistingPlacement` builds the same shape from a placement that survived a game restart, and `restartVerifier` builds a replacement after calling `startVerification` or `reset`. The invariant held by all three construction sites is `verifier == placement.getSchematicVerifier()`; `verifierStarted` is best-effort and can be `false` even when old mismatch results are still rendered (for example when the verifier was reset after a dimension mismatch).

The record is not stored on disk. Only the separate `LvcTrackingOverlayDescriptor` is persisted, so after a restart the service must rediscover the placement and wrap it. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackingOverlay.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlay.java
skinparam packageStyle rectangle

rectangle "LvcTrackingOverlay.java" <<FileLevel>> as file_LvcTrackingOverlay {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackingOverlay {
    component "LvcTrackingOverlay.java::<b>LvcTrackingOverlay()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcTrackingOverlay_decomposition_light.puml) · [dark theme](LvcTrackingOverlay_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.overlay;
```

```java
import fi.dy.masa.litematica.schematic.placement.SchematicPlacement;
import fi.dy.masa.litematica.schematic.verifier.SchematicVerifier;
```

- Litematica placement types  -  `SchematicPlacement` is the render/placement handle, and `SchematicVerifier` is the mismatch checker owned by that placement.

---

## 3. Class Declaration

```java
public record LvcTrackingOverlay(SchematicPlacement placement, SchematicVerifier verifier, boolean verifierStarted)
{
```

A public record, implicitly final, with three components, generated accessors `placement()`, `verifier()` and `verifierStarted()`, and value-based `equals`/`hashCode`/`toString`. It declares no explicit constructor or methods, so it cannot validate the invariant `verifier == placement.getSchematicVerifier()`; that invariant is maintained by the service.

---

## 4. Instance Fields

```java
private final SchematicPlacement placement;
private final SchematicVerifier verifier;
private final boolean verifierStarted;
```

| Field | Type | Description |
|-------|------|-------------|
| `placement` | `SchematicPlacement` | The registered Litematica placement rendering the tracking cache schematic; the service focuses it when creating the overlay. |
| `verifier` | `SchematicVerifier` | Verifier owned by `placement`; used to attach completion listeners, restart verification, and feed the change viewer. |
| `verifierStarted` | `boolean` | `true` only when a verification run was started, or was found active/paused/finished on a wrapped placement; gates listener attachment. |
