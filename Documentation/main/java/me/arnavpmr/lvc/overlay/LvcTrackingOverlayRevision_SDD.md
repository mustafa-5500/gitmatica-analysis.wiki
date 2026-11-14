# LvcTrackingOverlayRevision — Software Detailed Design

> **API Documentation:** [LvcTrackingOverlayRevision.md](./LvcTrackingOverlayRevision.md)  
> **Source File:** [LvcTrackingOverlayRevision.java](../../../../../../../../src/main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevision.java)

## Table of Contents

- [Usage](#usage)
- [1. Overview](#1-overview)
- [Decomposition Diagram](#decomposition-diagram)
- [2. Package Declaration & Imports](#2-package-declaration--imports)
- [3. Class Declaration](#3-class-declaration)
- [4. Instance Fields](#4-instance-fields)
- [5. Constructor](#5-constructor)
- [6. `serializedName()`](#6-serializedname)


## Usage

Overlay revision selection flows through this enum at three points: `GuiLvcChangeViewer` stores the revision currently displayed and swaps it when the revision button is pressed, `LvcSemanticOverlayTask` passes the requested constant to `LvcTrackingOverlayRevisionResolver.resolve`, and `LvcTrackingOverlayService.trackingOverlayRevision` maps a tracked placement back to `CURRENT` or `PARENT` from the persisted descriptor. Values are immutable and carry no state beyond their token, so they are safe to hold across ticks and to compare by identity. There is no resolution or I/O here  -  the enum only names the choice.

---

## 1. Overview

The enum gives type-safe names to the two snapshots Gitmatica compares in the world overlay, so code never passes around bare strings such as `"parent"`. Its only state is the serialized token, which is persisted through `LvcTrackingOverlayDescriptor` into `.git/lvc-cache/tracking-overlay.json` and compared on later loads: `LvcTrackingOverlayService.isSemanticTrackingCacheCurrent` treats a descriptor whose `revision` equals `PARENT.serializedName()` as not current, and `trackingOverlayRevision` returns `PARENT` only for a descriptor whose revision is that token and whose placement still matches. Every other case, including a missing or unreadable descriptor, resolves to `CURRENT`.

The constants are the input to `LvcTrackingOverlayRevisionResolver.resolve`, which reads `HEAD` and, for `PARENT`, its first parent; that resolver  -  not the enum  -  owns the repository access and the root-commit/air-schematic special case. Nested types: none.

---

## Decomposition Diagram

Function-level call decomposition for `LvcTrackingOverlayRevision.java`. The diagram shows which internal helpers call each other, which entry points act as the public surface, and which external APIs the implementation delegates to.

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
title Function Call Decomposition: main/java/me/arnavpmr/lvc/overlay/LvcTrackingOverlayRevision.java
skinparam packageStyle rectangle

rectangle "LvcTrackingOverlayRevision.java" <<FileLevel>> as file_LvcTrackingOverlayRevision {
  rectangle "Top-Level Functions" <<ClassLevel>> as globals_LvcTrackingOverlayRevision {
    component "LvcTrackingOverlayRevision.java::<b>serializedName()</b>" <<FunctionLevel>> as m_1
  }
}

@enduml
```

PlantUML sources: [light theme](LvcTrackingOverlayRevision_decomposition_light.puml) · [dark theme](LvcTrackingOverlayRevision_decomposition_dark.puml)

---

## 2. Package Declaration & Imports

```java
package me.arnavpmr.lvc.overlay;
```

The enum declares no imports; its only member type is `java.lang.String`, so the file contains no `import` statements.

---

## 3. Class Declaration

```java
public enum LvcTrackingOverlayRevision
{
```

A public enum with two constants and no implemented interfaces beyond the implicit `java.lang.Enum`. `serializedName()` has default (package-private) access, which keeps the persisted token readable only by the overlay package.

---

## 4. Instance Fields

```java
CURRENT("current"),
PARENT("parent");

private final String serializedName;
```

| Field | Type | Description |
|-------|------|-------------|
| `CURRENT` | `LvcTrackingOverlayRevision` | Constant for the `HEAD` snapshot; constructed with `"current"`. |
| `PARENT` | `LvcTrackingOverlayRevision` | Constant for the first-parent snapshot; constructed with `"parent"`. |
| `serializedName` | `String` | Token persisted in the overlay descriptor; assigned once by the constructor and immutable afterwards. |

---

## 5. Constructor

```java
LvcTrackingOverlayRevision(String serializedName)
```

Declared without an access modifier, so it is private to the enum and only the compiler's constant initialization can call it. The JVM invokes it once per constant in declaration order when the enum class is initialized. The body assigns `serializedName` directly and performs no null check, trimming, case folding or uniqueness check; duplicate tokens still produce distinct constants.

---

## 6. `serializedName()`

```java
String serializedName()
```

Returns the token stored at construction. `LvcTrackingOverlayService` passes it to the `LvcTrackingOverlayDescriptor` constructor when creating a revision-specific overlay, and reads it back through the descriptor's `revision()` accessor using `PARENT.serializedName().equals(...)`, making the returned string the persisted identity of the constant. The method is package-private, has no side effects, and never returns null.
