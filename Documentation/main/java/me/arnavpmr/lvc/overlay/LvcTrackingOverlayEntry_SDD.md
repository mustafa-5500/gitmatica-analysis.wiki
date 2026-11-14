# LvcTrackingOverlayEntry — Software Detailed Design

> **API Documentation:** [LvcTrackingOverlayEntry.md](./LvcTrackingOverlayEntry.md)  
> **Source File:** [LvcTrackingOverlayEntry.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayEntry.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)


## Usage

The entry lives only in memory, inside `LvcTrackingOverlayRegistry`'s map keyed by the normalized repository path, and is created and read entirely by `LvcTrackingOverlayService` on the client thread. It is built by `trackOverlay` when an overlay is added, restored, focused or refreshed, and by `persistedEntryIfCurrent` when the service reattaches to a placement that survived a restart; `LvcTrackingOverlayRegistry.remove` returns the removed entry so teardown can reach the placement. Nothing here schedules work or performs I/O; the service writes the descriptor separately when the entry carries one.

---

## 1. Overview

The entry exists because the service needs both the live Litematica objects and the metadata that says which commit/cache they represent, while the registry itself is keyed by repository path and must stay independent of descriptor parsing. `trackOverlay` sticks the pair together and, when `descriptor != null`, persists it through `LvcTrackingOverlayDescriptorStore.write`; only a successful write also removes other tracking placements and prunes stale cache files. When the descriptor is `null`, the service keeps the overlay but cannot prove it matches a later `HEAD`, so `entryMatchesTarget` falls back to `isSemanticTrackingCacheCurrent`. The pair is treated as immutable: refreshed verification produces a new `LvcTrackingOverlay` and a new entry.

`equals`/`hashCode` are value-based over both components, but service code only ever reads the parts through `overlay()` and `descriptor()`. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackingOverlayEntry.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayEntry.java
skinparam packageStyle rectangle

rectangle "LvcTrackingOverlayEntry.java" <<FileLevel>> as file_LvcTrackingOverlayEntry {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackingOverlayEntry {
    component "LvcTrackingOverlayEntry.java::<b>LvcTrackingOverlayEntry()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcTrackingOverlayEntry_decomposition_light.puml) · [dark theme](LvcTrackingOverlayEntry_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.overlay;
```

```java
import javax.annotation.Nullable;
```

- `javax.annotation.Nullable`  -  marks the `descriptor` component as intentionally nullable for static analysis; it has no runtime effect.

---

## 3. Class Declaration

```java
record LvcTrackingOverlayEntry(LvcTrackingOverlay overlay, @Nullable LvcTrackingOverlayDescriptor descriptor)
{
```

A package-private record: no `public` modifier, so the type cannot be named outside `me.arnavpmr.lvc.overlay`. It has two components with generated accessors `overlay()`/`descriptor()` and value-based `equals`/`hashCode`/`toString`, and declares no constructor or methods, so it imposes no null checks of its own beyond the annotations.

---

## 4. Instance Fields

```java
private final LvcTrackingOverlay overlay;
private final LvcTrackingOverlayDescriptor descriptor;
```

| Field | Type | Description |
|-------|------|-------------|
| `overlay` | `LvcTrackingOverlay` | Live overlay handle tracked for the repository; its placement is registered with Litematica and is the object later removed or focused. |
| `descriptor` | `LvcTrackingOverlayDescriptor` | Optional metadata (commit, site, dimension, cache file, overlay name, revision); `null` means metadata was unavailable and no descriptor file was written. |
