# LvcTrackingOverlayRevisionTarget — Software Detailed Design

> **API Documentation:** [LvcTrackingOverlayRevisionTarget.md](./LvcTrackingOverlayRevisionTarget.md)  
> **Source File:** [LvcTrackingOverlayRevisionTarget.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevisionTarget.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)


## Usage

`LvcTrackingOverlayRevisionTarget` crosses the boundary between repository resolution and the world-overlay task: `LvcTrackingOverlayRevisionResolver.resolve` builds it in `LvcSemanticOverlayTask.init` by opening the repository with JGit on the client thread, and the task's `ADD_OVERLAY` step reads it in the same chunked tick context to decide which committed manifest and chunk objects to render. It is immutable and carries no JGit objects, so it can outlive the `Git`/`RevWalk` used to produce it. The record does not touch the world or the scheduler; it only pins the commit decision that the task later enforces with `validateRevisionHead`.

---

## 1. Overview

The record exists so the overlay task does not have to reopen the repository to decide what to render, and so the decision stays pinned to the `HEAD` observed when the user asked for the switch. `resolve` produces exactly three shapes: `CURRENT` yields `(head, head, false)`; `PARENT` yields `(head, parent, false)` when `head.getParentCount() > 0`; and `PARENT` on a root commit yields `(head, null, true)`, which makes the task build an air schematic instead of reading a parent tree. Keeping `headCommitId` separate from `sourceCommitId` is what lets `validateRevisionHead` detect that a commit landed between resolution and placement and fail with `"The project commit changed while switching the diff overlay"`.

`LvcTrackingOverlayRevisionResolver.displayName` is the other consumer: it formats `"<project> @ <8-char source>"` normally and `"<project> @ <8-char head>^ (air)"` for the air case, which becomes the Litematica placement name. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackingOverlayRevisionTarget.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevisionTarget.java
skinparam packageStyle rectangle

rectangle "LvcTrackingOverlayRevisionTarget.java" <<FileLevel>> as file_LvcTrackingOverlayRevisionTarget {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackingOverlayRevisionTarget {
    component "LvcTrackingOverlayRevisionTarget.java::<b>LvcTrackingOverlayRevisionTarget()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcTrackingOverlayRevisionTarget_decomposition_light.puml) · [dark theme](LvcTrackingOverlayRevisionTarget_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.overlay;
```

```java
import javax.annotation.Nullable;
```

- `javax.annotation.Nullable`  -  marks the `sourceCommitId` component as intentionally nullable for static analysis; it has no runtime effect.

---

## 3. Class Declaration

```java
public record LvcTrackingOverlayRevisionTarget(String headCommitId, @Nullable String sourceCommitId,
                                               boolean airSchematic)
{
```

A public record with three components and generated accessors `headCommitId()`, `sourceCommitId()` and `airSchematic()`, plus value-based `equals`/`hashCode`/`toString`. It declares no constructor or methods, so nothing validates the `airSchematic`/`sourceCommitId` pairing; the resolver is responsible for keeping it consistent.

---

## 4. Instance Fields

```java
private final String headCommitId;
private final String sourceCommitId;
private final boolean airSchematic;
```

| Field | Type | Description |
|-------|------|-------------|
| `headCommitId` | `String` | Full id of `HEAD` when the target was resolved; revision guard and descriptor fallback. Never null. |
| `sourceCommitId` | `String` | Full id of the commit to render, or `null` only for a parent request on a root commit. |
| `airSchematic` | `boolean` | `true` when the parent does not exist and the overlay must be built from air. |
